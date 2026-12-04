---
layout: default
title: Electrónica y software
nav_order: 5
permalink: /04-electronica-software/
---

# Electrónica y software

El procedimiento paso a paso (fresado, soldadura, cableado, grabado y puesta en marcha) está en [Armado y puesta en marcha]({{ '/06-armado-puesta-en-marcha/' | relative_url }}).

Esta página documenta la electrónica **como quedó en las tarjetas** (rev. 2.2, 25-nov-2026): **dos tarjetas de una sola cara**, una de **tracción** y una de **servos**, unidas entre sí por UART. La de tracción es la maestra desde el 4-dic-2026; antes las coordinaba una Raspberry Pi 5. Todo lo que aparece aquí sale de los proyectos de KiCad, los `bom.csv` y la lista de materiales de las tarjetas. Lo que esos archivos no definen se marca como **pendiente**.

{: .important }
> **Cambio de arquitectura (4-dic-2026): el rover ya no lleva Raspberry Pi.** La Raspberry Pi 5 dejó de arrancar después de alimentarla por los pines del GPIO con la polaridad invertida. Como no había tiempo para reemplazarla, la **ESP32-A (tracción) pasó a ser la maestra**: crea la red Wi-Fi `Rover`, sirve el control al celular y manda las órdenes de los servos a la ESP32-B por el mismo UART que antes iba a la Pi. Las tarjetas no cambian; solo cambia un cable de 3 hilos y el firmware de la ESP32-A. El detalle está en las secciones [5](#5-arquitectura-del-software-b19) a [8](#8-librerías-funciones-y-código-b22b24) y el procedimiento en [Armado y puesta en marcha]({{ '/06-armado-puesta-en-marcha/' | relative_url }}). Lo que en esta página todavía menciona a la Raspberry describe la versión anterior.

{: .note }
> **Alcance actual (4-dic-2026):** el rover usa **4 motores Pololu 37D**, uno en cada rueda de esquina; **las 2 ruedas del centro quedan sin motor**. **El brazo se quitó** por restricciones de tiempo. Las tarjetas **se quedan en la rev. 2.2** y algunas de sus salidas quedan sin usar (L298N #2, encoders de M3 y M4, headers J35–J38). **No hay fusible, paro de emergencia, interruptor principal, sensores ni cámara**. **El firmware y el control ya están escritos**; la ESP32-A maestra ya crea su red Wi-Fi, pero **falta la prueba con motores y servos reales** (secciones [5](#5-arquitectura-del-software-b19) a [8](#8-librerías-funciones-y-código-b22b24)).

{: .important }
> **Las tarjetas cambian la arquitectura del [diagrama eléctrico v2]({{ '/02-diagramas-a-bloques/' | relative_url }}).** Hay 2 ESP32 en vez de 3, enlace **UART** en vez de I2C, **Raspberry Pi 5** en vez de Pi 4, drivers **L298N**, 4 motores 30:1 en vez de 6, 4 servos de dirección, sin brazo, sin sensores y **sin fusible**. La comparación completa y lo que eso deja sin cumplir está en la [sección 1](#cambios-respecto-al-diagrama-v2).

Contenido:
- [1) Diagrama de bloques (B13)](#1-diagrama-de-bloques-b13)
- [2) Lista de materiales electrónicos (B14)](#2-lista-de-materiales-electrónicos-b14)
- [3) Esquemático, tarjeta y montaje (B15–B17)](#3-esquemático-tarjeta-y-montaje-b15b17)
- [4) Pruebas por bloques (B18)](#4-pruebas-por-bloques-b18)
- [5) Arquitectura del software (B19)](#5-arquitectura-del-software-b19)
- [6) Diagrama de flujo (B20)](#6-diagrama-de-flujo-b20)
- [7) Interfaz y operación (B21)](#7-interfaz-y-operación-b21)
- [8) Librerías, funciones y código (B22–B24)](#8-librerías-funciones-y-código-b22b24)
- [9) Revisión crítica de las tarjetas](#9-revisión-crítica-de-las-tarjetas)
- [10) Motor 30:1 contra las métricas de tracción](#10-motor-301-contra-las-métricas-de-tracción)

---

## 1) Diagrama de bloques (B13)

Arquitectura que implementan las tarjetas (versión 3), con el alcance actual: 4 motores en las esquinas y sin brazo. Rojo: potencia; azul: señal.

```mermaid
flowchart LR
  BAT[LiPo 3S 11.1 V<br/>XT60 · sin fusible] --> DIST[Bloque de distribución<br/>GND en estrella]
  DIST --> L1[L298N #1<br/>M1 · M2]
  DIST --> L3[L298N #3<br/>M5 · M6]
  DIST --> SD[Step-down<br/>12 → 5 V · 5 A]
  DIST --> BEC[BEC<br/>12 → 6 V · ≥10 A]
  DIST -- J2 · medición --> TS
  CEL[Celular<br/>Chrome] -. Wi-Fi Rover .-> EA
  SD -- J5 --> TT
  SD -- J5 --> TS
  BEC -- J6 --> TS
  subgraph TT[Tarjeta de TRACCIÓN]
    EA[ESP32-A]
  end
  subgraph TS[Tarjeta de SERVOS]
    EB[ESP32-B]
  end
  EA -- UART · J9 a J9 --> EB
  EA -- J41 --> L1
  EA -- J43 --> L3
  L1 --> MOT[4 × Pololu 37D 12 V<br/>ruedas de esquina]
  L3 --> MOT
  MOT -- canal A · J7 · J8 --> EA
  EB -- J31–J34 --> SDIR[4 servos de dirección]
  linkStyle 0,1,2,3,4,5,7,8,9 stroke:#c62828
```

**Figura 1:** Diagrama de bloques de la versión 3: tarjetas de tracción y servos, 2 L298N, 4 motores y 4 servos de dirección. El L298N #2 (J42) y las salidas de servo J35–J38 existen en las tarjetas pero no se conectan.

| Bloque | Qué hace | Dónde está |
|:--|:--|:--|
| ~~Raspberry Pi 5~~ | **Ya no se usa** (4-dic-2026). Su papel de maestra lo hace la ESP32-A | — |
| **ESP32-A (tracción)** | 4 motores de esquina por 2 L298N (#1 delantero y #3 trasero), 4 encoders (canal A), `MOTOR_EN` común | Tarjeta de tracción |
| **ESP32-B (servos)** | 4 servos de dirección y medición del voltaje de batería | Tarjeta de servos |
| **Potencia** | LiPo 3S → bloque de distribución (**sin fusible**) → L298N (12 V directo), step-down 5 V y BEC 6 V | Fuera de las tarjetas |

### Cambios respecto al diagrama v2

| | Diagrama v2 (19-oct) | Tarjetas rev. 2.2 (25-nov) |
|:--|:--|:--|
| Computadora principal | Raspberry Pi 4 | **Raspberry Pi 5** |
| Microcontroladores | 3 ESP32: tracción, dirección y brazo | **2 ESP32**: tracción (A) y servos (B, dirección) |
| Enlace Pi ↔ ESP32 | Bus I2C a 100 kHz, `0x10`/`0x11`/`0x12` | **2 UART punto a punto**: UART2 (tracción) y UART4 (servos), 3 hilos trenzados <50 cm |
| Driver de motores | ≥4 A por canal | **L298N** (2 módulos en uso; la tarjeta tiene borna para un 3.º) |
| Motores | 6 motores DC 12 V, encoders en MI y MD | **4 Pololu 37D 12 V con encoder**, en las ruedas de esquina; **las ruedas del centro quedan sin motor**. Encoder en las 4 (solo canal A) |
| Servos | 4 MG996R + 5 del brazo (20, 60, 35 kg·cm, MG90S, tolva) | **4 servos de dirección** a 6 V; las notas de las tarjetas proponen el **Power HD 1501MG** |
| Brazo | 5 servos y sensores de color, distancia y peso | **Se quitó** por restricciones de tiempo |
| Rieles | VBAT, BEC A, BEC B y buck 5.1 V | VBAT, **un solo BEC 6 V** y step-down 5 V |
| Fusible | 30 A | **No hay.** Las notas de las tarjetas proponían uno de 15 A; el equipo decidió no ponerlo |
| Paro de emergencia e interruptor | Sí | **No hay** |
| Sensores (IMU, INA219, color, ToF, celda de carga, ultrasónicos) | Sí | **No hay.** Solo queda la medición de voltaje de batería en la ESP32-B y los encoders de los motores |

{: .warning }
> **Decisión del equipo (2-dic-2026):** sin fusible, sin paro de emergencia, sin interruptor y sin sensores. Los riesgos y las métricas que esto deja sin cubrir están en la [revisión crítica](#9-revisión-crítica-de-las-tarjetas).

---

## 2) Lista de materiales electrónicos (B14)

Cantidades tomadas de los `bom.csv` y de la lista de materiales de las tarjetas. Los precios se agregan al cotizar.

### Piezas soldadas en las tarjetas

| Pieza | Tracción | Servos | Total |
|:--|:--:|:--:|:--:|
| Resistencia 10k 1/4 W | 7 (R1–R6, R21) | — | 7 |
| Resistencia 20k 1/4 W | 6 (R7–R12) | — | 6 |
| Resistencia 1k 1/4 W | 2 (R13, R14) | 2 (R15, R16) | 4 |
| Resistencia 100k / 27k / 2.2k / 470 Ω | — | 1 c/u (R22, R23, R24, R26) | 4 |
| Resistencia 330 Ω | 1 (R25) | — | 1 |
| Cerámico 1 nF (102), paso 5 mm | 6 (C11–C16) | — | 6 |
| Cerámico 100 nF (104), paso 5 mm | — | 1 (C5) | 1 |
| Electrolítico 1000 µF 16 V, Ø10 mm, paso 5 mm | 1 (C2) | 2 (C3, C4) | 3 |
| Schottky 1N5819 (DO-41) | 1 (D5) | 1 (D6) | 2 |
| LED 5 mm | 1 verde (D3) | 1 rojo (D2), 1 azul (D4) | 3 |
| Header hembra 1x15 (zócalo de la ESP32) | 2 (U2) | 2 (U3) | 4 |
| Header macho 1x3 (servo) | — | 8 (J31–J38) | 8 |
| Borna KF350 3 vías, paso 3.5 mm | 9 | 1 | 10 |
| Borna KF350 2 vías, paso 3.5 mm | 2 | — | 2 |
| Borna KF301 2 vías, paso 5.08 mm | 1 (J5) | 3 (J2, J5, J6) | 4 |
| Cable 22 AWG para puentes por arriba | ~15 cm (W1–W4) | — | — |

### Módulos y electrónica fuera de las tarjetas

| Subsistema | Componente | Especificación | Cant. |
|:--|:--|:--|:--:|
| Control | ~~Raspberry Pi 5 + microSD~~ | Ya no se usa: la ESP32-A es la maestra | 0 |
| Control | HAT de bornas para el GPIO de 40 pines | Entrada de 5 V y salida de los 2 UART | 1 |
| Control | Diodo TVS SA5.0A | En las bornas 5V y GND del HAT, banda al 5V | 1 |
| Control | ESP32 DevKit V1, 30 pines, **25.4 mm entre filas** | ESP32-A y ESP32-B | 2 |
| Tracción | Módulo L298N | Sin los jumpers de ENA y ENB; #1 delantero y #3 trasero | 2 |
| Tracción | Motor Pololu 37D **30:1** 12 V con encoder de 64 CPR | Ruedas de esquina; solo se usa el canal A | 4 |
| Servos | Servo de 3 hilos a 6 V (las notas de las tarjetas proponen el Power HD 1501MG) | Dirección de las 4 esquinas | 4 |
| Potencia | Batería LiPo 3S 11.1 V con XT60 | Diseño pensado para 5000 mAh | 1 |
| Potencia | Bloque de distribución de 2 polos | 6 salidas por polo | 1 |
| Potencia | Step-down 12 → 5 V, 5 A | J5 de cada tarjeta | 1 |
| Potencia | BEC 12 → 6 V, ≥10 A | J6 de la tarjeta de servos | 1 |
| Cableado | Silicón 14–16 AWG rojo y negro (~2 m c/u), 18 AWG (~0.5 m c/u), 22 AWG de colores, 18 puntas Dupont hembra, XT60 | | — |
| Fabricación | Placa fenólica FR1 **una cara** 10 × 15 cm, fresa plana de 1.0 mm | | 2 (+1) · 1 (+1) |

### Qué no se monta con el alcance actual

La tarjeta **no cambia**, así que se puede fabricar tal cual. Con 4 motores y sin brazo, estas piezas quedan **sin uso** y se pueden omitir al soldar:

| Tarjeta | Se puede omitir | Por qué |
|:--|:--|:--|
| Tracción | Borna J42 (2 KF350 de 3 vías) | Era del L298N #2, ruedas del centro |
| Tracción | R3, C13 y R4, C14 | Mitad alta de los divisores y filtros de los encoders de M3 y M4. **R9 y R10 (20k a GND) sí se sueldan:** fijan en 0 V los GPIO34 y GPIO35, que no tienen resistencia interna, y el firmware deja activa su interrupción; sin ellas quedan flotando y el ruido genera pulsos falsos |
| Servos | Headers J35–J38 (4 × 1x3) | Eran los servos del brazo |

Fuera de las tarjetas también bajan las cantidades: **2 L298N** (no 3), **4 motores** (no 6), **4 servos** (no 8), **12 puntas Dupont** (8 para IN1–IN4 y 4 para los 2 cables en Y de EN) y 12 hilos de 22 AWG entre bornas y L298N.

Las cantidades de la tabla de piezas soldadas son las de la tarjeta completa: el equipo confirmó que **se queda en la rev. 2.2**.

### Lo que el diagrama v2 pedía y esta lista **no** incluye

Fusible, paro de emergencia, interruptor principal, **cámara**, IMU BNO055, INA219, sensores ultrasónicos y LIDAR. Los paquetes ZIP de las tarjetas todavía listan un portafusible y un fusible de 15 A: **no se compran**. Los sensores del brazo (color TCS34725, ToF VL53L1X, HX711 con celda de carga) salen junto con el brazo. Ver la [nota de la sección 1](#cambios-respecto-al-diagrama-v2).

---

## 3) Esquemático, tarjeta y montaje (B15–B17)

### Las dos tarjetas

| Tarjeta | Lleva | Tamaño | Cables por arriba | Fresado |
|:--|:--|:--|:--:|:--|
| **Tracción** (rev. 2.2-T) | ESP32-A, bornas para 3 L298N (se usan 2), encoders con divisores, entrada de 5 V, borna `PI` (UART2) | 96.2 × 110.5 mm | 4 | 30–50 min en LPKF · ~102 min en Cubiko |
| **Servos** (rev. 2.2-S) | ESP32-B, 8 headers de servo (se usan 4), entrada del BEC, medición de batería, borna `PI` (UART4) | 73.5 × 100 mm | 0 | 15–30 min en LPKF · ~56 min en Cubiko |

**Reglas de diseño de las dos tarjetas** (pensadas para fresar con una sola fresa plana de 1.0 mm):

- Cobre **solo en la cara inferior**; sin vías ni soldaduras por arriba.
- **Aislamiento de 2.0 mm** (el doble de la fresa), fresado en **2 pasadas por lado**.
- Pistas de **1.0 mm** o más; +5V, GND y el riel de servos van de 1.4 a 2.4 mm en los tramos principales.
- Junto a los pines a 2.54 mm el hueco no puede llegar a 2.0 mm: queda en 1.14 mm entre pads vecinos, 1.34 mm entre una pista y el pad vecino y 1.54 mm entre pistas de pines vecinos.
- Sin rellenos sueltos de cobre; 2 mm libres en la orilla; barrenos de solo **1.0, 1.3, 1.5 y 3.2 mm**.

### Asignación de pines

**ESP32-A (tracción)**

| GPIO | Red | Va a |
|:--|:--|:--|
| IO36, IO39, IO34, IO35, IO32, IO33 | `ENC1_A` … `ENC6_A` | Canal A de los encoders M1–M6, por divisor 10k/20k (5 V → 3.3 V) y filtro de 1 nF. **Se usan M1, M2, M5 y M6**; `ENC3_A` y `ENC4_A` quedan libres |
| IO23, IO22, IO1, IO21 | `U4_IN1` … `U4_IN4` | L298N #1 (M1/M2, delanteros) por J41 |
| IO19, IO18, IO5, IO17 | `U5_IN1` … `U5_IN4` | J42, **sin usar** (era el L298N #2 de las ruedas del centro) |
| IO16, IO4, IO2, IO15 | `U6_IN1` … `U6_IN4` | L298N #3 (M5/M6, traseros) por J43 |
| IO13 | `MOTOR_EN` | ENA + ENB de los 2 L298N (cable en Y). **Pull-down de 10k (R21)**: nada se mueve hasta que el firmware lo habilita |
| IO27 / IO14 | `ESPA_TX` / `ESPA_RX` | J9 → Pi GPIO5 (RXD2, pin 29) / GPIO4 (TXD2, pin 7), con 1k en serie |
| VIN | `VIN_A` | +5V por el Schottky D5 |

**ESP32-B (servos)**

| GPIO | Red | Va a |
|:--|:--|:--|
| IO23, IO22, IO21, IO19 | `SERVO1` … `SERVO4` | Dirección DI, DD, TI, TD (J31–J34) |
| IO18, IO17, IO16, IO4 | `SERVO5` … `SERVO8` | J35–J38, **sin usar** (eran los servos del brazo) |
| IO34 | `VBAT_SENSE` | Batería por divisor 100k/27k (12.6 V → 2.68 V) y 100 nF |
| IO2 / IO15 | `ESPB_TX` / `ESPB_RX` | J9 → Pi GPIO13 (RXD4, pin 33) / GPIO12 (TXD4, pin 32), con 1k en serie |
| VIN | `VIN_B` | +5V por el Schottky D6 |

### Esquemáticos

<div class="stl-grid">
  <figure><a href="{{ '/assets/img/rover/electronica/esquematico-traccion-2.png' | relative_url }}"><img src="{{ '/assets/img/rover/electronica/esquematico-traccion-2.png' | relative_url }}" alt="Esquemático de tracción: alimentación y enlace con la Pi" loading="lazy"></a>
    <figcaption><strong>Tracción, hoja 2:</strong> entrada de 5 V y UART2 con la Pi</figcaption></figure>
  <figure><a href="{{ '/assets/img/rover/electronica/esquematico-traccion-3.png' | relative_url }}"><img src="{{ '/assets/img/rover/electronica/esquematico-traccion-3.png' | relative_url }}" alt="Esquemático de tracción: ESP32-A y bornas de los L298N" loading="lazy"></a>
    <figcaption><strong>Tracción, hoja 3:</strong> ESP32-A y bornas de los L298N</figcaption></figure>
  <figure><a href="{{ '/assets/img/rover/electronica/esquematico-traccion-4.png' | relative_url }}"><img src="{{ '/assets/img/rover/electronica/esquematico-traccion-4.png' | relative_url }}" alt="Esquemático de tracción: encoders" loading="lazy"></a>
    <figcaption><strong>Tracción, hoja 4:</strong> encoders, divisores 5 V → 3.3 V</figcaption></figure>
  <figure><a href="{{ '/assets/img/rover/electronica/esquematico-servos-2.png' | relative_url }}"><img src="{{ '/assets/img/rover/electronica/esquematico-servos-2.png' | relative_url }}" alt="Esquemático de servos: alimentación, batería y UART4" loading="lazy"></a>
    <figcaption><strong>Servos, hoja 2:</strong> 5 V, servos 6 V, batería y UART4</figcaption></figure>
  <figure><a href="{{ '/assets/img/rover/electronica/esquematico-servos-3.png' | relative_url }}"><img src="{{ '/assets/img/rover/electronica/esquematico-servos-3.png' | relative_url }}" alt="Esquemático de servos: ESP32-B y 8 servos" loading="lazy"></a>
    <figcaption><strong>Servos, hoja 3:</strong> ESP32-B y 8 salidas de servo (se usan las 4 de dirección)</figcaption></figure>
</div>

**Figura 2:** Esquemáticos jerárquicos de las dos tarjetas (KiCad 7). Haz clic en cada hoja para verla completa. PDF: [tracción]({{ '/assets/rover/electronica/traccion/esquematico_traccion.pdf' | relative_url }}) · [servos]({{ '/assets/rover/electronica/servos/esquematico_servos.pdf' | relative_url }}).

### Tarjetas (B16)

<div class="stl-grid">
  <figure><a href="{{ '/assets/img/rover/electronica/mapa-cables-traccion.png' | relative_url }}"><img src="{{ '/assets/img/rover/electronica/mapa-cables-traccion.png' | relative_url }}" alt="Cobre de la tarjeta de tracción con los 4 cables por arriba" loading="lazy"></a>
    <figcaption><strong>Tracción</strong>, vista por el lado de componentes, con los 4 puentes W1–W4</figcaption></figure>
  <figure><a href="{{ '/assets/img/rover/electronica/mapa-cables-servos.png' | relative_url }}"><img src="{{ '/assets/img/rover/electronica/mapa-cables-servos.png' | relative_url }}" alt="Cobre de la tarjeta de servos" loading="lazy"></a>
    <figcaption><strong>Servos</strong>, vista por el lado de componentes, sin puentes</figcaption></figure>
  <figure><a href="{{ '/assets/img/rover/electronica/sim-aislamiento-traccion.png' | relative_url }}"><img src="{{ '/assets/img/rover/electronica/sim-aislamiento-traccion.png' | relative_url }}" alt="Simulación del aislamiento de la tarjeta de tracción" loading="lazy"></a>
    <figcaption><strong>Simulación del aislamiento</strong> de tracción, 2 pasadas</figcaption></figure>
  <figure><a href="{{ '/assets/img/rover/electronica/sim-aislamiento-servos.png' | relative_url }}"><img src="{{ '/assets/img/rover/electronica/sim-aislamiento-servos.png' | relative_url }}" alt="Simulación del aislamiento de la tarjeta de servos" loading="lazy"></a>
    <figcaption><strong>Simulación del aislamiento</strong> de servos, 2 pasadas</figcaption></figure>
</div>

**Figura 3:** Cobre de las dos tarjetas y simulación del aislamiento con la fresa de 1.0 mm. En verde, cobre que queda sin conexión (marco de la orilla y pads sin usar).

**Verificación del diseño** (reportada por el generador de las tarjetas; no la repetimos de forma independiente):

| Prueba | Tracción | Servos |
|:--|:--|:--|
| DRC de KiCad (aislamiento 2.0 mm, orilla 2 mm) | 0 violaciones, 0 pads sin conectar | 0 violaciones, 0 pads sin conectar |
| Esquemático contra PCB, pin por pin | 113 pines, 0 diferencias | 87 pines, 0 diferencias |
| Aislamiento simulado, 1 y 2 pasadas, corte real 0.8–1.1 mm | 0 cortos, 0 redes abiertas | 0 cortos, 0 redes abiertas |
| Pistas <1 mm · cobre a <2 mm de la orilla | 0 · 0 | 0 · 0 |

### Archivos de fabricación

| Archivo | Tracción | Servos |
|:--|:--|:--|
| Proyecto KiCad 7 (esquemático, PCB, librerías) | [kicad-traccion.zip]({{ '/assets/rover/electronica/traccion/kicad-traccion.zip' | relative_url }}) | [kicad-servos.zip]({{ '/assets/rover/electronica/servos/kicad-servos.zip' | relative_url }}) |
| Gerbers (cobre B.Cu, contorno, taladro) | [gerbers-traccion.zip]({{ '/assets/rover/electronica/traccion/gerbers-traccion.zip' | relative_url }}) | [gerbers-servos.zip]({{ '/assets/rover/electronica/servos/gerbers-servos.zip' | relative_url }}) |
| Cobre espejado 1:1 (para revisar contra la tarjeta fresada) | [PDF]({{ '/assets/rover/electronica/traccion/cobre_espejo_1a1.pdf' | relative_url }}) | [PDF]({{ '/assets/rover/electronica/servos/cobre_espejo_1a1.pdf' | relative_url }}) |
| Mapa de cables por arriba 1:1 | [PDF]({{ '/assets/rover/electronica/traccion/mapa_cables_1a1.pdf' | relative_url }}) · [CSV]({{ '/assets/rover/electronica/traccion/cables.csv' | relative_url }}) | [PDF]({{ '/assets/rover/electronica/servos/mapa_cables_1a1.pdf' | relative_url }}) |
| BOM | [bom.csv]({{ '/assets/rover/electronica/traccion/bom.csv' | relative_url }}) | [bom.csv]({{ '/assets/rover/electronica/servos/bom.csv' | relative_url }}) |
| Paquete completo (todo lo anterior y notas de fabricación) | [ZIP]({{ '/assets/rover/electronica/traccion/paquete-completo-traccion.zip' | relative_url }}) | [ZIP]({{ '/assets/rover/electronica/servos/paquete-completo-servos.zip' | relative_url }}) |

### Cableado entre tarjetas y módulos

**Enlace entre las dos tarjetas (J9 con J9, 3 hilos)**

Las bornas J9 se diseñaron para la Raspberry y sus tornillos llevan el nombre visto desde la Pi (TXD = lo que la Pi transmitía = **entrada** de la ESP32). Al unir las tarjetas entre sí, TX y RX se cruzan:

| J9 de tracción | | J9 de servos |
|:--|:-:|:--|
| **TXD2**, tornillo de arriba (entrada de la ESP32-A) | ⟷ | **RXD4**, tornillo derecho (salida de la ESP32-B) |
| **RXD2**, tornillo de en medio (salida de la ESP32-A) | ⟷ | **TXD4**, tornillo de en medio (entrada de la ESP32-B) |
| **GND**, tornillo de abajo | ⟷ | **GND**, tornillo izquierdo |

Son señales de 3.3 V a 115200 baudios; cada tarjeta ya tiene su resistencia de 1 kΩ en serie. No se conecta 5 V ni 3.3 V entre las J9.

**Bornas de 6 vías hacia los L298N (J41 y J43; J42 queda sin usar)**

| Pin de la borna | 1 | 2 | 3 | 4 | 5 | 6 |
|:--|:--:|:--:|:--:|:--:|:--:|:--:|
| Señal | EN | IN4 | IN3 | IN2 | IN1 | GND |
| Pin del L298N | **ENA + ENB** (cable en Y) | IN4 | IN3 | IN2 | IN1 | GND |

En cada módulo hay que **quitar los jumpers de ENA y ENB**.

**Encoders (J7 y J8):** J7 = A1, A2, A3, +5V, GND · J8 = GND, +5V, A6, A5, A4. Se conectan A1, A2, A5 y A6; **A3 y A4 quedan libres**. Cada borna tiene un solo tornillo de +5V y uno de GND, así que van 2 cables por tornillo. Cable Pololu: verde GND, azul VCC, amarillo A.

### Guías de soldadura y de conexiones

Hojas generadas desde los mismos archivos de KiCad que las tarjetas, para armar sin abrir el proyecto.

<div class="stl-grid">
  <figure><a href="{{ '/assets/img/rover/electronica/guia-soldadura.png' | relative_url }}"><img src="{{ '/assets/img/rover/electronica/guia-soldadura.png' | relative_url }}" alt="Guía de soldadura en una hoja" loading="lazy"></a>
    <figcaption><strong>Soldadura:</strong> valor y polaridad de cada pieza, vista por el lado de las piezas</figcaption></figure>
  <figure><a href="{{ '/assets/img/rover/electronica/guia-conexiones.png' | relative_url }}"><img src="{{ '/assets/img/rover/electronica/guia-conexiones.png' | relative_url }}" alt="Guía de conexiones: qué cable va en cada tornillo" loading="lazy"></a>
    <figcaption><strong>Conexiones:</strong> qué cable va en cada tornillo, colores del cable Pololu y del servo</figcaption></figure>
  <figure><a href="{{ '/assets/img/rover/electronica/guia-cobre-traccion.png' | relative_url }}"><img src="{{ '/assets/img/rover/electronica/guia-cobre-traccion.png' | relative_url }}" alt="Cobre real de la tarjeta de tracción" loading="lazy"></a>
    <figcaption><strong>Cobre, tracción:</strong> pistas reales para verificar el sentido al soldar</figcaption></figure>
  <figure><a href="{{ '/assets/img/rover/electronica/guia-cobre-servos.png' | relative_url }}"><img src="{{ '/assets/img/rover/electronica/guia-cobre-servos.png' | relative_url }}" alt="Cobre real de la tarjeta de servos" loading="lazy"></a>
    <figcaption><strong>Cobre, servos</strong></figcaption></figure>
  <figure><a href="{{ '/assets/img/rover/electronica/tabla-conexiones.png' | relative_url }}"><img src="{{ '/assets/img/rover/electronica/tabla-conexiones.png' | relative_url }}" alt="Tabla de conexiones de la Raspberry Pi y las ESP32" loading="lazy"></a>
    <figcaption><strong>Tabla de pines</strong> de las ESP32 (la columna de la Raspberry es de la versión anterior)</figcaption></figure>
</div>

**Figura 3b:** Guías de armado. PDF: [soldadura]({{ '/assets/rover/electronica/guias/guia_soldadura.pdf' | relative_url }}) · [soldadura paso a paso]({{ '/assets/rover/electronica/guias/guia_pasos.pdf' | relative_url }}) · [cobre]({{ '/assets/rover/electronica/guias/guia_cobre.pdf' | relative_url }}) · [conexiones]({{ '/assets/rover/electronica/guias/guia_conexiones.pdf' | relative_url }}).

{: .note }
> La guía de conexiones ya está hecha para el alcance actual (4 motores, 4 servos, sin Raspberry) e incluye el croquis del rover. La de soldadura muestra todo lo que la tarjeta admite.

### Montaje (B17)

1. **Antes de fresar, medir:** ancho de la ESP32 (~28.2–28.5 mm; si mide ~25.5 mm sus filas van a 22.86 mm y **no entra**), diámetro real de la fresa (≥0.98 mm), electrolíticos de **Ø10 mm** con paso de 5 mm y la diagonal del pin de las borneras.
2. **Puentes por arriba** (solo tracción, W1–W4): cable 22 AWG por el lado de componentes, **antes** que bornas y headers. Sin W1 y W3, los L298N #3 y #2 se quedan sin GND.
3. **Piezas bajas:** resistencias acostadas (7.62 mm), cerámicos con patas a 5 mm, Schottky con la banda hacia la ESP32, LED con el pad cuadrado (cátodo) a GND.
4. **Headers y bornas:** soldar los headers con la ESP32 insertada como guía.
5. **Pruebas sin energía** (ver [E-0](#4-pruebas-por-bloques-b18)).

{: .note }
> **Falta para cerrar B17:** fotos de las tarjetas fresadas y soldadas, y del cableado dentro del cuerpo. La propuesta es pasar los cables de motor **por dentro de los tubos** de la suspensión ([Integración]({{ '/05-integracion-conclusiones/' | relative_url }})); se confirma con el armado.

---

## 4) Pruebas por bloques (B18)

| # | Bloque | Prueba | Criterio de aceptación |
|:-:|:-------|:-------|:-----------------------|
| E-0 | Tarjetas sin energía | Multímetro, sin módulos | 5V–GND en J5 no pita; EN–GND de J41/J43 ≈10 kΩ (R21); GND de cada borna con continuidad al GND de J5 |
| E-1 | Rieles | Medir cada riel en vacío y con su carga, con fuente limitada en corriente | Step-down 5.0 V ±0.25; BEC 6 V; VBAT ≥9.9 V |
| E-2 | Arranque seguro | L298N alimentados, ESP32-A sin firmware o en reset | Pin 1 (EN) de cada borna a ~0 V: ningún motor se mueve |
| E-3 | Enlace UART | Prueba **Comunicación** del control: la ESP32-A pregunta a la ESP32-B por el cable J9–J9 | La ESP32-B responde con el voltaje de batería |
| E-4 | Failsafe por UART | Desconectar el cable UART con los motores girando | Motores parados en <500 ms (métrica 6) |
| E-4b | Failsafe por Wi-Fi | Apagar el Wi-Fi del celular con los motores girando (ruedas al aire) | Motores parados en <500 ms (métrica 6). Por código y en simulación: ≤0.4 s |
| E-5 | Medición de batería | Fuente variable en J2 de 9.9 a 12.6 V | Lectura de la ESP32-B dentro de ±0.2 V del multímetro |
| E-6 | Consumo | Ciclo de misión medido con pinza amperimétrica o multímetro en serie | Corriente por motor ≤2 A (límite continuo del L298N); total registrado para el presupuesto |
| E-7 | Servos | Los 4 servos de dirección moviéndose a la vez | El BEC no cae de 5.5 V; la ESP32-B no se reinicia |

{: .note }
> El diagrama v2 usaba el **INA219** para E-6. Como no hay sensores en esta versión, la corriente se mide con instrumento externo. E-3, E-4 y E-5 necesitan el firmware, que ya está escrito: E-3 corresponde a la prueba **Comunicación** de la app y las de motores y servos a sus pruebas de arranque ([sección 7](#7-interfaz-y-operación-b21)). **Ninguna se ha corrido todavía con el rover real.**

---

## 5) Arquitectura del software (B19)

| Nivel | Dónde corre | Responsabilidad |
|:------|:------------|:----------------|
| **Operador** | Celular Android, en Chrome | Joystick, paro, pruebas de arranque y telemetría. Se conecta al Wi-Fi que crea la ESP32-A. No hay video |
| **Maestra: ESP32-A** | Tarjeta de tracción | Punto de acceso Wi-Fi `Rover` (192.168.4.1). Sirve la página del control (puerto 80) y atiende su WebSocket (puerto 8765). Control de velocidad en lazo cerrado de cada rueda, `MOTOR_EN`, detección de rueda bloqueada, pruebas de arranque y **failsafe** de 250 ms. Reenvía los servos a la ESP32-B |
| **Esclava: ESP32-B** | Tarjeta de servos | Mueve los servos de dirección que le pide la ESP32-A y le reporta el voltaje de batería 5 veces por segundo. Su firmware es el mismo de la versión con Raspberry |

```mermaid
flowchart LR
  C[Celular · Chrome<br/>http://192.168.4.1] -- Wi-Fi Rover · WebSocket 8765 --> A[ESP32-A tracción<br/>MAESTRA y punto de acceso]
  A -- estado 5 Hz --> C
  A -- UART 115200 · J9 a J9 · órdenes de servo --> B[ESP32-B servos]
  B -- voltaje de batería --> A
  A --> M[2 L298N → 4 motores de esquina]
  M -- encoders canal A --> A
  B --> S[4 servos de dirección]
```

**Figura 4:** Arquitectura del software sin Raspberry.

### Por qué se cambió

La versión anterior tenía una Raspberry Pi 5 como maestra: creaba la red Wi-Fi y hablaba con cada ESP32 por un UART distinto. Esa versión llegó a funcionar hasta el punto en que el celular alcanzaba al servidor de la Pi. El 4-dic-2026, al pasar la alimentación de la Pi al step-down del rover por los pines del GPIO, primero se apagaba durante el arranque (caída de voltaje) y después, tras una conexión con la polaridad invertida, dejó de arrancar con cualquier fuente.

La ESP32-A ya tenía todo lo necesario para ocupar su lugar: radio Wi-Fi, el control de los motores y un UART cableado a una borna. Lo que hacía `rover_server.py` en Python se reescribió dentro del firmware de la ESP32-A con los mismos mensajes, así que **el control del celular es el mismo, sin cambios**.

| | Con Raspberry (hasta 3-dic) | Sin Raspberry (desde 4-dic) |
|:--|:--|:--|
| Maestra | Raspberry Pi 5 | ESP32-A |
| Red Wi-Fi | `Rover`, creada por la Pi (10.42.0.1) | `Rover`, creada por la ESP32-A (192.168.4.1) |
| Página del control | `http://10.42.0.1:8080` | `http://192.168.4.1` |
| Enlace a los servos | Pi → ESP32-B por UART4 | ESP32-A → ESP32-B por J9–J9 |
| Tiempo de arranque | ~1 min | ~2 s |
| Firmware de la ESP32-B | — | El mismo |

### Mensajes entre el celular y la ESP32-A (WebSocket, JSON)

| Del celular | Qué hace |
|:--|:--|
| `{"t":"enable","on":true}` | Arma o desarma los motores |
| `{"t":"drive","l":80,"r":80}` | rpm del lado izquierdo y del derecho; se repite cada 100 ms |
| `{"t":"stop"}` | Paro: frena, deshabilita y cancela la prueba en curso |
| `{"t":"servo","n":1,"deg":90}` | Servo `n` (1 a 8) a un ángulo |
| `{"t":"test","name":"com"}` | Prueba de arranque: `com`, `servos`, `motores`, `avanza`, `gira` |

La ESP32-A contesta con el estado 5 veces por segundo (rpm y cuentas de cada rueda, ruedas bloqueadas, motores habilitados, voltaje de batería y si la ESP32-B responde) y con las líneas de registro de las pruebas.

### Protocolo ESP32-A → ESP32-B (UART)

Líneas de texto a 115200 baudios, con suma de verificación (`*HH`, XOR).

| Dirección | Línea | Qué hace |
|:--|:--|:--|
| A → B | `A n grados` | Servo `n` a un ángulo (0–180) |
| A → B | `S n us` | Servo `n` por ancho de pulso |
| A → B | `?` | Pide el voltaje de batería |
| B → A | `B mV bandera` | Voltaje de batería en mV y bandera de batería baja; la ESP32-B lo manda sola cada 200 ms |

Si la ESP32-A no recibe ninguna línea `B` en 3 s, el control marca la ESP32-B como sin respuesta.

### Control de velocidad de las ruedas

El Pololu 37D 30:1 con encoder de 64 CPR, leyendo solo el flanco de subida del canal A, da **480 pulsos por vuelta de rueda**. Cada rueda tiene su propio lazo en la ESP32-A, a 100 Hz:

- **Adelanto + PI** (sin término derivativo): `salida = kff·ref + kp·error + ki·∫error`, con `kff = 3.3`, `kp = 2.0`, `ki = 12.0` y anti-windup. El adelanto da casi todo el PWM y el PI corrige la diferencia entre ruedas y la carga.
- La velocidad se mide sobre una ventana de 50 ms; la consigna sube con rampa de 500 rpm/s.
- Con consigna 0 la salida es 0 y el integrador se reinicia. El sentido de giro se toma de la salida aplicada, porque solo hay canal A.

{: .warning }
> Las ganancias salieron de la ficha del motor y de la simulación; **no se han ajustado con el rover real**. Hay que revisarlas en la primera prueba con las ruedas al aire.

---

## 6) Diagrama de flujo (B20)

Lazo de la ESP32-A maestra, como quedó en el firmware.

```mermaid
flowchart TD
  I[Inicio: MOTOR_EN en LOW<br/>crea la red Wi-Fi y los servidores] --> W{¿Llegó mensaje del celular?}
  W -- drive / enable --> G[Guardar consigna y marca de tiempo]
  W -- servo --> SB[Mandar la línea a la ESP32-B por UART]
  W -- stop --> P[Paro: consignas a 0, MOTOR_EN en LOW]
  G --> V{¿Armado y orden de hace menos de 250 ms?}
  SB --> V
  P --> V
  W -- No --> V
  V -- Sí --> C[PI de velocidad por rueda cada 10 ms<br/>MOTOR_EN en HIGH]
  V -- No --> F[Todo a cero, MOTOR_EN en LOW]
  C --> T[Cada 200 ms: estado al celular]
  F --> T
  T --> W
```

**Figura 5:** Lazo de control de la ESP32-A.

La cadena de seguridad quedó más corta que con la Raspberry: el control manda la orden de manejo 10 veces por segundo, y **si pasan 250 ms sin orden** (Wi-Fi caído, página cerrada, celular bloqueado) la ESP32-A pone todo en cero y baja `MOTOR_EN`. Si la orden vuelve tras un corte breve, rehabilita sin tener que armar de nuevo. Después de PARO sí hay que volver a armar.

{: .warning }
> **Métrica 6 (paro en <500 ms al perder el enlace):** por código, el paro por pérdida de Wi-Fi ocurre a los **250 ms**, sin intermediarios. **No se ha medido en el rover** (prueba E-4b). Los servos no tienen failsafe: se quedan en el último ángulo.

---

## 7) Interfaz y operación (B21)

El control es una app en React Native (Expo) exportada a web. Va **guardada dentro del firmware de la ESP32-A**, comprimida, así que el celular solo necesita Chrome: sin internet, sin instalar nada y sin otra computadora.

<div class="stl-grid">
  <figure><a href="{{ '/assets/img/rover/software/app-navegar.png' | relative_url }}"><img src="{{ '/assets/img/rover/software/app-navegar.png' | relative_url }}" alt="Pantalla Navegar" loading="lazy"></a>
    <figcaption><strong>Navegar:</strong> velocidad, trayectoria estimada, rpm por rueda, modos y joystick</figcaption></figure>
  <figure><a href="{{ '/assets/img/rover/software/app-control.png' | relative_url }}"><img src="{{ '/assets/img/rover/software/app-control.png' | relative_url }}" alt="Pantalla Control" loading="lazy"></a>
    <figcaption><strong>Control:</strong> habilitar motores, límite de rpm y lectura de cada rueda</figcaption></figure>
  <figure><a href="{{ '/assets/img/rover/software/app-servos.png' | relative_url }}"><img src="{{ '/assets/img/rover/software/app-servos.png' | relative_url }}" alt="Pantalla Servos" loading="lazy"></a>
    <figcaption><strong>Servos:</strong> un deslizador por servo</figcaption></figure>
  <figure><a href="{{ '/assets/img/rover/software/app-pruebas.png' | relative_url }}"><img src="{{ '/assets/img/rover/software/app-pruebas.png' | relative_url }}" alt="Pantalla Pruebas" loading="lazy"></a>
    <figcaption><strong>Pruebas de arranque</strong> con registro en vivo</figcaption></figure>
</div>

**Figura 6:** Pantallas del control, tomadas contra el **rover simulado**.

| Pantalla | Qué hace |
|:--|:--|
| **Navegar** | Tablero para manejar: ARMAR, PARO, joystick, modos ECO (60 rpm), CRUCERO (130) y TURBO (270), rpm de cada rueda, batería y trayectoria **estimada** con las rpm (se desvía cuando las ruedas patinan) |
| **Control** | Lo mismo en formato sencillo, con límite de velocidad continuo |
| **Servos** | Ángulo de cada servo, 0–180° |
| **Pruebas** | 1 Comunicación (no mueve nada) · 2 Servos · 3 Motores uno por uno · 4 Avanzar · 5 Girar |

{: .note }
> El joystick solo mueve los motores: el rover gira por diferencia de velocidad entre el lado izquierdo y el derecho. **Los servos de dirección se mueven a mano** desde la pantalla Servos. La app muestra los 6 canales de la tarjeta; con 4 motores, M3 y M4 marcan 0 y la prueba "Motores uno por uno" los reporta como REVISAR: es lo esperado.

### Operación

1. **Antes de encender:** batería cargada y balanceada, cable J9–J9 y cables de motor revisados, sin cables pelados ni tornillos sueltos en el bloque de distribución (no hay fusible que proteja un corto).
2. Conectar la batería: arrancan las dos ESP32. Los motores siguen quietos porque `MOTOR_EN` está en LOW (R21). En un par de segundos aparece la red Wi-Fi `Rover`.
3. En el celular: conectarse a `Rover` (clave `rover12345`), **apagar los datos móviles** y abrir `http://192.168.4.1` en Chrome. Debe decir **ENLACE ACTIVO**.
4. Correr la prueba **Comunicación** y verificar el voltaje de batería y la respuesta de la ESP32-B.
5. Tocar **ARMAR** y manejar **mirando el rover directamente**: no hay cámara.
6. Al terminar: **PARO** y desconectar la batería.

{: .warning }
> Sin el **paro de emergencia** ni el **interruptor principal** del diagrama v2, y **sin fusible**, la única forma de cortar los actuadores sin software es desconectar el XT60 de la batería. Ver la [revisión crítica](#9-revisión-crítica-de-las-tarjetas).

---

## 8) Librerías, funciones y código (B22–B24)

| Criterio | Estado |
|:---------|:-------|
| B22 · Librerías | **ESP32:** Arduino-ESP32 3 con PlatformIO: `WiFi` (punto de acceso), `esp_http_server` del ESP-IDF (página y WebSocket), `HardwareSerial` y LEDC para el PWM. Sin librerías externas. **Control:** React Native con Expo y TypeScript, exportado a web |
| B23 · Funciones | `motor_logic.h` (rampas, PI de velocidad, bloqueo), `rover_protocol.h` (tramas y suma de verificación), `rover_pins.h` (pines, cotejados con el esquemático) y `traction_ap/src/main.cpp`, organizado por bloques: control de motores, enlace con la ESP32-B, WebSocket, pruebas de arranque (en una tarea aparte) y servidores |
| B24 · Código | **Escrito y compilado** (1.09 MB, 55 % de la memoria de programa). La red Wi-Fi de la ESP32-A ya se ve desde el celular. Las pruebas del firmware en simulación cubren la lógica de motores y el protocolo (48, 38 y 12 comprobaciones, todas pasan), **no** la parte Wi-Fi ni el enlace entre las ESP32. **Sin probar con motores y servos reales** |

| Descarga | Contenido |
|:--|:--|
| [esp32a_maestra.bin]({{ '/assets/rover/software/esp32a_maestra.bin' | relative_url }}) | **ESP32-A maestra** (la que se usa): red Wi-Fi, control y motores |
| [esp32b_servos.bin]({{ '/assets/rover/software/esp32b_servos.bin' | relative_url }}) | ESP32-B, servos y medición de batería |
| [rover-software.zip]({{ '/assets/rover/software/rover-software.zip' | relative_url }}) | Todo el código: firmware, control, y también los programas de la versión con Raspberry |
| [esp32a_traccion.bin]({{ '/assets/rover/software/esp32a_traccion.bin' | relative_url }}) | ESP32-A de la versión anterior, esclava de la Raspberry |

Las imágenes se graban con `esptool` en la dirección `0x1000`. La clave de la red (`rover12345`) y su nombre se definen al compilar (`ROVER_PASS`, `ROVER_SSID`).

{: .warning }
> **Riesgo conocido: encoders en los pines 36 y 39.** En la ESP32, esos dos pines pueden registrar pulsos falsos cuando el Wi-Fi está encendido, y ahí están los encoders de M1 y M2. El firmware descarta pulsos separados por menos de 60 µs, pero falta comprobar en el rover que la lectura de rpm de esas dos ruedas sea estable.

---

## 9) Revisión crítica de las tarjetas

Revisión hecha contra la [tabla de métricas]({{ '/01-especificaciones/' | relative_url }}) y contra el propio netlist de las tarjetas. Los valores de catálogo de piezas compradas (L298N, servo 1501MG, motor 37D) se marcan como **(catálogo)**: hay que confirmarlos con la hoja de datos de la pieza que llegue. Los del motor 30:1 vienen de la [ficha de Pololu](https://www.pololu.com/product/4752/specs).

| # | Hallazgo | Por qué importa | Métrica |
|:-:|:--|:--|:--:|
| 1 | **El L298N no cumple la corriente del driver.** Da 2 A continuos y 3 A de pico por canal (catálogo), contra ≥5 A y ≥15 A pedidos. Además cae 2–3 V (catálogo), así que un motor de 12 V recibe 9–10 V | El motor 30:1 bloqueado pide 5.5 A (catálogo), casi el triple de lo que da el L298N. Estimado: el L298N limita la pendiente a **~12.5°** (ver [sección 10](#10-motor-301-contra-las-métricas-de-tracción)) | 28, 29 ❌, 13 ❌ |
| 2 | **Se quitó el brazo** | Las necesidades 5 (sujetar rocas), 6 (almacenar y depositar) y 7 (tablero) quedan **sin cubrir**, con todas las métricas de los bloques D y E. La misión se reduce a navegación y registro | 30–58 ❌ (fuera de alcance) |
| 3 | **Las ruedas del centro van sin motor** (4 motrices de 6) | Cumple el mínimo de la métrica 21 (≥4) pero no el ideal (6). Hipótesis: el bogie va al frente y lleva la rueda delantera y la del centro; al subir un escalón, la del centro no empuja y todo el empuje del bogie sale de la delantera. La prueba de obstáculo (métrica 15) lo confirma o lo descarta. La rueda del centro gira en un 608 sobre un eje de acero de Ø8 × 35 mm | 21 ⚠️, 15 ❓ |
| 4 | **No hay fusible** | Un LiPo 3S en corto entrega cientos de amperes: un cable de 14–16 AWG pelado o un tornillo suelto en el bloque de distribución se calienta hasta prender el aislante. Es el riesgo de seguridad más alto del rover (necesidad 12) | 12 ❌ |
| 5 | **No hay paro de emergencia ni interruptor principal** | El corte de actuadores depende solo del firmware (failsafe de 250 ms y botón PARO del control); si la ESP32-A se cuelga con `MOTOR_EN` en HIGH, solo queda desconectar el XT60 | 6 ❌, 64 ⚠️ |
| 6 | **No hay sensores ni cámara** | El operador conduce a la vista, así que la necesidad 2 (ver el entorno desde la laptop) y las métricas de video quedan sin cubrir. La métrica 9 pide ≥3 canales de sensor; quedan 2: voltaje de batería y encoders. Con este alcance, la Pi 5 solo hace de puente Wi-Fi → UART | 1, 2, 3 ❌, 9 ❌ |
| 7 | **Un BEC de 10 A para 4 servos de dirección** | Sin el brazo, la carga baja a la mitad; queda margen salvo con los 4 bloqueados a la vez (hipótesis; E-7 lo confirma) | — ✅ |
| 8 | **Un step-down de 5 A para las 2 ESP32 y los 4 encoders** | Sin la Raspberry sobra margen. La Pi 5 se apagaba al alimentarla desde este step-down por el GPIO, y se dañó al conectarla con la polaridad invertida: los pines de 5 V no tienen protección | — ✅ |
| 9 | **IO1 (TX0) maneja `U4_IN3`** del L298N #1 | El log de arranque sale por ese pin. Es seguro mientras `MOTOR_EN` esté en LOW, pero el firmware **no puede usar `Serial` (UART0)** con los motores habilitados | — ⚠️ |
| 10 | **Solo se lee el canal A** de cada encoder | Se mide velocidad, no sentido de giro; el sentido se toma del comando. Con la reducción 30:1 da 480 pulsos por vuelta de rueda (flancos de subida) | 27 ✅ |
| 11 | **El motor 30:1 es rápido y de poco par** para un rover de 12.5 kg | Par de bloqueo de 1.37 N·m contra ≥6.5 N·m, y 330 rpm contra 38–60 rpm. Ver la [sección 10](#10-motor-301-contra-las-métricas-de-tracción) | 18, 19, 20 ❌ |
| 12 | **El firmware está escrito pero sin probar en el rover** | Pasa sus pruebas en simulación; faltan E-3 a E-7 con el hardware y ajustar las ganancias del PI de velocidad. El failsafe es la única protección que queda, y por código para a los 250 ms de perder el Wi-Fi ([sección 6](#6-diagrama-de-flujo-b20)); falta medirlo. La parte Wi-Fi y el enlace entre las ESP32 no tienen prueba en simulación | 6 ❓ |

---

## 10) Motor 30:1 contra las métricas de tracción

Datos de la [ficha de Pololu](https://www.pololu.com/product/4752/specs) del 37D 30:1 de 12 V con encoder de 64 CPR. Pololu aclara que los valores de bloqueo son **extrapolados**, no medidos, y que el motor se detiene antes al calentarse.

| Dato | Valor (catálogo) |
|:--|:--|
| Velocidad sin carga a 12 V | 330 rpm, 0.2 A |
| Par de bloqueo | 14 kg·cm = **1.37 N·m**, 5.5 A |
| Carga continua recomendada | ≤10 kg·cm = **0.98 N·m** |
| Encoder | 1920 cuentas por vuelta de la salida (cuadratura, 2 canales y 2 flancos). Solo con el canal A: **480** flancos de subida o 960 con ambos flancos |

| Métrica | Pide | Con el 30:1 | |
|:--|:--|:--|:--:|
| 17 · Velocidad de traslado | ≥0.30 m/s | 2.42 m/s sin carga (330 rpm con rueda de 140 mm). Sobra; se limita por PWM | ✅ |
| 18 · Par nominal por rueda (4WD) | ≥2.2 N·m | ≤0.98 N·m continuos | ❌ |
| 19 · Par de bloqueo por motor | ≥6.5 N·m | 1.37 N·m | ❌ |
| 20 · Velocidad con carga | 38–60 rpm | 330 rpm sin carga: **~5.5 veces** más rápido | ❌ |
| 27 · Resolución de encoder | ≥200 pulsos por vuelta | 480 (canal A, flancos de subida) | ✅ |

**Estimación de pendiente.** Supuestos: masa de **12.5 kg** (la de las especificaciones; es una **estimación**: el rover sigue en armado y se espera que pese menos), rueda de **140 mm** (el diseño nuevo), peso repartido igual entre las 4 ruedas motrices, sin resistencia a la rodadura y modelo lineal del motor a 12 V.

| Límite | Par por rueda | Pendiente máxima |
|:--|:--|:--|
| Para subir 30° (métrica 13) se necesitan | 1.07 N·m (78 % del bloqueo, ~4.4 A por motor) | — |
| Carga continua recomendada por Pololu | 0.98 N·m | ~27° |
| Corriente continua del L298N (2 A) | 0.47 N·m | **~12.5°** |

Como la masa real todavía no se conoce, esta es la misma cuenta al revés: **masa máxima** con la que el rover subiría cada pendiente.

| Límite | 30° (métrica 13) | 20° | 12° |
|:--|:--:|:--:|:--:|
| Corriente continua del L298N (2 A) | ≤5.4 kg | ≤7.9 kg | ≤13.0 kg |
| Carga continua recomendada por Pololu | ≤11.4 kg | ≤16.7 kg | — |

Con 12.5 kg, el rover **no sube la pendiente de 30°**, y el cuello de botella es el L298N antes que el motor. La relación de velocidades (330 contra 60 rpm) sugiere una reducción del orden de **165:1** para cumplir las métricas 19 y 20. Es una estimación: hay que confirmarla con la masa real del rover y la ficha del motor que se elija.

---

**Lo que sí queda mejor que en el v2:** la lógica va en rieles separados del bus de motores (métrica 64 en lo eléctrico), `MOTOR_EN` con pull-down evita movimientos al arrancar, hay medición de batería en hardware y las tarjetas se pueden fresar en el taller con una sola herramienta.

---

## Navegación

[← Mecánica y materiales]({{ '/03-mecanica-materiales/' | relative_url }}) · [Armado y puesta en marcha →]({{ '/06-armado-puesta-en-marcha/' | relative_url }})
