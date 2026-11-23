# Ejecución de pruebas · Sprint 3

Las pruebas se ejecutan de forma automática en el workflow [`ci.yml`](https://github.com/MISOG6ProyectoFinal/solventa/actions/workflows/ci.yml) en cada pull request y en cada push a `main`. El job `detect-affected` identifica con Nx qué componentes cambiaron y solo corren las pruebas y el análisis de SonarQube de esos componentes; el resto aparece como omitido.

## Resumen del cierre del sprint

1.575 pruebas unitarias y de integración en total, con los últimos reportes de CI en `main`.

| Componente | Herramienta | Pruebas | Cobertura | Ejecución |
|---|---|---|---|---|
| Backend | pytest | 982 exitosas en 10 suites (14 omitidas) | 94,0 % de líneas (6.657 de 7.079) | [CI en main tras el PR #126, 22 nov](https://github.com/MISOG6ProyectoFinal/solventa/actions/runs/45079162044) |
| Portal web | Vitest | 278 exitosas en 38 archivos | 96,92 % de líneas | [CI del PR #120, 17 nov](https://github.com/MISOG6ProyectoFinal/solventa/actions/runs/44096190054) |
| App móvil | Jest | 315 exitosas en 57 suites | 91,97 % de líneas | [CI del PR #122, 21 nov](https://github.com/MISOG6ProyectoFinal/solventa/actions/runs/44849230230) |

## Backend

Ejecución: [CI del push a main con el merge del PR #126](https://github.com/MISOG6ProyectoFinal/solventa/actions/runs/45079162044), el 22 de noviembre. Corrieron `detect-affected`, `lint-build`, `backend-tests` y `backend-sonar`; web y móvil se omitieron porque el cambio solo tocó el backend.

<img width="900" alt="CI del backend" src="https://raw.githubusercontent.com/wiki/MISOG6ProyectoFinal/solventa/assets/sprint-3/deliverables/ci-backend.png" />

Job `backend-tests`: cada servicio corre sus pruebas con su propio entorno y al final se combina la cobertura.

| Suite | Pruebas |
|---|---|
| `libs/solventa_common` | 55 exitosas |
| `services/auditoria` | 2 exitosas |
| `services/canales` | 272 exitosas |
| `services/cotizacion` | 252 exitosas |
| `services/health_monitor` | 3 exitosas |
| `services/identidad` | 103 exitosas |
| `services/pagos` | 40 exitosas |
| `services/polizas` | 121 exitosas |
| `services/simuladores` | 14 exitosas |
| `services/siniestros` | 120 exitosas, 14 omitidas |

```text
TOTAL      Stmts 7079   Miss 422   Branch 918   BrPart 106   Cover 93%
# 6.657 de 7.079 líneas cubiertas (94,0 %); contando también las ramas, 93 %
```

## Portal web

Ejecución: [CI del PR #120](https://github.com/MISOG6ProyectoFinal/solventa/actions/runs/44096190054). Corrieron `lint-build`, `web-tests` y `web-sonar`.

<img width="900" alt="CI del portal web" src="https://raw.githubusercontent.com/wiki/MISOG6ProyectoFinal/solventa/assets/sprint-3/deliverables/ci-web.png" />

```text
 Test Files  38 passed (38)
      Tests  278 passed (278)
Statements   : 95.33% ( 3045/3194 )
Branches     : 90.39% ( 1120/1239 )
Functions    : 88.76% ( 490/552 )
Lines        : 96.92% ( 2047/2112 )
```

## App móvil

Ejecución: [CI del PR #122](https://github.com/MISOG6ProyectoFinal/solventa/actions/runs/44849230230). Corrieron `lint-build`, `mobile-tests` y `mobile-sonar`.

<img width="900" alt="CI de la app móvil" src="https://raw.githubusercontent.com/wiki/MISOG6ProyectoFinal/solventa/assets/sprint-3/deliverables/ci-mobile.png" />

```text
Test Suites: 57 passed, 57 total
Tests:       315 passed, 315 total
All files    Stmts 91.5   Branch 83.26   Funcs 86.04   Lines 91.97
```

## Pruebas de punta a punta

| Prueba | Herramienta | Qué valida |
|---|---|---|
| E001 web | Playwright (`apps/web-e2e`) | Cotización de viaje desde el portal contra el backend |
| E002 web | Playwright (`apps/web-e2e`) | Alta y consulta de un socio |
| E001 móvil | Maestro (`apps/mobile-e2e`) | Compra de una póliza en Android, de la cotización a la póliza |
| Recorrido de la API | Newman (`apps/backend/postman/recorrido-canales.postman_collection.json`) | Los endpoints de móvil, portal, API de socios y simuladores, incluidos los fallos simulados |

La colección completa se corrió contra AWS el 22 de noviembre de 2026 con la versión v2.2.1: 117 peticiones y 121 validaciones. La única validación fallida comparaba el correo del operador con un valor fijo y quedó corregida en [#127](https://github.com/MISOG6ProyectoFinal/solventa/pull/127).

## Revisión automática de código

Cada componente afectado pasa por SonarQube con quality gate en el mismo CI (`backend-sonar`, `web-sonar`, `mobile-sonar`). En las tres ejecuciones anteriores el job de Sonar terminó en verde.
