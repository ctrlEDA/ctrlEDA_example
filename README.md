# ctrlEDA examples

Projects drawn in [ctrlEDA](https://github.com/ctrlEDA/ctrlEDA), the free, open-source PCB design software, and well-known open projects brought over from KiCad.

| Example | What it is | State |
|---|---|---|
| [ctrl32-eval](ctrl32-eval/README.md) | Five ctrl32 eval processor boards in the Arduino Nano XL Link format and a common carrier board | specification; board S3: schematic, 3D models, main parts placed |
| [stmbl](stmbl/README.md) | The servo drive STMBL 4.0 (the original, KiCad 5) and 5.0 (the jstjst fork) | from KiCad: schematic and board |
| [zx-spectrum](zx-spectrum/README.md) | ZX Spectrum: the original Sinclair Issue Two board (1982) and the modern clone Sizif-512 with a real Z80 | from KiCad: Issue Two parts and silkscreen without tracks and schematic, Sizif-512 schematic and board |
| [inoswitch](inoswitch/README.md) | A 5-port gigabit switch with the RTL8367RB (lower board of inoSWITCH) | schematic; parts laid out below the board |
| [drony](drony/README.md) | Drones. ESC: OpenESC-20x20, OpenESC-30x30, VESC 4.12; flight controllers: OpenFC-Lite, HADES | from KiCad: schematic and board |

[plugins/board-stamp](plugins/board-stamp) is an example of a plugin.

They come with the program: File → Examples. In the repository of the program they are the submodule `examples`. A `.ctrlboard` file holds the schematic, the board and the 3D models it uses.

## Licences

Every folder has its own licence: the open projects keep the one of their authors, named in the README of the folder. The projects without a licence file (ctrl32-eval, inoswitch, plugins) are under GPL-3.0, like ctrlEDA.
