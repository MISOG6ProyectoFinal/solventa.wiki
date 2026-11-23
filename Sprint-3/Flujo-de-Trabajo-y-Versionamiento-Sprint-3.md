# Flujo de trabajo y estrategia de versionamiento · Sprint 3

**Modelo adoptado.** El equipo trabaja en el monorepo [MISOG6ProyectoFinal/solventa](https://github.com/MISOG6ProyectoFinal/solventa) con ramas de trabajo cortas y pull requests hacia `main`. `main` es la rama de integración y refleja el estado estable del producto: todo cambio entra por un pull request con el CI en verde.

## Flujo de trabajo

```mermaid
flowchart LR
    A[Rama desde main] --> B[Commits con tipo y alcance]
    B --> C[Pull request a main]
    C --> D[CI: detect-affected, lint-build, pruebas y Sonar]
    D -- falla --> B
    D -- verde --> E[Merge a main]
    E --> F[Release vX.Y.Z]
    F --> G[CD a AWS]
```

* **Ramificación.** Cada cambio sale de `main` en una rama nombrada por su tipo: `feat/`, `fix/`, `refactor/`, `docs/`, `chore/`, `perf/` o `ci/`, seguido de una descripción corta (por ejemplo `fix/tomador-en-emision-socio`). En el sprint 3, 50 de los 62 pull requests usaron este formato; los otros 12 salieron de ramas personales o de tarea (por ejemplo `jflorez-sprint3` o `web-e2e`).
* **Commits y títulos.** Los commits y los títulos de pull request siguen la convención `tipo(alcance): Descripción`, por ejemplo `fix(socios): La póliza del socio queda a nombre de su tomador`. Por tipo, el sprint cerró con 23 `fix`, 18 `feat`, 10 `refactor`, 2 `docs` y 2 `chore`.
* **Pull request.** El autor describe el cambio, su motivo y cómo se probó. El pull request dispara el workflow [CI](https://github.com/MISOG6ProyectoFinal/solventa/actions/workflows/ci.yml).
* **Integración continua.** `detect-affected` identifica con Nx qué componentes cambiaron; luego corren `lint-build` y, solo para los componentes afectados, las pruebas (`backend-tests`, `web-tests`, `mobile-tests`) y el análisis de SonarQube con quality gate (`backend-sonar`, `web-sonar`, `mobile-sonar`). Los cambios de backend corren además [Backend Deploy Checks](https://github.com/MISOG6ProyectoFinal/solventa/actions/workflows/backend-deploy-checks.yml): `terraform fmt` y `validate`, manifiestos de Kubernetes y construcción de una imagen.
* **Puerta de calidad.** Si el pipeline falla, el autor corrige y vuelve a subir a la misma rama hasta tenerlo en verde. La regla del equipo es no hacer merge a `main` con el CI en rojo.
* **Merge.** Con el CI en verde se integra a `main`. En el sprint 3, 48 integraciones fueron squash merge, que dejan cada pull request como un solo commit con su número (por ejemplo `feat: Add web e2e tests (#120)`), y 11 fueron merge commit (`Merge pull request #N`).

## Versionamiento

Cada entrega es un release de GitHub con versión semántica `vMAYOR.MENOR.PARCHE`, creado desde `main` con `npm run release` (`scripts/create-release.mts`). El comando calcula la siguiente versión (parche por defecto, `minor`, `major` o una explícita) y con `--draft` deja el release como borrador, sin desplegar hasta publicarlo. Una versión menor agrupa funcionalidades nuevas; un parche agrupa correcciones. El tag del release registra qué versión está desplegada.

<img width="900" alt="Releases del proyecto" src="https://raw.githubusercontent.com/wiki/MISOG6ProyectoFinal/solventa/assets/sprint-3/deliverables/releases.png" />

| Release | Fecha | Pull requests incluidos | CD |
|---|---|---|---|
| [v2.0.1](https://github.com/MISOG6ProyectoFinal/solventa/releases/tag/v2.0.1) | 2026-11-06 | 6 | Exitoso |
| [v2.0.2](https://github.com/MISOG6ProyectoFinal/solventa/releases/tag/v2.0.2) | 2026-11-06 | 1 | Exitoso |
| [v2.0.3](https://github.com/MISOG6ProyectoFinal/solventa/releases/tag/v2.0.3) | 2026-11-06 | 1 ([#77](https://github.com/MISOG6ProyectoFinal/solventa/pull/77), con el job de bootstrap de Cotización) | Exitoso |
| [v2.0.4](https://github.com/MISOG6ProyectoFinal/solventa/releases/tag/v2.0.4) | 2026-11-11 | 9 | Exitoso |
| [v2.1.0](https://github.com/MISOG6ProyectoFinal/solventa/releases/tag/v2.1.0) | 2026-11-12 | 27 | Exitoso |
| [v2.1.1](https://github.com/MISOG6ProyectoFinal/solventa/releases/tag/v2.1.1) | 2026-11-16 | 5 | Exitoso |
| [v2.2.0](https://github.com/MISOG6ProyectoFinal/solventa/releases/tag/v2.2.0) | 2026-11-22 | 4 | Exitoso |
| [v2.2.1](https://github.com/MISOG6ProyectoFinal/solventa/releases/tag/v2.2.1) | 2026-11-22 | 3 | Exitoso |

## Despliegue continuo (CD)

Publicar un release dispara el workflow [CD](https://github.com/MISOG6ProyectoFinal/solventa/actions/workflows/backend-cd.yml), que despliega en AWS el backend, el portal web y la app móvil con la misma versión.

```mermaid
flowchart LR
    A[Release vX.Y.Z] --> B[Preparar]
    B --> C[9 imágenes en paralelo a ECR]
    C --> D[Desplegar en el clúster]
    D --> E[Publicar el portal web]
    D --> F[Publicar el APK]
    D -. rollout fallido .-> G[Vuelve a la revisión anterior]
```

* **Preparar.** Valida que la versión tenga la forma `v1.2.3`, toma el código del tag y verifica que el clúster exista.
* **Imágenes.** Construye en paralelo una imagen por servicio (auditoría, canales, cotización, health_monitor, identidad, pagos, pólizas, simuladores y siniestros) y la publica en ECR con la versión del release.
* **Desplegar en el clúster.** Apunta cada servicio a su imagen nueva y aplica los manifiestos con rolling update; si los pods no quedan sanos a tiempo, vuelve a la revisión anterior.
* **Publicar el portal web.** Compila el portal con la URL del backend y lo publica en S3 y CloudFront.
* **Publicar el APK.** Compila la app móvil con la misma URL y adjunta el APK al release.
* **Rollback.** Ejecutar el CD a mano con el tag de una versión anterior vuelve a esa versión.

Ejemplo: el [CD de v2.2.1](https://github.com/MISOG6ProyectoFinal/solventa/actions/runs/45079180450), con sus 13 jobs en verde.

<img width="900" alt="CD de v2.2.1" src="https://raw.githubusercontent.com/wiki/MISOG6ProyectoFinal/solventa/assets/sprint-3/deliverables/cd-v2.2.1.png" />

La infraestructura se gestiona aparte con el workflow manual [Backend Infra](https://github.com/MISOG6ProyectoFinal/solventa/actions/workflows/backend-infra.yml) (Terraform), en modo ahorro (k3s sobre EC2) o en modo EKS.
