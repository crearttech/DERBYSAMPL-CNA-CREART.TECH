# DerbySamp.l

**Looper / sampler de audio en tiempo real construido sobre la plataforma de desarrollo Daisy Seed.**

DerbySamp.l es un dispositivo de audio portátil que permite grabar, reproducir, sobreponer capas (overdub) y manipular loops en tiempo real, con efectos y control visual mediante una pantalla TFT.

Proyecto desarrollado por el **Centro Nacional de las Artes Delia Zapata Olivella (CNA)** y **Creart.Tech**.

---

## Características

- **Fuente de alimentación:** USB-C, 5 V (por el conector de la Daisy Seed).
- **Grabación y reproducción:** loop de hasta 10 segundos a 48 kHz, con parada automática al llenarse.
- **Overdub:** sobregrabación de capas sobre el loop (la salida se silencia mientras se graba).
- **Efectos en tiempo real:** delay de 10 ms a 1 s; reverb estéreo de 8 líneas con SIZE, DECAY (0,4 a 8,4 s) y DAMP independientes; pitch de ±6 semitonos; filtros pasa altos y pasa bajos. Todos con parámetros suavizados.
- **Reproducción en reversa:** inversión de la dirección de reproducción.
- **Control de región:** punto de inicio, punto final y movimiento del loop.
- **Sin clics:** crossfade de 2,7 ms al cerrar el loop y fade-in de 30 ms al empezar a grabar.
- **Pantalla TFT:** forma de onda en tiempo real con la región del loop y el cabezal, y perillas circulares con su valor en unidades reales.
- **Limitador suave** en la salida.

## Hardware

| Componente | Descripción |
|---|---|
| Microcontrolador | Electro-Smith Daisy Seed (ARM Cortex-M7) |
| Pantalla | TFT ST7735 de 1,8" (160×128) |
| Micrófono | MAX9814 (amplificador con control de ganancia) |
| Entrada de audio | ADC integrado de la Daisy Seed (jack de entrada 3,5 mm y micrófono) |
| Salida de audio | DAC integrado de la Daisy Seed (jack de salida 3,5 mm) |
| Controles | 3 teclas (grabar, play/pausa y reversa), 4 encoders rotativos con pulsador y 1 botón de borrado de efectos |

Esquemático completo: [01 Esquemático_DerbySampl](Electr%C3%B3nica/01%20Esquem%C3%A1tico_DerbySampl.pdf).

## Controles

| Control | Función |
|---|---|
| Tecla **REC** | Mantener para grabar; con el loop sonando, mantener para overdub |
| Tecla **PLAY / PAUSA** | Reproducir y pausar; doble pulsación borra el loop |
| Tecla **REVERSA** | Activa y desactiva la reproducción en reversa |
| **ENC1** | Pitch, filtro pasa altos y pasa bajos |
| **ENC2** | Reverb: REVERB, SIZE, DECAY y DAMP |
| **ENC3** | Delay: tiempo, feedback y mezcla |
| **ENC4** | Ganancia, punto de inicio, punto final y movimiento de la región del loop |
| Botón de **borrado de efectos** | Doble pulsación: borra los efectos. Mantenido 1 s: borra también la ganancia y la región del loop |

El pulsador de cada encoder cambia el parámetro que controla.

## Código

Carpeta [Código de programación](C%C3%B3digo%20de%20programaci%C3%B3n):

| Carpeta / archivo | Contenido |
|---|---|
| [BIN](C%C3%B3digo%20de%20programaci%C3%B3n/BIN) | `DerbySampl.bin`: firmware compilado, listo para cargar en la Daisy Seed sin usar Arduino. |
| [Firmware](C%C3%B3digo%20de%20programaci%C3%B3n/Firmware/DerbySampl) | Código fuente para Arduino IDE: `DerbySampl.ino` (programa principal: pines, pantalla, controles y audio), `sampler_engine.h` (motor de grabación, reproducción y overdub) y `sampler_reverb.h` (reverb estéreo de 8 líneas). |
| [Guía Instalación Daisy SEED - Sampler DERBYSAMPL](C%C3%B3digo%20de%20programaci%C3%B3n/Gu%C3%ADa%20Instalaci%C3%B3n%20Daisy%20SEED%20-%20Sampler%20DERBYSAMPL.pdf) | Guía paso a paso, con capturas, para Windows y Mac. |

## Electrónica

Carpeta [Electrónica](Electr%C3%B3nica):

| Carpeta / archivo | Contenido |
|---|---|
| [01 Esquemático_DerbySampl](Electr%C3%B3nica/01%20Esquem%C3%A1tico_DerbySampl.pdf) | Esquemático de la placa madre, visto desde el lado de soldadura, con la forma de la PCB y la tabla de conexiones. Incluye el esquemático de la placa de teclas. |
| [02 Lista de materiales (BOM)_DerbySampl](Electr%C3%B3nica/02%20Lista%20de%20materiales%20%28BOM%29_DerbySampl.pdf) | Lista de componentes de la placa madre, la placa de teclas y el case. |
| [PCB / Placa madre](Electr%C3%B3nica/PCB/Placa%20madre) | `01 Capa superior` y `02 Capa inferior`: vistas de cada cara de la placa (la inferior lleva el logo del CNA). `03 Gerber`: archivos de fabricación de la PCB. |
| [PCB / Placa teclas](Electr%C3%B3nica/PCB/Placa%20teclas) | `01 Capa superior`, `02 Capa inferior` y `03 Gerber` de la placa de las 3 teclas. |

## Mecánica

Carpeta [Mecánica](Mec%C3%A1nica):

| Archivo | Contenido |
|---|---|
| [01 Planos mecánicos_DerbySampl](Mec%C3%A1nica/01%20Planos%20mec%C3%A1nicos_DerbySampl.pdf) | Planos del case metálico en 4 hojas: isométrico general, vista frontal con posiciones de agujeros, vistas laterales (jacks, USB-C y teclas) y case armado. |
| [02 Planos mecánicos_DerbySampl](Mec%C3%A1nica/02%20Planos%20mec%C3%A1nicos_DerbySampl) | Las mismas 4 hojas en formato DXF, editables en programas CAD. |
| [03 Vista 3D_DerbySampl](Mec%C3%A1nica/03%20Vista%203D_DerbySampl.stl) | Modelo 3D del case. GitHub lo muestra en 3D al abrirlo. |
| [04 Diseño impresión serigrafia](Mec%C3%A1nica/04%20Dise%C3%B1o%20impresi%C3%B3n%20serigrafia.pdf) | Arte del panel para la impresión en serigrafía. |
| 05 Planos de corte_DerbySampl ([PDF](Mec%C3%A1nica/05%20Planos%20de%20corte_DerbySampl.pdf) / [DXF](Mec%C3%A1nica/05%20Planos%20de%20corte_DerbySampl.dxf)) | Desarrollo en lámina del case para corte láser. |

## Instalación (Arduino + Daisy Seed)

Guía completa, con capturas: [Guía Instalación Daisy SEED - Sampler DERBYSAMPL](C%C3%B3digo%20de%20programaci%C3%B3n/Gu%C3%ADa%20Instalaci%C3%B3n%20Daisy%20SEED%20-%20Sampler%20DERBYSAMPL.pdf).

Versiones probadas (las más nuevas pueden no funcionar):

| Programa / librería | Versión |
|---|---|
| Arduino IDE | 2.3.6 |
| STM32CubeProgrammer | 2.20.0 |
| Placas *STM32 MCU based boards* | 2.11.0 (no use 3.x) |
| DaisyDuino | 1.7.0 |
| Adafruit GFX Library | 1.12.6 (no use 2.x) |
| Adafruit ST7735 and ST7789 Library | 1.11.0 |

1. En Arduino IDE, abra **Archivo > Preferencias**, agregue la URL de placas `https://github.com/stm32duino/BoardManagerFiles/raw/main/package_stmicroelectronics_index.json` e instale **STM32 MCU based boards 2.11.0**.
2. Instale **STM32CubeProgrammer**. Sin él, Arduino no puede cargar el código.
3. Instale las librerías de la tabla, con esas versiones.
4. Descargue la carpeta `Código de programación/Firmware/DerbySampl` y abra `DerbySampl.ino`. Arduino exige que la carpeta se llame igual que el archivo `.ino`.
5. En **Herramientas**, seleccione Placa **Generic STM32H7 Series**, Board part number **Daisy Seed** y Upload method **STM32CubeProgrammer (DFU)**.

### Pasos adicionales para Mac (macOS con chip M)

Cierre Arduino IDE antes de empezar y abra la aplicación **Terminal**.

1. Cree el enlace a STM32_Programmer_CLI para que Arduino lo encuentre:

```
sudo mkdir -p /usr/local/bin && sudo ln -sf "/Applications/STMicroelectronics/STM32Cube/STM32CubeProgrammer/STM32CubeProgrammer.app/Contents/MacOs/bin/STM32_Programmer_CLI" /usr/local/bin/STM32_Programmer_CLI
```

2. Instale Homebrew, si aún no lo tiene:

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

3. Instale getopt (solo en Mac) y agréguelo a la ruta del sistema:

```
brew install gnu-getopt
echo 'export PATH="/opt/homebrew/opt/gnu-getopt/bin:$PATH"' >> ~/.zshrc
```

4. Cierre Terminal y vuelva a abrir Arduino IDE.

## Cargar el firmware

**Windows:** ponga la Daisy Seed en modo carga (mantenga **BOOT**, pulse y suelte **RESET**, suelte **BOOT**) y pulse **Subir** en Arduino IDE.

**Mac:** se recomienda cargar el archivo `.bin` de la carpeta [BIN](C%C3%B3digo%20de%20programaci%C3%B3n/BIN) con el programador web <https://flash.daisy.audio/>, en Google Chrome, pestaña **File Upload**. Ponga la Daisy Seed en modo carga de la misma forma antes de cargarlo. Este método también funciona en Windows.

## Desarrolladores

**Creart.Tech**
- Andrés Melo
- Kelly Melo
- Rodrigo Aguilar

**CNA - Laboratorio Piso 8**
- Javier Beltrán
- Lorena Moros
- Jonathan Luengas
- Gadiel Beltrán

## Bibliografía y Referencias

### Hardware y Librerías Base
- **Electro-Smith**. (2020). *Daisy Seed Datasheet & Wiki*. [Daisy Seed Documentation](https://www.electro-smith.com/daisy/daisy).
- **DaisyDuino**. *Librería de soporte para el ecosistema Daisy en Arduino*. [GitHub Repository](https://github.com/electro-smith/DaisyDuino).
- **Adafruit Industries**. *Adafruit GFX Library*. [Documentation](https://learn.adafruit.com/adafruit-gfx-graphics-library).

### Procesamiento Digital de Señales (DSP)
- **Smith, S. W.** (1997). *The Scientist and Engineer's Guide to Digital Signal Processing*. California Technical Publishing.
- **Pirkle, W. C.** (2012). *Designing Audio Effect Plug-ins in C++*. Focal Press.
- **Zölzer, U.** (2011). *DAFX: Digital Audio Effects*. Wiley.

### Optimización y Algoritmos
- **ARM**. *CMSIS DSP Software Library Documentation*. [ARM Developer](https://arm-software.github.io/CMSIS_5/DSP/html/index.html).
- **D’Angelo, S., & Välimäki, V.** (2013). *Generalized Moog Ladder Filter*.

---

Creart.Tech, CNA Centro Nacional de las Artes - Delia Zapata Olivella. Bogotá, 2026
