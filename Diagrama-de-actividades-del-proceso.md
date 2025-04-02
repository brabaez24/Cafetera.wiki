## 🔄 Diagrama Secuencial del Proceso Automatizado

```mermaid
flowchart TD
    A[Inicio: Presionar BTN_INICIO] --> B[Activar dispensador de vaso]
    B --> C{Sensor detecta vaso?}
    C -->|Sí| D[Activar LED verde y continuar]
    C -->|No| E[Activar LED rojo - Error - Fin del ciclo]
    D --> F[Dispensar café molido]
    F --> G[Activar válvula de agua caliente]
    G --> H[Activar agitador]
    H --> I[Activar bomba de tinto]
    I --> J[Incrementar contador de vasos]
    J --> K[Esperar y reiniciar estados]
    K --> A
