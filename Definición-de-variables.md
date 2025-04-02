## Tabla de Variables

A continuación se describen todas las variables utilizadas en la lógica Ladder, indicando su tipo de dato, función dentro del sistema y uso en cada etapa del proceso:

| **Nombre de Variable** | **Tipo de Dato** | **Descripción / Función**                                          | **Uso Principal**                |
|------------------------|------------------|---------------------------------------------------------------------|----------------------------------|
| `BTN_INICIO`           | `BOOL`           | Botón físico de inicio del proceso                                 | Paso 1                           |
| `SENSOR_VASO`          | `BOOL`           | Sensor que detecta la presencia de un vaso                         | Paso 2                           |
| `LED_EN_VERDE`         | `BOOL`           | Indicador verde (vaso detectado)                                   | Paso 2                           |
| `LED_ROJO`             | `BOOL`           | Indicador rojo (error: vaso no detectado)                          | Paso 2                           |
| `DISPENSADOR_VASO`     | `BOOL`           | Activa el servomotor que dispensa el vaso                          | Paso 1                           |
| `DISPENSADOR_CAFE`     | `BOOL`           | Activa el motor/válvula de café molido                             | Paso 3                           |
| `DISPENSADOR_AGUA`     | `BOOL`           | Activa la válvula de agua caliente                                 | Paso 4                           |
| `MEZCLADOR`            | `BOOL`           | Activa el motor del agitador                                       | Paso 5                           |
| `BOMBA_TINTO`          | `BOOL`           | Activa la bomba para servir el tinto                               | Paso 6                           |
| `CONTADOR_VASOS`       | `INT`            | Acumula el número total de vasos servidos                          | Paso 6                           |
| `TMR_VASO`             | `TON`            | Temporizador para dispensador de vaso                              | Paso 1                           |
| `TMR_CAFE`             | `TON`            | Temporizador para dispensador de café molido                       | Paso 3                           |
| `TMR_AGUA`             | `TON`            | Temporizador para dispensador de agua                              | Paso 4                           |
| `TMR_MEZCLADOR`        | `TON`            | Temporizador para el mezclador                                     | Paso 5                           |
| `TMR_TINTO`            | `TON`            | Temporizador para servir el tinto                                  | Paso 6                           |
| `PTVASO`               | `TIME`           | Tiempo de activación de `TMR_VASO` (ej. T#2s)                      | Paso 1                           |
| `PTCAFE`               | `TIME`           | Tiempo de `TMR_CAFE`                                               | Paso 3                           |
| `PTAGUA`               | `TIME`           | Tiempo de `TMR_AGUA`                                               | Paso 4                           |
| `PTMEZCLADOR`          | `TIME`           | Tiempo de `TMR_MEZCLADOR`                                          | Paso 5                           |
| `PTTINTO`              | `TIME`           | Tiempo de `TMR_TINTO`                                              | Paso 6                           |
| `TRIG`                 | `R_TRIG`         | Flanco positivo para contar vasos (evita múltiples incrementos)    | Paso 6                           |
| `ESTADO_2`             | `BOOL`           | Activa la transición al paso 3                                     | Paso 2 → 3                       |
| `ESTADO_3`             | `BOOL`           | Controla dispensación de café molido                               | Paso 3                           |
| `ESTADO_4`             | `BOOL`           | Controla dispensación de agua caliente                             | Paso 4                           |
| `ESTADO_5`             | `BOOL`           | Controla mezcla del café                                           | Paso 5                           |
| `ESTADO_6`             | `BOOL`           | Controla servicio del tinto y conteo de vasos                      | Paso 6                           |
