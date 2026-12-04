# Fluid Flow Analysis System

API w Pythonie, które dla podanej długości i średnicy rury oraz przepływu
objętościowego oblicza liczbę Reynoldsa, określa reżim przepływu i szacuje
spadek ciśnienia z równania Darcy’ego–Weisbacha.

`Python` · `FastAPI` · `pytest` · `Docker Compose` · `Nginx` · `Kubernetes` · `Azure Pipelines`

| Endpoint | Zastosowanie |
| --- | --- |
| `GET /docs` | Swagger UI z formularzem do wywołania API |
| `POST /calculate` | Obliczenia dla podanych parametrów rury i cieczy |
| `GET /health` | Weryfikacja dostępności procesu HTTP |

W Docker Compose ruch przechodzi przez Nginx do FastAPI. Dostęp z hosta
prowadzi przez port `8500`. Backend odpowiada na `app:8000` w sieci Compose.

## Docker Compose i Nginx

W głównym katalogu, przy uruchomionym Dockerze:

```powershell
docker compose up -d --build --wait
docker compose ps
curl.exe -fsS http://localhost:8500/health
```

Oczekiwana odpowiedź: `{"status":"ok"}`. Swagger UI jest dostępne pod
`http://localhost:8500/docs`. Na Linuksie użyj `curl` zamiast `curl.exe`.

Żądanie przechodzi od portu `8500` hosta do Nginxa na porcie `80` w kontenerze.
Nginx przekazuje je do `app:8000` przez sieć Compose. Usługa `app` nie publikuje
portu na hoście. Jej healthcheck sprawdza `/health` wewnątrz kontenera.

W Swagger UI użyj tego przykładu dla `POST /calculate`:

```json
{
  "length_m": 10,
  "diameter_m": 0.05,
  "flow_rate_m3s": 0.002
}
```

### Przykład odpowiedzi z API

Swagger pokazuje wynik `POST /calculate` dla przykładowego przepływu. API zwróciło HTTP 200, liczbę Reynoldsa około 50 777 i spadek ciśnienia około 2,18 kPa.

[![Swagger UI z wynikiem obliczeń i kodem HTTP 200](docs/images/swagger-calculate.png)](docs/images/swagger-calculate.png)

Sprawdź logi poleceniem `docker compose logs app proxy`. Zatrzymaj środowisko
poleceniem `docker compose down`.

## Lokalny Kubernetes

Wymagane są Docker, kind i kubectl. Obraz ładowany jest bezpośrednio do lokalnego
klastra. Deployment utrzymuje dwie repliki API, a Service typu ClusterIP kieruje
ruch do gotowych podów. Readiness i liveness korzystają z `/health`. W tym
wariancie port-forward prowadzi bezpośrednio do Service API.

```powershell
docker build -t flow-analysis-system:1.0 .
kind create cluster --name flow-lab
kind load docker-image flow-analysis-system:1.0 --name flow-lab
kubectl --context kind-flow-lab apply -f deploy/k8s/app.yaml
kubectl --context kind-flow-lab rollout status deployment/flow-api --timeout=120s
kubectl --context kind-flow-lab get pods,svc
kubectl --context kind-flow-lab port-forward svc/flow-api 8080:80
```

W drugim terminalu:

```powershell
curl.exe -fsS http://localhost:8080/health
```

Przy problemach z uruchomieniem sprawdź `kubectl --context kind-flow-lab describe pod <nazwa>`
i `kubectl --context kind-flow-lab logs <nazwa>`. Po zmianie kodu użyj nowego tagu
w poleceniach budowania i ładowania obrazu oraz w manifeście Deploymentu.
Aby usunąć lokalny klaster z tego ćwiczenia, użyj `kind delete cluster --name flow-lab`.

## Testy i Azure Pipelines

Lokalnie, w aktywnym środowisku Python 3.11:

```powershell
python -m pip install -r requirements.txt
python -m pytest -q
```

Plik `azure-pipelines.yml` uruchamia testy, waliduje konfigurację Compose,
buduje obraz z identyfikatorem przebiegu i sprawdza `GET /health` w uruchomionym
kontenerze. W Azure DevOps utwórz pipeline dla repozytorium i wskaż istniejący plik
`azure-pipelines.yml`. Konfiguracja nie wymaga rejestru obrazów ani wdrożenia do chmury.

## Weryfikacja

Dwa testy automatyczne obejmują odpowiedź `/health` i obliczenia pod
`/calculate`. Oba przeszły. Te dwa endpointy sprawdzono również na uruchomionym
procesie Uvicorn. Konfiguracje dla kind i Azure Pipelines są przygotowane
do uruchomienia. Wynik pełnego przebiegu tych środowisk pozostaje do potwierdzenia.
