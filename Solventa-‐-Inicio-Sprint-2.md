El sprint 2 va del 19 de octubre al 1 de noviembre de 2026 (semanas 3 y 4). Esta página muestra el corte del 25 de octubre, día 7 del sprint.

## 1. Sprint Backlog y asignación por integrante

El backlog del sprint 2 son las tarjetas de Jira con la etiqueta [Sprint-2](https://uniandes-team-fbynxgba.atlassian.net/issues?jql=labels%20%3D%20Sprint-2%20ORDER%20BY%20project%20ASC%2C%20key%20ASC).

### 1.1. Historias de usuario

| Jira | Historia | PH | BV | Responsable | Estado al 25 de octubre |
|---|---|---:|---:|---|---|
| [KAN-18](https://uniandes-team-fbynxgba.atlassian.net/browse/KAN-18) | HU023: Persistencia local del reporte en modo offline | 8 | 4 | Nicolás Cárdenas | Finalizada |
| [KAN-26](https://uniandes-team-fbynxgba.atlassian.net/browse/KAN-26) | HU031: Pago de una cotización vigente | 5 | 6 | Daniel Serna | Finalizada |
| [KAN-27](https://uniandes-team-fbynxgba.atlassian.net/browse/KAN-27) | HU032: Confirmación y visualización de la póliza | 5 | 4 | Daniel Serna | Por hacer |
| [KAN-34](https://uniandes-team-fbynxgba.atlassian.net/browse/KAN-34) | HU002: Capturar consentimiento digital para Open Finance y Open Data | 5 | 4 | Jerson Flórez | Finalizada |
| [KAN-35](https://uniandes-team-fbynxgba.atlassian.net/browse/KAN-35) | HU003: Visualizar el desglose de cotización en tiempo real | 5 | 4 | Jerson Flórez | En curso |
| [KAN-46](https://uniandes-team-fbynxgba.atlassian.net/browse/KAN-46) | HU014: API de cotización embebida | 8 | 5 | Jonatan Hernández | Finalizada |
| [KAN-50](https://uniandes-team-fbynxgba.atlassian.net/browse/KAN-50) | HU018: Operación degradada ante fallo de un tercero | 8 | 4 | Jonatan Hernández | Por hacer |
| | **Total funcional** | **44** | | | |

HU018 entró al sprint el 25 de octubre. Completa el ASR-10, que el sprint mide con ARQ-15.

### 1.2. Ítems de arquitectura

| Jira | ASR | PH | Responsable | Estado al 25 de octubre |
|---|---|---:|---|---|
| [ARQ-2](https://uniandes-team-fbynxgba.atlassian.net/browse/ARQ-2) | ASR-02: Latencia del perfilamiento en línea de vida hipotecario | 5 | Jerson Flórez | Por hacer |
| [ARQ-15](https://uniandes-team-fbynxgba.atlassian.net/browse/ARQ-15) | ASR-10: Continuidad ante la degradación de un proveedor externo | 5 | Jerson Flórez | Por hacer |
| | **Total arquitectura** | **10** | | |

### 1.3. Carga por integrante

| Integrante | PH funcionales | PH arquitectura | PH totales | PH cerrados |
|---|---:|---:|---:|---:|
| Nicolás Cárdenas | 8 | 0 | 8 | 8 |
| Daniel Serna | 10 | 0 | 10 | 5 |
| Jerson Flórez | 10 | 10 | 20 | 5 |
| Jonatan Hernández | 16 | 0 | 16 | 8 |
| **Total** | **44** | **10** | **54** | **26** |

### 1.4. Historias del sprint 3 que ya están en main

| Jira | Historia | Responsable | Pull requests |
|---|---|---|---|
| [KAN-47](https://uniandes-team-fbynxgba.atlassian.net/browse/KAN-47) | HU015: API de emisión de póliza desde el canal del socio | Jonatan Hernández | [#49](https://github.com/MISOG6ProyectoFinal/solventa/pull/49), [#50](https://github.com/MISOG6ProyectoFinal/solventa/pull/50) |
| [KAN-21](https://uniandes-team-fbynxgba.atlassian.net/browse/KAN-21) | HU026: Solicitud de asistencia en sitio con un solo toque | Nicolás Cárdenas | [#51](https://github.com/MISOG6ProyectoFinal/solventa/pull/51), [#52](https://github.com/MISOG6ProyectoFinal/solventa/pull/52) |
| [KAN-20](https://uniandes-team-fbynxgba.atlassian.net/browse/KAN-20) | HU025: Mapa interactivo y geolocalización de prestadores cercanos | Nicolás Cárdenas | [#54](https://github.com/MISOG6ProyectoFinal/solventa/pull/54), [#55](https://github.com/MISOG6ProyectoFinal/solventa/pull/55) |

Estas historias cuentan en el sprint 3, que es donde las ubica el plan.

### 1.5. Historias que entran al sprint 3

| Jira | Historia | PH | BV | Responsable |
|---|---|---:|---:|---|
| [KAN-49](https://uniandes-team-fbynxgba.atlassian.net/browse/KAN-49) | HU017: Aplicación de alcances, cuotas y versión de contrato en el API Gateway | 8 | 5 | Jonatan Hernández |
| [KAN-43](https://uniandes-team-fbynxgba.atlassian.net/browse/KAN-43) | HU011: Cuotas de consumo y aislamiento de carga por socio | 8 | 4 | Jonatan Hernández |
| [KAN-41](https://uniandes-team-fbynxgba.atlassian.net/browse/KAN-41) | HU009: Rotación y revocación de credenciales | 5 | 3 | Jonatan Hernández |

Con ellas el sprint 3 pasa de 62 a 83 PH.

***

## 2. Evidencias de avance DevOps

### 2.1. Configuración del ambiente de trabajo

| Ambiente | Cómo se levanta | Para qué sirve |
|---|---|---|
| Desarrollo local | `docker compose` en `apps/backend`, `npm` para web y mobile | Desarrollar y probar cada servicio |
| Modo `local` | `apps/backend/deploy/scripts/local.sh up`: k3s dentro de Docker con `deploy/k8s/overlays/local` | Los mismos manifiestos de AWS en el portátil, con PostgreSQL, Redis y LocalStack. Aquí corren las pruebas de carga con k6 |
| `dev` en AWS, modo `ahorro` | `Backend Infra` y `CD` con `MODO_DESPLIEGUE=ahorro` | k3s en una EC2 spot, unos 17 USD al mes. Es el modo activo |
| `dev` en AWS, modo `eks-costoso` | `Backend Infra` y `CD` con `MODO_DESPLIEGUE=eks-costoso` | El modelo de despliegue VC-004: EKS, RDS, NLB, WAF y KEDA |

Los tres modos usan `deploy/k8s/base`. La infraestructura está en Terraform y el detalle está en el [README del backend](https://github.com/MISOG6ProyectoFinal/solventa/blob/main/apps/backend/README.md).

Herramientas del monorepo:

- **Nx** decide qué proyectos afecta cada cambio (`nx affected`), y el CI solo prueba esos.
- **Hook de pre-commit** (`scripts/git-hooks/pre-commit`): corre el chequeo de tipos de mobile antes de cada commit. `npm install` lo instala.
- **Métricas** (`tools/project-metrics`): genera el burndown, la velocidad, el business value, el release burndown y la cobertura con `npx nx generate-charts project-metrics`.

### 2.2. Parametrización de integración continua y despliegue continuo

| Workflow | Se dispara con | Qué hace |
|---|---|---|
| [CI](https://github.com/MISOG6ProyectoFinal/solventa/actions/workflows/ci.yml) | Push y pull request | Detecta lo afectado, corre lint y build, las pruebas con cobertura de backend, web y mobile, y Sonar por aplicación con su quality gate |
| [Backend Deploy Checks](https://github.com/MISOG6ProyectoFinal/solventa/actions/workflows/backend-deploy-checks.yml) | Pull request que toca `apps/backend/deploy`, el Dockerfile o los workflows del backend | Valida Terraform, los manifiestos de Kubernetes y la construcción de la imagen |
| [Backend Infra](https://github.com/MISOG6ProyectoFinal/solventa/actions/workflows/backend-infra.yml) | Manual (`plan`, `apply`, `stop`, `destroy`) | Aplica la infraestructura del modo elegido |
| [CD](https://github.com/MISOG6ProyectoFinal/solventa/actions/workflows/backend-cd.yml) | Publicación de un release | Construye las imágenes con la versión del tag, las publica en ECR, despliega con rolling update, publica el portal web en S3 y CloudFront y adjunta el APK al release |
| [Mobile APK](https://github.com/MISOG6ProyectoFinal/solventa/actions/workflows/mobile-apk.yml) | Manual o llamado desde CD | Compila el APK con la URL pública del backend |

Parámetros principales:

- `MODO_DESPLIEGUE` elige el destino de `Backend Infra` y `CD` (`ahorro` o `eks-costoso`).
- `AWS_REGION` y `AWS_DEPLOY_ROLE_ARN` van en el Environment `dev` de GitHub. El pipeline asume el rol `solventa-github-deploy-dev` con OIDC, sin llaves de acceso guardadas.
- `CD` valida que la versión tenga la forma `v1.2.3` y despliega uno a la vez. Si el rollout no queda sano en 10 minutos, vuelve a la revisión anterior.
- Lanzar `CD` a mano con un tag ya publicado vuelve a esa versión (rollback).

### 2.3. Flujo de trabajo y estrategia de versionamiento

- **Ramas.** Cada historia sale de `main` en su propia rama: `feat/hu014-cotizacion-embebida`, `feat/KAN-21-assistance-backend`, `fix/breaker-errores-cliente`, `jflorez-sprint2`.
- **Commits.** Siguen Conventional Commits con alcance (`feat(cotizacion): …`, `fix(common): …`, `docs(metrics): …`) y citan la HU o la tarjeta de Jira.
- **Pull request.** Todo llega a `main` por pull request y con el CI en verde.
- **Versiones.** Cada entrega a `dev` es un release SemVer creado desde `main` con `npm run release`. En este sprint van de [v0.0.10](https://github.com/MISOG6ProyectoFinal/solventa/releases/tag/v0.0.10) a [v0.0.14](https://github.com/MISOG6ProyectoFinal/solventa/releases/tag/v0.0.14), y cada uno disparó `CD`.

| Release | Fecha | Contenido principal |
|---|---|---|
| [v0.0.10](https://github.com/MISOG6ProyectoFinal/solventa/releases/tag/v0.0.10) | 21 de octubre | HU014, HU015, HU031 y HU026 |
| [v0.0.11](https://github.com/MISOG6ProyectoFinal/solventa/releases/tag/v0.0.11) | 22 de octubre | API de prestadores cercanos (HU025) |
| [v0.0.12](https://github.com/MISOG6ProyectoFinal/solventa/releases/tag/v0.0.12) a [v0.0.14](https://github.com/MISOG6ProyectoFinal/solventa/releases/tag/v0.0.14) | 25 de octubre | Registro desde la app, selector de idioma en el login y validaciones del registro |

### 2.4. Commits y pull requests

| PR | Autor | Contenido | Merge |
|---|---|---|---|
| [#46](https://github.com/MISOG6ProyectoFinal/solventa/pull/46) | Daniel Serna | HU031: pago de una cotización vigente | 20 de octubre |
| [#47](https://github.com/MISOG6ProyectoFinal/solventa/pull/47) | Jonatan Hernández | HU014: API de cotización embebida | 20 de octubre |
| [#48](https://github.com/MISOG6ProyectoFinal/solventa/pull/48) | Jonatan Hernández | Los 4xx de quien llama ya no abren el circuit breaker | 20 de octubre |
| [#49](https://github.com/MISOG6ProyectoFinal/solventa/pull/49) | Jonatan Hernández | HU015: emisión de póliza desde el canal del socio | 21 de octubre |
| [#50](https://github.com/MISOG6ProyectoFinal/solventa/pull/50) | Jonatan Hernández | Balanceo entre réplicas en las llamadas entre servicios | 21 de octubre |
| [#51](https://github.com/MISOG6ProyectoFinal/solventa/pull/51) | Nicolás Cárdenas | HU026: API de asistencia en sitio | 21 de octubre |
| [#52](https://github.com/MISOG6ProyectoFinal/solventa/pull/52) | Nicolás Cárdenas | HU026: flujo de asistencia en la app | 21 de octubre |
| [#53](https://github.com/MISOG6ProyectoFinal/solventa/pull/53) | Jerson Flórez | HU002: consentimiento digital en el portal web | 24 de octubre |
| [#54](https://github.com/MISOG6ProyectoFinal/solventa/pull/54) | Nicolás Cárdenas | HU025: API de prestadores cercanos | 22 de octubre |
| [#55](https://github.com/MISOG6ProyectoFinal/solventa/pull/55) | Nicolás Cárdenas | HU025: mapa de prestadores en la app | 22 de octubre |
| [#56](https://github.com/MISOG6ProyectoFinal/solventa/pull/56) | Nicolás Cárdenas | Registro desde la app en el backend | 25 de octubre |
| [#57](https://github.com/MISOG6ProyectoFinal/solventa/pull/57) | Daniel Serna | Gráficas de la semana 3 | 25 de octubre |

La lista completa está en [pull requests](https://github.com/MISOG6ProyectoFinal/solventa/pulls?q=is%3Apr+created%3A%3E%3D2026-10-19).

### 2.5. Ejecución de pruebas

Corrida de referencia: [CI 40217880097](https://github.com/MISOG6ProyectoFinal/solventa/actions/runs/40217880097), del 25 de octubre en `main`, con las tres aplicaciones afectadas.

| Aplicación | Herramienta | Pruebas | Cobertura de líneas |
|---|---|---:|---:|
| Backend | pytest | 460 (13 omitidas) | 90 % |
| Web | Vitest | 142 en 24 archivos | 96,4 % |
| Mobile | Jest | 260 en 45 suites | 92,2 % |

El backend exige 85 % de cobertura para pasar. Las pruebas de carga con k6 están en `apps/backend/load-tests`, y la evidencia de la semana está en [#49](https://github.com/MISOG6ProyectoFinal/solventa/pull/49) y [#50](https://github.com/MISOG6ProyectoFinal/solventa/pull/50).

![Cobertura de código](https://raw.githubusercontent.com/wiki/MISOG6ProyectoFinal/solventa/assets/sprint-2/inicio/coverage.png)

### 2.6. Peer review y revisión automática de código

- **Peer review.** En [#46](https://github.com/MISOG6ProyectoFinal/solventa/pull/46) se pidieron cambios antes del merge. [#48](https://github.com/MISOG6ProyectoFinal/solventa/pull/48) quedó aprobado por Daniel Serna. En [#53](https://github.com/MISOG6ProyectoFinal/solventa/pull/53) hubo comentarios de Nicolás Cárdenas.
- **Revisión automática.** El job de Sonar de cada aplicación publica los issues y los hotspots y aplica el quality gate. El 25 de octubre el gate de mobile frenó el commit [c16cc59](https://github.com/MISOG6ProyectoFinal/solventa/commit/c16cc59) por una expresión regular vulnerable a ReDoS. El arreglo llegó en [ed28552](https://github.com/MISOG6ProyectoFinal/solventa/commit/ed28552) y el CI volvió a verde.

***

## 3. Evidencias de avance semanal (semana 3)

### 3.1. Burndown chart

![Sprint Burndown](https://raw.githubusercontent.com/wiki/MISOG6ProyectoFinal/solventa/assets/sprint-2/inicio/burndown.png)

De 54 PH, 26 están cerrados: 21 el día 2 (HU023, HU031 y HU014) y 5 el día 3 (HU002). Siguen abiertas HU003, HU018, HU032, ARQ-2 y ARQ-15, con 28 PH. HU018 entró el día 7, y la línea ideal ya la incluye desde el inicio.

### 3.2. Velocity chart

![Velocidad](https://raw.githubusercontent.com/wiki/MISOG6ProyectoFinal/solventa/assets/sprint-2/inicio/velocity.png)

La semana 3 cerró 26 PH frente a 23 planeados.

### 3.3. Value chart

![Business Value](https://raw.githubusercontent.com/wiki/MISOG6ProyectoFinal/solventa/assets/sprint-2/inicio/business-value.png)

El sprint 2 sumó 19 puntos de business value: 15 el 20 de octubre y 4 el 21. El acumulado del proyecto va en 43.

### 3.4. Release burndown chart

![Release Burndown](https://raw.githubusercontent.com/wiki/MISOG6ProyectoFinal/solventa/assets/sprint-2/inicio/release-burndown.png)

El release burndown se mueve al cerrar cada sprint. El plan del release es de 175 PH en tres sprints: 38, 54 y 83.

***

## 4. Tablero del Proyecto

- [Tablero de Jira](https://uniandes-team-fbynxgba.atlassian.net/jira/software/projects/KAN/boards/2)
- [Historias y ASR del sprint 2](https://uniandes-team-fbynxgba.atlassian.net/issues?jql=labels%20%3D%20Sprint-2%20ORDER%20BY%20project%20ASC%2C%20key%20ASC)

El estado de cada historia pasa por Tareas por hacer, En curso, En revisión y Finalizada. El equipo pasa una historia a Finalizada cuando su pull request queda en `main`.
