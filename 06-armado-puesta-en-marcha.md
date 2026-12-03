---
layout: default
title: Armado y puesta en marcha
nav_order: 6
permalink: /06-armado-puesta-en-marcha/
---

# Armado y puesta en marcha

El procedimiento **tal como lo hicimos**, en orden: fresar las tarjetas, soldarlas, cablearlas, grabar las dos ESP32, preparar la Raspberry Pi desde cero y manejar el rover desde el celular. El diseño y sus razones están en [Electrónica y software]({{ '/04-electronica-software/' | relative_url }}); aquí están los pasos.

{: .warning }
> **Estado al 3-dic-2026.** Hecho: tarjetas fresadas y soldadas, ESP32-A grabada, Raspberry configurada con su red Wi-Fi y el servidor corriendo, y el celular llega al servidor por esa red. **Pendiente:** grabar la ESP32-A con el firmware de control de velocidad, y **todas** las pruebas con motores y servos reales. El firmware, el servidor y la app solo se han probado en simulación.

Contenido:
- [1) Fresado de las tarjetas](#1-fresado-de-las-tarjetas)
- [2) Soldadura paso a paso](#2-soldadura-paso-a-paso)
- [3) Conexiones](#3-conexiones)
- [4) Grabar las ESP32](#4-grabar-las-esp32)
- [5) Raspberry Pi desde cero](#5-raspberry-pi-desde-cero)
- [6) Manejar el rover](#6-manejar-el-rover)
- [7) Pruebas de arranque](#7-pruebas-de-arranque)
- [8) Problemas que encontramos](#8-problemas-que-encontramos)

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
  <figure><a href="{{ '/assets/img/rover/electronica/guia-conexiones.png' | relative_url }}"><img src="{{ '/assets/img/rover/electronica/guia-conexiones.png' | relative_url }}" alt="Guía de conexiones" loading="lazy"></a>
    <figcaption><strong>Qué cable va en cada tornillo</strong> de las dos tarjetas</figcaption></figure>
  <figure><a href="{{ '/assets/img/rover/electronica/tabla-conexiones.png' | relative_url }}"><img src="{{ '/assets/img/rover/electronica/tabla-conexiones.png' | relative_url }}" alt="Tabla de pines" loading="lazy"></a>
    <figcaption><strong>Tabla de pines</strong> de la Raspberry Pi y las ESP32</figcaption></figure>
</div>

**Figura 2:** Guía de conexiones. [PDF]({{ '/assets/rover/electronica/guias/guia_conexiones.pdf' | relative_url }}).

| De | A | Notas |
|:--|:--|:--|
| Raspberry pin 7 (GPIO4, TXD2) | J9 de tracción, tornillo TXD2 | UART2 → `/dev/ttyAMA2` |
| Raspberry pin 29 (GPIO5, RXD2) | J9 de tracción, tornillo RXD2 | |
| Raspberry pin 6 (GND) | J9 de tracción, tornillo GND | |
| Raspberry pin 32 (GPIO12, TXD4) | J9 de servos, tornillo TXD4 | UART4 → `/dev/ttyAMA4` |
| Raspberry pin 33 (GPIO13, RXD4) | J9 de servos, tornillo RXD4 | |
| Raspberry pin 34 (GND) | J9 de servos, tornillo GND | |
| J41, J42, J43 (EN, IN4, IN3, IN2, IN1, GND) | Un L298N cada una | EN va a ENA **y** ENB con cable en Y; se quitan los 2 jumpers del módulo |
| J7 (A1 A2 A3 +5V GND) · J8 (GND +5V A6 A5 A4) | Encoders | Cable Pololu: amarillo = canal A, azul = +5 V, verde = GND. El blanco (canal B) no se usa |
| OUT1/OUT2 y OUT3/OUT4 de cada L298N | Rojo y negro de cada motor | Izquierda: M1, M3, M5 · Derecha: M2, M4, M6 |
| J5 de las dos tarjetas | Step-down de 5 V | |
| J6 de servos | Step-down de 6 V de los servos | |
| J2 de servos | Batería (solo medición) | |

Todos los negativos van unidos: batería, los step-down, los L298N, las dos tarjetas y la Raspberry.

---

## 4) Grabar las ESP32

Se hace desde Windows con Python y `esptool`, sin PlatformIO. Los binarios ya vienen compilados: [esp32a_traccion.bin]({{ '/assets/rover/software/esp32a_traccion.bin' | relative_url }}) y [esp32b_servos.bin]({{ '/assets/rover/software/esp32b_servos.bin' | relative_url }}).

1. Instalar el controlador **CP210x** de Silicon Labs (sin él, Windows muestra la ESP32 como "CP2102 USB to UART Bridge Controller" con el código 28).
2. Ver en qué puerto quedó:

   ```
   python -m pip install esptool pyserial
   python -m serial.tools.list_ports
   ```

3. Grabar cada tarjeta, **en la dirección `0x1000`** (el archivo trae bootloader, particiones y programa):

   ```
   python -m esptool --chip esp32 --port COM4 --baud 460800 write-flash 0x1000 firmware\bin\esp32a_traccion.bin
   python -m esptool --chip esp32 --port COM4 --baud 460800 write-flash 0x1000 firmware\bin\esp32b_servos.bin
   ```

   Con `esptool` 5 el comando es `write-flash` (con guion). El puerto puede ser otro en cada computadora.

---

## 5) Raspberry Pi desde cero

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

## 6) Manejar el rover

**Desde el celular** (lo recomendado):

1. Conectarse al Wi-Fi `Rover` y **apagar los datos móviles**.
2. Abrir `http://10.42.0.1:8080` en Chrome. Debe decir **ENLACE ACTIVO**.
3. Tocar **ARMAR** y mover el joystick. **PARO** frena y deshabilita los motores.
4. Opcional: en el menú de Chrome, "Agregar a pantalla principal" deja un icono como de app.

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

**Desde la laptop:** `pip install websockets` y `python pc\control_tk.py`. Flechas o WASD para manejar, **M** arma, **espacio** es paro, **1 2 3** cambian el modo. Funciona por el Wi-Fi `Rover` o por el cable Ethernet.

**Sin el rover:** `python3 rover_server.py --sim` simula las dos ESP32, para revisar la interfaz en cualquier computadora.

Si la app, la laptop o el Wi-Fi fallan, el rover se frena solo: la ESP32-A corta los motores a los 300 ms sin recibir comando.

---

## 7) Pruebas de arranque

En la pestaña **Pruebas**, en este orden y con las **ruedas al aire** las tres primeras veces:

| # | Prueba | Qué hace | Qué se espera |
|:-:|:--|:--|:--|
| 1 | Comunicación | Pregunta a las dos ESP32. No mueve nada | "RESPONDE" en las dos y el voltaje de batería |
| 2 | Servos | Cada servo a 90°, 45°, 135° y 90° | Los servos conectados se mueven en orden |
| 3 | Motores uno por uno | Cada motor a 60 rpm adelante y atrás | La rpm medida queda cerca de 60 y la rueda correcta gira en el sentido correcto |
| 4 | Avanzar | 80 rpm durante 3 s | Las ruedas giran parejo |
| 5 | Girar | 60 rpm en sentidos opuestos durante 2 s | El rover gira sobre su eje |

Si una rueda gira al revés se cruzan su rojo y su negro en el L298N. Si la rpm medida es 0 con la rueda girando, revisar el cable amarillo del encoder y su +5 V.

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
| La app en Expo Go se queda en "BUSCANDO AL ROVER" aunque Chrome sí llega al servidor | No se identificó la causa | La Raspberry sirve el control como página web y se usa Chrome |
| El joystick quedaba cortado en un celular de pantalla chica | El tablero no se adaptaba a la altura | Se rehízo para ajustarse a la pantalla |

---

## Navegación

[← Electrónica y software]({{ '/04-electronica-software/' | relative_url }}) · [Integración y conclusiones →]({{ '/05-integracion-conclusiones/' | relative_url }})
