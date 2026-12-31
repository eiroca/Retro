# DAI Personal Computer

## Technical Information

Source: [DAI development hardware documentation](REFERENCE.md#dai-development-hardware-documentation)

| | |
|---|---|
| Processor | 8080A at 2 MHz |
| RAM | 8K, 12K, 32K, 36K or 48K dynamic, plus 256 bytes static for the stack |
| ROM | 24K: 8K fixed, 16K in four switched 4K banks |
| Maths | Socket for an AMD 9511, optional |
| Display | Own logic, reads main RAM. PAL, SECAM, NTSC or monitor by plug-in module. 16 colours |
| Sound | Intel 8253, three oscillators; noise generator; four volume controls; stereo |
| Timers, interrupts, serial, keyboard | One chip, called TICC (TMS 5501) |
| Parallel port | Intel 8255, brought out as the DCE bus |
| Other | Two cassette interfaces with motor control, two paddles with three controls each |

All input and output is memory mapped; the 8080's IN and OUT ports are not used for anything inside the machine.

### Block diagram

    +--------+    +---------+    +-------------+    +---------+ 16 bits +---------+
    | 8080A  |--->| address |--->| RAM address |--->|   RAM   |-------->| video   |--> TV
    |        |    | routing |    | multiplexer |<-+ |  A B C  |         | and     |
    +--------+    +---------+    +-------------+  | +---------+         | chars   |
        |           |     |                       +---------------------|         |
        |        24K ROM  I/O select              video addresses       +---------+
        |                 |
    ====+=================+============== 8-bit data bus ========================
          |        |         |         |          |          |          |
        TICC     9511     cassettes  keyboard  paddles   8253+noise    8255
        RS232    socket    1 and 2   via TICC            sound        DCE bus



Detailed hardware information is in [Hardware.md](Hardware.md).

## Memory Map

Detailed hardware information is in [Hardware.md](Hardware.md#memory).

| Type | Memory Address | Description |
|---|----------------|-------------|
| RAM | `0000-02EB` | DAI reserved |
| RAM | `02EC-xxxx` | free RAM |
| RAM | `xxxx-BFFF` | video memory (mode-0) B350-BFFF |
| RAM | `C000-EFFF` | ROM  |
| ROM | `F000-F7FF` | ROM extension |
| RAM | `F800-F8FF` | CPU Stack |
| Device | `F900-FFFF` | memory-mapped devices |

### ROM Index
The ROM index for firmware 1.1 is documented in [Firmware1.1.md](Firmware1.1.md).

## Devices
Device registers, interrupts, and timing details are in [Hardware.md](Hardware.md).

### Memory Mapped I/O
| Memory Address | Description |
|----------------|-------------|
| `F900-FAFF` | spare |
| `FB00-FBFF` | AMD9511 math chip (optional) |
| `FC00-FCFF` | 8253 programmable interval timer |
| `FD00-FDFF` | discrete devices |
| `FE00-FEFF` | 8255 PIO (DCE bus) |
| `FF00-FFFF` | timer + 5501 interrupt controller (TICC) |

### DCE-bus
The DCE-bus is the DAI expansion bus, based internally on an 8255 PIO mapped at `FE00-FEFF`. It offers basic mode, for a single device, and DCE mode, with predefined ports for addressing cards on the bus. See [DCE-bus](DCE.md) for the operating modes, port usage, pinout, and source reference.

### KEN-DOS ROM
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
