---
layout: default
title: Mecánica y materiales
nav_order: 4
permalink: /03-mecanica-materiales/
stl_viewer: true
---

# Mecánica y materiales

Esta página documenta la mecánica del rover **como está en el ensamble final del equipo** (Inventor 2027, exportado a STEP el 2-dic-2026): chasis, suspensión balancín-bogie, módulos de esquina con dirección, ruedas, lista de materiales, fabricación y pruebas.

| Elemento | Material | Cómo se fabrica |
|:---------|:---------|:----------------|
| Chasis | **Perfil de aluminio 20×20** (4 de 300, 4 de 220 y 4 de 140 mm), 2 placas laterales de **acrílico** de 301 × 103 × 3 mm y una tapa de **MDF** | Corte a medida; uniones del perfil por documentar |
| Eslabones de la suspensión | **Tubo redondo de aluminio Ø18 × 1 mm** (Ø16 interior) | Corte a medida |
| Uniones, soportes de motor y de servo, rines y molde | **PLA** | Impresión 3D (FDM) |
| Ejes de los pivotes y de la rueda del centro | **Acero**, barra de Ø10 rebajada a Ø8 | Torno |
| Llantas | **Ecoflex 00-35 FAST** (silicón de curado platino, Smooth-On), elegido por su curado rápido para el prototipo | Colado sobre el rin dentro de un molde impreso |

{: .note }
> **Estado: en armado.** Las piezas impresas, los tubos y los ejes **ya están hechos**; las llantas están **por colar**. Las cotas y masas de esta página salen del STEP del equipo, no de mediciones de las piezas reales. Las fotos, mediciones y resultados de prueba se agregan conforme se arme. Los renders se marcan como renders.

{: .important }
> Esta página **sustituye a la propuesta anterior** (modelo paramétrico con tubo de Ø30 × 1.5 mm, pivotes y terminales impresos), que se conserva como versión 1 en la [comparación de versiones]({{ '/05-integracion-conclusiones/' | relative_url }}#5-comparación-de-versiones-b29).

Contenido:
- [1) Por qué estos materiales (B03)](#1-por-qué-estos-materiales-b03)
- [2) Arquitectura y dimensiones mecánicas (B05)](#2-arquitectura-y-dimensiones-mecánicas-b05)
- [3) Piezas (B07)](#3-piezas-b07)
- [4) Ensamble del rover](#4-ensamble-del-rover)
- [5) Planos de fabricación (B08)](#5-planos-de-fabricación-b08)
- [6) Cálculos de verificación](#6-cálculos-de-verificación)
- [7) Lista de materiales mecánicos (B06)](#7-lista-de-materiales-mecánicos-b06)
- [8) Fabricación (B09)](#8-fabricación-b09)
- [9) Secuencia de ensamblaje (B10)](#9-secuencia-de-ensamblaje-b10)
- [10) Versión ensamblada (B11)](#10-versión-ensamblada-b11)
- [11) Pruebas mecánicas (B12)](#11-pruebas-mecánicas-b12)

---

## 1) Por qué estos materiales (B03)

### Eslabones y chasis

Matriz con la que el equipo eligió el material de los eslabones (calificación **del equipo**, no una medición; escala de 1 a 5):

| Criterio (peso) | Tubo de aluminio | Eslabón impreso | Tubo de PVC hidráulico | Perfil de aluminio 20×20 |
|:----------------|:--:|:--:|:--:|:--:|
| Rigidez a flexión (30 %) | **5** | 2 | 2 | 5 |
| Masa por metro (20 %) | **4** | 4 | 4 | 3 |
| Facilidad de fabricación (20 %) | 4 | **5** | 4 | 4 |
| Pasar cables por dentro (15 %) | **5** | 2 | 5 | 1 |
| Costo y disponibilidad (15 %) | 3 | **5** | 5 | 3 |
| **Total ponderado** | **4.30** | 3.45 | 3.70 | 3.50 |

El tubo de aluminio ganó para los eslabones; el perfil 20×20 se usó para el **chasis**. La matriz se hizo con el tubo de Ø30 × 1.5 de la versión 1; en el diseño final el tubo es de **Ø18 × 1 mm**: tiene un momento de inercia de **1 936 mm⁴**, pesa **144 g/m** y deja **Ø16 mm** libres por dentro para cables ([cálculo](#6-cálculos-de-verificación)). El perfil 20×20 del STEP pesa ≈490 g/m.

### Piezas impresas: se diseñaron para PETG, se imprimieron en PLA

El diseño eligió **PETG** sobre PLA por estas razones:

- **Temperatura:** el PETG se ablanda alrededor de 80 °C; el PLA, alrededor de 55–60 °C. Un rover en exteriores, con motores calientes junto a sus soportes, está más cerca de lo segundo de lo que parece.
- **Tenacidad:** el PETG se deforma antes de romperse; el PLA es frágil al impacto, y las uniones reciben los golpes de la suspensión.
- **Fricción y desgaste:** el PETG tolera mejor los asientos de rodamiento a presión.

**Lo que se hizo:** las piezas se imprimieron en **PLA**, porque era el filamento disponible en la universidad. En consecuencia, las tres razones son ahora **riesgos**: no dejar el rover al sol ni pegado a un motor caliente, revisar grietas en uniones y soportes después de cada prueba y vigilar que los rodamientos 608 no se aflojen en su asiento. Ver [Problemas encontrados y mejoras a futuro]({{ '/05-integracion-conclusiones/' | relative_url }}#problemas-encontrados-y-mejoras-a-futuro).

### Llantas: Ecoflex 00-35 FAST

| Opción | A favor | En contra |
|:-------|:--------|:----------|
| **Ecoflex 00-35 FAST colado sobre el rin** | Máximo agarre en arena y roca; se cuela en la forma exacta del molde, con tacos incluidos; mezcla sencilla **1A:1B por volumen**; **cura en ≈5 min**, así que se cuelan las 6 llantas en una sesión | Blando (dureza Shore 00-35): los tacos pueden doblarse bajo carga. No se adhiere al PLA, y el rin es liso: la llanta solo queda sujeta por los biseles de las caras ([riesgo](#rin-llanta-y-molde)) |
| Llanta impresa en TPU | Una sola pieza, sin molde | Menos agarre; tiempos de impresión largos |
| Rueda rígida impresa con tacos | La más ligera y barata | Poco agarre en superficies lisas; no amortigua |
| Llanta comercial de hule | Probada | Diámetros y bujes que no coinciden con el motor; tacos fijos |

{: .warning }
> **Riesgo identificado: dureza.** Shore 00-35 es un silicón blando, de la misma familia que se usa para piel y prótesis. Los tacos de 3 mm pueden doblarse en lugar de clavarse en la arena. La prueba **P-5** ([sección 11](#11-pruebas-mecánicas-b12)) decide si se queda o si se cambia por un silicón más duro de la misma familia (por ejemplo **Ecoflex 00-50**, o **Dragon Skin 10**, del mismo fabricante), que usa **el mismo molde**.

---

## 2) Arquitectura y dimensiones mecánicas (B05)

[![Render del rover completo]({{ '/assets/img/rover/mecanica/v3/render-rover.png' | relative_url }})]({{ '/assets/img/rover/mecanica/v3/render-rover.png' | relative_url }})
**Figura 1:** Render del rover completo a partir del STEP del equipo, con las [correcciones de abajo](#correcciones-al-step) (modelo, no foto). El visor interactivo está en la [sección 4](#4-ensamble-del-rover).

La suspensión es un **balancín-bogie** (*rocker-bogie*) de 6 ruedas, con el **bogie al frente**. Por lado:

- **Balancín** (*rocker*): **gira** respecto al chasis por un tubo lateral de 50 mm que llega a la placa lateral, **sin barra diferencial** entre los dos lados, a **227 mm** del suelo y al centro del chasis. De ahí salen un tubo horizontal de **125 mm** hacia la esquina trasera y un tubo de **50 mm** a 45° hacia abajo, hasta el pivote del bogie.
- **Bogie**: un tubo de **192 mm** a 45° que va de la esquina delantera (arriba) a la rueda del centro (abajo). Gira en su punto medio sobre un **eje de acero de Ø8**, con un rodamiento 608 en cada una de las dos placas del pivote.
- **Esquinas (4)**: cada una es un **módulo con dirección**. Arriba va el servo en su soporte; baja un tubo vertical de **100 mm** hasta los soportes del motor Pololu (arriba y abajo), y el rin entra directo en la flecha del motor.
- **Rueda del centro (2)**: sin motor ni dirección. Gira con un rodamiento 608 en su soporte, sobre un eje de acero de Ø8 × 35 mm.

[![Plano de conjunto del rover con cotas generales]({{ '/assets/img/rover/mecanica/v3/plano-conjunto.png' | relative_url }})]({{ '/assets/img/rover/mecanica/v3/plano-conjunto.png' | relative_url }})
**Figura 2:** Vista lateral y planta del rover con las cotas generales (render del modelo).

| Cota | Valor | Métrica relacionada |
|:-----|:------|:--------------------|
| Largo × ancho × alto | **487 × 541 × 279 mm** | 11 · envolvente ≤100 cm (ideal ≤60) ✅ |
| Distancia entre ejes, delantera a trasera | **347 mm** (195 + 152) | |
| Vía, centro a centro de rueda | **491 mm** en las esquinas; **397 mm** en las del centro | 14 · ángulo de vuelco (se mide en P-8) |
| Diámetro de rueda con tacos | **140 mm** | 22 · ≥13 cm (ideal ≥16) ✅ |
| Ancho de banda de rodadura | **50 mm** | 23 · ≥40 mm (ideal ≥60) ✅ |
| Altura de taco (*grouser*) | **3 mm**, 72 tacos | 24 · ≥6 mm (ideal ≥10) ❌ |
| Despeje bajo el chasis | **135 mm** | 16 · ≥5 cm ✅ |
| Punto más bajo fuera de las ruedas | **48 mm** (soportes de motor, junto a cada rueda) | 16 ⚠️: queda al lado de la rueda, no bajo el cuerpo |
| Pivote balancín–chasis / pivote del bogie | **227 mm** / **152 mm** sobre el suelo | 15 · obstáculo ≥8 cm (se prueba en P-7) |

### Correcciones al STEP

El STEP del equipo tiene algunas piezas movidas. Para el visor, el plano de conjunto y las cotas de esta página se corrigieron así:

| Qué estaba mal en el STEP | Cómo se detectó | Corrección |
|:--|:--|:--|
| **Todo el balancín del lado 2** está corrido 16.8 mm hacia atrás, y la rueda trasera de ese lado queda 28 mm más atrás que la del lado 1 | El pivote del balancín del lado 1 cae exactamente al centro del chasis (223.5 contra 223.3 mm); el del lado 2, no | El lado 2 se arma como **espejo del lado 1** respecto al plano medio del chasis |
| En las esquinas del lado 2, el soporte de arriba, la unión y el tubo vertical están desplazados 10 mm y **se meten de 8 a 17 mm en el motor** | Interferencia entre piezas | Resuelto por el espejo |
| En la esquina delantera del lado 1, el soporte de arriba y la unión tubo–soporte están girados 3.6° respecto a la esquina trasera, y el soporte **se mete 14 mm en el motor** | Interferencia entre piezas | Esas dos piezas toman la misma posición relativa al soporte de abajo que en la esquina trasera |
| **Pivote del bogie:** las 2 placas no están alineadas entre sí (6.3° de diferencia) y su línea de barrenos pasa al lado del tubo de 50 mm del balancín, así que los pernos de Ø4 no lo atraviesan. Además, el eje está 2 mm fuera del barreno del tubo de 192 mm | Interferencia y holgura entre piezas | El eje se centra en el barreno, que está a la mitad del tubo de 192 mm. Las placas se giran sobre el eje (a 63.7°) hasta que sus **barrenos 4 y 5**, a 46 y 53 mm del eje, quedan sobre el tubo de 50 mm: los pernos lo cruzan a 1 mm de su eje. Para eso sirven los 5 barrenos de la placa |
| No vienen las llantas ni el eje de la rueda del centro | — | Se agregaron: llanta generada a partir del molde (Ø140 × 50 mm, 72 tacos de 3 mm) y eje Ø8 × 35 mm |
| El eje del pivote del bogie mide 37 mm en el STEP; el que se maquinó mide **50 mm** | Dato del equipo | Se documenta el de 50 mm; el visor conserva el del STEP |

Después de corregir, ninguna pieza queda suelta ni se mete más de 2.3 mm en otra. Esos traslapes son ajustes a presión: los soportes sobre el motor, el eje en el barreno del tubo de 192 mm y los pernos en las placas. El STEP no trae los 2 barrenos de Ø4 del tubo de 50 mm por donde pasan los pernos.

---

## 3) Piezas (B07)

Arrastra para girar, rueda para acercar. Cada visor tiene su enlace de descarga. Las piezas salen del STEP del equipo; el nombre en Inventor va entre paréntesis.

### Módulo de esquina

<div class="stl-grid">
  <figure>
    <div class="stl-viewer" data-stl="{{ '/assets/stl/rover/v3/piezas/soporte-motor-arriba.stl' | relative_url }}" data-color="#E00034"></div>
    <figcaption><strong>Soporte de motor, arriba</strong> (<code>Parte_Pololu_arriba</code>) · <a href="{{ '/assets/stl/rover/v3/piezas/soporte-motor-arriba.stl' | relative_url }}" download>STL</a></figcaption>
  </figure>
  <figure>
    <div class="stl-viewer" data-stl="{{ '/assets/stl/rover/v3/piezas/soporte-motor-abajo.stl' | relative_url }}" data-color="#E00034"></div>
    <figcaption><strong>Soporte de motor, abajo</strong> (<code>Parte_Pololu_abajo</code>) · <a href="{{ '/assets/stl/rover/v3/piezas/soporte-motor-abajo.stl' | relative_url }}" download>STL</a></figcaption>
  </figure>
  <figure>
    <div class="stl-viewer" data-stl="{{ '/assets/stl/rover/v3/piezas/union-tubo-soporte.stl' | relative_url }}" data-color="#E00034"></div>
    <figcaption><strong>Unión tubo–soporte</strong> (<code>Parte_Pololu_union</code>): también en la rueda del centro · <a href="{{ '/assets/stl/rover/v3/piezas/union-tubo-soporte.stl' | relative_url }}" download>STL</a></figcaption>
  </figure>
  <figure>
    <div class="stl-viewer" data-stl="{{ '/assets/stl/rover/v3/piezas/soporte-servo.stl' | relative_url }}" data-color="#E00034"></div>
    <figcaption><strong>Soporte del servo</strong> (<code>Parte_servo</code>) · <a href="{{ '/assets/stl/rover/v3/piezas/soporte-servo.stl' | relative_url }}" download>STL</a></figcaption>
  </figure>
</div>

### Uniones de la suspensión

<div class="stl-grid">
  <figure>
    <div class="stl-viewer" data-stl="{{ '/assets/stl/rover/v3/piezas/union-45.stl' | relative_url }}" data-color="#E00034"></div>
    <figcaption><strong>Unión 45°</strong> (<code>Union_45_grados</code>): tubo del bogie a la esquina delantera · <a href="{{ '/assets/stl/rover/v3/piezas/union-45.stl' | relative_url }}" download>STL</a></figcaption>
  </figure>
  <figure>
    <div class="stl-viewer" data-stl="{{ '/assets/stl/rover/v3/piezas/union-90.stl' | relative_url }}" data-color="#E00034"></div>
    <figcaption><strong>Unión 90°</strong> (<code>Union_90_grados</code>): tubo de 125 mm a la esquina trasera · <a href="{{ '/assets/stl/rover/v3/piezas/union-90.stl' | relative_url }}" download>STL</a></figcaption>
  </figure>
  <figure>
    <div class="stl-viewer" data-stl="{{ '/assets/stl/rover/v3/piezas/union4-45.stl' | relative_url }}" data-color="#E00034"></div>
    <figcaption><strong>Unión de 4 vías</strong> (<code>Union4_45_grados</code>): nudo del balancín junto al chasis · <a href="{{ '/assets/stl/rover/v3/piezas/union4-45.stl' | relative_url }}" download>STL</a></figcaption>
  </figure>
  <figure>
    <div class="stl-viewer" data-stl="{{ '/assets/stl/rover/v3/piezas/union3-45.stl' | relative_url }}" data-color="#E00034"></div>
    <figcaption><strong>Unión de 3 vías</strong> (<code>Union3_45_grados</code>), 2 por lado · <a href="{{ '/assets/stl/rover/v3/piezas/union3-45.stl' | relative_url }}" download>STL</a></figcaption>
  </figure>
  <figure>
    <div class="stl-viewer" data-stl="{{ '/assets/stl/rover/v3/piezas/placa-balero.stl' | relative_url }}" data-color="#E00034"></div>
    <figcaption><strong>Placa del pivote del bogie</strong> (<code>Parte_Balero</code>), 2 por lado, con un 608 cada una · <a href="{{ '/assets/stl/rover/v3/piezas/placa-balero.stl' | relative_url }}" download>STL</a></figcaption>
  </figure>
  <figure>
    <div class="stl-viewer" data-stl="{{ '/assets/stl/rover/v3/piezas/placa-lateral.stl' | relative_url }}" data-color="#94A3B8"></div>
    <figcaption><strong>Placa lateral del chasis</strong> (<code>Placa_Lateral</code>): acrílico de 301 × 103 × 3 mm, barreno de Ø22 del pivote del balancín · <a href="{{ '/assets/stl/rover/v3/piezas/placa-lateral.stl' | relative_url }}" download>STL</a></figcaption>
  </figure>
</div>

### Rin, llanta y molde

<div class="stl-grid">
  <figure>
    <div class="stl-viewer" data-stl="{{ '/assets/stl/rover/rueda/rin-esquina.stl' | relative_url }}" data-color="#1D4ED8"></div>
    <figcaption><strong>Rin de esquina (PLA)</strong> (<code>RIn</code>): barreno en D de 6 mm para la flecha del motor · <a href="{{ '/assets/stl/rover/rueda/rin-esquina.stl' | relative_url }}" download>STL</a></figcaption>
  </figure>
  <figure>
    <div class="stl-viewer" data-stl="{{ '/assets/stl/rover/rueda/rin-centro.stl' | relative_url }}" data-color="#3B82F6"></div>
    <figcaption><strong>Rin del centro (PLA)</strong> (<code>RIn2</code>): barreno de Ø8 para el eje de acero · <a href="{{ '/assets/stl/rover/rueda/rin-centro.stl' | relative_url }}" download>STL</a></figcaption>
  </figure>
  <figure>
    <div class="stl-viewer" data-stl="{{ '/assets/stl/rover/rueda/molde-llanta-v2.stl' | relative_url }}" data-color="#F59E0B"></div>
    <figcaption><strong>Molde (PLA)</strong>: una sola pieza, Ø150 × 60 mm, 72 costillas · <a href="{{ '/assets/stl/rover/rueda/molde-llanta-v2.stl' | relative_url }}" download>STL</a></figcaption>
  </figure>
  <figure>
    <div class="stl-viewer" data-stl="{{ '/assets/stl/rover/rueda/soporte-rueda-centro.stl' | relative_url }}" data-color="#E00034"></div>
    <figcaption><strong>Soporte de la rueda del centro (PLA)</strong> (<code>Parte_RIn</code>): alojamiento de un 608 · <a href="{{ '/assets/stl/rover/rueda/soporte-rueda-centro.stl' | relative_url }}" download>STL</a></figcaption>
  </figure>
</div>

| Pieza | Medidas (de cortar los STL capa por capa) |
|:--|:--|
| **Rin** (2 variantes) | Cilindro de **Ø100 × 50 mm** con un bisel de 2 mm en cada cara que sube a Ø104. Un lado lleva un disco de 25 mm con **6 ventanas** y el barreno central; el otro queda abierto, con boca de Ø80 que se cierra en cono. **Esquinas (4):** barreno en **D de 6.0 × 5.5 mm**. **Centro (2):** barreno de **Ø8 mm** |
| **Molde** | Vaso de **una sola pieza**, Ø150 × 60 mm, con piso de 10 mm. Cavidad de **Ø140 × 50 mm** con **72 costillas** de 3 mm de fondo y 2.9 mm de ancho (una cada 5°). Al centro del piso, un **anillo de Ø80 × 10 mm** con chaflán centra el rin por su boca |
| **Soporte de la rueda del centro** | 24 mm de espesor, **alojamiento pasado de Ø22 mm** para un rodamiento 608 y una oreja a 45° que se une, con la unión tubo–soporte, al extremo inferior del tubo del bogie. ≈20 g de PLA |
| **Llanta que resulta** | **Ø140 × 50 mm**, de 17 a 20 mm de espesor de Ecoflex, con **72 tacos de 3 mm**. **≈345 cm³** y **≈370 g** de Ecoflex por llanta ([volumen a preparar](#volumen-de-ecoflex)) |

**Congruencia:**

- **Rin–molde:** el rin de 50 mm apoyado en el piso queda **al ras** del borde del molde, y el anillo lo centra. El anillo mide **Ø80.0** y la boca del rin **Ø80.0**, **sin holgura**: si no entra, se lija el anillo.
- **Rueda con motor:** la flecha de 6 mm en D del Pololu entra **16 mm** en el disco de 25 mm del rin de esquina, sin holgura (6.0 contra 6.0) y sin prisionero.
- **Rueda del centro:** el 608 va a presión en el soporte (Ø22 contra Ø22), el eje de 8 × 35 mm pasa por el rodamiento y entra en el rin. El alojamiento no tiene tope: el rodamiento se sostiene solo por el ajuste.

{: .warning }
> **Riesgo: la llanta puede girar sobre el rin.** El silicón de platino **no se pega al PLA** y el rin es **liso por fuera**: solo los biseles de 2 mm de las caras sujetan la llanta, y solo de lado. Con el par del motor, la llanta puede patinar sobre el rin. Antes de colar las 6, conviene probar una rueda (prueba P-4b) y, si patina, rayar o ranurar la cara exterior del rin.

### Archivos

| Archivo | Para qué sirve |
|:--------|:---------------|
| [`Rover.stp`]({{ '/assets/rover/mecanica/Rover.stp' | relative_url }}) | **Ensamble completo del equipo** en STEP (Inventor 2027), tal como lo exportó el equipo, sin las correcciones de la sección 2 |
| [Ensamble corregido para el visor]({{ '/assets/stl/rover/v3/ensamble/rover.json' | relative_url }}) | Las piezas del visor de la sección 4, agrupadas por material, en STL y ya en su posición |
| STL de cada pieza | Enlaces de descarga bajo cada visor |

---

## 4) Ensamble del rover

<div class="stl-viewer stl-viewer--tall" data-assembly="{{ '/assets/stl/rover/v3/ensamble/rover.json' | relative_url }}" data-base="{{ '/assets/stl/rover/v3/ensamble/' | relative_url }}"></div>

**Figura 3:** Rover completo, interactivo, con las [correcciones al STEP](#correcciones-al-step). **Separar piezas** abre los dos lados de la suspensión hacia afuera y separa ruedas y llantas. Motores y servos son modelos de referencia.

---

## 5) Planos de fabricación (B08)

- **Plano de conjunto:** [figura 2](#2-arquitectura-y-dimensiones-mecánicas-b05), con las cotas generales.
- **Rin, molde y soporte de la rueda del centro:** cotas en la [tabla de la sección 3](#rin-llanta-y-molde).
- **Cortes de tubo y perfil:** en la [lista de materiales](#7-lista-de-materiales-mecánicos-b06).
- **Piezas impresas:** el STL de cada una está bajo su visor, y la geometría completa en [`Rover.stp`]({{ '/assets/rover/mecanica/Rover.stp' | relative_url }}).

{: .note }
> **Pendiente:** los planos acotados pieza por pieza se sacan de Inventor (dibujo `.idw`) y se agregan aquí. Los planos publicados antes eran de la propuesta anterior y ya no aplican.

---

## 6) Cálculos de verificación

Cálculo de escritorio para saber si el tubo aguanta. No sustituye la prueba P-3.

**Sección del tubo** (Ø18 × Ø16):

| Propiedad | Fórmula | Valor |
|:----------|:--------|------:|
| Área | π/4 · (18² − 16²) | 53.4 mm² |
| Momento de inercia | π/64 · (18⁴ − 16⁴) | 1 936 mm⁴ |
| Módulo de sección | I / 9 | 215.1 mm³ |
| Masa por metro | 53.4 mm² · 2.70 g/cm³ | 144 g |

**Caso de carga:** rover de **12.5 kg** (la masa con la que se dimensionó la tracción; es una **estimación**, el rover real puede pesar menos) repartido en 6 ruedas, con **factor dinámico de 2** por golpes: **F = 12.5 · 9.81 / 6 · 2 = 40.9 N** por rueda.

| Verificación | Resultado | Contra qué |
|:-------------|----------:|:-----------|
| **Brazo trasero del balancín** (el más largo): la carga de la rueda trasera a 174 mm de la raíz del tubo de 125 mm. M = 40.9 N · 174 mm = 7.1 N·m → σ = M / W | **33 MPa** | Fluencia del aluminio: ≈145 MPa en 6063-T5 (factor 4.4), ≈48 MPa recocido (factor 1.45). **Hipótesis:** no se conoce la aleación ni el temple del tubo |
| Brazo delantero del bogie: carga a 106 mm del pivote | **20 MPa** | Mismas referencias |
| Deflexión del brazo trasero: δ = F·L³ / (3·E·I), con E = 69 GPa y L = 174 mm | **0.54 mm** | Despreciable a escala de la rueda |
| Par de bloqueo del motor 30:1 (1.37 N·m, catálogo) sobre el tubo vertical de la esquina | **6.4 MPa** | Mismas referencias |

**Conclusión:** con Ø18 × 1 mm, el tubo trabaja **dos veces más cargado** que el de Ø30 × 1.5 de la propuesta anterior (33 contra 15.6 MPa), pero sigue con margen si es un aluminio templado. Los puntos débiles son las **uniones de PLA** que reciben esos 7 N·m, en particular la unión de 4 vías junto al chasis y la unión a 90° de la esquina trasera. P-3 las prueba.

---

## 7) Lista de materiales mecánicos (B06)

Para el **rover completo**, contada en el STEP (los dos lados). Las masas de las piezas impresas son de la pieza **100 % sólida** en PLA (1.24 g/cm³), es decir, un **techo**: con relleno parcial pesan menos.

### Material y cortes

| Material | Uso | Cantidad |
|:---------|:----|:--|
| Perfil de aluminio 20×20 | Chasis | 4 × 300 mm, 4 × 220 mm y 4 × 140 mm (2.64 m) |
| Acrílico de 3 mm, 301 × 103 mm, con barreno de Ø22 | Placas laterales del chasis | 2 |
| MDF | Tapa del chasis | 1 (**no viene en el STEP**; medidas por documentar) |
| Tubo de aluminio Ø18 × 1 mm | Eslabones y postes de dirección | 4 × 100 mm, 2 × 192 mm, 2 × 125 mm y 4 × 50 mm (1.23 m) |
| Filamento PLA (el que había en la universidad) | Uniones, soportes, rines y molde | ≈2.6 kg de pieza (techo) |
| Ecoflex 00-35 FAST (A + B) | Llantas | **≈2.3 L** de mezcla con 10 % de merma (≈1.15 L de A y ≈1.15 L de B), ≈2.45 kg; ver [volumen de Ecoflex](#volumen-de-ecoflex) |
| Desmoldante (por ejemplo, Ease Release 200) | Molde | 1 |

### Piezas impresas

| Pieza | STL | Cantidad | Masa sólida c/u | Total |
|:------|:----|:--:|--:|--:|
| Soporte de motor, arriba | `soporte-motor-arriba.stl` | 4 | 23.0 g | 92 g |
| Soporte de motor, abajo | `soporte-motor-abajo.stl` | 4 | 22.7 g | 91 g |
| Unión tubo–soporte | `union-tubo-soporte.stl` | 6 | 8.7 g | 52 g |
| Soporte del servo | `soporte-servo.stl` | 4 | 13.5 g | 54 g |
| Unión 45° | `union-45.stl` | 2 | 15.0 g | 30 g |
| Unión 90° | `union-90.stl` | 2 | 16.6 g | 33 g |
| Unión de 4 vías | `union4-45.stl` | 2 | 16.1 g | 32 g |
| Unión de 3 vías | `union3-45.stl` | 4 | 12.2 g | 49 g |
| Placa del pivote del bogie | `placa-balero.stl` | 4 | 5.0 g | 20 g |
| Soporte de la rueda del centro | `soporte-rueda-centro.stl` | 2 | 20.2 g | 40 g |
| Rin de esquina | `rin-esquina.stl` | 4 | 291.2 g | 1 165 g |
| Rin del centro | `rin-centro.stl` | 2 | 290.5 g | 581 g |
| Molde de llanta | `molde-llanta-v2.stl` | 1 | 402.4 g | 402 g |

### Componentes

| Componente | Uso | Cantidad |
|:-----------|:----|:--:|
| Rodamiento 608 (8 × 22 × 7 mm) | Pivote del bogie (2 por lado) y rueda del centro (1 por lado) | 6 |
| Eje de acero Ø8 × 50 mm, maquinado | Pivote del bogie | 2 |
| Eje de acero Ø8 × 35 mm, maquinado | Rueda del centro | 2 |
| Perno Ø4 × 34 mm (`Barilla4mm`) | Une las placas del pivote del bogie al tubo de 50 mm del balancín (barrenos 4 y 5 de las placas) | 4 |
| Motor Pololu 37D 30:1 con encoder | Ruedas de esquina | 4 |
| Servo de dirección | Esquinas | 4 |
| Tornillería y esquineros del perfil | Chasis y uniones | **No vienen en el STEP**; por documentar |

{: .note }
> **Pivote balancín–chasis:** según el equipo, **cada balancín gira** respecto al chasis en el barreno de Ø22 de la placa lateral, y **no hay barra diferencial** entre los dos balancines. Ver el riesgo en [Integración]({{ '/05-integracion-conclusiones/' | relative_url }}#1-integración-física-b25).

### Presupuesto de masa

| Grupo | Masa |
|:------|-----:|
| Perfil 20×20 del chasis | 1.29 kg |
| Placas laterales de acrílico | 0.21 kg |
| Tapa de MDF | Por pesar (no viene en el STEP) |
| Tubos de aluminio | 0.18 kg |
| Piezas impresas de la suspensión (techo) | 0.49 kg |
| Rines (techo) | 1.75 kg |
| Llantas de Ecoflex | 2.22 kg |
| Ejes y pernos de acero | 0.08 kg |
| **Estructura, sin tapa, motores, servos, electrónica ni batería** | **≈6.2 kg** |

Contra el objetivo de **<12 kg** del rover completo (métrica 12, valor ideal): las ruedas son **más de la mitad** de la estructura, ≈660 g cada una. Si el presupuesto no cierra, lo primero es imprimir los rines con menos relleno y adelgazar la banda de la llanta.

---

## 8) Fabricación (B09)

### Impresión en PLA

Se imprimió en **PLA** porque era el filamento disponible en la universidad (el diseño original era para PETG).

| Parámetro | Valor | Por qué |
|:----------|:------|:--------|
| Boquilla / cama | 200–215 °C / 55–65 °C | Rango típico del PLA; ajustar a la ficha del carrete |
| Ventilador de capa | 50–100 % | El PLA lo necesita para los voladizos; si las uniones se abren entre capas, se baja |
| Altura de capa | 0.2 mm | |
| Perímetros | **4** (1.6 mm con boquilla de 0.4) | Las paredes alrededor del tubo quedan casi sólidas |
| Relleno | 40 % giroide | |
| Superficie de cama | PEI liso o texturizado, o cinta azul | El PLA se despega fácil del PEI cuando la cama se enfría |

### Corte de tubo y perfil

Los tramos se cortan a escuadra y se les quita la rebaba por dentro y por fuera (por dentro pasan cables). Cortes en la [lista de materiales](#material-y-cortes).

### Volumen de Ecoflex

El volumen de una llanta es el hueco entre la pared con costillas del molde y el rin: área anular de **6 928 mm²** (Ø140 con costillas, menos el rin de Ø100) por **50 mm** de alto, menos los biseles del rin (≈1 cm³).

| | Por llanta | 6 llantas | 6 llantas + 10 % de merma |
|:--|--:|--:|--:|
| **Volumen de mezcla** | **≈345 cm³** | **≈2.07 L** | **≈2.3 L** |
| Parte A (1:1 por volumen) | ≈173 cm³ | ≈1.04 L | **≈1.15 L** |
| Parte B (1:1 por volumen) | ≈173 cm³ | ≈1.04 L | **≈1.15 L** |
| Masa (densidad 1.07 g/cm³, según la [ficha de Smooth-On](https://www.smooth-on.com/products/ecoflex-00-35/)) | ≈370 g | ≈2.22 kg | ≈2.45 kg |

La merma de 10 % cubre lo que se queda en el vaso y en el palito de mezclar. Con el curado rápido conviene **mezclar una llanta a la vez** (≈175 cm³ de A y ≈175 cm³ de B), no todo junto: la mezcla se gelifica antes de alcanzar a verter varias.

### Colado de las llantas (Ecoflex 00-35 FAST)

1. **Preparar el molde.** Aplicar desmoldante en la pared con costillas y en el piso. **No** aplicarlo en el rin: ahí se busca agarre.
2. **Armar.** Meter el rin con la boca de Ø80 hacia abajo sobre el anillo central, hasta que apoye en el piso. Su cara superior queda al ras del borde del molde. Si el anillo no entra (no tiene holgura), lijarlo.
3. **Mezclar una llanta a la vez:** ≈175 cm³ de A y ≈175 cm³ de B (1:1 por volumen), **90 s** raspando paredes y fondo del vaso. No da tiempo de desgasificar al vacío.
4. **Verter de inmediato** en un hilo delgado desde un solo punto del anillo entre el rin y la pared, para que el aire salga por delante del silicón, hasta el borde. Son ≈345 cm³ por llanta. El tiempo de trabajo es de **≈2.5 min** a 23 °C, y menos si hace calor.
5. **Curar** sin mover el molde: **≈5 min** a temperatura ambiente, según la [ficha de Smooth-On](https://www.smooth-on.com/products/ecoflex-00-35/). No curar por debajo de 18 °C.
6. **Desmoldar** jalando el rin hacia arriba: el molde es de una pieza, y el Ecoflex estira lo suficiente para salir de las 72 costillas. Recortar la rebaba del borde.

{: .note }
> **Inhibición del curado.** Los silicones de platino pueden **no curar** al contacto con azufre, estaño, látex y algunos plásticos. Antes de colar la primera llanta, se hace una **prueba de 10 g** sobre un recorte impreso con el mismo PLA (prueba P-6). Tampoco se usan guantes de látex: nitrilo.

### Ejes de acero

Se maquinaron en el **torno del taller de mecánica** a partir de una barra de acero de **Ø10 mm**: cilindrado de Ø10 a **Ø8 mm** y corte a medida.

| Eje | Cantidad | Largo | Dónde va |
|:--|:--:|:--|:--|
| Corto | 2 | 35 mm | **Rueda del centro**: pasa por el 608 del [soporte de la rueda del centro](#rin-llanta-y-molde) y entra en el rin |
| Largo | 2 | 50 mm | **Pivote del bogie**: cruza el tubo de 192 mm y los 608 de las dos placas del pivote |

{: .note }
> Los ejes **solo se colocan**: no llevan tuerca, anillo de retención ni prisionero, porque el proyecto se movió a un **prototipo** y no a un producto final. Los mantiene en su lugar el ajuste con los rodamientos y las piezas que los rodean. **Riesgo:** con la vibración pueden desplazarse; se revisa en la prueba P-9. En el STEP el eje del pivote mide 37 mm, justo el ancho de las dos placas; el de 50 mm sobresale unos 13 mm.

### Registro de fabricación por pieza

Cada pieza se anota aquí al fabricarse: fecha, carrete o lote, tiempo real, masa real y defectos.

| Pieza | Cantidad | Material | Estado |
|:------|:--:|:---------|:-------|
| Soportes de motor (arriba y abajo), uniones tubo–soporte y soportes de servo | 4 + 4 + 6 + 4 | PLA | **Impreso** |
| Uniones 45°, 90°, de 4 vías y de 3 vías | 2 + 2 + 2 + 4 | PLA | **Impreso** |
| Placas del pivote del bogie | 4 | PLA | **Impreso** |
| Soporte de la rueda del centro | 2 | PLA | **Impreso** y montado |
| Rin de esquina y del centro | 4 + 2 | PLA | **Impreso** |
| Molde | 1 | PLA | **Impreso** |
| Tubos de aluminio Ø18 × 1 | 12 tramos | Aluminio | **Cortados**; el de 192 mm, con barreno de Ø8 a la mitad para el eje del pivote |
| Ejes de acero Ø8 | 2 × 35 mm, 2 × 50 mm | Acero, barra de Ø10 | **Maquinados** (torno del taller) |
| Llantas | 6 | Ecoflex 00-35 FAST | **Por colar** (después de P-6) |
| Chasis de perfil 20×20, placas laterales y tapa | 12 + 2 + 1 | Aluminio, acrílico y MDF | Por documentar |

---

## 9) Secuencia de ensamblaje (B10)

Orden propuesto a partir del STEP, para un lado; el otro es el espejo. Se ajusta con el armado real.

1. **Chasis.** Armar el marco con los 12 perfiles 20×20 y fijar las 2 placas laterales de acrílico. La tapa de MDF va al final, después de la electrónica.
2. **Ruedas.** Colar la llanta sobre cada rin (sección 8) y dejar curar.
3. **Módulos de esquina (2 por lado).** Montar el motor entre el soporte de abajo y el de arriba; fijar la unión tubo–soporte y el tubo vertical de 100 mm; arriba, el soporte del servo con su servo. Meter el rin de esquina en la flecha en D.
4. **Rueda del centro.** Prensar el 608 en su soporte, unir el soporte al extremo del tubo de 192 mm con una unión tubo–soporte, pasar el eje de 35 mm y montar el rin del centro.
5. **Bogie.** El tubo de 192 mm lleva un barreno de Ø8 a la mitad para el eje. Prensar un 608 en cada placa del pivote; pasar el eje de 50 mm por las placas y por el tubo. Unir el extremo superior del tubo al módulo delantero con la unión 45°.
6. **Balancín.** Unión de 4 vías con el tubo lateral de 50 mm (hacia la placa lateral), el tubo de 125 mm y la unión 90° hacia el módulo trasero; el tubo de 50 mm a 45° con las uniones de 3 vías. Girar las placas del pivote hasta que sus **barrenos 4 y 5** (a 46 y 53 mm del eje) queden sobre el tubo de 50 mm, y pasar los 2 pernos de Ø4 por placas y tubo.
7. **Unir el balancín al chasis** por el barreno de Ø22 de la placa lateral, de modo que gire libre. Sin barra diferencial, los dos balancines giran de forma independiente.
8. **Cables** de motor y encoder por dentro de los tubos hasta el chasis.

---

## 10) Versión ensamblada (B11)

Por ahora existe **solo el ensamble virtual** (figuras 1 a 3). **Las fotos del armado se agregan aquí cuando el equipo las tenga:**

- Foto de un lado completo, de frente y de perfil.
- Foto de un módulo de esquina y del pivote del bogie con sus rodamientos.
- Masa real del rover, para compararla con el presupuesto de masa de la sección 7.

---

## 11) Pruebas mecánicas (B12)

Cada prueba está ligada a una métrica de las [especificaciones]({{ '/01-especificaciones/' | relative_url }}) y tiene un criterio de aceptación fijado **antes** de hacerla.

| # | Prueba | Procedimiento | Criterio de aceptación | Métrica |
|:-:|:-------|:--------------|:-----------------------|:--:|
| P-1 | Ajuste tubo–unión | Meter cada tramo de tubo en su unión impresa | Entra con presión de la mano, sin juego radial perceptible | — |
| P-2 | Extracción del tubo | Colgar peso del tubo con la unión fija | ≥20 kg sin deslizamiento ni fisuras | — |
| P-3 | Flexión del brazo trasero | Balancín apoyado en el chasis, 4.2 kg (≈41 N) en la esquina trasera | Deflexión ≤2 mm, sin fisuras en la unión de 4 vías ni en la de 90° | 13, 14 |
| P-4 | Par en el soporte del motor | Rueda bloqueada, motor a par de bloqueo durante 3 s | El motor no gira dentro de sus soportes | 19 |
| P-4b | Llanta contra rin | Rueda colada con el motor bloqueado; aplicar el par a mano con una llave en la flecha | La llanta no gira sobre el rin | 18 |
| P-5 | Tacos de Ecoflex | Rueda cargada con 2.1 kg rodando sobre arena | Los tacos no se doblan por completo; la rueda avanza sin patinar en 30° | 13, 24, 25 |
| P-6 | Curado sobre PLA | 10 g de Ecoflex sobre recorte de PLA | Cura completo, sin zona pegajosa | — |
| P-7 | Obstáculo | Un lado de la suspensión cruza un escalón de 8 cm | Las 3 ruedas siguen en contacto con el suelo | 15 |
| P-8 | Pendiente y vuelco | Rover completo en rampa de 30° y luego inclinación lateral | Sube sin patinar; no vuelca antes de 40° | 13, 14 |
| P-9 | Ejes sin retención | Marcar la posición de los 4 ejes de acero, recorrer 5 m de terreno emulado y cruzar el escalón de P-7 | Ningún eje se desplaza más de 2 mm; si se mueve, se agrega un anillo de retención o un prisionero | 15 |
| P-10 | Dirección | Girar cada esquina con su servo de tope a tope, con la rueda apoyada | El módulo gira sin rozar con el chasis ni con la llanta vecina | — |

---

## Navegación

[← Diagramas a bloques]({{ '/02-diagramas-a-bloques/' | relative_url }}) · [Electrónica y software →]({{ '/04-electronica-software/' | relative_url }})
