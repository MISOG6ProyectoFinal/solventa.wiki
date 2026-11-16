# Favorecimiento del atributo de calidad: disponibilidad

Para favorecer la disponibilidad de Solventa trabajamos sobre dos situaciones: actualizar los servicios sin interrumpir las consultas y recuperar la atención cuando falla un nodo que también aloja la base de datos principal.

La solución combina réplicas distribuidas en Kubernetes, despliegues graduales, recuperación de PostgreSQL con CloudNativePG y monitoreo continuo. Ejecutamos las pruebas sobre el clúster local `solventa-ha-local` y guardamos las mediciones en [`apps/backend/reports/availability`](https://github.com/MISOG6ProyectoFinal/solventa/tree/main/apps/backend/reports/availability).

## 1. Qué hicimos para favorecer la disponibilidad

### Servicios replicados

Configuramos un clúster k3d con un nodo de control y dos workers, identificados como `ha-zone-a` y `ha-zone-b`. Los servicios de canales, identidad, cotización, pagos, pólizas y siniestros tienen dos réplicas, una por worker. Las reglas de distribución de Kubernetes evitan que ambas queden en el mismo nodo.

También configuramos los despliegues graduales para sustituir las réplicas sin retirar todas al mismo tiempo. Con esto, el servicio puede seguir atendiendo mientras Kubernetes actualiza sus pods. Redis, LocalStack y los simuladores necesarios para las consultas quedaron en el nodo de control.

### Base de datos con recuperación automática

Configuramos PostgreSQL con CloudNativePG y dos instancias: una primaria y una réplica. Cada una corre en un worker diferente. Las aplicaciones acceden por `solventa-pg-rw`, de manera que el cambio de primario no les exige cambiar la dirección de conexión.

Para comprobar el mecanismo, ubicamos el primario en el nodo que íbamos a interrumpir. Tras la falla, CloudNativePG promovió la instancia que permaneció activa y PostgreSQL volvió a aceptar conexiones. La replicación es asíncrona; en esta prueba medimos recuperación del servicio, no pérdida potencial de datos.

### Monitoreo y modo de prueba

El monitor ejecuta sondas de venta y siniestros cada cinco segundos. Guarda los resultados en `monitor.jsonl` y publica métricas que consultamos desde Prometheus y Grafana. Los cálculos finales se hacen con los registros de las sondas; el tablero nos sirve para ver el estado de los nodos, las réplicas y PostgreSQL durante la ejecución.

El entorno se administra desde [`modo-local.mjs`](https://github.com/MISOG6ProyectoFinal/solventa/blob/main/apps/backend/deploy/scripts/ha/modo-local.mjs). Permite **activar**, **probar** y **desactivar** HA-TEST sin alterar el Compose habitual del backend.

## 2. Cómo medimos la disponibilidad

Usamos consultas funcionales que pasan por canales:

- **Venta:** `GET /web/ramos`, validando que la respuesta incluya ramos con productos.
- **Siniestros:** `GET /movil/siniestros` y `GET /movil/prestadores/cercanos`.

Cada ciclo se evalúa una vez por flujo. En siniestros, si falla cualquiera de las dos consultas, el ciclo completo se considera fallido. Los errores HTTP, de red y de tiempo de espera cuentan como fallos. Los intervalos sin muestras se identifican por separado para no alterar el porcentaje observado.

Probamos la **continuidad durante un rolling update** y la **recuperación posterior a una interrupción abrupta de un nodo**. En los dos casos monitoreamos venta y siniestros mientras ocurría el cambio.

## 3. Continuidad durante un despliegue

Reiniciamos el deployment `canales` mientras el monitor seguía consultando ambos flujos. El rolling update terminó correctamente y no registramos interrupciones en las sondas durante la ventana de **03:01:58 a 03:03:22 UTC**.

### Disponibilidad de las consultas

<img src="https://raw.githubusercontent.com/MISOG6ProyectoFinal/solventa/main/apps/backend/reports/availability/disponibilidad.png" alt="Disponibilidad de venta y siniestros durante el rolling update" width="900" />

[Ver gráfica completa](https://github.com/MISOG6ProyectoFinal/solventa/blob/main/apps/backend/reports/availability/disponibilidad.png)

El eje horizontal muestra el tiempo transcurrido; el vertical indica si cada ciclo fue exitoso o fallido. Venta y siniestros aparecen en series separadas. Las marcas verticales señalan el inicio y el cierre del despliegue.

**Los 28 ciclos terminaron bien: 14 de venta y 14 de siniestros.** La disponibilidad observada durante esta ejecución fue del **100 %**, sin huecos de monitoreo. El resultado muestra que las consultas siguieron funcionando mientras Kubernetes reemplazaba las réplicas de canales.

### Latencia durante la actualización

<img src="https://raw.githubusercontent.com/MISOG6ProyectoFinal/solventa/main/apps/backend/reports/availability/latencia-arq12.png" alt="Latencia de las consultas durante el rolling update" width="900" />

[Ver gráfica completa](https://github.com/MISOG6ProyectoFinal/solventa/blob/main/apps/backend/reports/availability/latencia-arq12.png)

Esta gráfica conserva el mismo eje temporal y muestra la latencia en milisegundos. Venta tuvo un máximo de **142 ms** y siniestros de **221 ms**. El mayor valor de siniestros apareció durante el despliegue, pero las consultas continuaron respondiendo. No hubo solicitudes fallidas en esta ventana.

### Estado del sistema en Grafana

<img src="https://raw.githubusercontent.com/MISOG6ProyectoFinal/solventa/main/apps/backend/reports/availability/grafana-normal.png" alt="Grafana con los nodos, réplicas y servicios disponibles durante el despliegue" width="900" />

[Ver captura completa](https://github.com/MISOG6ProyectoFinal/solventa/blob/main/apps/backend/reports/availability/grafana-normal.png)

Al iniciar el despliegue, Grafana mostraba los tres nodos listos y las réplicas disponibles. Las métricas HTTP de la ventana reciente se mantenían en 100 % y el contador de fallos no aumentaba. Esta captura complementa las sondas: permite ver que el despliegue ocurrió con la infraestructura operativa.

## 4. Recuperación después de perder un nodo

Para la segunda prueba ubicamos el PostgreSQL primario (`solventa-pg-2`) en `ha-zone-a` y dejamos la réplica (`solventa-pg-1`) en `ha-zone-b`. Luego interrumpimos abruptamente `k3d-solventa-ha-local-agent-0` con `docker kill`, sin realizar un drenado previo. El nodo de control, el otro worker y el monitor permanecieron activos.

La falla comenzó a las **03:04:09.403 UTC**. El primer ciclo fallido terminó a las **03:04:30.468 UTC**. La recuperación estable se registró a las **03:05:26.698 UTC**, después de seis ciclos consecutivos exitosos en ambos flujos.

### Lo que registró Grafana durante la falla

<img src="https://raw.githubusercontent.com/MISOG6ProyectoFinal/solventa/main/apps/backend/reports/availability/grafana-durante.png" alt="Grafana durante la interrupción del worker y el failover de PostgreSQL" width="900" />

[Ver captura completa](https://github.com/MISOG6ProyectoFinal/solventa/blob/main/apps/backend/reports/availability/grafana-durante.png)

Aquí se observa que `agent-0` dejó de estar listo y que las réplicas del worker interrumpido salieron de servicio. El otro worker siguió disponible. PostgreSQL entró en *failover* y `solventa-pg-1` asumió como primario.

El porcentaje HTTP que aparece en algunos paneles corresponde a una ventana móvil, no al acumulado de toda la prueba. Para conocer la disponibilidad total usamos el registro de las sondas, que también conserva los fallos.

### Disponibilidad y tiempo de recuperación

<img src="https://raw.githubusercontent.com/MISOG6ProyectoFinal/solventa/main/apps/backend/reports/availability/recuperacion.png" alt="Resultados HTTP, fallos, intervalos sin observación y tiempo de recuperación" width="900" />

[Ver gráfica completa](https://github.com/MISOG6ProyectoFinal/solventa/blob/main/apps/backend/reports/availability/recuperacion.png)

El eje horizontal representa el tiempo. En el vertical vemos el resultado de cada ciclo: los aciertos se muestran arriba y los fallos en rojo. Las franjas grises indican intervalos sin mediciones. La franja del RTO comienza con el corte del nodo y termina cuando ambos flujos vuelven a responder de forma estable.

El sistema tuvo fallos durante la recuperación: **40 de 48 ciclos fueron exitosos y 8 fallaron**, para una disponibilidad observada del **83,33 %** en esta fase. El tiempo de recuperación fue de **77,295 segundos**, frente al objetivo de **600 segundos**. El RTO se calculó desde el inicio de la falla, no desde la primera solicitud fallida.

### Latencia durante la recuperación

<img src="https://raw.githubusercontent.com/MISOG6ProyectoFinal/solventa/main/apps/backend/reports/availability/latencia-arq13.png" alt="Latencia de las respuestas exitosas durante la interrupción y recuperación" width="900" />

[Ver gráfica completa](https://github.com/MISOG6ProyectoFinal/solventa/blob/main/apps/backend/reports/availability/latencia-arq13.png)

La gráfica solo incluye respuestas exitosas. Por eso aparecen espacios durante los fallos: una petición que no obtuvo respuesta no se registra como una latencia de 0 ms. Después de la recuperación hubo respuestas que superaron los dos segundos, pero los tiempos volvieron a bajar una vez estabilizado el servicio.

### Nodos, réplicas y PostgreSQL

<img src="https://raw.githubusercontent.com/MISOG6ProyectoFinal/solventa/main/apps/backend/reports/availability/infraestructura-arq13.png" alt="Evolución de los nodos, las réplicas disponibles y el failover de PostgreSQL" width="900" />

[Ver gráfica completa](https://github.com/MISOG6ProyectoFinal/solventa/blob/main/apps/backend/reports/availability/infraestructura-arq13.png)

La parte superior muestra la disponibilidad de los workers; la inferior, las réplicas críticas listas en cada uno. Cuando interrumpimos `agent-0`, sus réplicas desaparecieron de la medición. El worker restante siguió atendiendo y recuperó sus réplicas disponibles. Las marcas de PostgreSQL permiten ubicar tanto el cambio de primario previo a la prueba como la promoción automática durante la falla.

Cuando restauramos el worker, sus réplicas volvieron a aparecer. El primario permaneció en `solventa-pg-1`, la instancia que había asumido durante la recuperación.

### Antes de restaurar el worker

<img src="https://raw.githubusercontent.com/MISOG6ProyectoFinal/solventa/main/apps/backend/reports/availability/grafana-despues.png" alt="Grafana con la atención recuperada y el worker interrumpido todavía detenido" width="900" />

[Ver captura completa](https://github.com/MISOG6ProyectoFinal/solventa/blob/main/apps/backend/reports/availability/grafana-despues.png)

Esta captura se tomó cuando las consultas ya se habían estabilizado, pero `agent-0` todavía estaba detenido. El primario era `solventa-pg-1` y el contador de fallos había dejado de aumentar. Nos sirve para separar dos momentos: recuperar la atención y restaurar después el nodo que interrumpimos.

### Estado final

<img src="https://raw.githubusercontent.com/MISOG6ProyectoFinal/solventa/main/apps/backend/reports/availability/grafana-final.png" alt="Grafana tras restaurar el worker y recuperar las réplicas" width="900" />

[Ver captura completa](https://github.com/MISOG6ProyectoFinal/solventa/blob/main/apps/backend/reports/availability/grafana-final.png)

Con `agent-0` nuevamente activo, ambos workers volvieron a estar listos. CloudNativePG cerró en estado saludable, con dos instancias listas y un solo primario. Al finalizar, desactivamos HA-TEST y retiramos sus contenedores, redes y volúmenes temporales.

## 5. Resultados

| Prueba | Qué observamos | Resultado |
|---|---|---|
| Despliegue gradual de `canales` | 28 ciclos de venta y siniestros, todos exitosos | **100 % de disponibilidad observada** durante el rolling update |
| Interrupción abrupta del worker con PostgreSQL primario | 40 ciclos exitosos y 8 fallidos, con promoción automática de la réplica | **RTO de 77,295 s**, inferior a los 600 s establecidos |

Las dos pruebas muestran el aporte de las réplicas, los despliegues graduales y el failover de PostgreSQL a la disponibilidad del sistema. En la primera mantuvimos las consultas durante la actualización; en la segunda comprobamos cuánto tardaron en estabilizarse después de perder el nodo principal.

La meta de disponibilidad mensual es **99,97 %**. Para evaluarla necesitamos las mediciones de un mes completo; el 100 % corresponde únicamente a la ventana del despliegue. Asimismo, las sondas empleadas comprueban consultas de venta y siniestros, no todas las operaciones de esos procesos.

## 6. Datos de la prueba

Los resultados originales están publicados en [`apps/backend/reports/availability`](https://github.com/MISOG6ProyectoFinal/solventa/tree/main/apps/backend/reports/availability):

| Archivo | Contenido |
|---|---|
| [`arq12.json`](https://github.com/MISOG6ProyectoFinal/solventa/blob/main/apps/backend/reports/availability/arq12.json) | Disponibilidad durante el despliegue |
| [`arq13.json`](https://github.com/MISOG6ProyectoFinal/solventa/blob/main/apps/backend/reports/availability/arq13.json) | Falla, recuperación y estado de PostgreSQL |
| [`monitor.jsonl`](https://github.com/MISOG6ProyectoFinal/solventa/blob/main/apps/backend/reports/availability/monitor.jsonl) | Resultado y latencia de cada sonda |
| [`eventos.json`](https://github.com/MISOG6ProyectoFinal/solventa/blob/main/apps/backend/reports/availability/eventos.json) | Marcas de tiempo de los eventos |
| [`infra.jsonl`](https://github.com/MISOG6ProyectoFinal/solventa/blob/main/apps/backend/reports/availability/infra.jsonl) | Lecturas de nodos, réplicas y PostgreSQL |

Las gráficas también están disponibles en SVG dentro de esa misma carpeta. Todas las imágenes de esta página están enlazadas directamente a los archivos de `main`.
