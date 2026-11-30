# demo-api

> API mínima en Python que sirve de sujeto de pruebas a la plataforma:
> se construye en CI, se publica en GHCR y se desplegará por GitOps sobre Kubernetes.

## Estado

**Fase 4 completada.** 11 tests en verde. Construye y publica el artefacto;
todavía no lo despliega.

## Endpoints

| Ruta | Devuelve | Propósito |
|---|---|---|
| `/` | `{status, version, service}` | Identidad del pod: qué servicio es y qué versión corre |
| `/livez` | `{status: "ok"}` | **Liveness.** No consulta dependencias: un fallo de la BD no debe reiniciar el pod en bucle |
| `/readyz` | `{status: "ok"}` | **Readiness.** Aquí irá la comprobación de la BD; si falla → `503` y el pod sale del Service sin reiniciarse |
| `/metrics` | Texto Prometheus | Scrapeado por Prometheus |
| `/docs` | Swagger UI | Documentación autogenerada por FastAPI |

## Stack

- Python 3.12 · FastAPI + uvicorn
- `prometheus-client` para métricas
- pytest + httpx + ruff (solo desarrollo)

## Cómo reproducirlo

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r app/requirements.txt -r tests/requirements-dev.txt

pytest -v
ruff check .

uvicorn app.main:app --reload
```

## Validar

```bash
curl localhost:8000/          # identidad y versión
curl localhost:8000/livez     # {"status":"ok"}
curl localhost:8000/readyz    # {"status":"ok"}
curl localhost:8000/metrics   # formato de exposición Prometheus
```

## Imagen de contenedor

Multi-stage: el builder instala las dependencias en un virtualenv y la etapa final
copia solo ese virtualenv.

- **No reduce el tamaño** (no hay compilación), pero separa responsabilidades y
  mejora la caché de capas.
- **Usuario non-root** (UID/GID 10001), requisito para `runAsNonRoot`.
- **`HEALTHCHECK`** contra `/livez`, no `/readyz`: una dependencia caída no debe
  provocar reinicios.
- **`APP_VERSION`** con `ARG`/`ENV` en la etapa final, no en el builder (los `ARG`
  no cruzan de etapa). El orquestador puede sobrescribirlo.

```bash
docker build --build-arg APP_VERSION=local -t demo-api:local .
docker run --rm -p 8000:8000 demo-api:local
curl localhost:8000/          # "version":"local"
```

## CI — GitHub Actions

`.github/workflows/ci.yaml`, dos jobs encadenados.

**En pull request** (verificar, no publicar): lint + tests → imagen con `push: false`
y `load: true` → arrancarla y comprobar que `/livez` responde 200 y que `/` devuelve
el SHA del commit → eliminar el contenedor.

Ese último paso verifica que el `ARG` llegó al `ENV`. Si falla no rompe el build:
produce una imagen que arranca bien y reporta la versión equivocada.

**En push a `main`** (producir el artefacto): mismos tests y build + push a
`ghcr.io/roberrr12/demo-api` con los tags `<sha-corto>` y `latest`.

### Invariantes

- Si los tests fallan, el job de build **no arranca** (`needs`). Verificado con un
  fallo real: `test` → failure, `build` → skipped.
- Una imagen por commit, identificada por su SHA.
- Un run obsoleto de la misma rama se cancela (`concurrency`).

### Por qué no despliega

No tiene `kubectl`, ni `kubeconfig`, ni credenciales del clúster. El despliegue lo
gobierna el estado declarado del repositorio de entorno (fase 6, GitOps). Un
pipeline con permisos sobre el clúster en cada push mezcla construir y desplegar, y
multiplica la superficie de ataque.

## Descargar la imagen

El paquete en GHCR es **público**: no hace falta autenticarse.

```bash
docker pull ghcr.io/roberrr12/demo-api:<sha-corto>

docker run --rm -d --name verif -p 8000:8000 ghcr.io/roberrr12/demo-api:<sha-corto>
curl -s localhost:8000/ ; echo
docker rm -f verif
```

`version` debe devolver el SHA **completo** (40 caracteres), no `dev`.

