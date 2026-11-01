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

## Despliegue continuo (CD)

Después del merge a `main`, la entrega al ambiente `dev` en AWS se hace con releases versionados. Publicar un release dispara el workflow [CD](https://github.com/MISOG6ProyectoFinal/solventa/actions/workflows/backend-cd.yml), que despliega el backend, el portal web y la app móvil con la misma versión.

```mermaid
flowchart LR
    A[Merge a main] --> B[Release vX.Y.Z]
    B --> C[Preparar]
    C --> D[Construir imágenes]
    D --> E[Desplegar backend]
    E --> F[Publicar portal web]
    E --> G[Publicar APK]
    E -. rollout fallido .-> H[Vuelve a la revisión anterior]
```

**Versionamiento.** Cada entrega es un release con una versión (`v0.0.14`, `v1.2.3`) creado desde `main` con `npm run release`. El comando calcula la siguiente versión (parche, menor o una explícita) y con `--draft` lo deja como borrador, sin desplegar hasta que se publique. El tag del release es el registro de qué versión está desplegada.

**Flujo del CD**

* **Disparador**. Se ejecuta al publicar un release o a mano, indicando el tag de un release existente. Solo corre un despliegue a la vez: el siguiente espera en lugar de cancelar un despliegue a medias.

* **Preparar**. Valida que la versión tenga la forma `v1.2.3`, toma el código del tag del release y verifica que el clúster exista antes de construir nada.

* **Construir**. Genera una imagen por servicio del backend y la publica en ECR con la versión del release.

* **Desplegar**. Cambia la versión de la imagen de cada servicio para que apunte a las recién publicadas en ECR, aplica los manifiestos en el clúster con rolling update (los pods se reemplazan de a poco, sin cortar el servicio) y espera a que queden sanos. Si no quedan sanos en 10 minutos, vuelve a la revisión anterior.

* **Publicar el portal web**. Compila el portal con la URL del backend y lo publica en S3 y CloudFront.

* **Publicar el APK**. Compila la app móvil con la misma URL pública del backend y adjunta el APK al release.

* **Rollback**. Ejecutar el CD a mano con el tag de una versión anterior vuelve a esa versión.
