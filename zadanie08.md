# Zadanie 8

## 1. Frontend w pipeline

Uruchomienie z nieudanym build-frontend:
https://github.com/BartoszPreus/breach-checker/actions/runs/48608119915

Błąd htmlhint z logu:
```
L14 |        <h1>Breach Checker zmieniany
             ^ Tag must be paired, missing: [ </h1> ], start tag match failed [ <h1> ] on line 14. (tag-pair)
```

Następne, zielone uruchomienie:
https://github.com/BartoszPreus/breach-checker/actions/runs/48609193798

W zielonym uruchomieniu job verify pobiera z rejestru oba obrazy produkcyjne (backend i frontend) zbudowane z tego samego commita i uruchamia z nich cały projekt, więc sprawdza dokładnie to, co trafi na produkcję. We wcześniejszej wersji pipeline'u z rejestru pochodził tylko backend, a frontend był budowany na runnerze z kodu, więc opublikowany obraz frontendu nie był weryfikowany.

## 2. latest tylko po weryfikacji

Uruchomienie z nieudanym verify i pominiętym promote:
https://github.com/BartoszPreus/breach-checker/actions/runs/48612037063

Następne, zielone uruchomienie:
https://github.com/BartoszPreus/breach-checker/actions/runs/48612755581

Po nieudanym uruchomieniu latest backendu nadal wskazywał ostatni obraz, który przeszedł weryfikację, a nie zepsuty obraz z 127.0.0.1 (ten dostał tylko tag ze skrótem commita). Ktoś, kto pobiera obraz bez podawania tagu (docker pull domyślnie bierze latest), dostaje więc działającą wersję, a nie obraz, który nie przeszedł testu dymnego.

## 3. Publiczny pakiet - odczyt bez tokenu, zapis z tokenem


```
PS> docker logout ghcr.io
Removing login credentials for ghcr.io

PS> docker pull ghcr.io/bartoszpreus/breach-checker-backend:latest
latest: Pulling from bartoszpreus/breach-checker-backend
...
Digest: sha256:65c722a6e1ba99455105f366269976c8f20965a8ed3f5a7a2c25d046a47be55f
Status: Downloaded newer image for ghcr.io/bartoszpreus/breach-checker-backend:latest

PS> docker pull ghcr.io/bartoszpreus/breach-checker-backend:ecccd9a3611efdcab84057e3a6dd05cb9616d7d3
ecccd9a3611efdcab84057e3a6dd05cb9616d7d3: Pulling from bartoszpreus/breach-checker-backend
Digest: sha256:8116dc0ab34b61cef4c1cd4d11f90bc555a8319dca0c379a6ec6859ef9f5a8f9
Status: Downloaded newer image for ghcr.io/bartoszpreus/breach-checker-backend:ecccd9a3611efdcab84057e3a6dd05cb9616d7d3

PS> docker images --digests ghcr.io/bartoszpreus/breach-checker-backend
REPOSITORY                                    TAG                                        DIGEST                                                                    IMAGE ID       SIZE
ghcr.io/bartoszpreus/breach-checker-backend   ecccd9a3611efdcab84057e3a6dd05cb9616d7d3   sha256:8116dc0ab34b61cef4c1cd4d11f90bc555a8319dca0c379a6ec6859ef9f5a8f9   8116dc0ab34b   212MB
ghcr.io/bartoszpreus/breach-checker-backend   latest                                     sha256:65c722a6e1ba99455105f366269976c8f20965a8ed3f5a7a2c25d046a47be55f   65c722a6e1ba   212MB

PS> docker push ghcr.io/bartoszpreus/breach-checker-backend:latest
The push refers to repository [ghcr.io/bartoszpreus/breach-checker-backend]
30cf67d7101c: Layer already exists
...
latest: digest: sha256:65c722a6e1ba99455105f366269976c8f20965a8ed3f5a7a2c25d046a47be55f size: 403

PS> docker tag ghcr.io/bartoszpreus/breach-checker-backend:latest ghcr.io/bartoszpreus/breach-checker-backend:proba
PS> docker push ghcr.io/bartoszpreus/breach-checker-backend:proba
The push refers to repository [ghcr.io/bartoszpreus/breach-checker-backend]
...
error from registry: unauthenticated: User cannot be authenticated with the token provided.
```

Digesty obu tagów się różnią, ale to ten sam obraz: job promote nadawał latest poleceniem `docker buildx imagetools create`, które nie kopiuje manifestu 1:1, tylko tworzy nowy indeks wskazujący na ten sam obraz. Dlatego digest latest (indeks) jest inny niż digest tagu commita, a warstwy są identyczne - przy pull tagu commita nic się nie pobrało, a przy push wszystkie warstwy miały „Layer already exists". Pull zadziałał bez logowania, bo pakiet jest publiczny i odczyt nie wymaga uprawnień. `docker push :latest` nie zgłosił błędu tylko dlatego, że Docker sprawdził, że rejestr ma już identyczny manifest pod tym tagiem, i niczego nie wysłał; próba opublikowania nowego tagu (`:proba`) kończy się błędem `unauthenticated`, bo zapis zawsze wymaga uwierzytelnienia tokenem z prawem zapisu. Token z zakresem write:packages w kroku 1 służył właśnie do ręcznej publikacji obrazu w GHCR; w pipeline tę rolę przejął automatyczny GITHUB_TOKEN.