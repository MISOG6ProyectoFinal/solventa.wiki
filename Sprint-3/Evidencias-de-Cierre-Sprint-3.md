# Evidencias de cierre de sprint · Sprint 3

Gráficas generadas con [`tools/project-metrics`](https://github.com/MISOG6ProyectoFinal/solventa/tree/main/tools/project-metrics) a partir de los datos del sprint 3 en Jira (etiqueta `Sprint-3`: 16 ítems, 83 puntos de historia y 60 puntos de valor de negocio, todos finalizados) y de los artefactos de cobertura de GitHub Actions en `main`. Sprint 3: del 2 al 22 de noviembre de 2026.

## Burndown chart

Los 83 puntos llegan a cero el día 19 (20 de noviembre). El 11 de noviembre se cerraron 34 puntos: HU009, HU011, HU015, HU017 y HU025.

![Sprint Burndown Chart](https://raw.githubusercontent.com/wiki/MISOG6ProyectoFinal/solventa/assets/sprint-3/deliverables/burndown.svg)

## Velocity chart

El sprint 3 ocupa las semanas 5, 6 y 7, con 24, 44 y 15 puntos. La semana 6 alcanzó 44 puntos frente a 28 planeados.

![Velocidad del equipo](https://raw.githubusercontent.com/wiki/MISOG6ProyectoFinal/solventa/assets/sprint-3/deliverables/velocity.svg)

## Value chart

Valor de negocio acumulado como porcentaje del total del release. El sprint 3 aportó 60 de los 120 puntos, el 50 %, y el release cierra en el 100 %.

![Business Value entregado](https://raw.githubusercontent.com/wiki/MISOG6ProyectoFinal/solventa/assets/sprint-3/deliverables/business-value.svg)

## Release burndown chart

175 de 175 puntos del release: 38 en el sprint 1, 54 en el sprint 2 y 83 en el sprint 3.

![Release Burndown Chart](https://raw.githubusercontent.com/wiki/MISOG6ProyectoFinal/solventa/assets/sprint-3/deliverables/release-burndown.svg)

## Code coverage chart

Cobertura de líneas por semana en `main`. Al cierre del sprint: portal web 96,9 %, backend 94,0 % y app móvil 92,0 %.

![Cobertura de código](https://raw.githubusercontent.com/wiki/MISOG6ProyectoFinal/solventa/assets/sprint-3/deliverables/coverage.svg)

## Retrospectiva

| Qué funcionó | Qué aprendimos | Qué cambiamos en el siguiente sprint |
|---|---|---|
| Ocho releases en el sprint, de v2.0.1 a v2.2.1, cada uno desplegado en AWS por el CD. | Correr la colección de Postman completa contra AWS al cierre encontró dos desajustes: rutas y datos fijos de la colección, y la póliza del socio emitida sin tomador. Se corrigieron en [#125](https://github.com/MISOG6ProyectoFinal/solventa/pull/125), [#126](https://github.com/MISOG6ProyectoFinal/solventa/pull/126) y [#127](https://github.com/MISOG6ProyectoFinal/solventa/pull/127). | Correr el recorrido de Newman contra AWS después de cada CD, no solo al cierre. |
| CI con detect-affected y Sonar en cada pull request; las tres apps cierran con más del 90 % de cobertura. | Las pruebas de disponibilidad (ASR-07, ASR-08 y ASR-09) necesitaron un clúster local con dos zonas para medir conmutación y pérdida de datos. | Pedir revisión de otro integrante en cada pull request además del CI. |
| 16 de 16 ítems y 83 de 83 puntos finalizados, con tres ASR de disponibilidad medidos. | Medir con datos de Jira (fechas de resolución) dio un burndown más fiel que la carga manual. | Seguir con los ASR de escalabilidad (ASR-04 a ASR-06) usando el perfil de carga de k6 ya preparado. |
