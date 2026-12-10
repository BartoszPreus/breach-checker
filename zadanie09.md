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