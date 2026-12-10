# Zadanie 9

## 1. Metryki usługi log

Wynik `docker compose exec prometheus wget -qO- http://log:5001/metrics` (linie z log_attempts_total):
```
# HELP log_attempts_total Liczba zarejestrowanych prób sprawdzenia hasła
# TYPE log_attempts_total counter
log_attempts_total{found="true"} 3.0
log_attempts_total{found="false"} 4.0
```

Wartości z panelu w Grafanie (Table view):
- found="true": 3
- found="false": 4

Etykietą licznika jest tylko found, bo hash_prefix to fragment skrótu sprawdzanego hasła - zapisany w Prometheusie razem z czasem pozwalałby śledzić, jakie hasła sprawdzano, a metryki są przechowywane długo i oglądane przez wiele osób. Drugi powód to liczba szeregów czasowych: każda unikalna wartość etykiety tworzy osobny szereg, a hash_prefix ma 16^5 ≈ 1 mln możliwych wartości, co zapchałoby Prometheusa, podczas gdy found daje tylko dwa szeregi. Po `docker compose up -d --build log` licznik zaczyna od zera, bo jest trzymany tylko w pamięci procesu - nowy obraz oznacza nowy kontener i nowy proces, więc poprzednie wartości znikają. Prometheus traktuje taki spadek jako reset licznika (funkcje rate/increase to uwzględniają), a historia sprzed restartu zostaje w jego bazie.

## 2. Usługa log w pipeline

Zielone uruchomienie z jobem build-log:
https://github.com/BartoszPreus/breach-checker/actions/runs/48655822472

Wynik kroku „Usługa log zapisała próbę" (job verify):
```
Run docker compose logs log | grep "'hash_prefix': '7c4a8'"
log-1  | log: {'time': '2026-12-10T21:52:15+00:00', 'hash_prefix': '7c4a8', 'found': True}
```

Backend celowo ukrywa awarię usługi log (timeout i obsługa wyjątku), więc użytkownik dostaje tę samą poprawną odpowiedź niezależnie od tego, czy log działa - sam test odpowiedzi nie wykryłby zepsutego obrazu log. Dlatego test dymny sprawdza log usługi log: tylko tam widać, że opublikowany obraz log faktycznie przyjął i zapisał próbę.

## 3. Cache - szybko, ale nieaktualnie

```
PS> '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' | curl.exe -s -w " czas: %{time_total}s\n" -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
{
  "found": false
}
 czas: 0.023650s

PS> docker compose exec db psql -U breach -d breachdb -c "INSERT INTO leaked_hashes VALUES ('bc45408273d7e1914b741c3407b0b559764f7876');"
INSERT 0 1

PS> (curl jak wyżej)
{
  "found": false
}
 czas: 0.013151s

PS> docker compose exec redis redis-cli TTL bc45408273d7e1914b741c3407b0b559764f7876
(integer) 260

PS> docker compose exec redis redis-cli DEL bc45408273d7e1914b741c3407b0b559764f7876
(integer) 1

PS> (curl jak wyżej)
{
  "found": true
}
 czas: 0.012345s

PS> docker compose stop redis
PS> (curl jak wyżej)
{
  "found": true
}
 czas: 3.982061s
```

Linie z logów backendu:
```
backend-1  | check: hash=bc454... cache=miss
backend-1  | check: hash=bc454... cache=hit
backend-1  | check: hash=bc454... cache=miss
backend-1  | check: hash=bc454... cache=niedostępny
```

Backend odpowiadał false, choć skrót był już w bazie, bo wynik „nie ma w wycieku" został wcześniej zapisany w Redisie z TTL 300 s - przy trafieniu w cache (cache=hit) backend w ogóle nie pyta bazy, więc przez czas życia klucza zwraca nieaktualny wynik. Można to naprawić na dwa sposoby: unieważniać (usuwać, DEL) klucz w cache przy każdym dodaniu skrótu do bazy albo skrócić TTL, szczególnie dla wyników negatywnych (np. nie cache'ować wyników "0" wcale). Gdyby w find_cached nie było except redis.RedisError, przy zatrzymanym Redisie wyjątek połączenia przerwałby obsługę żądania i użytkownik dostałby błąd 500 zamiast wyniku - cache stałby się warunkiem koniecznym działania aplikacji. Dzięki obsłudze wyjątku backend pyta bazę bezpośrednio: odpowiada wolniej (ok. 4 s zamiast setnych sekundy), ale poprawnie.