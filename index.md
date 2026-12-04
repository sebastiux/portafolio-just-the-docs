---
layout: default
title: Proyecto y equipo
nav_order: 1
---

# Rover Lunar

**Equipo de Integración Mecatrónica Otoño 2026**  
**Integrantes:** Juan Pablo Martha, Carlos Sebastián Ortega, Santiago Alejandro Velázquez

Contenido:
- [1. Proyecto y equipo](#descripción-del-proyecto-b01) (esta página): problema, misión, arquitectura y mapa de la documentación
- [2. Características técnicas y necesidades]({{ '/01-especificaciones/' | relative_url }}): necesidades, métricas y supuestos
- [3. Diagramas a bloques (mecánico y eléctrico/electrónico)]({{ '/02-diagramas-a-bloques/' | relative_url }})
- [4. Mecánica y materiales]({{ '/03-mecanica-materiales/' | relative_url }}): chasis de perfil 20×20, suspensión de tubo de aluminio, piezas impresas en PLA, llantas de Ecoflex, ensamble 3D, BOM y pruebas
- [5. Electrónica y software]({{ '/04-electronica-software/' | relative_url }})
- [6. Integración y conclusiones]({{ '/05-integracion-conclusiones/' | relative_url }})

> Estado: **prototipo en armado**. Las piezas ya están fabricadas, salvo las llantas; faltan el firmware y las pruebas. Los valores marcados con **(H)** son hipótesis de ingeniería, no datos del reglamento, y requieren validación por prototipo.

---

## Descripción del proyecto (B01)

Como proyecto de la clase de **Integración Mecatrónica Otoño 2026**, el equipo manufacturará un rover lunar teledirigido capaz de completar la misión propuesta: recorrer un terreno lunar emulado, recolectar muestras (rocas), almacenarlas a bordo, depositarlas en un contenedor y accionar un tablero de interruptores y botones, todo dentro del tiempo de misión.

La operación es **completamente remota**: no hay navegación autónoma. Un operador controla el rover desde un **celular** (o una laptop), conectado al **Wi-Fi que crea el propio rover**. El plan original era una laptop con control de Xbox. En esta versión **no hay cámara**: el operador conduce mirando el rover directamente. Por eso los sensores del rover se especifican por su valor para el operador (latencia, cuadros por segundo, canales visibles) y no por desempeño autónomo.

### Misión que debe cumplir

| Etapa | Qué debe hacer el rover | Referencia |
|:------|:------------------------|:-----------|
| Navegación | Atravesar valles, surcos y pendientes de ±30° sin volcar ni atascarse. | Necesidad 4 |
| Recolección | Sujetar rocas de tamaño y color variables sin dañarlas ni soltarlas. **Fuera del alcance de esta versión: se quitó el brazo.** | Necesidad 5 |
| Almacenamiento | Alojar a bordo todas las muestras (se asumen 10) y depositarlas dentro del contenedor. **Fuera del alcance de esta versión.** | Necesidad 6 |
| Tablero | Accionar 2 interruptores y 2 botones en un rango vertical de 0 a 1 m con el brazo. **Fuera del alcance de esta versión.** | Necesidad 7 |
| Registro | Registrar y georreferenciar rocas y relieves durante la misión. | Necesidad 9 |
| Tiempo | Completar la misión en 10 min (+5 min de mantenimiento guiado). | Necesidad 8 |

### Arquitectura general (B04)

El rover se organiza en cuatro subsistemas, según el [diagrama eléctrico v3]({{ '/02-diagramas-a-bloques/' | relative_url }}). El brazo se quitó por restricciones de tiempo. La mecánica de la suspensión está en [Mecánica y materiales]({{ '/03-mecanica-materiales/' | relative_url }}).

| Subsistema | Función | Componentes principales |
|:-----------|:--------|:------------------------|
| **Control** | Recibe los comandos del operador y los reparte a las 2 ESP32. | ESP32-A como maestra (crea la red Wi-Fi y manda por UART a la ESP32-B). Sin Raspberry desde el 4-dic-2026. Sin cámara |
| **Velocidad (tracción)** | Mueve el rover en el terreno. | ESP32-A en la tarjeta de tracción, 2 L298N, 4 motores Pololu 37D 30:1 de 12 V con encoder en las ruedas de esquina (las 2 del centro sin motor), suspensión balancín-bogie |
| **Dirección** | Orienta las ruedas de esquina. | ESP32-B en la tarjeta de servos, 4 servos de 6 V |
| **Alimentación** | Energiza todo el sistema con lógica separada de potencia. | LiPo 3S 5000 mAh sin fusible, VBAT directo a los L298N, BEC de 6 V para servos y step-down de 5 V para la lógica |

### Alcance y supuestos

- Proyecto **100 % teledirigido** (control desde el celular + enlace Wi-Fi directo a la ESP32 de tracción).
- **Prototipo, no producto final:** varias uniones van sin retención ni protecciones (por ejemplo, los ejes de acero solo se colocan). Lo que no se cierra en esta versión queda marcado como pendiente o riesgo en cada página.
- **Alcance reducido (2-dic-2026):** sin brazo y con 4 ruedas motrices de 6. La entrega cubre la navegación a la vista del operador, sin cámara, sensores, fusible ni paro de emergencia; recolección, almacenamiento y tablero (necesidades 5, 6 y 7) quedan fuera.
- Se asume una envolvente de **100 cm por lado** y **10 rocas** por misión, según el análisis del reglamento (ver [supuestos]({{ '/01-especificaciones/' | relative_url }}#4-supuestos-y-contradicciones-detectadas-en-el-reglamento)).
- Faltan por definir con los asesores: presupuesto techo, costo objetivo por subsistema, proveedores y método de verificación de cada métrica.

### Bocetos y alternativas (B02 · B03)

[![Boceto de concepto del rover]({{ '/assets/img/rover/mecanica/boceto-rover.png' | relative_url }})]({{ '/assets/img/rover/mecanica/boceto-rover.png' | relative_url }})
**Figura 1:** Boceto de concepto inicial (versión 1 de la mecánica). El diseño final, con chasis de perfil 20×20, tubo de aluminio Ø18 y dirección en las 4 esquinas, está en [Mecánica y materiales]({{ '/03-mecanica-materiales/' | relative_url }}#2-arquitectura-y-dimensiones-mecánicas-b05).

La comparación de alternativas de materiales (eslabones, uniones y llantas), con su matriz de decisión, está en [Mecánica y materiales]({{ '/03-mecanica-materiales/' | relative_url }}#1-por-qué-estos-materiales-b03).

---

## Mapa de la documentación

Dónde se documenta cada criterio de la evaluación.

| Criterio | Dónde |
|:---------|:------|
| B01 Problema, objetivos y requisitos | [Esta página](#descripción-del-proyecto-b01) · [Necesidades y métricas]({{ '/01-especificaciones/' | relative_url }}) |
| B02 Bocetos · B03 Alternativas | [Esta página](#bocetos-y-alternativas-b02--b03) · [Matriz de materiales]({{ '/03-mecanica-materiales/' | relative_url }}#1-por-qué-estos-materiales-b03) |
| B04 Arquitectura general | [Esta página](#arquitectura-general-b04) · [Diagramas a bloques]({{ '/02-diagramas-a-bloques/' | relative_url }}) |
| B05–B12 Mecánica: dimensiones, BOM, archivos, planos, fabricación, ensamble y pruebas | [Mecánica y materiales]({{ '/03-mecanica-materiales/' | relative_url }}) |
| B13–B24 Electrónica y software | [Diagrama eléctrico]({{ '/02-diagramas-a-bloques/' | relative_url }}) · [Electrónica y software]({{ '/04-electronica-software/' | relative_url }}) |
| B25–B31 Integración, pruebas, comparación, conclusiones y evidencias | [Integración y conclusiones]({{ '/05-integracion-conclusiones/' | relative_url }}) |

---

## Siguiente sección

[Características técnicas y necesidades]({{ '/01-especificaciones/' | relative_url }})
