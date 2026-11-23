# Documentación técnica del producto

Solventa es una plataforma de seguros: cotiza, emite y administra pólizas, cobra la prima y atiende siniestros con evidencia y asistencia en sitio. Llega a sus usuarios por tres canales: un portal web de back-office para los operadores de la aseguradora, una app móvil para los clientes y una API pública para los socios que venden seguros dentro de sus propios productos.

Todo el código está en el monorepo [MISOG6ProyectoFinal/solventa](https://github.com/MISOG6ProyectoFinal/solventa), administrado con Nx.

## Arquitectura

El backend son microservicios en Python con FastAPI. La regla para partirlo es un servicio por almacén de datos: cada servicio tiene su propia base PostgreSQL y ningún servicio lee la base de otro. Dentro de cada servicio, cada componente del modelo de componentes (VC-003) es un módulo con tres partes: `domain/` (modelos, puertos y casos de uso), `adapters/` (repositorios, clientes y bus) y `api.py` (su router).

Los tres canales entran por un solo servicio, `canales`, que reúne el BFF web, el BFF móvil y la API de socios. El ingress del clúster solo expone `canales` y `simuladores`; el resto de servicios es interno.

```mermaid
flowchart LR
    WEB["Portal web<br/>Angular"]
    APP["App móvil<br/>React Native"]
    SOC["Sistemas de socios"]
    CF["CloudFront"]
    S3W[("S3: portal")]
    ING["Ingress"]
    CAN["canales<br/>/web /movil /socios"]
    COT["cotizacion<br/>3 réplicas"]
    POL["polizas"]
    IDE["identidad"]
    SIN["siniestros"]
    PAG["pagos"]
    BUS[["SNS + SQS"]]
    AUD["auditoria"]
    WRK["siniestros-worker"]
    SIM["simuladores<br/>Open Finance, pasarela,<br/>notificaciones, red de asistencia"]
    EVI[("S3: evidencias")]
    RED[("Redis")]
    HM["health-monitor"]

    WEB --> CF
    APP --> CF
    SOC --> CF
    CF --> S3W
    CF --> ING
    ING --> CAN
    ING --> SIM
    CAN --> COT & POL & IDE & SIN & PAG
    POL --> COT & PAG
    SIN --> POL
    COT --> RED
    COT & PAG & IDE & SIN --> SIM
    POL & SIN --> BUS
    BUS --> AUD & WRK
    SIN --> EVI
    APP -. "carga con URL prefirmada" .-> EVI
    HM -. "latido /health/ready" .-> CAN
```

### Servicios

| Servicio | Módulos | Responsabilidad | Almacén |
|---|---|---|---|
| `canales` | `web`, `movil`, `socios` | BFF del portal, BFF de la app y API pública de socios. Verifica la sesión de operadores y clientes, y las credenciales y la cuota de cada socio | |
| `cotizacion` | `catalogo`, `rating`, `consenso`, `gobierno_socios` | Catálogo de ramos y productos por canal, reglas de rating versionadas, cotización validada por consenso entre 3 réplicas, y socios con sus credenciales, alcances y cuotas | PostgreSQL `cotizacion`, Redis |
| `polizas` | `suscripcion`, `ciclo_vida`, `reaseguro` | Emisión, endosos, cancelación con cálculo de devolución y renovación. Publica en el bus los eventos del ciclo de vida | PostgreSQL `polizas` |
| `identidad` | `kyc`, `perfilamiento`, `operadores` | Registro e inicio de sesión de clientes, consentimiento con OTP, operadores del portal y sus roles. Firma los tokens de sesión | PostgreSQL `identidad` |
| `siniestros` | `avisos`, `asistencia`, `prestadores`, `parametrico` | Avisos de siniestro con evidencia, asistencia en sitio (grúa, ambulancia o perito), prestadores cercanos con PostGIS y recepción de eventos paramétricos | PostgreSQL `siniestros`, S3 |
| `siniestros-worker` | `parametrico.worker` | Consume de SQS los eventos paramétricos y liquida una sola vez con una clave de idempotencia. Usa la misma imagen que `siniestros` | PostgreSQL `siniestros` |
| `pagos` | `cobros` | Cobro de la prima contra la pasarela de pagos | PostgreSQL `pagos` |
| `auditoria` | `linaje`, `analitica`, `notificaciones` | Consume los eventos del bus para auditoría y linaje, analítica y notificaciones | PostgreSQL `auditoria` |
| `health-monitor` | | Latido cada 500 ms a `/health/ready` de cada servicio y retiro tras 2 fallas consecutivas | |
| `simuladores` | `control`, `providers` | Terceros simulados con el mismo contrato de los reales. Cada uno tiene modo normal, lento, caído o respuesta inválida | En memoria |

La librería `solventa_common` reúne lo que comparten los servicios: los endpoints `/health/live` y `/health/ready`, la publicación en SNS y el consumo en SQS, el validador de claves de idempotencia sobre PostgreSQL, el circuit breaker y la caché del último valor bueno en Redis, el error 422 `datos_invalidos` común a todos los canales, la firma de sesiones y los adaptadores HTTP de cada tercero.

### Cómo se comunican

- **Llamadas síncronas.** `canales` llama a los servicios internos por HTTP con un timeout por destino y un circuit breaker por servicio; con el circuito abierto responde 503. `polizas` lee la cotización en `cotizacion` y el cobro en `pagos`, y pide a Cotización el cálculo de la devolución al cancelar. `siniestros` consulta a `polizas`.
- **Eventos.** `polizas` y `siniestros` publican en un tópico SNS. `auditoria` y `siniestros-worker` consumen de colas SQS con cola de mensajes fallidos (DLQ) después de 3 intentos.
- **Terceros.** Cotización obtiene el score de riesgo de Open Finance, Pagos cobra en la pasarela, Identidad envía el OTP por el proveedor de notificaciones y Siniestros despacha la red de asistencia. Cada URL es una variable de entorno que por defecto apunta a `simuladores`. Si Open Finance falla o tarda más de 300 ms, la cotización usa el último valor bueno guardado en Redis o un valor neutral y queda marcada como `degradada`.
- **Sesiones.** Identidad firma tokens con HMAC-SHA256 y la clave `SESION_SECRETO`. `canales` los verifica con la misma clave, sin consultar la base. El token del portal dura 8 horas y lleva el rol del operador: `administrador`, `asesor` o `consulta`.
- **Una sola cotización.** Móvil, portal y socios cotizan por el mismo flujo de `consenso`. El producto define el contrato del cuerpo y Rating tarifa con las reglas vigentes; una versión nueva de las reglas aplica desde la siguiente cotización, sin redesplegar.

La vista completa del modelo está en [Vision_Arquitectura.pdf](https://github.com/MISOG6ProyectoFinal/solventa/blob/main/docs/Vision_Arquitectura.pdf) y en el diagrama editable [Arquitectura_Solventa.drawio](https://github.com/MISOG6ProyectoFinal/solventa/blob/main/docs/Arquitectura_Solventa.drawio).

## Tecnologías por componente

| Componente | Tecnologías |
|---|---|
| Backend | Python 3.12 en la imagen (mínimo 3.11), FastAPI, Uvicorn, Pydantic 2 y pydantic-settings, SQLAlchemy 2 con psycopg 3, httpx, boto3 y redis-py. Poetry para dependencias, pytest con pytest-cov y Ruff |
| Datos y mensajería | PostgreSQL 17 con PostGIS 3.5, Redis 7, Amazon S3, SNS y SQS. LocalStack 3 reemplaza SNS, SQS y S3 en local |
| Portal web | Angular 22 (componentes standalone, sin Zone.js, con Signals), Native Federation como shell de micro frontends, Tailwind CSS 4 y TypeScript 6. Pruebas con Vitest y jsdom. Textos en español e inglés |
| App móvil | React Native 0.87 con React 19, React Navigation 7, Zustand, react-native-maps (Google Maps), react-native-vision-camera, react-native-video, react-native-keychain, react-native-blob-util y Reanimated. Pruebas con Jest y Testing Library. Textos en español e inglés |
| Pruebas de punta a punta | Playwright (portal), Maestro (app Android), Newman sobre la colección de Postman, k6 para carga |
| Contenedores e infraestructura | Docker (una sola imagen con `--build-arg SERVICE`), Kubernetes con kustomize, k3s, Amazon EKS, Terraform 1.14, KEDA, NGINX Ingress y Traefik |
| Monorepo y entrega | Nx 23, npm, GitHub Actions, SonarQube y ESLint |

## Despliegue en AWS

La infraestructura está en Terraform, en [`apps/backend/deploy/terraform`](https://github.com/MISOG6ProyectoFinal/solventa/tree/main/apps/backend/deploy/terraform). Cada stack tiene su propio estado y sus valores por ambiente en `environments/dev/<stack>/`. Los manifiestos de Kubernetes están en [`apps/backend/deploy/k8s`](https://github.com/MISOG6ProyectoFinal/solventa/tree/main/apps/backend/deploy/k8s): la base define un Deployment y un Service por servicio, HPA, PodDisruptionBudget, Ingress, NetworkPolicy y los Jobs `cotizacion-bootstrap` y `siniestros-prestadores-sync`. Los overlays `aws`, `ahorro` y `local` adaptan esa base a cada destino.

La variable del repositorio `MODO_DESPLIEGUE` elige el destino. Si no está definida, se usa `ahorro`.

| Modo | Infraestructura | Stacks |
|---|---|---|
| `ahorro` | k3s en una instancia EC2 `t3.medium` spot persistente. PostgreSQL con PostGIS dentro del clúster, ingress de Traefik y una réplica por servicio (Cotización con 3). El puerto 80 solo acepta tráfico de CloudFront y el pipeline entra al clúster por un túnel de Session Manager | `network`, `container_registry`, `messaging`, `ahorro`, `edge` |
| `eks-costoso` | EKS con node groups por zona, RDS PostgreSQL con RDS Proxy, ElastiCache Redis, NGINX Ingress detrás de un NLB, KEDA para escalar el worker por mensajes en SQS, metrics-server y WAF en CloudFront | `network`, `container_registry`, `eks`, `data`, `messaging`, `cluster_addons`, `platform`, `edge` |

En los dos modos:

- **ECR** guarda un repositorio por servicio (9 imágenes) y cada imagen lleva como etiqueta la versión del release.
- **CloudFront** publica el portal y la API bajo una misma dirección. El portal sale de un bucket S3 y las rutas `/web/*`, `/movil/*`, `/socios/*` y `/simuladores*` van al ingress del clúster.
- **SNS y SQS** forman el bus de eventos, con DLQ y alarmas (stack `messaging`).
- **El portal web** se compila con `npm run build:deploy`, que toma `API_BASE_URL` (la dirección de CloudFront), se sube al bucket y se invalida la caché.
- **La app móvil** se compila con esa misma URL y el APK `mobile-release.apk` queda adjunto al release de GitHub.
- **GitHub Actions** entra a AWS con un rol asumido por OIDC (stack `github_oidc`), sin claves de acceso en el repositorio.

Un release publicado (`npm run release` desde `main`) dispara el workflow `CD`, que construye las imágenes, actualiza el clúster con rolling update y publica el portal y el APK. `Backend Infra` corre a mano con `plan`, `apply`, `destroy`, `stop` y `start`. El flujo completo de CI y CD está en [Flujo de trabajo y estrategia de versionamiento](https://github.com/MISOG6ProyectoFinal/solventa/wiki/Flujo-de-Trabajo-y-Versionamiento-Sprint-3).

El mismo script de los workflows también corre a mano desde `apps/backend`:

```bash
MODO=ahorro ./deploy/scripts/deploy-aws.sh plan     # también: infra, images, k8s, web, stop, start, destroy
```

## Cómo ejecutar el proyecto localmente

Requisitos: Node.js 26 (el `.nvmrc` de la raíz), Python 3.11 o superior, Poetry y Docker. Para Android, además, Java, el Android SDK, el NDK 27.1.12297006 y CMake 3.31.6.

### Backend con Docker Compose

Levanta Canales con Cotización, Pólizas, Identidad, Siniestros, Pagos, Simuladores, PostgreSQL y LocalStack. Canales queda en `http://localhost:8000`.

```bash
cd apps/backend
cp .env.example .env                      # definir SESION_SECRETO
docker compose up -d canales
CONTRASENA=<clave> EN_IDENTIDAD="docker compose exec -T identidad" \
  ./scripts/crear_administrador.sh admin@solventa.local
docker compose run --rm siniestros-prestadores-sync
OPERADOR_CONTRASENA=<clave> python scripts/poblar_datos.py
```

El tercer comando crea el primer administrador del portal. El cuarto carga el catálogo de prestadores (seed de aliados y datos de OpenStreetMap). El último crea socios, clientes, cotizaciones por los tres canales y avisos de siniestro con evidencia, siempre a través de la API.

### Backend en un clúster local

```bash
cd apps/backend
./deploy/scripts/local.sh up         # k3s dentro de Docker con los manifiestos de AWS
./deploy/scripts/local.sh status     # pods, servicios e ingress
./deploy/scripts/local.sh logs canales
./deploy/scripts/local.sh down       # borra el clúster y sus datos
```

`local.sh up` construye las imágenes en la máquina, aplica `deploy/k8s/overlays/local` con PostgreSQL en el clúster y LocalStack en lugar de SNS, SQS y S3, genera `SESION_SECRETO` y crea el administrador `admin@solventa.local`. La API queda en `http://localhost:8000` y LocalStack en `http://localhost:4566`.

### Pruebas y lint del backend

```bash
cd apps/backend
poetry install
poetry run ./scripts/test-all.sh
```

Desde la raíz del monorepo: `npx nx test backend`, `npx nx lint backend`, `npx nx tf-validate backend` y `npx nx k8s-render backend --overlay=local`.

### Portal web

```bash
cd apps/web/Web.Solventa.Angular
npm install
npm run start:local
```

El portal abre en `http://localhost:4200` y apunta al backend de `http://localhost:8000`. Las pruebas corren con `npm test`.

### App móvil

Desde la raíz del repositorio:

```bash
npm install
cp apps/mobile/.env.example apps/mobile/.env
./scripts/startemu.sh            # opcional: abre el emulador Pixel_8
npm run metro                    # terminal 1
npm run android                  # terminal 2
```

`API_BASE_URL` en `apps/mobile/.env` define el backend. En compilaciones de desarrollo la pantalla de herramientas de desarrollo permite cambiarla. Para generar e instalar el APK de release: `./scripts/build-apk.sh` y `./scripts/install-apk.sh`. En Windows existen los mismos scripts en `.ps1`.

### Pruebas de punta a punta

```bash
npx nx e2e web-e2e        # Playwright; arranca el portal y usa el backend en el puerto 8000
npx nx e2e mobile-e2e     # Maestro; lee apps/mobile-e2e/properties.json
cd apps/backend && npx newman run postman/recorrido-canales.postman_collection.json \
  --env-var baseUrl=http://localhost:8000 --env-var operadorContrasena=<clave>
```

## Configuración

Los servicios leen su configuración de variables de entorno con pydantic-settings. En Kubernetes llegan del ConfigMap `solventa-services`, del ConfigMap `solventa-platform` y de los Secret de cada base.

| Ámbito | Variables |
|---|---|
| Todos los servicios | `SERVICE_NAME`, `ENVIRONMENT`, `LOG_LEVEL`, `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `REDIS_URL`, `AWS_REGION`, `AWS_ENDPOINT_URL`, `EVENTS_TOPIC_ARN`, `EVENTS_QUEUE_URL` |
| `canales` | `COTIZACION_URL`, `POLIZAS_URL`, `SINIESTROS_URL`, `IDENTIDAD_URL`, `PAGOS_URL`, `SESION_SECRETO`, `COTIZACION_TIMEOUT_S`, `POLIZAS_TIMEOUT_S`, `PAGOS_TIMEOUT_S`, `PAYMENT_SIMULATION_ENABLED`, `CORS_ORIGINS` |
| `cotizacion` | `COTIZACION_REPLICAS_HOST`, `REPLICAS_ESPERADAS`, `QUORUM`, `CONSENSO_TIMEOUT_S`, `QUOTE_BUDGET_S`, `OPEN_FINANCE_URL`, `OPEN_FINANCE_API_KEY`, `OPEN_FINANCE_TIMEOUT_S`, `OPEN_FINANCE_BREAKER_FAILURES`, `OPEN_FINANCE_BREAKER_RESET_S`, `SIGNAL_CACHE_TTL_S`, `SIGNAL_FRESH_S`, `CREDENTIAL_GRACE_MINUTES` |
| `identidad` | `SESION_SECRETO`, `FIRMA_NOTIFICACION_URL`, `FIRMA_NOTIFICACION_API_KEY` |
| `polizas` | `COTIZACION_URL`, `PAGOS_URL` |
| `pagos` | `PASARELA_URL`, `PASARELA_API_KEY` |
| `siniestros` | `EVIDENCIAS_BUCKET`, `RED_ASISTENCIA_URL`, `POLIZAS_URL`, `PERSISTENT_STORES` |
| `health-monitor` | `HEALTH_TARGETS`, `HEARTBEAT_INTERVAL_S`, `HEARTBEAT_TIMEOUT_S`, `FALLAS_PARA_RETIRO` |
| `simuladores` | `DEMORA_LENTO_S` |
| Portal web | `API_BASE_URL` y `ENVIRONMENT_NAME` para `npm run build:deploy`. Las demás configuraciones de Angular toman la URL de `src/environments/` |
| App móvil | `API_BASE_URL` en `apps/mobile/.env`, `GOOGLE_MAPS_API_KEY` como variable de entorno o propiedad de Gradle |
| Scripts | `OPERADOR_CORREO` y `OPERADOR_CONTRASENA` (`poblar_datos.py` y k6), `CONTRASENA` y `EN_IDENTIDAD` (`crear_administrador.sh`), `MODO` y `ENV` (`deploy-aws.sh`) |
| GitHub Actions | Variables `MODO_DESPLIEGUE`, `AWS_REGION` y `AWS_DEPLOY_ROLE_ARN`; secreto `GOOGLE_MAPS_API_KEY` para el APK |

## APIs

Toda la API pública pasa por `canales`. Los errores de datos responden 422 `datos_invalidos` con cada campo y su motivo; los errores de negocio responden `{codigo, mensaje}`.

### Portal web (`/web`)

Requiere el token del operador en `Authorization: Bearer`. Sin token responde 401 `sesion_invalida` y con un rol sin permiso responde 403 `permiso_denegado`.

| Grupo | Rutas | Rol mínimo |
|---|---|---|
| Sesión | `POST /web/sesiones`, `GET /web/sesion` | |
| Catálogo | `GET /web/ramos`, `GET /web/productos/{id}/contrato`, `GET /web/tipos-documento` | `consulta` |
| Cotización asistida | `POST /web/cotizaciones`, `GET /web/cotizaciones/{id}` | `asesor` para cotizar |
| Pólizas | `GET /web/polizas`, `GET /web/polizas/{id}`, catálogos de estados, causas de cancelación y tipos de endoso, `POST .../endosos`, `POST .../cancelacion/calculo`, `POST .../cancelacion` | `asesor` para modificar |
| Consentimientos | `POST /web/consentimientos/solicitar`, `POST /web/consentimientos/validar`, `GET /web/consentimientos/{id}` | `asesor` para solicitar y validar |
| Socios | `POST /web/socios`, `GET /web/socios`, tipos y alcances, detalle, `GET` y `PUT .../configuracion`, `GET .../consumo`, `PUT .../cuota`, `POST .../credencial/rotacion`, `POST .../credencial/revocacion`, `GET .../credencial/eventos` | `administrador` para crear y modificar |
| Operadores | `GET /web/operadores`, `POST /web/operadores`, `PATCH /web/operadores/{id}` | `administrador` |

### App móvil (`/movil`)

El cliente se registra o inicia sesión y usa el token en `Authorization: Bearer` en el resto de rutas.

| Grupo | Rutas |
|---|---|
| Acceso | `POST /movil/registros`, `POST /movil/sesiones`, `GET /movil/sesion`, `GET /movil/tipos-documento` |
| Cotizar y comprar | `GET /movil/productos`, `GET /movil/productos/{id}/contrato`, `POST /movil/cotizaciones`, `POST /movil/cotizaciones/{id}/pagos`, `POST /movil/cotizaciones/{id}/polizas` |
| Pólizas y renovación | `GET /movil/polizas`, `GET /movil/polizas/{id}/renovacion/oferta`, `POST /movil/polizas/{id}/renovacion/pagos`, `POST /movil/polizas/{id}/renovaciones` |
| Siniestros | `GET` y `POST /movil/siniestros`, `POST .../{aviso_id}/radicar`, `POST .../evidencias/cargas`, `POST .../evidencias/{evidencia_id}/confirmar`, `GET .../evidencias`, `GET` y `POST .../asistencias` |
| Prestadores | `GET /movil/prestadores/cercanos` |

La evidencia se sube directo a S3: `evidencias/cargas` entrega una URL prefirmada, la app sube el archivo y luego confirma la carga.

### API de socios (`/socios/v1`)

| Ruta | Alcance | Detalle |
|---|---|---|
| `GET /socios/` | | Versiones disponibles del contrato |
| `GET /socios/v1/productos` | `cotizacion` | Productos habilitados para el socio, con sus coberturas y su contrato |
| `POST /socios/v1/cotizaciones` | `cotizacion` | Cotización embebida |
| `POST /socios/v1/cotizaciones/{id}/pagos` | `emision` | Cobro de la prima con el token de la pasarela (`medio_token`) |
| `POST /socios/v1/polizas` | `emision` | Emisión a nombre del tomador |
| `GET /socios/v1/polizas/{id}` | `consulta` | Estado de una póliza emitida por el socio |
| `GET /socios/v1/siniestros/{id}` | `consulta` | Siniestro de una póliza del socio |

- **Credenciales.** Cada petición lleva `X-Client-Id` y `X-Api-Key`. Gobierno de Socios, dentro de Cotización, valida la credencial y el alcance de la operación. Un recurso de otro socio responde 403 `recurso_fuera_de_alcance`.
- **Rotación y revocación.** El administrador rota o revoca la credencial desde el portal. Al rotar una credencial activa, la anterior sigue válida durante un periodo de gracia (`CREDENTIAL_GRACE_MINUTES`, 1.440 minutos por defecto).
- **Cuotas.** Cada socio tiene una cuota de solicitudes por minuto. Las respuestas traen `X-RateLimit-Limit`, `X-RateLimit-Remaining` y `X-RateLimit-Reset`. Al superarla responde 429 `cuota_excedida` con `Retry-After`.
- **Idempotencia.** El pago y la emisión exigen el encabezado `Idempotency-Key`. Repetir la emisión con la misma clave devuelve la misma póliza.
- **Versionamiento.** La versión va en la ruta (`/socios/v1/...`) o en el encabezado `X-Api-Version: v1` sobre la ruta sin versión (`/socios/productos`). Una versión desconocida responde 400 `version_no_soportada` con la lista de versiones disponibles.

### Simuladores (`/simuladores`)

`GET /simuladores` y `GET /simuladores/{proveedor}` muestran el modo, la demora y las llamadas de cada tercero. `PUT /simuladores/{proveedor}/modo` lo pasa a `normal`, `lento`, `caido` o `invalida`, y `DELETE /simuladores/{proveedor}/llamadas` reinicia el conteo. `GET /simuladores/notificaciones/mensajes?to=` muestra los mensajes enviados, útil para leer un OTP.

La colección [recorrido-canales.postman_collection.json](https://github.com/MISOG6ProyectoFinal/solventa/blob/main/apps/backend/postman/recorrido-canales.postman_collection.json) documenta todos los endpoints públicos con su descripción, sus errores y sus pruebas, en el orden de un recorrido que Newman corre de principio a fin.

## Pruebas y calidad

El backend se prueba con pytest y una cobertura mínima de 85 % configurada en `pyproject.toml`; el portal con Vitest y la app con Jest. Playwright, Maestro y Newman cubren los recorridos de punta a punta, y k6 mide la carga sobre Canales con los perfiles de `apps/backend/reports/load-tests`. El workflow `CI` corre lint, pruebas y SonarQube con quality gate solo para los componentes que cambiaron. Los resultados están en [Ejecución de pruebas](https://github.com/MISOG6ProyectoFinal/solventa/wiki/Ejecucion-de-Pruebas-Sprint-3).

## Estructura del repositorio

```
solventa/
├── apps/
│   ├── backend/            # Microservicios FastAPI, librería común, Docker, Terraform, Kubernetes, Postman y k6
│   ├── web/                # Portal web Angular (Web.Solventa.Angular)
│   ├── web-e2e/            # Pruebas de punta a punta del portal con Playwright
│   ├── mobile/             # App React Native (Android e iOS)
│   └── mobile-e2e/         # Flujos de Maestro para la app Android
├── docs/                   # Visión de arquitectura, diagrama drawio, documentos de los ASR y accesibilidad móvil
├── experimentation/        # Experimentos de arquitectura
├── mockup/                 # Mockups de las historias de usuario web y móvil
├── scripts/                # Release, APK, emulador, git hooks y Sonar local
├── tools/project-metrics/  # Gráficas de seguimiento del proyecto
└── .github/workflows/      # CI, Backend Deploy Checks, Backend Infra, CD y Mobile APK
```

## Documentos relacionados

- [README del repositorio](https://github.com/MISOG6ProyectoFinal/solventa/blob/main/README.md)
- [README del backend](https://github.com/MISOG6ProyectoFinal/solventa/blob/main/apps/backend/README.md): servicios, desarrollo local, modos de despliegue, prueba de carga y Postman
- [README del portal web](https://github.com/MISOG6ProyectoFinal/solventa/blob/main/apps/web/Web.Solventa.Angular/README.md)
- [README de la app móvil](https://github.com/MISOG6ProyectoFinal/solventa/blob/main/apps/mobile/README.md): entorno Android, mapa de prestadores, idiomas y APK
- [README de mobile-e2e](https://github.com/MISOG6ProyectoFinal/solventa/blob/main/apps/mobile-e2e/README.md)
- [Vision_Arquitectura.pdf](https://github.com/MISOG6ProyectoFinal/solventa/blob/main/docs/Vision_Arquitectura.pdf) y [Arquitectura_Solventa.drawio](https://github.com/MISOG6ProyectoFinal/solventa/blob/main/docs/Arquitectura_Solventa.drawio)
- [Accesibilidad de la app móvil](https://github.com/MISOG6ProyectoFinal/solventa/blob/main/docs/accesibilidad-mobile.md)
- [Carpeta docs](https://github.com/MISOG6ProyectoFinal/solventa/tree/main/docs), con los documentos de los ASR
- [Colecciones de Postman](https://github.com/MISOG6ProyectoFinal/solventa/tree/main/apps/backend/postman)
- [Flujo de trabajo y estrategia de versionamiento](https://github.com/MISOG6ProyectoFinal/solventa/wiki/Flujo-de-Trabajo-y-Versionamiento-Sprint-3)
- [Ejecución de pruebas](https://github.com/MISOG6ProyectoFinal/solventa/wiki/Ejecucion-de-Pruebas-Sprint-3)
