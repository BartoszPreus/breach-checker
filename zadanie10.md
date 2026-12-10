# Zadanie 10

## 1. Utwardzenie backendu i usługi log

Stan Podów backendu w trakcie pierwszej próby (sam `securityContext`, bez zapisywalnego `/tmp`):
```
PS> kubectl get pods -l app=backend
NAME                      READY   STATUS      RESTARTS        AGE
backend-5dd5cf596-lzzmk   0/1     Completed   2 (7m11s ago)   7m14s
backend-5dd5cf596-wbwkz   1/1     Running     2 (7m10s ago)   7m14s
backend-fd448cb59-22fdh   1/1     Running     0               2s
backend-fd448cb59-cr4bt   0/1     Error       0               3s

PS> kubectl get pods -l app=backend
NAME                      READY   STATUS   RESTARTS      AGE
backend-fd448cb59-22fdh   0/1     Error    3 (42s ago)   60s
backend-fd448cb59-cr4bt   0/1     Error    3 (46s ago)   61s
```

Strona w tym czasie:
```
PS> '{"hash":"7c4a8d09ca3762af61e59520943dc26494f8941b"}' | curl.exe -s -w " kod: %{http_code}\n" -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
<html>
<head><title>502 Bad Gateway</title></head>
...
 kod: 502
```

Błąd z logów nowego Poda:
```
FileNotFoundError: [Errno 2] No usable temporary directory found in ['/tmp', '/var/tmp', '/usr/tmp', '/app']
```

Wyniki po dodaniu zapisywalnego `/tmp` (emptyDir, medium: Memory):
```
PS> kubectl exec deploy/backend -- id
uid=999(appuser) gid=999(appuser) groups=999(appuser)

PS> kubectl exec deploy/backend -- touch /etc/test
touch: cannot touch '/etc/test': Read-only file system
command terminated with exit code 1

PS> kubectl exec deploy/backend -- touch /tmp/test

PS> kubectl exec deploy/backend -- grep CapEff /proc/1/status
CapEff: 0000000000000000

PS> kubectl exec deploy/log -- touch /app/test
touch: cannot touch '/app/test': Read-only file system
command terminated with exit code 1
```

Klucze z docker-compose.yml mają w manifeście odpowiedniki: `read_only: true` → `securityContext.readOnlyRootFilesystem: true`, `cap_drop: [ALL]` → `securityContext.capabilities.drop: ["ALL"]`, `security_opt: no-new-privileges:true` → `securityContext.allowPrivilegeEscalation: false`, a `tmpfs: /tmp` → wolumen `emptyDir` z `medium: Memory` podłączony w `volumeMounts` pod `/tmp`. Przy zmianie wzoru Poda Deployment robi aktualizację stopniową: tworzy nowy ReplicaSet i usuwa stare Pody dopiero wtedy, gdy nowe są gotowe - stare repliki obsługują ruch do tego czasu. U mnie strona przestała jednak działać (502), bo manifest nie ma readinessProbe: Kubernetes uznał nowy Pod za gotowy, gdy tylko proces wystartował (gunicorn zdążył wypisać „Listening at"), więc usunął stare Pody, zanim nowe zdążyły się wywrócić - bez sondy gotowości Running nie oznacza, że usługa działa. `CapEff: 0000000000000000` oznacza, że proces w kontenerze nie ma żadnych efektywnych uprawnień jądra (capabilities) - nawet gdyby ktoś przejął backend, nie zmieni właściciela plików, nie zwiąże portu poniżej 1024 ani nie wykona innych operacji uprzywilejowanych.


## 2. Dane w emptyDir i cache

```
PS> '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' | curl.exe -s -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
{"found":false}

PS> kubectl exec deploy/db -- psql -U breach -d breachdb -c "INSERT INTO leaked_hashes VALUES ('bc45408273d7e1914b741c3407b0b559764f7876');"
INSERT 0 1

PS> kubectl exec deploy/redis -- redis-cli DEL bc45408273d7e1914b741c3407b0b559764f7876
1

PS> (curl jak wyżej)
{"found":true}

PS> kubectl delete pod -l app=db
pod "db-99dccd974-bzcn6" deleted from default namespace

PS> kubectl get pods -l app=db -w
NAME                 READY   STATUS    RESTARTS   AGE
db-99dccd974-bmf92   1/1     Running   0          3s

PS> (curl jak wyżej)
{"found":true}

PS> kubectl exec deploy/db -- psql -U breach -d breachdb -c "SELECT count(*) FROM leaked_hashes;"
 count
-------
    89
(1 row)

PS> kubectl exec deploy/redis -- redis-cli DEL bc45408273d7e1914b741c3407b0b559764f7876
1

PS> (curl jak wyżej)
{"found":false}
```

Linie z logów backendu (`kubectl logs -l app=backend --prefix --tail 50 | Select-String "bc454"`, pogrupowane według Poda):
```
[pod/backend-69db88c886-sb9xx/backend] check: hash=bc454... cache=miss
[pod/backend-69db88c886-sjj8w/backend] check: hash=bc454... cache=miss
[pod/backend-69db88c886-sjj8w/backend] check: hash=bc454... cache=hit
[pod/backend-69db88c886-sjj8w/backend] check: hash=bc454... cache=miss
```

Po usunięciu Poda bazy backend nadal odpowiadał true, bo wynik był zapisany w Redisie (cache=hit) - przy trafieniu backend w ogóle nie pyta bazy, a Redis działa w osobnym Podzie, którego usunięcie bazy nie dotknęło. Dane bazy zniknęły razem z Podem: katalog `/var/lib/postgresql/data` był wolumenem emptyDir, który żyje dokładnie tyle co Pod, więc nowy Pod dostał pusty katalog. Obraz postgres uruchamia skrypty z `/docker-entrypoint-initdb.d` tylko przy pustym katalogu danych, dlatego init.sql z ConfigMap wykonał się ponownie i wczytał próbkę od nowa - stąd count 89 zamiast 90, a dodany skrót przepadł. W Compose wolumen pgdata jest niezależny od kontenera i przetrwa `docker compose down` i `up` (usuwa go dopiero `down -v`), więc dodany skrót zostałby w bazie, a init.sql nie wykonałby się drugi raz.

## 3. Skalowanie i awaria usługi log

```
PS> kubectl scale deployment backend --replicas 3
deployment.apps/backend scaled

PS> kubectl get pods -l app=backend
NAME                       READY   STATUS    RESTARTS   AGE
backend-69db88c886-hklcm   1/1     Running   0          3s
backend-69db88c886-sb9xx   1/1     Running   0          6m11s
backend-69db88c886-sjj8w   1/1     Running   0          6m12s

PS> kubectl exec deploy/frontend -- nslookup backend
Server:         10.96.0.10
Address:        10.96.0.10:53

** server can't find backend.cluster.local: NXDOMAIN
** server can't find backend.svc.cluster.local: NXDOMAIN

Name:   backend.default.svc.cluster.local
Address: 10.107.134.2

command terminated with exit code 1
```

Linie logów z trzech różnych Podów (`kubectl logs -l app=backend --prefix --tail 5`, fragment):
```
[pod/backend-69db88c886-hklcm/backend] check: hash=7c4a8... cache=hit
[pod/backend-69db88c886-sb9xx/backend] check: hash=7c4a8... cache=miss
[pod/backend-69db88c886-sjj8w/backend] check: hash=7c4a8... cache=hit
```

Liczba Podów po `kubectl apply -f k8s/backend.yaml`:
```
PS> kubectl get pods -l app=backend
NAME                       READY   STATUS    RESTARTS   AGE
backend-69db88c886-sb9xx   1/1     Running   0          7m10s
backend-69db88c886-sjj8w   1/1     Running   0          7m11s
```

Czas odpowiedzi przy zatrzymanej usłudze log (`kubectl scale deployment log --replicas 0`):
```
PS> '{"hash":"7c4a8d09ca3762af61e59520943dc26494f8941b"}' | curl.exe -s -w " czas: %{time_total}s\n" -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
{"found":true}
 czas: 0.010049s
```

`nslookup backend` przy trzech replikach zwraca jeden adres - wirtualny ClusterIP Service'u (10.107.134.2), a nie adresy Podów; w Compose przy `--scale backend=3` nazwa backend zwraca trzy adresy, po jednym na każdy kontener. Frontendu nie trzeba było restartować, bo nginx zna tylko stały adres Service'u, a rozdzielaniem ruchu na aktualne Pody zajmuje się klaster (kube-proxy), który sam dopisuje nową replikę do listy endpoints - w Compose nginx zapamiętałby adresy z chwili startu i nowej repliki by nie widział. `kubectl apply` zmniejszył liczbę replik z powrotem do 2, bo źródłem prawdy o stanie pożądanym jest manifest w repozytorium (`replicas: 2`), a `kubectl scale` był tylko ręczną zmianą, którą apply nadpisał. Zatrzymana usługa log spowolniła odpowiedź znacznie mniej niż w Compose, bo nazwa log nie zniknęła z DNS klastra - Service istnieje dalej ze swoim ClusterIP, tylko bez endpoints, więc połączenie jest od razu odrzucane i backend natychmiast przechodzi do obsługi wyjątku; w Compose zatrzymany kontener znikał z DNS, a backend kilka sekund czekał na rozwiązanie nazwy, czego timeout=1 nie obejmuje.