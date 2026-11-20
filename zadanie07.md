# Zadanie 1 — Raport podatności

Data skanu: 2026-11-20. Trivy: 0.76.2.

```
docker build --pull -t breach-checker-frontend:prod frontend
docker build --pull -t breach-checker-backend:prod backend
```

Oba obrazy zbudowały się poprawnie. Skany wykonano z `--severity HIGH,CRITICAL`, na tej samej bazie podatności przed i po przebudowie. Podsumowania wypisano w formacie `template`, żeby pokazać `Total: 0` także dla sekcji bez podatności.

## Backend — bez --ignore-unfixed

```text
breach-checker-backend:prod (debian 13.7)
Total: 48 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 48, CRITICAL: 0)

Python
Total: 0 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 0, CRITICAL: 0)
```

## Backend — z --ignore-unfixed

```text
breach-checker-backend:prod (debian 13.7)
Total: 1 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 1, CRITICAL: 0)

Python
Total: 0 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 0, CRITICAL: 0)
```

## Frontend — bez --ignore-unfixed

```text
breach-checker-frontend:prod (alpine 3.24.4)
Total: 0 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 0, CRITICAL: 0)
```

## Frontend — z --ignore-unfixed

```text
breach-checker-frontend:prod (alpine 3.24.4)
Total: 0 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 0, CRITICAL: 0)
```

Ponowne `--pull` nie zmieniło wyniku żadnego obrazu: backend nadal ma 48 HIGH i 0 CRITICAL, a frontend 0 HIGH i 0 CRITICAL, ponieważ używane bazy były już aktualne.
Większa różnica między frontendem `:przed` i `:prod` wynika z wcześniejszego usunięcia narzędzi Node.js przez multi-stage i nowszej bazy nginx, natomiast w backendzie nadal zostają podatności pakietów Debiana.

Pełne zestawienie czterech obrazów i decyzje są w `SECURITY.md`.

# Zadanie 2 — Utwardzenie kontenera

Do backendu w `docker-compose.yml` dodałem:

```yaml
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
```

```
docker compose -f docker-compose.yml up -d --build
```

Backend zakończył działanie z kodem 255. Ostatnia linia błędu z `docker compose -f docker-compose.yml logs backend`:

```text
backend-1  | FileNotFoundError: [Errno 2] No usable temporary directory found in ['/tmp', '/var/tmp', '/usr/tmp', '/app']
```

Gunicorn nie mógł utworzyć pliku tymczasowego. Dodałem do backendu:

```yaml
    tmpfs:
      - /tmp
```

Po ponownym `docker compose -f docker-compose.yml up -d --build` backend miał status `healthy`.

```
docker compose exec -T backend touch /etc/test
touch: cannot touch '/etc/test': Read-only file system
```

```
docker compose exec -T backend touch /tmp/test
```

Polecenie nie wypisało błędu i zakończyło się kodem 0.

```
docker compose exec -T backend grep CapEff /proc/1/status
CapEff:	0000000000000000
```

Powrót do konfiguracji deweloperskiej:

```
docker compose up -d --build
docker compose exec -T backend pytest
============================= test session starts ==============================
platform linux -- Python 3.12.15, pytest-8.4.2, pluggy-1.7.0
rootdir: /app
collected 7 items

tests/test_check.py .......                                              [100%]

============================== 7 passed in 0.13s ===============================
```

`read_only` blokuje zmiany w systemie plików kontenera, a `USER appuser` tylko uruchamia proces jako użytkownik bez roota, który nadal może zapisywać w katalogach, do których ma uprawnienia.
`cap_drop: ALL` odbiera dodatkowe uprawnienia jądra, a `no-new-privileges` blokuje zdobycie nowych uprawnień, np. przez program z ustawionym setuid.
`tmpfs` daje Gunicornowi zapisywalny `/tmp` w pamięci, a w trybie deweloperskim bind mount `/app` pozostaje zapisywalny i testy przechodzą.

# Zadanie 3 — Sekret w usuniętym pliku

Ćwiczenie wykonałem w osobnym katalogu poza projektem. W `klucz.txt` wpisałem `tajny-klucz-Bartosz`, a w `Dockerfile.plik`:

```dockerfile
FROM alpine:3.22
COPY klucz.txt /tmp/klucz.txt
RUN test -s /tmp/klucz.txt && echo "pobieram zależność z kluczem"
RUN rm /tmp/klucz.txt
```

```
docker build -t sekret-demo:plik -f Dockerfile.plik .
docker run --rm sekret-demo:plik ls /tmp
```

`ls /tmp` nie wypisało żadnych plików.

```
docker history sekret-demo:plik
IMAGE          CREATED         CREATED BY                                      SIZE      COMMENT
d014a8b7a65f   2 seconds ago   RUN /bin/sh -c rm /tmp/klucz.txt # buildkit     8.19kB    buildkit.dockerfile.v0
<missing>      2 seconds ago   RUN /bin/sh -c test -s /tmp/klucz.txt && ech…   4.1kB     buildkit.dockerfile.v0
<missing>      2 seconds ago   COPY klucz.txt /tmp/klucz.txt # buildkit        12.3kB    buildkit.dockerfile.v0
<missing>      2 weeks ago     CMD ["/bin/sh"]                                 0B        buildkit.dockerfile.v0
<missing>      2 weeks ago     ADD alpine-minirootfs-3.22.8-x86_64.tar.gz /…   8.97MB    buildkit.dockerfile.v0
```

Odzyskanie pliku z warstwy:

```powershell
docker save -o obraz.tar sekret-demo:plik
mkdir obraz
tar -xf obraz.tar -C obraz
Get-ChildItem obraz/blobs/sha256 -File | Where-Object { tar -tf $_.FullName 2>$null | Select-String '^tmp/klucz.txt$' } | ForEach-Object { tar -xOf $_.FullName tmp/klucz.txt }
```

Wynik:

```text
tajny-klucz-Bartosz
```

Po ćwiczeniu usunąłem `obraz.tar` i katalog `obraz`.

`RUN rm` usunęło plik z końcowego widoku kontenera, ale jego zawartość nadal była we wcześniejszej warstwie utworzonej przez `COPY`.
Klucz należało przekazać przez `docker build --secret` i odczytać w `RUN --mount=type=secret`, wtedy nie zostałby zapisany w warstwie obrazu.
