## Restricciones de Diseño

Durante el diseño del sistema automatizado, se identificaron diversas restricciones que influyen directamente en la solución técnica final. Estas se agrupan en tres categorías: técnicas, funcionales y de seguridad.


### Restricciones Técnicas

#### Compatibilidad eléctrica
Todos los sensores y actuadores seleccionados deben ser compatibles con las salidas y entradas digitales del PLC (OpenPLC), el cual opera con niveles lógicos de 5V o 12V según la tarjeta utilizada. Esto limitó el uso de componentes de mayor consumo, como motores AC o relés industriales.

#### Limitación de E/S del PLC
El número de entradas y salidas disponibles en el PLC es limitado. Por ello, se priorizó el uso de componentes digitales simples (sensores tipo ON/OFF, relés, LED indicadores) y se evitó la implementación de múltiples caminos paralelos en el sistema.

### Restricciones Funcionales

#### Verificación obligatoria del vaso
No puede activarse ningún subsistema (café, agua, agitador, bomba) si no se detecta la presencia física de un vaso. Esta verificación por sensor es obligatoria para evitar derrames y garantizar la seguridad del usuario.

#### Procesamiento secuencial
El sistema debía seguir una lógica de estados secuenciales con paso condicional. Cada etapa (dispensar vaso, verificar, servir café, etc.) solo puede activarse si se completó la anterior correctamente. No se permite avanzar en paralelo ni omitir pasos.

#### Contador exacto de producción
La empresa requiere un control preciso del número de vasos servidos por máquina para fines logísticos. Se definió que el contador solo se incremente en el estado final (`ESTADO_6`) y mediante detección de flanco (`R_TRIG`), evitando dobles conteos por rebotes eléctricos.


### Restricciones de Validación y Seguridad

#### Visualización del estado del proceso
El operador debe poder verificar en todo momento el estado del sistema mediante indicadores LED y, si es posible, por HMI. Esto impone restricciones en cuanto al diseño visual y control de variables internas que reflejan el estado real.

#### Interrupción por emergencia
Se reserva una entrada digital para un botón de paro de emergencia físico que, al ser activado, debe detener de inmediato todo el proceso. Esta condición tiene prioridad sobre cualquier otro estado del sistema.
