## 1. Evidencias de avance DevOps

### 1.1. Commits / pullrequest

<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/0530d02d-0461-4e41-96b7-a47ed51e52e7" />

<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/9ff12086-549b-4059-bc24-a78c68030fdf" />

Las imagenes anteriores muestra las iteraciones que se tiene sobre una rama creada desde la rama principal main y sus commits


<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/0f0badb1-0428-4704-9ac4-398ba5a09533" />

La imagen anterior representa todos los pull request que se hicieron hacia la rama main, los cuales se evidencia que ya estan todos cerrados y validados por los actions antes de integrar la implementación a la rama principal.

<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/f1dc9e92-f11f-48c3-8922-f134ad3fe9fa" />

La imagen anterior muestra la conversación de uno de los pull request, donde se ve la confirmación de cada uno de los integrantes del grupo y adicionalmente los comentarios realizados antes de realizar el merge con la rama principal

<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/e760be73-9bcf-4ccd-861b-6587967deab4" />

La imagen anterior representa los commits que se encuentra relacionado al pull request, una de las reglas acordadas con el equipo es que no se acepta un merge a la rama principal hasta que no pase el pipeline correctamente!.

<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/35b5bb64-68e4-4999-b6cd-a21f6fadc853" />

Por ùltimo se evidencia los checks del pipeline antes de aceptar el merge.

<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/535c7902-9062-46dd-8270-40a9e95262fa" />

Ya cuando todo se encuentra bien teniendo en cuenta lo acordado por el equipo se acepta el merge y se integra el nuevo desarrollo a nuestro mono repo.

### 1.2. Flujo de trabajo y estrategia de versionamiento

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

## 1.3. Ejecución de pruebas

Como se puede ver en la siguiente imagen se muestra el resumen de uno de los pull request, para este caso, es sobre la implementación web y backen de la aplicación.

<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/87e93772-f6b3-437b-8a2c-b9acfe0d0ac4" />

Las siguientes imagenes muestran el resultado de los Unit test del backend con Coverage.

<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/9bf86589-e92e-4921-8d9b-69331b6ce876" />
<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/2a4f4c6a-7c8a-477f-8174-89b1f901e44f" />
<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/434d4859-c9b2-4320-beb2-c95b51aa3bab" />

Las Siguientes imagenes muestra el resultado de los Unit Test del Web con Coverage.

<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/e6f021e4-f521-4b15-a014-25cb7b48ddcb" />
<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/7e2f4aa6-2802-456c-87cc-9f283c01120e" />


***

## 2. Evidencias de cierre sprint-1

### 2.1. Burndown chart 

![alt](https://github.com/MISOG6ProyectoFinal/solventa/blob/900220c/tools/project-metrics/output/burndown.svg)

### 2.2. Velocity chart

![alt](https://github.com/MISOG6ProyectoFinal/solventa/blob/900220c/tools/project-metrics/output/velocity.svg)

### 2.3. Value chart 

![alt](https://github.com/MISOG6ProyectoFinal/solventa/blob/900220c/tools/project-metrics/output/business-value.svg)

### 2.4. Releaseburndown chart

![alt](https://github.com/MISOG6ProyectoFinal/solventa/blob/900220c/tools/project-metrics/output/release-burndown.svg)

### 2.5. Codecoverage chart

![alt](https://github.com/MISOG6ProyectoFinal/solventa/blob/900220c/tools/project-metrics/output/coverage.svg)

### 2.6. Retrospectiva

<img width="900" height="700" alt="image" src="https://github.com/user-attachments/assets/e98e8997-34a0-481f-8385-0c2c3dbaf8ae" />


***

## 3. Historias de usuario detalladas del Sprint 2

Nuestras Historias de usuarios para el sprint 2 se encuentra detallada en nuestro [JIRA](https://uniandes-team-fbynxgba.atlassian.net/issues?jql=labels%20%3D%20Sprint-2%20ORDER%20BY%20project%20ASC%2C%20key%20ASC)

Donde se puede acceder a cualquiera de las Historias de Usuario y ver el detalle, como se puede eobservar en la siguientes imagenes

<img width="1525" height="540" alt="image" src="https://github.com/user-attachments/assets/9888be81-cfee-4761-b7b4-bfbc483237de" />

<img width="1279" height="851" alt="image" src="https://github.com/user-attachments/assets/6c17704a-70c5-457a-b424-36f181eb26ca" />



Tambien se encuentra detallada en nuestro [tablero de Jira](https://uniandes-team-fbynxgba.atlassian.net/jira/software/projects/KAN/boards/2?filter=labels%20%3D%20sprint-2&groupBy=none)


***

## 4. Tablero del Proyecto

Nuestro Tablero se encuentra en [JIRA - Solventa](https://uniandes-team-fbynxgba.atlassian.net/jira/software/projects/KAN/boards/2?filter=&groupBy=none)


***

## 5. Funcionalidades

### 5.1. Funcionalidad Web

Nuestra funcionalidad web se encuentra desplegada en el siguiente link [Solventa](https://dzwq94g5om86y.cloudfront.net/ops)

### 5.2. Funcionalidad Mobile

Nuestra funcionalidad Mobile se puede generar un apk como lo indica el readme del proyecto, pero también pueden observar lo que llevamos implementado hasta el momento en el siguiente [Video](https://drive.google.com/file/d/17doC4HWLBbQTgh9hVtkn5b0vqdosDC6_/view?usp=sharing)

