Para poder construir el experimento explicado en el [[Post 4. Pro-Aliasing !!]], había algunos aspectos que debía arreglar de mi prototipo actual.

En primer lugar, como de momento no necesito grabar vídeo he decidido prescindir del ESP32-CAM y controlar todo desde el Arduino UNO. Pensaba que con sus 5V de potencia sería suficiente para hacer algunos tests.

Cambiando el código que usaba el Arduino para opacar o aclarar las gafas cuando recibía la señal del ESP32, ahora simplemente parpadeaba a la frecuencia por segundo que le indicase. He refactorizado la gestión del tiempo en el código: como en OSOM los cristales tenían que estar simplemente en negro, lo que hacía era crear una onda simulando corriente alterna utilizando delays. Ahora, como deben parpadear muy rápido, estos delays introducían un pequeño aliasing y algunos parpadeos duraban más que otros. 

Para hacer una prueba rápida del efecto estroboscópico antes de empezar con motores en la vida real, usé el clásico [UFO test](https://testufo.com/), una web utilizada para probar frecuencias de actualización de la pantalla. No es la mejor solución ya que la propia pantalla está limitada a 60fps, pero al menos podía ir experimentando con algunos efectos.

También experimenté viendo contenido 3D haciendo que los cristales se alternasen en su parpadeo. Encontré un efecto curioso: si te pones las gafas y enfocas la vista en un objeto, parece como si el resto del mundo temblase.

En seguida me di cuenta de un problema: los 5V del arduino no eran suficientes para opacar el cristal por completo. Con esta potencia, no se producía el efecto estroboscópico que busco ya que entraba suficiente luz en los parpadeos como para seguir el movimiento del ovni. Esto es algo que ya sabía que tendría que mejorar en un futuro, pero ya iba siendo el momento.

El nuevo esquema de conexión es el siguiente:

```
ETAPA 1: BUFFER DE CORRIENTE
                                  Arduino 5V
                                      │
                                    ┌─┴─┐ C (Colector)
  Arduino Pin 3 ──[ 220Ω ]──┬───────┤   │ Q1: S8050 (NPN)
  (Onda 31 kHz)             │       └─┬─┘ E (Emisor)
                            │         ├──────────────► NODO_OSC (a C1- y C3-)
                            │       ┌─┴─┐ E (Emisor)
                            └───────┤   │ Q2: S8550 (PNP)
                                    └─┬─┘ C (Colector)
                                      │
                                 Arduino GND

                 ETAPA 2: TRIPLICADOR DE VOLTAJE (~13,5 V DC)
               (La raya del diodo | apunta siempre a la derecha)

  Arduino 5V ──►|├───┬───►|├───┬───►|├───┬───►|├───┬───────► V_BOOST (~13,5 V)
               D1    │   D2    │   D3    │   D4    │             (al Pin 8 del L293D)
                    (+)       (+)       (+)       (+)
                   ═╪═ C1    ═╪═ C2    ═╪═ C3    ═╪═ C4        ═╪═ C5 (100 nF)
                    (-)       (-)       (-)       (-)            │
                     │         │         │         │             │
  NODO_OSC ──────────┴─────────┼─────────┘         │             │
  Arduino GND ─────────────────┴───────────────────┴─────────────┴──► GND común

                 ETAPA 3: DRIVER L293D Y GAFAS LCD (16 PINES)

                           ┌─────────┴─────────┐
  Arduino 5V ──────────────┤ 1 (EN1)  16 (Vss) ├────────────── Arduino 5V
  Arduino Pin 8 (R1) ──────┤ 2 (IN1)  15 (IN4) ├────── Arduino Pin 11 (L2)
  Lente R (Term. 1) ─[220Ω]┤ 3 (OUT1) 14 (OUT4)├[220Ω]─ Lente L (Term. 2)
  Arduino GND ─────────────┤ 4 (GND)  13 (GND) ├───────────── Arduino GND
  Arduino GND ─────────────┤ 5 (GND)  12 (GND) ├───────────── Arduino GND
  Lente R (Term. 2) ─[220Ω]┤ 6 (OUT2) 11 (OUT3)├[220Ω]─ Lente L (Term. 1)
  Arduino Pin 9 (R2) ──────┤ 7 (IN2)  10 (IN3) ├────── Arduino Pin 10 (L1)
  V_BOOST (~13,5 V) ───────┤ 8 (Vs)    9 (EN2) ├────────────── Arduino 5V
                           └───────────────────┘

                 ETAPA 4: APAGADO SEGURO (SAFE POWER-OFF)

  Arduino Pin 2 ───────────[ Pulsador ]─────────── Arduino GND
```

La primera etapa tiene dos transistores para asegurar que la corriente es la adecuada para los componentes. La segunda etapa es un truco para aumentar el voltaje a 13,5V usando varios diodos y condensadores conectados en serie. Como los cristales no necesitan mucha intensidad esto debería ser suficiente para que se opaquen completamente. La tercera etapa es el Arduino UNO, y finalmente la 4 es un botón para apagar los cristales.

## Añadiendo un motor

Para validar mi concepto de una escultura que gire muy rápidamente y solo sea apreciable con las gafas, voy a crear un prototipo con un motor giratorio y un objeto de poliexpán.

Hay que tener en cuenta que un motor de corriente continua no gira a una velocidad perfectamente constante. Si basamos la sincronización solo en tiempo, la escultura se desfasará o dará pequeños saltos si cambia un poco el voltaje. Para solucionarlo, la base giratoria llevará un pequeño imán de neodimio y, en la base, pondré un sensor de efecto Hall para detectar cada vez que el imán pase por ese punto.

Las gafas LCD tardan entre 1,5 y 2,5 milisegundos en pasar de opacas a transparentes y volver a cerrarse. El motor debe girar entre 10 a 25 vueltas por segundo para que el efecto funcione bien.

Y este sería el esquema de conexión del circuito con el motor:

```
1. SENSOR HALL A3144 (Interrupción exacta en Pin 2)
   (Mirando la cara plana con letras de frente: 1=VCC, 2=GND, 3=OUT)

   Arduino 5V ──────┬────────────────────► Pata 1 (VCC) del A3144
                    │
                 [ 10kΩ ] (Pull-up)
                    │
   Arduino Pin 2 ───┴────────────────────► Pata 3 (OUT) del A3144
   Arduino GND ──────────────────────────► Pata 2 (GND) del A3144

2. CONTROL DE VELOCIDAD DEL MOTOR DC (PWM en Pin 5)

   Pilas +6V ───────┬─────────┐
                    │       ┌─┴─┐
                 [Motor]   ─┴─  ▲  Diodo rectificador (1N4007 / kit)
                    │      (Raya hacia +6V; protege contra picos del motor)
                    ├─────────┘
                  ┌─┴─┐ C (Colector)
   Arduino Pin 5 ─┤   │ S8050 (NPN)  (con resistencia de 220Ω en la Base)
   (PWM 0-255)    └─┬─┘ E (Emisor)
                    │
   Arduino GND ─────┴────────────────────► Negativo (-) de las pilas (GND común)

3. AJUSTE DE ÁNGULO / FASE (Potenciómetro en A0)

   Arduino 5V ──────► Extremo 1 del potenciómetro
   Arduino A0 ──────► Pata central (cursor) del potenciómetro
   Arduino GND ─────► Extremo 2 del potenciómetro

4. APAGADO SEGURO

   Arduino Pin 4 ───[ Pulsador ]─────────► Arduino GND
```

Con todos los materiales comprados, es una cuestión de montarlo y probarlo. Un desafío es cómo sujetar el motor para que no se caiga, y la escultura al eje rotatorio para que esté firme al girar muy rápido y no actúe como una broca en el poliexpán.