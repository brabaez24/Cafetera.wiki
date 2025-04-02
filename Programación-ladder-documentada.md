# Programación Ladder Documentada  
**Proyecto:** Automatización de máquina de café  
**Entorno:** OpenPLC - Lenguaje Ladder (IEC 61131-3)  
**Objetivo:** Automatizar la preparación de café desde la dispensación del vaso hasta el servicio del tinto, con control de errores y contador de producción.

---

## Lógica general

La automatización se basa en una **secuencia de estados** controlados por condiciones temporizadas y sensores.  
Cada estado representa una fase del proceso de preparación de café.



---

## OpenPLC

En OpenPLC el código quedo de la siguiente forma

![Imprimiendo Printout_page-0001](https://github.com/user-attachments/assets/d1ec954f-f13e-4967-9814-c388042e6015)



## CODESYS 

En CODESYS el código Ladder es prácticamente igual al de OpenPLC con la diferencia de la realización del HMI quedando de la siguiente manera.

![WhatsApp Image 2025-04-01 at 23 08 07](https://github.com/user-attachments/assets/78caf342-d1bd-4ab3-b43e-f5b136010f51)


## Dispensación del vaso

**Condición:**  
El operador presiona el botón `BTN_INICIO`.

**Acción:**  
Se activa el temporizador `TMR_VASO` durante 2 segundos (`PTVASO`).

**Salida:**  
Se activa `DISPENSADOR_VASO` mientras `TMR_VASO.Q` esté en alto.



```ladder
BTN_INICIO ────[ ]──── TON ────> TMR_VASO (PT: PTVASO = T#2s)
TMR_VASO.Q ───────────────( ) DISPENSADOR_VASO
TMR_VASO.Q  SENSOR_VASO ───[ ]──[ ]────( ) LED_EN_VERDE
                                     └─( ) ESTADO_2

TMR_VASO.Q /SENSOR_VASO ───[ ]──[\]────( ) LED_ROJO
ESTADO_2 ───────────────( ) ESTADO_3
ESTADO_3 ────── TON ────> TMR_CAFE (PT: PTCAFE = T#2s)
TMR_CAFE.Q ─────────────( ) DISPENSADOR_CAFE
ESTADO_3 ───────────────( ) ESTADO_4
ESTADO_4 ────── TON ────> TMR_AGUA (PT: PTAGUA = T#2s)
TMR_AGUA.Q ─────────────( ) DISPENSADOR_AGUA
ESTADO_4 ───────────────( ) ESTADO_5
ESTADO_5 ────── TON ────> TMR_MEZCLADOR (PT: PTMEZCLADOR = T#3s)
TMR_MEZCLADOR.Q ───────( ) MEZCLADOR
ESTADO_5 ───────────────( ) ESTADO_6
ESTADO_6 ────── TON ────> TMR_TINTO (PT: PTTINTO = T#2s)
TMR_TINTO.Q ────────────( ) BOMBA_TINTO

// Flanco positivo para contar
TRIG (R_TRIG) con CLK := ESTADO_6
TRIG.Q ────── ADD (IN1: CONTADOR_VASOS, IN2: 1, OUT: CONTADOR_VASOS)
TMR_TINTO.Q ──(R) ESTADO_2
             └─(R) ESTADO_3
             └─(R) ESTADO_4
             └─(R) ESTADO_5
             └─(R) ESTADO_6
