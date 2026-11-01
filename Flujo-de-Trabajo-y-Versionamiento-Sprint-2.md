# Flujo de trabajo y estrategia de versionamiento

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
