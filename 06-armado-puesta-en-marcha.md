---
layout: default
title: Armado y puesta en marcha
nav_order: 6
permalink: /06-armado-puesta-en-marcha/
---

# Armado y puesta en marcha

El procedimiento **tal como lo hicimos**, en orden: fresar las tarjetas, soldarlas, cablearlas, grabar las dos ESP32 y manejar el rover desde el celular. Incluye el cambio de última hora: **la Raspberry Pi se dañó y la ESP32 de tracción quedó como maestra**. El diseño y sus razones están en [Electrónica y software]({{ '/04-electronica-software/' | relative_url }}); aquí están los pasos.

{: .warning }
> **Estado al 4-dic-2026.** Hecho: tarjetas fresadas y soldadas; ESP32-A grabada con el firmware de maestra, y su red Wi-Fi `Rover` ya aparece en el celular. **Pendiente:** confirmar que el celular entra a la red y abre el control, la prueba de comunicación con la ESP32-B, y **todas** las pruebas con motores y servos reales. La lógica de motores solo se ha probado en simulación; la parte Wi-Fi y el enlace entre las ESP32 no tienen prueba previa.

Contenido:
- [1) Fresado de las tarjetas](#1-fresado-de-las-tarjetas)
- [2) Soldadura paso a paso](#2-soldadura-paso-a-paso)
- [3) Conexiones](#3-conexiones)
- [4) Grabar las ESP32](#4-grabar-las-esp32)
- [5) Manejar el rover](#5-manejar-el-rover)
- [6) Pruebas de arranque](#6-pruebas-de-arranque)
- [7) Cambio a ESP32 maestra: qué pasó con la Raspberry](#7-cambio-a-esp32-maestra-qué-pasó-con-la-raspberry)
- [8) Problemas que encontramos](#8-problemas-que-encontramos)
- [Anexo: la versión con Raspberry Pi](#anexo-la-versión-con-raspberry-pi)

---

## 1) Fresado de las tarjetas

Las dos tarjetas son de **una sola cara** y se fresan con **una sola fresa plana de 1.0 mm**.

| | Tracción (rev. 2.2-T) | Servos (rev. 2.2-S) |
|:--|:--:|:--:|
| Tamaño | 96.2 × 110.5 mm | 73.5 × 100 mm |
| Puentes de alambre por arriba | 4 (W1–W3 GND, W4 +5V) | 0 |
| Archivos para la CNC (G-code y Gerbers) | [cnc-traccion.zip]({{ '/assets/rover/electronica/cnc/cnc-traccion.zip' | relative_url }}) | [cnc-servos.zip]({{ '/assets/rover/electronica/cnc/cnc-servos.zip' | relative_url }}) |

- **Aislamiento de 2.0 mm** entre redes (el doble de la fresa), en **2 pasadas por lado**. Junto a los pines a 2.54 mm el hueco es menor porque el paso no da más: 1.14, 1.34 y 1.54 mm.
- Pistas de 1.0 mm o más, **sin esquinas a 90°** (chaflán a 45°) y sin rellenos sueltos de cobre que obliguen a cortes de más.
- Ningún cobre a menos de 2 mm de la orilla.
- Brocas: **1.0, 1.3, 1.5 y 3.2 mm**.

Los proyectos de KiCad, Gerbers y PDF 1:1 están en [Archivos de fabricación]({{ '/04-electronica-software/' | relative_url }}#archivos-de-fabricación).

**Alternativa en placa perforada.** Si no hay CNC, las mismas dos tarjetas se pueden armar en placa perforada (tracción 31 × 49 barrenos, servos 30 × 34), con borneras KF301 de 5.08 mm: [guía en imagen]({{ '/assets/img/rover/armado/guia_perforada.png' | relative_url }}) · [PDF]({{ '/assets/rover/electronica/guias/guia_perforada.pdf' | relative_url }}). Nosotros usamos las tarjetas fresadas.

---

## 2) Soldadura paso a paso

Todo se mete por el lado de las piezas y se suelda por el lado del cobre. El orden va de la pieza más baja a la más alta.

<div class="stl-grid">
  <figure><a href="{{ '/assets/img/rover/armado/paso_1.png' | relative_url }}"><img src="{{ '/assets/img/rover/armado/paso_1.png' | relative_url }}" alt="Paso 1: Puentes de alambre" loading="lazy"></a>
    <figcaption><strong>1 · Puentes de alambre.</strong> Solo tracción: W1 a W4, cable aislado 22 AWG por el lado de las piezas</figcaption></figure>
  <figure><a href="{{ '/assets/img/rover/armado/paso_2.png' | relative_url }}"><img src="{{ '/assets/img/rover/armado/paso_2.png' | relative_url }}" alt="Paso 2: Resistencias" loading="lazy"></a>
    <figcaption><strong>2 · Resistencias.</strong> Todas acostadas, sin polaridad</figcaption></figure>
  <figure><a href="{{ '/assets/img/rover/armado/paso_3.png' | relative_url }}"><img src="{{ '/assets/img/rover/armado/paso_3.png' | relative_url }}" alt="Paso 3: Diodos 1N5819" loading="lazy"></a>
    <figcaption><strong>3 · Diodos 1N5819.</strong> La banda va donde lo marca el dibujo</figcaption></figure>
  <figure><a href="{{ '/assets/img/rover/armado/paso_4.png' | relative_url }}"><img src="{{ '/assets/img/rover/armado/paso_4.png' | relative_url }}" alt="Paso 4: Capacitores cerámicos" loading="lazy"></a>
    <figcaption><strong>4 · Capacitores cerámicos.</strong> Sin polaridad</figcaption></figure>
  <figure><a href="{{ '/assets/img/rover/armado/paso_5.png' | relative_url }}"><img src="{{ '/assets/img/rover/armado/paso_5.png' | relative_url }}" alt="Paso 5: LEDs" loading="lazy"></a>
    <figcaption><strong>5 · LEDs.</strong> Pata corta en “K”</figcaption></figure>
  <figure><a href="{{ '/assets/img/rover/armado/paso_6.png' | relative_url }}"><img src="{{ '/assets/img/rover/armado/paso_6.png' | relative_url }}" alt="Paso 6: Headers" loading="lazy"></a>
    <figcaption><strong>6 · Headers.</strong> Zócalos de las ESP32 (soldarlos con la ESP32 puesta) y pines de los servos</figcaption></figure>
  <figure><a href="{{ '/assets/img/rover/armado/paso_7.png' | relative_url }}"><img src="{{ '/assets/img/rover/armado/paso_7.png' | relative_url }}" alt="Paso 7: Electrolíticos de 1000 µF" loading="lazy"></a>
    <figcaption><strong>7 · Electrolíticos de 1000 µF.</strong> Pata larga en “+”</figcaption></figure>
  <figure><a href="{{ '/assets/img/rover/armado/paso_8.png' | relative_url }}"><img src="{{ '/assets/img/rover/armado/paso_8.png' | relative_url }}" alt="Paso 8: Bornas" loading="lazy"></a>
    <figcaption><strong>8 · Bornas.</strong> Con la boca del cable hacia la orilla</figcaption></figure>
  <figure><a href="{{ '/assets/img/rover/armado/paso_9.png' | relative_url }}"><img src="{{ '/assets/img/rover/armado/paso_9.png' | relative_url }}" alt="Paso 9: Refuerzo y pruebas" loading="lazy"></a>
    <figcaption><strong>9 · Refuerzo y pruebas.</strong> Alambre sobre los rieles de servos y pruebas con multímetro antes de conectar</figcaption></figure>
</div>

**Figura 1:** Los 9 pasos de soldadura. En cada imagen, lo que toca soldar va a color y lo ya soldado, atenuado. [PDF con los 9 pasos]({{ '/assets/rover/electronica/guias/guia_pasos.pdf' | relative_url }}) · [todo en una hoja]({{ '/assets/rover/electronica/guias/guia_soldadura.pdf' | relative_url }}) · [vista del cobre real]({{ '/assets/rover/electronica/guias/guia_cobre.pdf' | relative_url }}).

{: .warning }
> **R9 y R10 (20k) sí se sueldan**, aunque los encoders de M3 y M4 no se usen. Son la mitad baja de sus divisores y fijan en 0 V los GPIO34 y GPIO35 de la ESP32-A, que no tienen resistencia interna; el firmware deja activa su interrupción, así que sin ellas quedan flotando y el ruido genera pulsos falsos. Lo que sí se puede omitir de esos dos canales es **R3, R4, C13 y C14** ([detalle en Electrónica]({{ '/04-electronica-software/' | relative_url }}#qué-no-se-monta-con-el-alcance-actual)).

<div class="stl-grid">
  <figure><a href="{{ '/assets/img/rover/armado/lista_materiales.png' | relative_url }}"><img src="{{ '/assets/img/rover/armado/lista_materiales.png' | relative_url }}" alt="Lista de materiales" loading="lazy"></a>
    <figcaption><strong>Lista de materiales</strong> de las dos tarjetas</figcaption></figure>
  <figure><a href="{{ '/assets/img/rover/electronica/guia-cobre-traccion.png' | relative_url }}"><img src="{{ '/assets/img/rover/electronica/guia-cobre-traccion.png' | relative_url }}" alt="Cobre real de tracción" loading="lazy"></a>
    <figcaption><strong>Cobre real, tracción:</strong> para verificar de qué lado estás soldando</figcaption></figure>
  <figure><a href="{{ '/assets/img/rover/electronica/guia-cobre-servos.png' | relative_url }}"><img src="{{ '/assets/img/rover/electronica/guia-cobre-servos.png' | relative_url }}" alt="Cobre real de servos" loading="lazy"></a>
    <figcaption><strong>Cobre real, servos</strong></figcaption></figure>
</div>

**Antes de conectar nada** (multímetro, sin las ESP32):

- +5V contra GND y +6V contra GND **no** deben pitar de forma continua.
- Todos los tornillos GND de una tarjeta deben tener continuidad entre sí.
- En tracción, EN contra GND en J41, J42 y J43 debe medir unos 10 kΩ.

---

## 3) Conexiones

<div class="stl-grid">
  <figure><a href="{{ '/assets/img/rover/electronica/guia-conexiones.png' | relative_url }}"><img src="{{ '/assets/img/rover/electronica/guia-conexiones.png' | relative_url }}" alt="Guía de conexiones con el croquis del rover" loading="lazy"></a>
    <figcaption><strong>Qué cable va en cada tornillo</strong>, con el croquis del rover: 4 motores, 4 servos, sin Raspberry</figcaption></figure>
</div>

**Figura 2:** Guía de conexiones. [PDF]({{ '/assets/rover/electronica/guias/guia_conexiones.pdf' | relative_url }}).

**Numeración** (rover visto desde arriba). Impares a la izquierda, pares a la derecha:

| Rueda | Motor | L298N y salidas | Encoder | Servo de dirección |
|:--|:-:|:--|:-:|:--|
| Delantera izquierda | **M1** | J41 · OUT1/OUT2 | A1 (J7) | S1 · J31 |
| Delantera derecha | **M2** | J41 · OUT3/OUT4 | A2 (J7) | S2 · J32 |
| Trasera izquierda | **M5** | J43 · OUT1/OUT2 | A5 (J8) | S3 · J33 |
| Trasera derecha | **M6** | J43 · OUT3/OUT4 | A6 (J8) | S4 · J34 |

Las ruedas de en medio no llevan motor. Quedan libres J42, los encoders A3 y A4 y los headers J35 a J38. Los motores traseros son M5 y M6 (borna J43), **no** M3 y M4.

**Cableado, en este orden y sin batería:**

| # | De | A | Notas |
|:-:|:--|:--|:--|
| 1 | Batería − | Los 2 step-down, los 2 L298N y el GND de las 2 tarjetas | Todos los negativos unidos |
| 2 | Step-down de 5 V | J5 de las dos tarjetas | Ajustado a 5.0 V **antes** de conectarlo |
| 3 | Step-down de 6 V | J6 de servos | Ajustado a 6.0 V; cable grueso |
| 4 | Batería + y − | J2 de servos | Solo mide el voltaje; cable delgado |
| 5 | Batería + y − | +12V y GND de cada L298N | Cable 18 AWG o más grueso. La borna +5V del módulo queda **sin conectar** y su jumper de 5 V, puesto |
| 6 | J41 y J43 (EN, IN4, IN3, IN2, IN1, GND) | Un L298N cada una | EN va a ENA **y** ENB con cable en Y; se quitan esos 2 jumpers del módulo |
| 7 | OUT1/OUT2 y OUT3/OUT4 de cada L298N | Rojo y negro de cada motor | OUT1/OUT2 el izquierdo, OUT3/OUT4 el derecho |
| 8 | Encoders | J7 (delanteros) y J8 (traseros) | Cable Pololu: amarillo = canal A, azul = +5 V, verde = GND. El blanco no se usa |
| 9 | **J9 de tracción** | **J9 de servos** | 3 hilos, **cruzados**: TXD2 ↔ RXD4 · RXD2 ↔ TXD4 · GND ↔ GND |
| 10 | Servos | Headers J31 a J34 | Naranja en la fila SIG, café en la fila GND |

{: .note }
> Los tornillos de J9 llevan el nombre visto desde la Raspberry (TXD = lo que la Pi transmitía). Por eso, al unir las dos tarjetas, TXD de una va con RXD de la otra. Si la prueba de Comunicación dice que la ESP32-B no responde, lo primero es intercambiar esos dos cables en una de las bornas.

**Primer encendido:** sin las ESP32 puestas, conectar la batería y medir 5 V en J5 y 6 V en J6. Apagar, colocar las ESP32 y encender.

---

## 4) Grabar las ESP32

Se hace desde Windows con Python y `esptool`, sin PlatformIO. Los binarios ya vienen compilados: [esp32a_maestra.bin]({{ '/assets/rover/software/esp32a_maestra.bin' | relative_url }}) (ESP32-A, la maestra) y [esp32b_servos.bin]({{ '/assets/rover/software/esp32b_servos.bin' | relative_url }}) (ESP32-B).

1. Instalar el controlador **CP210x** de Silicon Labs (sin él, Windows muestra la ESP32 como "CP2102 USB to UART Bridge Controller" con el código 28).
2. Ver en qué puerto quedó:

   ```
   python -m pip install esptool pyserial
   python -m serial.tools.list_ports
   ```

3. Grabar cada tarjeta, **en la dirección `0x1000`** (el archivo trae bootloader, particiones y programa):

   ```
   python -m esptool --chip esp32 --port COM4 --baud 460800 write-flash 0x1000 firmware\bin\esp32a_maestra.bin
   python -m esptool --chip esp32 --port COM4 --baud 460800 write-flash 0x1000 firmware\bin\esp32b_servos.bin
   ```

   Con `esptool` 5 el comando es `write-flash` (con guion). El puerto puede ser otro en cada computadora. Debe terminar con *Hash of data verified*.

La interfaz del control va **dentro** de `esp32a_maestra.bin`: no hay que instalar ni copiar nada más.

---

## 5) Manejar el rover

1. Encender el rover. En unos 2 segundos la ESP32-A crea la red Wi-Fi **`Rover`**.
2. En el celular: conectarse a `Rover` con la clave **`rover12345`**, **apagar los datos móviles** y aceptar quedarse en una red sin internet.
3. Abrir `http://192.168.4.1` en Chrome. Debe decir **ENLACE ACTIVO**.
4. Tocar **ARMAR** y mover el joystick. **PARO** frena y deshabilita los motores.
5. Opcional: en el menú de Chrome, "Agregar a pantalla principal" deja un icono como de app.

<div class="stl-grid">
  <figure><a href="{{ '/assets/img/rover/software/app-navegar.png' | relative_url }}"><img src="{{ '/assets/img/rover/software/app-navegar.png' | relative_url }}" alt="Pantalla Navegar" loading="lazy"></a>
    <figcaption><strong>Navegar</strong></figcaption></figure>
  <figure><a href="{{ '/assets/img/rover/software/app-control.png' | relative_url }}"><img src="{{ '/assets/img/rover/software/app-control.png' | relative_url }}" alt="Pantalla Control" loading="lazy"></a>
    <figcaption><strong>Control</strong></figcaption></figure>
  <figure><a href="{{ '/assets/img/rover/software/app-servos.png' | relative_url }}"><img src="{{ '/assets/img/rover/software/app-servos.png' | relative_url }}" alt="Pantalla Servos" loading="lazy"></a>
    <figcaption><strong>Servos</strong></figcaption></figure>
  <figure><a href="{{ '/assets/img/rover/software/app-pruebas.png' | relative_url }}"><img src="{{ '/assets/img/rover/software/app-pruebas.png' | relative_url }}" alt="Pantalla Pruebas" loading="lazy"></a>
    <figcaption><strong>Pruebas</strong></figcaption></figure>
</div>

**Figura 3:** Pantallas del control, contra el rover simulado.

- El joystick mueve solo los motores (giro por diferencia de velocidad entre lados). Los **servos de dirección** se ajustan en la pantalla Servos.
- Si el celular pierde la red, se cierra la página o se bloquea la pantalla, la ESP32-A corta los motores a los **250 ms**.
- Si el celular ya tenía guardada una red `Rover` con otra clave, hay que **olvidarla** antes de conectarse.

---

## 6) Pruebas de arranque

En la pantalla **Pruebas**, en este orden y con las **ruedas al aire** las tres primeras veces:

| # | Prueba | Qué hace | Qué se espera |
|:-:|:--|:--|:--|
| 1 | Comunicación | La ESP32-A pregunta a la ESP32-B por el cable J9–J9. No mueve nada | "RESPONDE" en las dos y el voltaje de batería |
| 2 | Servos | Cada servo a 90°, 45°, 135° y 90° | S1 a S4 se mueven en orden; S5 a S8 no tienen servo |
| 3 | Motores uno por uno | Cada motor a 60 rpm adelante y atrás | M1, M2, M5 y M6 quedan cerca de 60 rpm y gira la rueda correcta. M3 y M4 saldrán como REVISAR: no tienen motor |
| 4 | Avanzar | 80 rpm durante 3 s | Las 4 ruedas giran parejo hacia adelante |
| 5 | Girar | 60 rpm en sentidos opuestos durante 2 s | El rover gira sobre su eje |

Si una rueda gira al revés se cruzan su rojo y su negro en el L298N. Si la rpm medida es 0 con la rueda girando, revisar el cable amarillo del encoder y su +5 V. Si la rpm de M1 o M2 salta estando la rueda quieta, es el ruido de los pines 36 y 39 con el Wi-Fi ([Electrónica y software]({{ '/04-electronica-software/' | relative_url }}#8-librerías-funciones-y-código-b22b24)).

---

## 7) Cambio a ESP32 maestra: qué pasó con la Raspberry

**Qué pasó.** El diseño original tenía una Raspberry Pi 5 como maestra. Quedó configurada y el celular llegaba a su servidor por la red `Rover`. El 4-dic-2026, al montarla en el rover:

1. Se alimentó desde el step-down de 5 V por los pines 2 y 4 del GPIO. Con 5.0 V exactos, el LED pasaba de verde a rojo a los pocos segundos: la Pi se apagaba sola durante el arranque.
2. Subir el voltaje y mejorar los cables solo alargó el tiempo antes del apagado.
3. En uno de los intentos se conectó con la **polaridad invertida**. Después de eso hace lo mismo con cualquier fuente, incluso sola y con un cargador USB-C: verde unos segundos, parpadea y queda en rojo.

**Por qué.** Los pines de 5 V del GPIO van directo a la placa, sin la protección que sí tiene el puerto USB-C. La Pi 5 además pide picos de varios amperes al arrancar, y cables delgados o un step-down justo hacen caer el voltaje.

**Qué se decidió.** Sin tiempo para reponerla, la ESP32-A tomó su lugar. Los cambios fueron tres:

| Cambio | Detalle |
|:--|:--|
| Firmware de la ESP32-A | Nuevo (`esp32a_maestra.bin`): crea la red Wi-Fi, sirve la página del control, atiende el WebSocket y habla con la ESP32-B |
| Cableado | Los 3 hilos de cada J9 que iban a la Pi ahora unen las dos tarjetas entre sí, cruzando TX y RX |
| Dirección del control | De `http://10.42.0.1:8080` a `http://192.168.4.1`; clave de la red `rover12345` |

No cambian las tarjetas, el firmware de la ESP32-B, la interfaz del celular ni el control de velocidad de los motores.

**Lo que se pierde:** el panel de la laptop por cable Ethernet y la posibilidad de agregar una cámara. **Lo que se gana:** una pieza menos que alimentar, arranque en 2 segundos en vez de un minuto, y un paro por pérdida de enlace más directo (250 ms).

**Lección para la próxima vez:** alimentar una Raspberry siempre por USB-C (con un step-down que tenga esa salida, o una batería externa), nunca por los pines; y poner un fusible y un conector con polaridad única en la entrada de batería.

---

## 8) Problemas que encontramos

| Problema | Causa | Solución |
|:--|:--|:--|
| Cortes de más y "burbujas" de cobre al fresar | Rellenos sueltos de cobre en el diseño | Se quitaron los rellenos; el plano de GND solo entra donde caben 2 mm |
| Windows no ve la ESP32 (código 28) | Falta el controlador del CP2102 | Instalar el controlador CP210x de Silicon Labs |
| `esptool` rechaza `write_flash` | En la versión 5 el comando cambió | Usar `write-flash` |
| No se encuentra la Raspberry en la red de la universidad | La red aísla los equipos | Cable Ethernet directo a la laptop |
| `nmcli`: "Scanning not allowed while unavailable" | Wi-Fi bloqueado por no tener país configurado | `raspi-config nonint do_wifi_country MX` y `rfkill unblock wifi` |
| La clave del Wi-Fi no funciona en `nmcli` | Tenía un `$` y la terminal lo interpretaba | Escribirla entre comillas simples |
| La red `Rover` no acepta la clave elegida | WPA2 exige 8 caracteres o más | Clave más larga |
| `git pull` falla en la Raspberry | Al ser punto de acceso, ya no tiene internet | Copiar con `scp` por el cable Ethernet |
| Expo arranca con `Promise.withResolvers is not a function` | Node 20; esta versión de Expo pide Node 22 | Actualizar Node |
| La Raspberry se apaga al arrancar alimentada desde el step-down (LED de verde a rojo) | Caída de voltaje en los pines del GPIO durante el arranque | No se resolvió: ver el siguiente renglón |
| La Raspberry dejó de arrancar con cualquier fuente | Se conectó con la polaridad invertida por los pines de 5 V, que no tienen protección | Se quitó del rover; la ESP32-A quedó como maestra ([sección 7](#7-cambio-a-esp32-maestra-qué-pasó-con-la-raspberry)) |
| El celular ve la red `Rover` pero no puede conectarse | Tenía guardada la red del mismo nombre con la clave de la versión anterior | Olvidar la red en el celular y entrar con la clave nueva |
| La app en Expo Go se queda en "BUSCANDO AL ROVER" aunque Chrome sí llega al servidor | No se identificó la causa | El control se sirve como página web y se usa Chrome |
| El joystick quedaba cortado en un celular de pantalla chica | El tablero no se adaptaba a la altura | Se rehízo para ajustarse a la pantalla |

---

## Anexo: la versión con Raspberry Pi

Así se preparó la Raspberry Pi 5 antes de que se dañara. Se conserva por si se repone: el software sigue en el repositorio y las tarjetas no cambian (solo hay que regresar los cables de J9 a la Pi y grabar `esp32a_traccion.bin`).

{: .warning }
> Alimentar la Pi **solo por su puerto USB-C**. Por los pines del GPIO no hay protección contra polaridad invertida ni sobrevoltaje.

1. **Grabar la microSD** con Raspberry Pi Imager: Raspberry Pi OS (64 bits), con usuario, nombre de equipo y SSH activados desde el propio Imager.
2. **Primera conexión por cable Ethernet** directo a la laptop: `ssh <usuario>@<nombre>.local`. En la red de la universidad los equipos no se ven entre sí, por eso el cable.
3. **Internet temporal** con el punto de acceso de un celular, para instalar paquetes:

   ```
   sudo raspi-config nonint do_wifi_country MX
   sudo rfkill unblock wifi
   sudo nmcli radio wifi on
   sudo nmcli dev wifi connect '<red>' password '<clave>'
   ```

4. **Activar los dos UART** en `/boot/firmware/config.txt` y reiniciar:

   ```
   dtoverlay=uart2-pi5
   dtoverlay=uart4-pi5
   ```

   Deben aparecer `/dev/ttyAMA2` (tracción) y `/dev/ttyAMA4` (servos).

5. **Copiar el software** a `~/electronicarover` e instalar el servidor:

   ```
   bash firmware/pi/instala_servidor.sh '<clave de 8 o más caracteres>'
   ```

   El script instala `python3-websockets` y `python3-serial`, crea la red Wi-Fi **`Rover`** (la Raspberry queda en `10.42.0.1`) y deja `rover_server.py` como servicio que arranca al encender.

{: .note }
> Desde ese momento el Wi-Fi de la Raspberry ya no sale a internet. Para actualizarla se copian los archivos desde la laptop por el cable Ethernet: `scp -r firmware\pi <usuario>@<nombre>.local:~/electronicarover/firmware/`, y luego `sudo systemctl restart rover`.

---

## Navegación

[← Electrónica y software]({{ '/04-electronica-software/' | relative_url }}) · [Integración y conclusiones →]({{ '/05-integracion-conclusiones/' | relative_url }})
