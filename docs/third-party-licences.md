# Third-party licences

Engineering Studio includes work by others under their own licences.

## SPICE models in the Studio library

Many of the SPICE models in the Studio library come from the eSim project by FOSSEE, IIT Bombay, and are used under the GNU General Public License, version 3 (GPL-3.0).

- Source: [github.com/FOSSEE/eSim](https://github.com/FOSSEE/eSim)
- Licence text: [GNU GPL-3.0](https://www.gnu.org/licenses/gpl-3.0.html)

The model texts are served as they were published, including any copyright lines inside them. You may use, change and pass on these models under the same licence.

## Reading datasheets

Upload Datasheet reads the graphs of a PDF with these open packages, used unchanged:

| Package | Licence |
|---|---|
| [pdfplumber](https://github.com/jsvine/pdfplumber) 0.11.9 | MIT |
| [pdfminer.six](https://github.com/pdfminer/pdfminer.six) 20251230 | MIT |
| [pypdfium2](https://github.com/pypdfium2-team/pypdfium2) 5.13.0, with PDFium | BSD-3-Clause and Apache-2.0; PDFium and its parts under their own licences, included in the package |
| [charset-normalizer](https://github.com/jawah/charset_normalizer) 3.5.3 | MIT |
| [cryptography](https://github.com/pyca/cryptography) 50.0.0 | Apache-2.0 or BSD-3-Clause |
| [cffi](https://github.com/python-cffi/cffi) 2.1.1 | MIT-0 |
| [pycparser](https://github.com/eliben/pycparser) 3.0 | BSD-3-Clause |

## Program files for real boards

**Build file** runs these compilers and libraries, unchanged:

| Package | Licence |
|---|---|
| [Arduino core for STM32](https://github.com/stm32duino/Arduino_Core_STM32) 3.1.0, with ST's HAL | Each part under its own licence, mainly BSD-3-Clause, Apache-2.0 and LGPL-2.1 |
| [xPack GNU Arm Embedded GCC](https://github.com/xpack-dev-tools/arm-none-eabi-gcc-xpack) 14.2.1 | GPL-3.0 with the GCC runtime exception |
| [Arduino core for ESP32](https://github.com/espressif/arduino-esp32) 4.0.0, with ESP-IDF | LGPL-2.1; ESP-IDF mainly Apache-2.0 |
| [Espressif GCC](https://github.com/espressif/crosstool-NG) 15.2.0 | GPL-3.0 with the GCC runtime exception |
| [esptool](https://github.com/espressif/esptool) 5.3.1 | GPL-2.0 or later |

## Modules for other simulation programs (FMU)

An exported FMU follows the open FMI 2.0 standard of the Modelica Association. The file contains parts of these packages, unchanged. Their licence notes are inside each file.

| Package | Licence |
|---|---|
| [GCC](https://gcc.gnu.org/) runtime libraries 14.2 | GPL-3.0 with the GCC runtime exception |
| [MinGW-w64](https://www.mingw-w64.org/) 12.0 with winpthreads, for Windows | Zope Public License 2.1, MIT and others |

## PLC programs

PLC programs are compiled with this package, unchanged:

| Package | Licence |
|---|---|
| [STruC++](https://github.com/Autonomy-Logic/STruCpp) 1.0.1-rc4 by Autonomy Logic, part of the OpenPLC project | GPL-3.0 with a runtime exception for the programs it makes |
