## Diagrama Secuencial del Proceso Automatizado

```mermaid
graph TD
    A[Inicio: Presionar BTN_INICIO] --> B[Activar dispensador de vaso (2s)]
    B --> C{¿Sensor detecta vaso?}
    C -- Sí --> D[Activar LED verde y pasar a siguiente estado]
    C -- No --> E[Activar LED rojo - Error - Fin del ciclo]
    D --> F[Activar dispensador de café molido (2s)]
    F --> G[Activar válvula de agua caliente (2s)]
    G --> H[Activar agitador (3s)]
    H --> I[Activar bomba de tinto (2s)]
    I --> J[Incrementar contador de vasos]
    J --> K[Esperar 2s y reiniciar estados]
    K --> A
