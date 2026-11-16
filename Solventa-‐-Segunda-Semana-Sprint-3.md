## 1. Sprint Backlog y asignación por integrante

El backlog del sprint 3 son las tarjetas de Jira con la etiqueta [Sprint-3](https://uniandes-team-fbynxgba.atlassian.net/jira/software/projects/KAN/list?jql=project%20%3D%20KAN%20AND%20labels%20%3D%20Sprint-3%20ORDER%20BY%20cf%5B10019%5D%20ASC)

### 1.1. Historias de usuario
| Jira | Historia | PH | BV | Responsable | Estado al 14 de noviembre |
|---|---|---:|---:|---|---|
| [KAN-37](https://uniandes-team-fbynxgba.atlassian.net/jira/software/projects/KAN/boards/2?filter=labels%20%3D%20Sprint-3&groupBy=none&selectedIssue=KAN-37) | HU005: Consultar estado y detalles de una póliza emitida | 3 | 3 | Jerson Flórez | Finalizada |
| [KAN-38](https://uniandes-team-fbynxgba.atlassian.net/jira/software/projects/KAN/boards/2?filter=labels%20%3D%20Sprint-3&groupBy=none&selectedIssue=KAN-38) | HU006: Registrar endoso (modificación) de póliza | 5 | 4 | Jerson Flórez | Finalizada |
| [KAN-39](https://uniandes-team-fbynxgba.atlassian.net/jira/software/projects/KAN/boards/2?filter=labels%20%3D%20Sprint-3&groupBy=none&selectedIssue=KAN-39) | HU007: Procesar cancelación de póliza con recálculo | 5 | 4 | Jerson Flórez | Finalizada |
| [KAN-41](https://uniandes-team-fbynxgba.atlassian.net/jira/software/projects/KAN/boards/2?filter=labels%20%3D%20Sprint-3&groupBy=none&selectedIssue=KAN-41) | HU009: Rotación y revocación de credenciales | 5 | 3 | Jonatan Hernández | Finalizada |
| [KAN-43](https://uniandes-team-fbynxgba.atlassian.net/jira/software/projects/KAN/boards/2?filter=labels%20%3D%20Sprint-3&groupBy=none&selectedIssue=KAN-43) | HU011: Cuotas de consumo y aislamiento de carga por socio | 8 | 4 | Jonatan Hernández | Finalizada |
| [KAN-47](https://uniandes-team-fbynxgba.atlassian.net/jira/software/projects/KAN/boards/2?filter=labels%20%3D%20Sprint-3&groupBy=none&selectedIssue=KAN-47) | HU015: API de emisión de póliza desde el canal del socio | 5 | 6 | Jonatan Hernández | Finalizada |
| [KAN-48](https://uniandes-team-fbynxgba.atlassian.net/jira/software/projects/KAN/boards/2?filter=labels%20%3D%20Sprint-3&groupBy=none&selectedIssue=KAN-48) | HU016: API de consulta de estado de póliza y de siniestro | 3 | 5 | Jonatan Hernández | Finalizada |
| [KAN-49](https://uniandes-team-fbynxgba.atlassian.net/jira/software/projects/KAN/boards/2?filter=labels%20%3D%20Sprint-3&groupBy=none&selectedIssue=KAN-49) | HU017: Aplicación de alcances, cuotas y versión de contrato en el API Gateway | 8 | 5 | Jonatan Hernández | Finalizada |
| [KAN-20](https://uniandes-team-fbynxgba.atlassian.net/jira/software/projects/KAN/boards/2?filter=labels%20%3D%20Sprint-3&groupBy=none&selectedIssue=KAN-20) | HU025: Mapa Interactivo y Geolocalización de Prestadores Cercanos | 8 | - | Nicolás Cárdenas | Finalizada |
| [KAN-21](https://uniandes-team-fbynxgba.atlassian.net/jira/software/projects/KAN/boards/2?filter=labels%20%3D%20Sprint-3&groupBy=none&selectedIssue=KAN-21) | HU026: Solicitud de Asistencia en Sitio con Un Solo Toque | 5 | 5 | Nicolás Cárdenas | Finalizada |
| [KAN-30](https://uniandes-team-fbynxgba.atlassian.net/jira/software/projects/KAN/boards/2?filter=labels%20%3D%20Sprint-3&groupBy=none&selectedIssue=KAN-30) | HU035: Consulta de Condiciones de Renovación | 3 | 3 | Daniel Serna | Finalizada |
| [KAN-31](https://uniandes-team-fbynxgba.atlassian.net/jira/software/projects/KAN/boards/2?filter=labels%20%3D%20Sprint-3&groupBy=none&selectedIssue=KAN-31) | HU036: Pago de Renovación | 5 | 6 | Daniel Serna | Finalizada |
| [KAN-32](https://uniandes-team-fbynxgba.atlassian.net/jira/software/projects/KAN/boards/2?filter=labels%20%3D%20Sprint-3&groupBy=none&selectedIssue=KAN-32) | HU037: Confirmación de la Renovación | 5 | 4 | Daniel Serna | Finalizada |
| | **Total funcional** | **68** | | | |


### 1.2. Ítems de arquitectura
| Jira | ASR | PH | Responsable | Estado al 14 de noviembre |
|---|---|---:|---|---|
| [ARQ-12](https://uniandes-team-fbynxgba.atlassian.net/jira/software/projects/ARQ/boards/3?filter=labels%20%3D%20Sprint-3&groupBy=none&selectedIssue=ARQ-12) | ASR-07: Disponibilidad de los flujos críticos | 5 | Daniel Serna | En curso |
| [ARQ-13](https://uniandes-team-fbynxgba.atlassian.net/jira/software/projects/ARQ/boards/3?filter=labels%20%3D%20Sprint-3&groupBy=none&selectedIssue=ARQ-13) | ASR-08: Recuperación ante la caída de una zona | 5 | Daniel Serna | En curso |
| [ARQ-14](https://uniandes-team-fbynxgba.atlassian.net/jira/software/projects/ARQ/boards/3?filter=labels%20%3D%20Sprint-3&groupBy=none&selectedIssue=ARQ-14) | ASR-09: Pérdida de datos ante la caída de una zona | 5 | Nicolás Cárdenas | En curso |
| | **Total arquitectura** | **15** | | |

El trabajo sobre el atributo de calidad disponibilidad, junto con las pruebas y sus resultados, está documentado en [Disponibilidad](https://github.com/MISOG6ProyectoFinal/solventa/wiki/Disponibilidad). La tabla anterior conserva el estado del 14 de noviembre.

### 1.3. Carga por integrante

| Integrante | PH funcionales | PH arquitectura | PH totales | PH cerrados |
| --- | ---: | ---: | ---: | ---: |
| Nicolás Cárdenas | 13 | 5 | 18 | 13 |
| Daniel Serna | 13 | 10 | 23 | 13 |
| Jerson Flórez | 13 | 0 | 13 | 13 |
| Jonatan Hernández | 29 | 0 | 29 | 29 |
| Total | 68 | 15 | 83 | 68 |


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


Ejecución de [Integración Continua CI](https://github.com/MISOG6ProyectoFinal/solventa/actions/runs/42947677578) para el componente Web y Backend con sus respectiva ejecución de los test y Sonar Q.

<img width="1213" height="663" alt="image" src="https://github.com/user-attachments/assets/17dc05ac-477e-40c2-b440-0925542044eb" />

[Checks dl Pull Request Continuo CD](https://github.com/MISOG6ProyectoFinal/solventa/pull/115/checks), que alista los artefactos para el despliegue continuo.

<img width="1200" height="600" alt="image" src="https://github.com/user-attachments/assets/fe3648b8-ac45-4aa3-98b9-689a19a19e65" />

Ejecución de [Despliegue Continuo CD](https://github.com/MISOG6ProyectoFinal/solventa/actions/runs/43152867838), donde se encarga de preparar la versión, construye las imagenes y luego despliega en el cluster y por último publica en el portal web y genera su archivo APK

<img width="1236" height="600" alt="image" src="https://github.com/user-attachments/assets/6e205958-2921-4d66-9d5a-fafde1cecba7" />



### 2.3. Flujo de trabajo y estrategia de versionamiento

<img width="600" height="800" alt="image" src="https://github.com/user-attachments/assets/00dbe2e9-d966-47d9-bd42-e505578aec67" />

**Modelo adoptado**. El equipo trabaja sobre un Monorepo en GitHub(MISOG6ProyectoFinal/solventa) con un flujo basado en ramas de funcionalidad (feature branches) y pull requests (PR). main es la rama de integración y refleja siempre el estado estable del producto. Ningún cambio llega a ella por commit directo: todo ingresa mediante un PR que pasa por revisión por pares y validación automática.

**Flujo de trabajo**

* **Ramificación**. Cada integrante crea su propia rama feature a partir de main (por ejemplo, jflorez-sprint1). Así el trabajo en paralelo queda aislado y main no se ve afectada por código en desarrollo.

* **Implementación y publicación**. El desarrollador implementa la historia de usuario y sube sus commits a su rama en GitHub.
Pull request. Al terminar, abre un PR con destino main y asigna como revisores a los demás compañeros del equipo.

* **Revisión por pares**. Los revisores inspeccionan los cambios y pueden dejar comentarios antes de aprobar. Esto asegura que al menos otras personas del equipo conozcan y validen cada cambio.

* **Integración continua (CI)**. En paralelo, cada PR dispara de forma automática un pipeline. Evidencia en el repositorio: detect-affected, lint-build, backend-tests, web-tests y análisis de calidad con SonarQube por componente (backend-sonar, web-sonar). Las pruebas y el análisis de móvil se ejecutan solo cuando el cambio afecta ese componente.

* **Puerta de calidad**. Si el pipeline falla o hay observaciones pendientes, el autor aplica los ajustes y hace un nuevo push a la misma rama. El PR se actualiza y el pipeline se ejecuta otra vez. El ciclo se repite hasta cumplir las dos condiciones: revisión aprobada y CI en verde.

* **Merge**. Con ambas condiciones cumplidas se hace el merge a main. La nueva implementación queda integrada en el monorepo y el tablero del proyecto actualiza la historia a Done mediante automatización.

**Nota**. Durante esta semana se realizó un despliegue que va de la version [v2.0.4](https://github.com/MISOG6ProyectoFinal/solventa/releases/tag/v2.0.4) a la [v2.1.0](https://github.com/MISOG6ProyectoFinal/solventa/releases/tag/v2.1.0), donde cada uno disparú si CD

<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/1cb8135d-5055-4094-85fb-c3b8a9ccac4f" />

### 2.4. Commits y pull requests

| PR | Autor | Contenido | Merge |
|---|---|---|---|
| [#85](https://github.com/MISOG6ProyectoFinal/solventa/pull/85) | Jerson Flórez | jflorez-sprint3 to main | 10 de noviembre |
| [#86](https://github.com/MISOG6ProyectoFinal/solventa/pull/86) | Jerson Flórez | PR - jflorez-sprint3 a main | 11 de noviembre |
| [#87](https://github.com/MISOG6ProyectoFinal/solventa/pull/87) | Jonatan Hernandez | fix(portal): El historial de endosos usa los textos de i18n | 12 de noviembre |
| [#88](https://github.com/MISOG6ProyectoFinal/solventa/pull/88) | Jonatan Hernandez | fix(scripts): El script de datos congruentes no redefine el catálogo de Cotización | 12 de noviembre |
| [#89](https://github.com/MISOG6ProyectoFinal/solventa/pull/89) | Jonatan Hernandez | feat(cotizacion): Cuota de consumo por socio (HU011) | 12 de noviembre |
| [#90](https://github.com/MISOG6ProyectoFinal/solventa/pull/90) | Jonatan Hernandez | feat(canales): Gateway de socios con alcance, cuota y versión de contrato (HU017) | 12 de noviembre |
| [#91](https://github.com/MISOG6ProyectoFinal/solventa/pull/91) | Jonatan Hernandez | feat(portal): Consumo y ajuste de la cuota del socio (HU011) | 12 de noviembre |
| [#92](https://github.com/MISOG6ProyectoFinal/solventa/pull/92) | Jonatan Hernandez | fix(polizas): Tipos de endoso por ramo en la base de Pólizas | 12 de noviembre |
| [#93](https://github.com/MISOG6ProyectoFinal/solventa/pull/93) | Jonatan Hernandez | feat: Rotación y revocación de la credencial del socio (HU009) | 12 de noviembre |
| [#94](https://github.com/MISOG6ProyectoFinal/solventa/pull/94) | Jonatan Hernandez | fix(common): Circuit breaker con una sola prueba en half-open, compartido por destino | 12 de noviembre |
| [#95](https://github.com/MISOG6ProyectoFinal/solventa/pull/95) | Jonatan Hernandez | chore(portal): Sin el simulador de Open Finance en el portal | 12 de noviembre |
| [#96](https://github.com/MISOG6ProyectoFinal/solventa/pull/96) | Jonatan Hernandez | fix(siniestros): Un aviso solo se abre sobre una póliza activa del cliente | 12 de noviembre |
| [#97](https://github.com/MISOG6ProyectoFinal/solventa/pull/97) | Jonatan Hernandez | fix(canales): El consentimiento de la cotización web debe ser del mismo cliente | 12 de noviembre |
| [#98](https://github.com/MISOG6ProyectoFinal/solventa/pull/98) | Jonatan Hernandez | fix(canales): La cotización del móvil no expone campos internos | 12 de noviembre |
| [#99](https://github.com/MISOG6ProyectoFinal/solventa/pull/99) | Jonatan Hernandez | fix(portal): El consentimiento no inventa máscara, código ni registro | 12 de noviembre |
| [#100](https://github.com/MISOG6ProyectoFinal/solventa/pull/100) | Jonatan Hernandez | fix(canales): La lista de pólizas del portal sin N+1 | 12 de noviembre |
| [#101](https://github.com/MISOG6ProyectoFinal/solventa/pull/101) | Jonatan Hernandez | perf(cotizacion): Presupuesto único, quórum temprano y caché primero (ASR-02) | 12 de noviembre |
| [#102](https://github.com/MISOG6ProyectoFinal/solventa/pull/102) | Jonatan Hernandez | refactor(common): Un solo helper para el error de negocio | 12 de noviembre |
| [#103](https://github.com/MISOG6ProyectoFinal/solventa/pull/103) | Jonatan Hernandez | refactor(canales): Validadores y lecturas de catálogo compartidos entre los BFF | 12 de noviembre |
| [#104](https://github.com/MISOG6ProyectoFinal/solventa/pull/104) | Jonatan Hernandez | chore: Quita código sin uso | 12 de noviembre |
| [#105](https://github.com/MISOG6ProyectoFinal/solventa/pull/105) | Jonatan Hernandez | fix(portal): El formulario de cotización sale del contrato del producto | 12 de noviembre |
| [#106](https://github.com/MISOG6ProyectoFinal/solventa/pull/106) | Jonatan Hernandez | fix(canales): Un solo cobro de cotización y controles de prototipo detrás de un flag | 12 de noviembre |
| [#107](https://github.com/MISOG6ProyectoFinal/solventa/pull/107) | Jonatan Hernandez | fix(canales): Ids de ruta validados en todos los BFF | 12 de noviembre |
| [#108](https://github.com/MISOG6ProyectoFinal/solventa/pull/108) | Jonatan Hernandez | fix(polizas): La versión vigente del asegurado la decide Pólizas | 12 de noviembre |
| [#109](https://github.com/MISOG6ProyectoFinal/solventa/pull/109) | Jonatan Hernandez | fix(common): Pool, ping, caché y timeouts acotados para ASR-02 y ASR-10 | 12 de noviembre |
| [#110](https://github.com/MISOG6ProyectoFinal/solventa/pull/110) | Jonatan Hernandez | refactor: Contratos y constantes de negocio en un solo sitio | 12 de noviembre |
| [#111](https://github.com/MISOG6ProyectoFinal/solventa/pull/111) | Jonatan Hernandez | refactor(polizas): Casos de uso por capacidad y repositorio en memoria aparte | 12 de noviembre |
| [#112](https://github.com/MISOG6ProyectoFinal/solventa/pull/112) | Jonatan Hernandez | refactor(identidad): Casos de uso de KYC separados por capacidad | 12 de noviembre |
| [#113](https://github.com/MISOG6ProyectoFinal/solventa/pull/113) | Jonatan Hernandez | docs: ASR-02 y ASR-10 al día con el código | 12 de noviembre |
| [#114](https://github.com/MISOG6ProyectoFinal/solventa/pull/114) | Jonatan Hernandez | refactor(portal): Sistema de diseño aplicado con más sobriedad | 14 de noviembre |
| [#115](https://github.com/MISOG6ProyectoFinal/solventa/pull/115) | Jonatan Hernandez | fix(deploy): Modo local con PostGIS multiarquitectura para Macs arm64 | 14 de noviembre |

### 2.5. Ejecución de pruebas

Corrida de referencia: [CI 43137800227](https://github.com/MISOG6ProyectoFinal/solventa/actions/runs/43137800227), del 12 de noviembre en `main`, con las tres aplicaciones afectadas.

| Aplicación | Herramienta | Pruebas | Cobertura de líneas |
|---|---|---:|---:|
| Backend | pytest | 583 (14 omitidas) | 93 % |
| Web | Vitest | 272 en 37 archivos | 96,9 % |
| Mobile | Jest | 313 en 57 suites | 91,97 % |

El backend exige 85 % de cobertura para pasar. Las pruebas de carga con k6 están en `apps/backend/load-tests`, y la evidencia de la semana está en [#104](https://github.com/MISOG6ProyectoFinal/solventa/pull/104).

![Coverage](https://github.com/MISOG6ProyectoFinal/solventa/blob/main/tools/project-metrics/output/coverage.svg)

## 3. Evidencias de avance semanal (semana 6)

### 3.1. Burndown chart

![Burndown](https://github.com/MISOG6ProyectoFinal/solventa/blob/main/tools/project-metrics/output/burndown.svg)

### 3.2. Velocity chart

![Velocity](https://github.com/MISOG6ProyectoFinal/solventa/blob/main/tools/project-metrics/output/velocity.svg)

### 3.3. Value chart

![Chart](https://github.com/MISOG6ProyectoFinal/solventa/blob/main/tools/project-metrics/output/release-burndown.svg)

***

## 4. Tablero del Proyecto

- [Tablero de Jira](https://uniandes-team-fbynxgba.atlassian.net/jira/software/projects/KAN/boards/2?filter=labels%20%3D%20Sprint-3&groupBy=none)
- [Historias y ASR del sprint 3](https://uniandes-team-fbynxgba.atlassian.net/issues?jql=labels+%3D+Sprint-3+ORDER+BY+project+ASC%2C+key+ASC)

El estado de cada historia pasa por Tareas por hacer, En curso, En revisión y Finalizada. El equipo pasa una historia a Finalizada cuando su pull request queda en `main`.



