## Tabla de Variables Principales

| **Nombre**              | **Tipo**   | **Dirección en OpenPLC**                         | **Descripción**                                         |
|--------------------------|------------|--------------------------------------------------|---------------------------------------------------------|
| `BTN_INICIO`             | `BOOL`     | `CONFIG0.RES0.INSTANCE0.BTN_INICIO`              | Botón para iniciar el proceso                           |
| `SENSOR_VASO`            | `BOOL`     | `CONFIG0.RES0.INSTANCE0.SENSOR_VASO`             | Sensor para detectar si hay un vaso                     |
| `LED_EN_VERDE`           | `BOOL`     | `CONFIG0.RES0.INSTANCE0.LED_EN_VERDE`            | LED indicador de proceso correcto                       |
| `LED_EN_ROJO`            | `BOOL`     | `CONFIG0.RES0.INSTANCE0.LED_EN_ROJO`             | LED indicador de error por ausencia de vaso             |
| `DISPENSADOR_VASO`       | `BOOL`     | `CONFIG0.RES0.INSTANCE0.DISPENSADOR_VASO`        | Activa servomotor de vaso                               |
| `DISPENSADOR_CAFE`       | `BOOL`     | `CONFIG0.RES0.INSTANCE0.DISPENSADOR_CAFE`        | Activa dispensador de café molido                       |
| `DISPENSADOR_AGUA`       | `BOOL`     | `CONFIG0.RES0.INSTANCE0.DISPENSADOR_AGUA`        | Activa válvula de agua caliente                         |
| `MEZCLADOR`              | `BOOL`     | `CONFIG0.RES0.INSTANCE0.MEZCLADOR`               | Motor agitador                                          |
| `BOMBA_TINTO`            | `BOOL`     | `CONFIG0.RES0.INSTANCE0.BOMBA_TINTO`             | Activa bomba que sirve el café                          |
| `CONTADOR_VASOS`         | `INT`      | `CONFIG0.RES0.INSTANCE0.CONTADOR_VASOS`          | Contador de vasos servidos                              |
| `TRIG`                   | `R_TRIG`   | `CONFIG0.RES0.INSTANCE0.TRIG`                    | Detector de flanco positivo para contar                 |

### Temporizadores y parámetros de tiempo

| **Variable**             | **Tipo**   | **Dirección en OpenPLC**                         | **Función**                        |
|--------------------------|------------|--------------------------------------------------|-------------------------------------|
| `TMR_VASO`               | `TON`      | `CONFIG0.RES0.INSTANCE0.TMR_VASO`                | Temporizador de vaso (2s)          |
| `TMR_CAFE`               | `TON`      | `CONFIG0.RES0.INSTANCE0.TMR_CAFE`                | Temporizador de café (2s)          |
| `TMR_AGUA`               | `TON`      | `CONFIG0.RES0.INSTANCE0.TMR_AGUA`                | Temporizador de agua caliente (2s) |
| `TMR_MEZCLADOR`          | `TON`      | `CONFIG0.RES0.INSTANCE0.TMR_MEZCLADOR`           | Temporizador del mezclador (3s)    |
| `TMR_TINTO`              | `TON`      | `CONFIG0.RES0.INSTANCE0.TMR_TINTO`               | Temporizador bomba de tinto (2s)   |
| `PTVASO`                 | `TIME`     | `CONFIG0.RES0.INSTANCE0.PTVASO`                  | Tiempo de vaso                     |
| `PTCAFE`                 | `TIME`     | `CONFIG0.RES0.INSTANCE0.PTCAFE`                  | Tiempo de café                     |
| `PTAGUA`                 | `TIME`     | `CONFIG0.RES0.INSTANCE0.PTAGUA`                  | Tiempo de agua                     |
| `PTMEZCLADOR`            | `TIME`     | `CONFIG0.RES0.INSTANCE0.PTMEZCLADOR`             | Tiempo del mezclador              |
| `PTTINTO`                | `TIME`     | `CONFIG0.RES0.INSTANCE0.PTTINTO`                 | Tiempo de servir café              |

### Estados del proceso

| **Estado**      | **Tipo**   | **Dirección en OpenPLC**                     | **Descripción**                          |
|------------------|------------|----------------------------------------------|------------------------------------------|
| `ESTADO_2`       | `BOOL`     | `CONFIG0.RES0.INSTANCE0.ESTADO_2`            | Dispensar café                           |
| `ESTADO_3`       | `BOOL`     | `CONFIG0.RES0.INSTANCE0.ESTADO_3`            | Dispensar agua                           |
| `ESTADO_4`       | `BOOL`     | `CONFIG0.RES0.INSTANCE0.ESTADO_4`            | Activar mezclador                        |
| `ESTADO_5`       | `BOOL`     | `CONFIG0.RES0.INSTANCE0.ESTADO_5`            | Activar bomba de tinto                   |
| `ESTADO_6`       | `BOOL`     | `CONFIG0.RES0.INSTANCE0.ESTADO_6`            | Estado de conteo y reinicio              |
