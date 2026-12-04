# Fluid Flow Analysis System

API w Pythonie do obliczania liczby Reynoldsa i spadku ciśnienia w rurze.
Podajesz długość i średnicę rury oraz przepływ objętościowy. Wynik zawiera też
reżim przepływu. Do oszacowania spadku ciśnienia API stosuje równanie
Darcy’ego–Weisbacha.

`Python` · `FastAPI` · `pytest` · `Docker Compose` · `Nginx` · `Kubernetes` · `Azure Pipelines`

| Endpoint | Zastosowanie |
| --- | --- |
| `GET /docs` | Swagger UI z formularzem do wywołania API |
| `POST /calculate` | Obliczenia dla podanych parametrów rury i cieczy |
| `GET /health` | Weryfikacja dostępności procesu HTTP |

## Docker Compose i Nginx

W głównym katalogu, przy uruchomionym Dockerze:

```powershell
docker compose up -d --build --wait
docker compose ps
curl.exe -fsS http://localhost:8500/health
```

Oczekiwana odpowiedź: `{"status":"ok"}`. Swagger UI jest dostępne pod
`http://localhost:8500/docs`. Na Linuksie użyj `curl` zamiast `curl.exe`.

Nginx przyjmuje ruch z portu `8500` hosta na porcie `80` i przekazuje go do
`app:8000` w sieci Compose. Backend jest dostępny w tej sieci, a jego
healthcheck odpytuje `/health` wewnątrz kontenera.

W Swagger UI użyj tego przykładu dla `POST /calculate`:

```json
{
  "length_m": 10,
  "diameter_m": 0.05,
  "flow_rate_m3s": 0.002
}
```

### Przykład odpowiedzi z API

Dla tych danych `POST /calculate` zwrócił HTTP 200, liczbę Reynoldsa około
50 777 i spadek ciśnienia około 2,18 kPa.

[![Swagger UI z wynikiem obliczeń i kodem HTTP 200](docs/images/swagger-calculate.png)](docs/images/swagger-calculate.png)

Sprawdź logi poleceniem `docker compose logs app proxy`. Zatrzymaj środowisko
poleceniem `docker compose down`.

## Lokalny Kubernetes

Wymagane są Docker, kind i kubectl. Obraz ładowany jest bezpośrednio do lokalnego
klastra. Deployment utrzymuje dwie repliki API, a Service typu ClusterIP udostępnia
je w klastrze. Sondy readiness i liveness sprawdzają `/health`. Do lokalnej próby
użyj `kubectl port-forward` z nazwą usługi.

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

W `azure-pipelines.yml` są testy, sprawdzenie konfiguracji Compose, budowa obrazu
z tagiem zawierającym identyfikator przebiegu i test `GET /health` w uruchomionym
kontenerze. W Azure DevOps wybierz to repozytorium i wskaż istniejący plik YAML.

## Weryfikacja

Lokalnie przeszły oba testy `pytest`. Na uruchomionym API sprawdziłem odpowiedzi
z `/health` i `/calculate`. Do sprawdzenia pozostały start w `kind` i pierwszy
przebieg w Azure Pipelines.
