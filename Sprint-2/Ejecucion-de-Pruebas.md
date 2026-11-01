# Ejecución de pruebas

Las pruebas se ejecutan de forma automática en el workflow `ci.yml` de GitHub Actions. El job `detect-affected` determina qué componentes cambiaron, y solo se ejecutan las pruebas y el análisis de SonarQube de los componentes afectados (el resto aparece como omitido).

## Ejecuciones de CI

| Ejecución | Disparador | Componentes ejecutados | Resultado |
|---|---|---|---|
| [CI #244, PR jflorez-sprint2 a main](https://github.com/MISOG6ProyectoFinal/solventa/actions/runs/40788136050) | Pull request #62 | Backend y web | Exitoso (5m 43s) |
| [CI #241, push a main](https://github.com/MISOG6ProyectoFinal/solventa/actions/runs/40718592241) | Push a `main` (commit b8fd05b, PR #64) | Mobile | Exitoso (4m 25s) |

## Backend y web

Ejecución: [CI #244](https://github.com/MISOG6ProyectoFinal/solventa/actions/runs/40788136050). Los jobs `lint-build`, `backend-tests`, `web-tests`, `backend-sonar` y `web-sonar` finalizaron en verde. `mobile-tests` y `mobile-sonar` se omitieron porque el cambio no afectó a mobile.

<img width="800" alt="Resumen de la ejecución de CI #244" src="https://raw.githubusercontent.com/wiki/MISOG6ProyectoFinal/solventa/assets/sprint-2/deliverables/ci-run.png" />

### Pruebas unitarias del backend con cobertura

Job `backend-tests` (paso "Run backend tests with coverage"), que ejecuta `nx run backend:test` y reporta la cobertura por módulo.

<img width="800" alt="Pruebas unitarias del backend con cobertura" src="https://raw.githubusercontent.com/wiki/MISOG6ProyectoFinal/solventa/assets/sprint-2/deliverables/backend-tests.png" />

Resumen final de la cobertura del backend: 4641 sentencias, 376 sin cubrir, para una cobertura total del 90 %.

<img width="800" alt="Cobertura total de las pruebas del backend" src="https://raw.githubusercontent.com/wiki/MISOG6ProyectoFinal/solventa/assets/sprint-2/deliverables/backend-tests-2.png" />

### Pruebas unitarias de web con cobertura

Job `web-tests` (paso "Run web tests with coverage"): 25 archivos de prueba y 152 pruebas exitosas. Cobertura: 94.89 % en sentencias, 86.94 % en ramas, 88.72 % en funciones y 96.41 % en líneas.

<img width="800" alt="Pruebas unitarias del web con cobertura" src="https://raw.githubusercontent.com/wiki/MISOG6ProyectoFinal/solventa/assets/sprint-2/deliverables/web-tests.png" />

## Mobile

Ejecución: [CI #241](https://github.com/MISOG6ProyectoFinal/solventa/actions/runs/40718592241). Los jobs `lint-build`, `mobile-tests` y `mobile-sonar` finalizaron en verde. Los jobs de backend y web se omitieron porque el cambio solo afectó a mobile.

<img width="800" alt="Resumen de la ejecución de CI #241" src="https://raw.githubusercontent.com/wiki/MISOG6ProyectoFinal/solventa/assets/sprint-2/deliverables/mobile-run.png" />

### Pruebas unitarias del mobile con cobertura

Job `mobile-tests` (paso "Run mobile tests with coverage"): 49 suites y 282 pruebas exitosas.

<img width="800" alt="Pruebas unitarias del mobile con cobertura" src="https://raw.githubusercontent.com/wiki/MISOG6ProyectoFinal/solventa/assets/sprint-2/deliverables/mobile-tests.png" />
