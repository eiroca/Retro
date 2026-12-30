# DAI Personal Computer

## Technical Information

CPU: Intel 8080 2MHz

Detailed hardware information is in [Hardware.md](Hardware.md).

## Memory Map

| Memory Address | Description |
|----------------|-------------|
| `0000-BFFF` | RAM |
| `C000-DFFF` | ROM (non-switchable) |
| `E000-EFFF` | ROM (4 switchable banks) |
| `F000-F7FF` | ROM extension (optional); writing here signals stack overflow |
| `F800-F8FF` | CPU Stack |
| `F900-FAFF` | spare |
| `FB00-FFFF` | memory-mapped devices |

### FIRMWARE MODULES

| Memory Address  | Description |
|-----------------|-------------|
| ` C000 -  C6BF` | Math. utilities |
| ` C6C0 -  C718` | Bank Switching |
| ` C719 -  D100` | BASIC handler |
| ` D101 -  D194` | string handler |
| ` D195 -  D23C` | Heap handler |
| ` D23D -  D8FA` | I/O handler |
| ` D8FB -  D9F4` | Interrupt handler |
| ` D9F5 -  DAD3` | Error handler |
| ` DAD4 -  DDD0` | Print routines |
| ` DDD1 -  DE01` | Encoding service routines |
| ` DE02 -  DEB4` | Single/double byte utilities |
| ` DEB5 - 0ECAA` | BASIC execution/run-time module |
| `0ECAB - 0EFFF` | List handler |
| `1E000 - 1EE6D` | Math. package |
| `1EE6E - 1EFFF` | Sound module |
| `2E000 - 2EBF3` | Screen driving package |
| `2EBF4 - 2EFFF` | Editor package |
| `3E000 - 3E9FF` | Encoding package |
| `3EA00 - 3EFFF` | Utility package |

### RAM

| Memory Address | Description |
|----------------|-------------|
| `0000-02EB` | DAI system-heap |
| `02EC-B350` | free RAM (mode-0) |
| `B350-BFFF` | video memory (mode-0) |

### Memory Mapped I/O

Device registers, interrupts, and timing details are in [Hardware.md](Hardware.md).

#### I/O Area

| Memory Address | Description |
|----------------|-------------|
| `F900-FAFF` | spare |
| `FB00-FBFF` | AMD9511 math chip (optional) |
| `FC00-FCFF` | 8253 programmable interval timer |
| `FD00-FDFF` | discrete devices |
| `FE00-FEFF` | 8255 PIO (DCE bus) |
| `FF00-FFFF` | timer + 5501 interrupt controller |

#### Discrete Devices

| Memory Address | bit | Description |
|------------|-----|-------------|
| `FD00` | | POR1 IN |
| | 0 | none |
| | 1 | none |
| | 2 | PIPGE: Page signal |
| | 3 | PIDTR: Serial output ready|
| | 4 | PIBU1: Button on paddle 1 (1 = closed) |
| | 5 | PIBU2: Button on paddle 2 (1 = closed) |
| | 6| PIRPI: Random data |
| | 7 | PICAI: Cassette input data |
| `FD01` | | PDLST:  IN  Single pulse used to trigger paddle timer circuit |
| `FD04` | | POR1:   OUT  |
| | 0-3 | Volume oscillator channel 0 |
| | 4-7 | Volume oscillator channel 1 |
| `FD05` | | POR1:   OUT  |
| | 0-3 | Volume oscillator channel 2 |
| | 4-7 | Volume random noise generator |
| `FD06` | | POR0:   OUT |
| | 0 | POCAS: Cassette data output |
| | 1-3 | Paddle select and enable (see [Hardware.md](Hardware.md)) |
| | 4 | POCM1:  Cassette 1 motor control (0 = run) |
| | 5 | POCM2:  Cassette 2 motor control (0 = run)) |
| | 6-7 | ROM bank switching |

#### KEN-DOS ROM

| Memory Address | Description |
|----------------|-------------|
| `F000-F8FF` | KEN-DOS ROM |
| `F900-FAFF` | KEN-DOS heap/bank select address |
| `AD50` | KEN-DOS start of FAM (mode-0) |
| `AF50` | KEN-DOS start of directory (mode-0) |
| `F000` | Pointer to initializing-routine which enables KEN-DOS commands to be used in Basic programs |
| `FA50` | KEN-DOS start of bank-switch routine |
| `01B0` | Buffer for drive select byte |
| `0296` | Inswitch vector; 0 = RS232, 2 = pointer op #02E0 |
| `0297-0298` | Pointer to KEN-DOS command-table |
| `02C5-02EB` | Pointer for disk and/or cassette. Do not change these addresses! |
| `F98C-F98D` | On this address "10" is written during start-up. Second byte for motor-on time after finishing disk-access. Is used together with `#F9BC` as count-down buffer. |
| `FAFE-FAFF` | Offset pointers to relocate the 1.5Kbyte needed by the KEN-DOS system as buffer for FAM and directory |

## ROM Index

The ROM index for firmware 1.1 is documented in [Firmware1.1.md](Firmware1.1.md).

## DCE-bus

The DCE-bus is the DAI expansion bus, based internally on an 8255 PIO mapped at `FE00-FEFF`. It offers basic mode, for a single device, and DCE mode, with predefined ports for addressing cards on the bus. See [DCE-bus](DCE.md) for the operating modes, port usage, pinout, and source reference.

## Storage Options

The DAI knew several file storage systems other than audio cassette. Here a list with an indication of access times:

| Storage type | storage time 10kByte | command form |
| --- | --- | --- |
| Cassette | ~160s | SAVE"filename" |
| MDCR | ~43s | CALLM#F000:REM com. |
| KEN DOS | \<3s | CALLM#F000:REM com. |
| DAI Floppy | ~13s | POKE :?"com.": POKE |
| VC-1541 | ~27s | real BASIC-commands |
| DAI-star | ? | real BASIC-commands |

The DAI-star wasn't just a floppy disk system, but a complete CP/M system, with the extra functionality to act as a DAI file server.

Source: DAInamic 26 & 30 (1985)  
Reference: [Electrickery DAI page](REFERENCE.md#electrickery-dai-page)

SD-DOS replaces the cassette recorder with an SD card connected to the DCE bus; see [SD-DOS.md](SD-DOS.md).

## Software

- [Semicompiler.md](Semicompiler.md) describes the DAI BASIC semi-compiler and encoded program format.
- [DAI-files.md](DAI-files.md) describes DAI program files and composite tapes.

## Documentation

The documentation supplied with the DAI is listed in [REFERENCE.md](REFERENCE.md#dai-documentation).

## Graphic

### Color Palette
![Palette](img/palette.png)

[ROM Index](Firmware1.1.md)
