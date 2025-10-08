# ESP8266 IO board — KiCad project

> **This repository contains the KiCad sources, assets and exported files for an educational ESP8266 I/O board.**

---

![BOARD](./imgs/pcb-montado-y-soldado.jpg)

## 🇬🇧 English

### Overview

This repository hosts the KiCad project for an **ESP8266 I/O board for education** (board files, symbols/footprints library, 3D models and assets). The design was also shared on PCBWay: [https://www.pcbway.com/project/shareproject/ESP8266\_IO\_board\_for\_education\_88e91d05.html](https://www.pcbway.com/project/shareproject/ESP8266_IO_board_for_education_88e91d05.html)

The goal of the board is to provide a simple, robust development/teaching breakout for ESP8266 modules (NodeMCU/ESP-12 family) including power supply, a selectable USB-UART option, a multi‑color RGB LED, headers for digital and analog signals and prototyping pads.

### Repository structure (important files & folders)

```
/ (root)
├─ docs/                 # layout previews, SVGs and supporting images
├─ imgs/                 # photographs, renders and PCB images used in this README
├─ libs/                 # local KiCad libraries (symbols, footprints, 3D shapes)
├─ esp8266_io.kicad_pro  # KiCad project file
├─ esp8266_io.kicad_sch  # Eeschema schematic
├─ esp8266_io.kicad_pcb  # Pcbnew layout
├─ LICENSE               # Project license
└─ README.md             # ← this file
```

### Quick preview

Thumbnail / zoom:

| ![pcbway_pile](imgs/pila_pcbs_pcbway.jpg) | ![pcbway zoom](imgs/pcb_zoom.jpg)|
|-|-|

Rendered board (KiCad render):


| ![top layout with nodemcu](imgs/render-esp8266_io-con-componentes+nodemcu.png) | ![top layout without nodemcu](imgs/render_esp8266_io-con-compontenes.png)|
|-|-|
|<p style="text-align:center;">top layout + NodeMCU v2.1</p>|<p style="text-align:center;">top layout</p>|

### What you'll find here

- **KiCad project:** schematic (`.kicad_sch`), board (`.kicad_pcb`) and project files.
- **Local libs:** symbol/footprint/3D-shape libraries used by the project in `/libs`.
- **Gerbers:** ready-to-manufacture Gerber files in `/gerbers` (check `esp8266_io-job.gbrjob`).
- **Documentation images:** layout previews and component diagram SVGs in `/docs`.

### How to open & inspect

1. Install KiCad (recommended: KiCad 9 or newer).
2. Open `esp8266_io.kicad_pro` with KiCad's project manager.
3. Inspect schematic in Eeschema and layout in Pcbnew.
4. To view renders open the `.kicad_pcb` in Pcbnew and use 3D viewer (or open `layout.png` in `/docs`).

### License

This project is licensed under **Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)**. See the [LICENSE](LICENSE) file in the repository root for the full terms.

### Credits & links

- PCB shared on PCBWay: [https://www.pcbway.com/project/shareproject/ESP8266\_IO\_board\_for\_education\_88e91d05.html](https://www.pcbway.com/project/shareproject/ESP8266_IO_board_for_education_88e91d05.html)
- KiCad files authored by tute-avalos (Matías S. Ávalos).

### Contributing

If you want to contribute:

- Open an issue describing what you want to change.
- If you propose footprint or schematic changes, include screenshots and explain the motivation.
- Keep library updates in `/libs` (do not change global user library files without a clear reason).

---

## 🇪🇸 Español

### Resumen

Este repositorio contiene el proyecto KiCad de una **placa de E/S con ESP8266 orientada a docencia** (archivos de diseño, librerías locales, modelos 3D y activos). El diseño también se publicó en PCBWay: [https://www.pcbway.com/project/shareproject/ESP8266\_IO\_board\_for\_education\_88e91d05.html](https://www.pcbway.com/project/shareproject/ESP8266_IO_board_for_education_88e91d05.html)

La placa está pensada como un breakout simple y robusto para módulos ESP8266 (NodeMCU / ESP‑12), incluyendo fuente de alimentación, opción USB‑UART, un LED RGB, conectores para señales digitales y analógicas y pads para prototipado.

### Estructura del repositorio (archivos y carpetas importantes)

```
/ (raíz)
├─ docs/                 # vistas, SVGs y imágenes de apoyo
├─ imgs/                 # fotos, renders e imágenes de la PCB usadas en este README
├─ libs/                 # librerías locales de KiCad (símbolos, huellas, 3D)
├─ esp8266_io.kicad_pro  # archivo de proyecto KiCad
├─ esp8266_io.kicad_sch  # esquema Eeschema
├─ esp8266_io.kicad_pcb  # diseño en Pcbnew
├─ LICENSE               # licencia del proyecto
└─ README.md             # ← este archivo
```

### Vista rápida

Zoom:

| ![pcbway_pile](imgs/pila_pcbs_pcbway.jpg) | ![pcbway zoom](imgs/pcb_zoom.jpg)|
|-|-|

Render con componentes:


| ![top layout with nodemcu](imgs/render-esp8266_io-con-componentes+nodemcu.png) | ![top layout without nodemcu](imgs/render_esp8266_io-con-compontenes.png)|
|-|-|
|<p style="text-align:center;">top layout + NodeMCU v2.1</p>|<p style="text-align:center;">top layout</p>|

### Qué encontrarán aquí

- **Proyecto KiCad:** esquema, layout y archivos de proyecto.
- **Librerías locales:** símbolos, huellas y modelos 3D en `/libs`.
- **Gerbers:** archivos listos para fabricar en `gerbers/`.
- **Modelos 3D / STEP:** `esp8266_io.step` y archivos de FreeCAD en `/freecad`.
- **Documentación gráfica:** vistas y diagramas en `/docs`.
- **BOM:** `BOM.info`.

### Cómo abrir e inspeccionar

1. Instalen KiCad (recomendado: KiCad 9 o posterior).
2. Abrir `esp8266_io.kicad_pro` con el administrador de proyectos de KiCad.
3. Inspeccionar el esquema en Eeschema y el layout en Pcbnew.
4. Para ver renders usar el visor 3D o abrir `layout.png` en `/docs`.

### Archivos para fabricación

- Los gerbers están en `gerbers/`. El archivo `esp8266_io-job.gbrjob` es el CAM job usado para exportarlos.
- Para reproducir la placa exactamente chequear `BOM.info` y las versiones de huellas dentro de `/libs`.

### Licencia

Este proyecto está licenciado bajo **Creative Commons Reconocimiento-CompartirIgual 4.0 Internacional (CC BY‑SA 4.0)**. Consultá el archivo [LICENSE](LICENSE) en la raíz del repositorio para ver los términos completos.

### Créditos y enlaces

- Proyecto en PCBWay: [https://www.pcbway.com/project/shareproject/ESP8266\_IO\_board\_for\_education\_88e91d05.html](https://www.pcbway.com/project/shareproject/ESP8266_IO_board_for_education_88e91d05.html)
- Archivos KiCad desarrollados por tute-avalos (Matías S. Ávalos)

### Contribuciones

Si querés contribuir:

- Abrí un *issue* describiendo el cambio propuesto.
- Para cambios en huellas o esquemas adjuntá capturas explicando la motivación.
- Mantené las actualizaciones de librerías locales en `/libs` (no modifiques las librerías globales del usuario sin motivo).

