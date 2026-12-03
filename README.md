# Portafolio: Rover Lunar

Documentación del **Rover Lunar** del equipo de la clase de **Integración Mecatrónica, Otoño 2026**, publicada con [Just the Docs](https://just-the-docs.com/) (Jekyll) en GitHub Pages:

**https://sebastiux.github.io/portafolio-just-the-docs/**

## Contenido del sitio

| Página | Archivo | Qué documenta |
|:--|:--|:--|
| Proyecto y equipo | `index.md` | Problema, misión, arquitectura general y mapa de criterios |
| Características técnicas y necesidades | `01-especificaciones.md` | 13 necesidades y 70 métricas |
| Diagramas a bloques | `02-diagramas-a-bloques.md` | Diagrama eléctrico (v1, v2 y v3) y diagrama mecánico |
| Mecánica y materiales | `03-mecanica-materiales.md` | Chasis, suspensión balancín-bogie, ruedas, BOM, fabricación y pruebas, a partir del STEP del equipo |
| Electrónica y software | `04-electronica-software.md` | Tarjetas de tracción y servos (KiCad, rev. 2.2), pinout, BOM, pruebas y software |
| Integración y conclusiones | `05-integracion-conclusiones.md` | Integración, pruebas de misión, versiones, conclusiones, problemas y mejoras |
| Brazos robóticos | `brazos/` | Proyecto aparte del brazo robótico (impresión 3D, corte láser, electrónica) |

## Dónde están los archivos

| Qué | Dónde |
|:--|:--|
| Imágenes | `assets/img/` |
| STL de piezas y ensambles para los visores 3D | `assets/stl/` |
| Ensamble del rover en STEP | `assets/rover/mecanica/Rover.stp` |
| Proyectos KiCad, Gerbers y BOM de las tarjetas | `assets/rover/electronica/` |
| Visor 3D (three.js) | `assets/js/stl-viewer.js` |
| Estilos | `assets/css/custom.css` |
| Scripts de la versión 1 de la mecánica (modelo paramétrico) | `tools/` |

## Publicar cambios

1. Editar los `*.md` o los archivos de `assets/` y subir el cambio a `main`.
2. GitHub Pages compila y publica solo: el avance se ve en **Actions → pages build and deployment**.
3. Si no se ven los cambios, recargar el navegador con `Ctrl + F5` (Windows) o `Cmd + Shift + R` (macOS).

La configuración del sitio (URL, `baseurl`, Mermaid, archivos excluidos) está en `_config.yml`.
