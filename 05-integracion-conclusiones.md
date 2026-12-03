---
layout: default
title: Integración y conclusiones
nav_order: 7
permalink: /05-integracion-conclusiones/
---

# Integración y conclusiones

Cómo se juntan mecánica, electrónica y software, cómo se prueba el rover completo, y qué se concluye del diseño final.

Contenido:
- [1) Integración física (B25)](#1-integración-física-b25)
- [2) Integración entre electrónica y software (B26)](#2-integración-entre-electrónica-y-software-b26)
- [3) Pruebas de los modos de operación (B27)](#3-pruebas-de-los-modos-de-operación-b27)
- [4) Prueba funcional completa (B28)](#4-prueba-funcional-completa-b28)
- [5) Comparación de versiones (B29)](#5-comparación-de-versiones-b29)
- [6) Conclusiones técnicas (B30)](#6-conclusiones-técnicas-b30)
- [7) Evidencias y archivos (B31)](#7-evidencias-y-archivos-b31)

---

## 1) Integración física (B25)

| Interfaz | Cómo se resuelve |
|:---------|:-----------------|
| Balancín ↔ chasis | Cada balancín **gira** en el barreno de Ø22 de su placa lateral de acrílico, a 227 mm del suelo, a través del tubo lateral de 50 mm. **No hay barra diferencial.** Sin ella, nada fija el cabeceo del chasis: cuelga de los dos pivotes y se inclina por su propio peso, por las aceleraciones y por la reacción del par de los motores. Es estable solo si su centro de masa queda **debajo** de los pivotes (hipótesis: depende de dónde vaya la batería). El STEP no dibuja ni eje ni rodamiento en este punto |
| Bogie ↔ balancín | Eje de acero Ø8 × 50 mm que cruza el tubo de 192 mm y los rodamientos 608 de las dos placas del pivote; las placas se unen al tubo de 50 mm del balancín con 2 pernos de Ø4, por los barrenos 4 y 5 |
| Motor ↔ suspensión | Soportes de motor (arriba y abajo) unidos al tubo vertical de 100 mm de cada esquina |
| Motor ↔ rueda | La flecha de 6 mm en D entra directo en el barreno en D del rin de esquina (16 mm de 25), sin prisionero |
| Rueda del centro ↔ suspensión | Sin motor: un **rodamiento 608** va a presión en un soporte impreso (Ø22 mm) unido al extremo del tubo del bogie, y la rueda gira con él sobre un **eje de acero Ø8 × 35 mm** ([Mecánica, sección 8]({{ '/03-mecanica-materiales/' | relative_url }}#ejes-de-acero)) |
| Servos de dirección ↔ suspensión | Servo en su soporte, arriba de cada esquina; gira el tubo vertical de 100 mm con el módulo del motor |
| Cables de motor ↔ chasis | **Propuesta:** por dentro de los tubos de Ø18 × 1 (Ø16 libre) hasta el chasis. En las esquinas, el tubo vertical gira con la dirección: el cable necesita un bucle flojo para no torcerse. Se confirma con el armado |
| Batería ↔ chasis | **Propuesta:** dentro del marco de perfil 20×20, al centro y **lo más abajo posible**, para no cargar más un lado que otro y bajar el centro de masa por debajo de los pivotes del balancín (no hay barra diferencial) |

---

## 2) Integración entre electrónica y software (B26)

El orden de integración va **de abajo hacia arriba**, para que cada paso tenga una sola cosa nueva que pueda fallar:

1. Una ESP32 en su tarjeta con sus actuadores, comandada por USB desde una PC.
2. La Pi comandando una ESP32 por UART (pruebas [E-3 y E-4]({{ '/04-electronica-software/' | relative_url }}#4-pruebas-por-bloques-b18)).
3. La Pi con las dos ESP32 a la vez (tracción por UART2 y servos por UART4).
4. La estación comandando a la Pi por Wi-Fi (sin video: no hay cámara).

---

## 3) Pruebas de los modos de operación (B27)

| Modo | Prueba | Criterio de aceptación | Métrica |
|:-----|:-------|:-----------------------|:--:|
| Traslado | Recorrido de 5 m en terreno emulado | ≥0.30 m/s | 17 |
| Pendiente | Rampa de 30° con carga completa | Sube sin patinar | 13 |
| Obstáculo | Escalón de 8 cm | Lo libra sin perder contacto de las 6 ruedas | 15 |
| Recolección | Aproximar, tomar y guardar una roca. **Fuera de alcance: sin brazo** | ≤45 s por roca | 66 |
| Tablero | 2 interruptores + 2 botones. **Fuera de alcance: sin brazo** | ≤300 s | 68 |
| Paro | Desconectar el enlace Wi-Fi o UART durante traslado (**no hay paro de emergencia**: se prueba el failsafe) | Se detiene en <500 ms | 6 |

---

## 4) Prueba funcional completa (B28)

Con el alcance actual (sin brazo), la prueba completa es la parte de **navegación** de la misión, con el operador mirando el rover directamente (no hay cámara), dentro de los **≤600 s** de la métrica 67. Recolección, almacenamiento, descarga y tablero quedan fuera. Se registran la corriente y el voltaje de toda la misión (con instrumento externo, porque no hay sensores). Se documenta con video y con la hoja de tiempos por etapa.

---

## 5) Comparación de versiones (B29)

La mecánica pasó por dos versiones. La **versión 1** fue una propuesta generada con un modelo paramétrico (scripts `tools/r1` a `tools/r4` del repositorio); la **versión final** es la que el equipo modeló en Inventor y se está armando ([Mecánica y materiales]({{ '/03-mecanica-materiales/' | relative_url }})).

| Aspecto | Versión 1 (modelo paramétrico) | Versión final (STEP de Inventor) |
|:--------|:-------------------------------|:---------------------------------|
| Eslabones | Tubo Al 6063 **Ø30 × 1.5 mm**, tramos de 300, 115 y 150 mm | Tubo de aluminio **Ø18 × 1 mm**, tramos de 192, 125, 100 y 50 mm |
| Esfuerzo en el tubo (caso de carga de 40.9 N) | 15.6 MPa | **33 MPa** |
| Uniones | Pivotes, terminales de eje y de motor con casquillo de Ø30.4 y tornillo M4 | Uniones a 45° y 90°, de 3 y 4 vías, soportes de motor y de servo |
| Cuerpo | Sin medidas; marco de tubo con codos impresos | Chasis de perfil 20×20 de 340 × 260 × 143 mm, placas laterales de acrílico y tapa de MDF |
| Dirección | No resuelta: terminales de motor fijos | **Módulo de esquina con servo** en las 4 esquinas |
| Rueda | Ø152 mm, rin con 16 costillas, molde de 2 mitades, 16 tacos de 8 mm | Ø140 mm, rin liso, molde de una pieza, 72 tacos de 3 mm |
| Unión rueda–motor | Prisionero M3 en flecha de 6 mm en D | Barreno en D en el rin, sin prisionero |

La versión 1 queda en el historial del repositorio: [STL](https://github.com/sebastiux/portafolio-just-the-docs/tree/main/assets/stl/rover/uniones), [planos y renders](https://github.com/sebastiux/portafolio-just-the-docs/tree/main/assets/img/rover/mecanica) y [scripts](https://github.com/sebastiux/portafolio-just-the-docs/tree/main/tools).

Llantas: **Ecoflex 00-35 FAST** (el que se usa, por su curado rápido) contra **Ecoflex 00-50 o Dragon Skin 10**, con el mismo molde. Se decide con la prueba [P-5]({{ '/03-mecanica-materiales/' | relative_url }}#11-pruebas-mecánicas-b12).

---

## 6) Conclusiones técnicas (B30)

1. **El tubo de Ø18 × 1 mm aguanta, con menos margen que el de la versión 1.** Con la carga de diseño trabaja a 33 MPa: factor de 4.4 si es aluminio templado y de 1.45 si es recocido (no se conoce el temple).
2. **Los puntos débiles son las uniones de PLA y los soportes del motor.** La unión de 4 vías y la de 90° reciben los 7 N·m del brazo trasero del balancín, y el PLA se ablanda con el calor y es frágil al impacto; los soportes del motor tienen que resistir el par de bloqueo sin que el motor gire dentro de ellos, y es lo primero que hay que probar (P-4).
3. **Las ruedas son la parte más pesada:** con el rin y el molde nuevos, ≈660 g cada una y ≈4 kg las seis. Es lo primero a aligerar si el presupuesto de masa no cierra.
4. **El Ecoflex 00-35 FAST puede ser blando** para tacos de 3 mm. El molde y el procedimiento sirven igual para un silicón más duro, así que el cambio es barato.
5. **La dirección ya está diseñada:** cada esquina es un módulo con servo, soportes de motor y tubo vertical. Falta probar que gire de tope a tope sin rozar (prueba P-10).
6. **El alcance se redujo:** sin brazo y con 4 ruedas motrices de 6. La misión queda en navegación a la vista del operador (sin cámara); con las ruedas del centro sin motor, la prueba de obstáculo de 8 cm es la que más riesgo tiene.
7. **La tracción no da para 30°.** Con el motor 30:1 y el L298N, la pendiente máxima estimada es de ~12.5° ([Electrónica, sección 10]({{ '/04-electronica-software/' | relative_url }}#10-motor-301-contra-las-métricas-de-tracción)). Es el riesgo principal de la misión que queda.
8. **Sin fusible ni paro de emergencia,** la seguridad depende del cableado y de un firmware que falta escribir.
9. **El STEP tenía piezas movidas:** el balancín del lado 2 corrido 16.8 mm, 3 módulos de esquina con interferencias y las placas del pivote del bogie desalineadas, con sus pernos fuera del tubo de 50 mm. En el sitio se corrigieron armando el lado 2 como espejo del lado 1 y girando las placas del pivote ([Mecánica, sección 2]({{ '/03-mecanica-materiales/' | relative_url }}#correcciones-al-step)); conviene corregirlo también en Inventor.

### Problemas encontrados y mejoras a futuro

| # | Problema | Consecuencia | Mejora a futuro |
|:-:|:--|:--|:--|
| 1 | **Las piezas impresas se hicieron en PLA**, no en PETG, porque era el filamento disponible en la universidad | El PLA se ablanda a 55–60 °C (el PETG, a ~80 °C), es frágil al impacto y aguanta peor los rodamientos a presión. Uniones, soportes de motor y rines pueden rajarse o deformarse junto a un motor caliente o al sol | Reimprimir en **PETG** las piezas que más trabajan: uniones, soportes de motor y rines. Mientras tanto, revisar grietas después de cada prueba |
| 2 | **Se quitó el brazo** por restricciones de tiempo | Recolección, almacenamiento y tablero (necesidades 5, 6 y 7) quedan sin cubrir | Retomar el brazo con servos que den el par de las métricas 33–36; la tarjeta de servos ya tiene 4 salidas libres (J35–J38) |
| 3 | **Ruedas del centro sin motor** (4 motrices de 6) | Menos empuje al subir escalones | Motorizar las 6: la tarjeta ya tiene la borna y los encoders del L298N #2 |
| 4 | **Motor 30:1 con L298N** | Pendiente máxima estimada de ~12.5° contra 30° | Motor con reducción del orden de 165:1 y driver de ≥5 A por canal |
| 5 | **Sin fusible, paro de emergencia ni interruptor** | Un corto en la batería no tiene protección; el paro depende del software | Fusible en el positivo de la batería, interruptor principal y paro que corte los actuadores |
| 6 | **Sin cámara ni sensores** | El operador conduce a la vista; las métricas de video y de sensores no se cumplen | Cámara en la Pi y, al menos, medición de corriente |
| 7 | **El firmware falta escribirlo** | No se pueden correr las pruebas eléctricas E-3 a E-7 | Escribir primero el failsafe y el enlace UART |
| 8 | **Ejes de acero sin retención** (prototipo) | Pueden desplazarse con la vibración | Anillos de retención o prisioneros si la prueba P-9 muestra movimiento |
| 9 | **Rin nuevo liso por fuera** y tacos de 3 mm | El Ecoflex no se pega al PLA: la llanta puede girar sobre el rin. Los tacos de 3 mm no cumplen la métrica 24 (≥6 mm) | Ranurar el rin o agregarle costillas; costillas más profundas en el molde |
| 10 | **Sin barra diferencial**: los balancines giran libres respecto al chasis | El chasis puede cabecear al arrancar, frenar o subir. Además, el pivote es un tubo de aluminio girando en un barreno de acrílico de 3 mm, que se desgasta | Barra diferencial entre los dos balancines (o un tope que limite el cabeceo); rodamiento 608 en el pivote. Mientras tanto, batería lo más abajo posible para bajar el centro de masa |

---

## 7) Evidencias y archivos (B31)

| Evidencia | Dónde está |
|:----------|:-----------|
| Requisitos y métricas | [Características técnicas y necesidades]({{ '/01-especificaciones/' | relative_url }}) |
| Diagramas de bloques | [Diagramas a bloques]({{ '/02-diagramas-a-bloques/' | relative_url }}) |
| Boceto de concepto | [Inicio, figura 1]({{ '/' | relative_url }}#bocetos-y-alternativas-b02--b03) |
| Render y plano de conjunto | [Mecánica y materiales, sección 2]({{ '/03-mecanica-materiales/' | relative_url }}#2-arquitectura-y-dimensiones-mecánicas-b05) |
| STL de cada pieza | [Mecánica y materiales, sección 3]({{ '/03-mecanica-materiales/' | relative_url }}#3-piezas-b07) |
| Ensamble completo del equipo (STEP) | [`Rover.stp`]({{ '/assets/rover/mecanica/Rover.stp' | relative_url }}) |
| Ensamble 3D del rover | [Mecánica, sección 4]({{ '/03-mecanica-materiales/' | relative_url }}#4-ensamble-del-rover) |
| Planos | [Mecánica y materiales, sección 5]({{ '/03-mecanica-materiales/' | relative_url }}#5-planos-de-fabricación-b08) |
| Lista de materiales | [Mecánica]({{ '/03-mecanica-materiales/' | relative_url }}#7-lista-de-materiales-mecánicos-b06) · [Electrónica]({{ '/04-electronica-software/' | relative_url }}#2-lista-de-materiales-electrónicos-b14) |
| Esquemáticos, PCB, Gerbers y BOM de las tarjetas de tracción y servos | [Electrónica y software, sección 3]({{ '/04-electronica-software/' | relative_url }}#3-esquemático-tarjeta-y-montaje-b15b17) |
| Versión 1 de la mecánica (modelo paramétrico) | [Comparación de versiones](#5-comparación-de-versiones-b29) |

---

## Navegación

[← Armado y puesta en marcha]({{ '/06-armado-puesta-en-marcha/' | relative_url }}) · [Proyecto y equipo]({{ '/' | relative_url }})
