# Raport bezpieczeństwa

- **Data skanu:** 2026-11-20
- **Wersja Trivy:** 0.76.2
- **Zakres:** `--severity HIGH,CRITICAL`, bez `--ignore-unfixed` i z tą opcją.

## Zestawienie

Rozmiary odczytano z `docker image inspect` (1 MB = 1 000 000 bajtów). Podatności zsumowano ze wszystkich sekcji skanu; kolumny „z poprawką” to wynik z `--ignore-unfixed`.

| Obraz | Rozmiar | HIGH — wszystkie | CRITICAL — wszystkie | HIGH — z poprawką | CRITICAL — z poprawką |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `breach-checker-backend:dev` | 227,40 MB | 50 | 0 | 3 | 0 |
| `breach-checker-backend:prod` | 211,52 MB | 48 | 0 | 1 | 0 |
| `breach-checker-frontend:przed` | 229,04 MB | 27 | 1 | 27 | 1 |
| `breach-checker-frontend:prod` | 93,67 MB | 0 | 0 | 0 | 0 |

## Decyzje i dalsze działania

Frontend ma multi-stage, dzięki czemu Node.js, npm i HTMLHint nie trafiają do obrazu produkcyjnego.
Oba obrazy produkcyjne przebudowano z `--pull`, ale wynik się nie zmienił, ponieważ ich bazy były już aktualne.
W backendzie pozostaje 47 wykryć HIGH bez dostępnej poprawki wskazanej przez Trivy dla używanych pakietów Debiana, więc samo przebudowanie obrazu ich nie usuwa.
Jedna podatność HIGH ma poprawkę: `zlib1g` / `CVE-2026-85091` wymaga aktualizacji do `1:1.3.dfsg+really1.3.1-1+deb13u1`, której obecny obraz bazowy jeszcze nie zawiera.
Następny skan zostanie wykonany 2026-11-27 albo wcześniej po aktualizacji pakietów lub obrazów bazowych.

