## Etapas de diseño

El proceso de diseño inició con una reunión del equipo para analizar el problema y definir los requerimientos de la cafetera automatizada. Durante esta fase, utilizamos compuertas lógicas para modelar la solución de manera estructurada, facilitando la comprensión del flujo del sistema.

Los principales aspectos definidos en esta etapa fueron:

* Identificación de los sensores y actuadores necesarios.

* Definición de los procesos secuenciales de la cafetera.

* Implementación de un contador de vasos para llevar registro del uso del sistema.


## Desarrollo

Con el diseño definido, procedimos a la programación Ladder en CODESYS. Se implementaron las siguientes funciones clave:

* Inputs y outputs simulados: Sensores de proximidad, botones de inicio y salidas para motores.

* Timers para controlar los tiempos de dispensación de café y agua.

* Contador para registrar la cantidad de vasos utilizados.

Paralelamente, desarrollamos el HMI de la cafetera, incorporando:

* Indicadores visuales con luces y animaciones que reflejan el estado del sistema.

* Visualización de los tiempos de cada fase del proceso.

* Registro del número de vasos servidos.

El sistema sigue esta secuencia de operación:

1. Movimiento del vaso hasta la posición adecuada mediante un motor.

2. Detección del vaso con un sensor de proximidad.

3. Dispensación del café durante 2 segundos, seguido del cierre de la compuerta.

4. Dispensación del agua durante 2 segundos, con posterior cierre de la compuerta.

5. Mezcla del contenido durante 2 segundos.

6. Entrega del café en el vaso en un proceso de 2 segundos.

7. Finalización del proceso con el cierre de la válvula y actualización del contador.

## Implementación

Tras validar la lógica en CODESYS, migramos el código a OpenPLC considerando sus restricciones y diferencias con CODESYS.
Luego, mapeamos las salidas del sistema a las direcciones correspondientes del Arduino Uno, que se utilizaría para controlar la maqueta física.

**Construcción de la maqueta**

Se ensambló la maqueta utilizando los siguientes componentes:

* Servomotores para mover los vasos y abrir las compuertas.

* Bombas de agua para simular la dispensación de líquidos.

* Sensores infrarrojos para detectar la presencia del vaso.

El sistema físico replica la lógica desarrollada en el software, permitiendo la interacción con los elementos reales.

## Validación de funcionamiento del proceso automatizado

Para verificar el correcto desempeño del sistema, se realizaron pruebas en dos niveles:

1. **Simulación en CODESYS y OpenPLC**

* Evaluamos la secuencia de funcionamiento.

* Comprobamos la correcta activación de sensores y actuadores.

* Ajustamos tiempos y condiciones de operación.

2. **Pruebas en la maqueta física**

* Confirmamos el movimiento preciso de los servomotores.

* Validamos la dispensación correcta de café y agua.

* Probamos la precisión del contador de vasos.

Finalmente, se implementó una interfaz en el terminal, mostrando el contador de vasos y los tiempos de cada proceso, validando que el sistema funcionara conforme a los requerimientos establecidos.