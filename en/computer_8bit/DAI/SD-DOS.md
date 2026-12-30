# SD-DOS: how it works and how it connects to the DAI

Source: [DAI SD-DOS documentation](REFERENCE.md#dai-sd-dos-documentation)

SD-DOS, by Pierre Durant (2019-2020), replaces the cassette recorder with an SD card. The ROM source
is `documents/reference/sddos/sddos.asm`; `make` there builds `sddos.bin` and checks it against the published
version 1.0 image. The manual and the Arduino program describe version 1.5; the project publishes no ROM
source for that version, so anything below about 1.5 comes from those two.

## The two halves

| Part | Where | Job |
|---|---|---|
| ROM, 2K | X-bus socket, $F000-$F7FF | Adds commands to BASIC, replaces the tape routines |
| Arduino Mega with card reader | DCE port, 34-way cable, pin 1 to pin 1 | Holds the file system, answers the ROM |

The DAI knows nothing about the card's format. It sends an order, a name and bytes; the Arduino does the rest.

## How it gets into BASIC

BASIC V1.1 has three features that make this possible without changing its ROMs.

**Vectors in RAM.** Tape and character input go through jumps at $02C5-$02E2. `SelectSdCard` copies a
new table over them:

| Vector | Now goes to |
|---|---|
| Write: open, block, close | `SdWriteOpen`, `SdWriteBlock`, `SdWriteClose` |
| Read: open, block, close | `SdReadOpen`, `SdReadBlock`, `SdReadClose` |
| Check block | `SdCheckBlock` |
| Device input (`DINC`, $02E0) | `InputHook` |

`SAVE`, `LOAD`, `SAVEA`, `LOADA` and the utility's `R` and `W` therefore work without knowing. `TAP` puts
the firmware's own vectors back but keeps `InputHook`, so that `SDC` still works.

**A hook on typing.** `Initialise` sets bit 1 of `inputSwitch` ($0296), so every key is fetched through
`InputHook`. That passes the old input through (keyboard, or RS232 at $02E3) and looks
only at RETURN when BASIC is waiting for a command. It then searches its own command tables. If the line
is an SD-DOS command it is run, and BASIC sees an empty line. If not, BASIC sees the RETURN as usual.

**The firmware's own table search.** Commands are in the same format as BASIC's keywords and are found
with the same `FindKeyword`. $0297 points to the table, and each table ends with the address of the next, or 0.
Another program can add commands by linking a table in.

### From a program

An SD-DOS command in a program goes after `REM`, as BASIC will not encode it otherwise. Calling
$F003 (`RunRemCommand`) makes it look at the next statement: if that is a REM token ($A9), its text is run as a
command. If it is not found, the result is a syntax error.

### Entry points

| Address | Name | Use |
|---|---|---|
| $F000 | `Initialise` | Start SD-DOS: `CALLM 61440` |
| $F003 | `RunRemCommand` | Run the command in the following `REM` |
| $F006 | `OnErrorEnable` | Continue at a chosen place after an error |
| $F009 | `OnErrorDisable` | Normal errors again |
| $F00C | `SelectSdCard` | As the `SDC` command |
| $F00F | `SelectTape` | As the `TAP` command |
| $F012 | `CommandCls` | Clear the screen |

### RAM used

| Address | Use |
|---|---|
| $01B0 | Column where the parameter starts. This is inside BASIC's encode buffer |
| $0297 | Address of the first command table |
| $0299 | Stack pointer while a command runs |
| $02C5-$02E5 | Vectors, and the saved input vector |

## Starting by itself

At reset the firmware calls `DceInitialise` ($EF90, bank 3), which looks for something to boot from
on the DCE port. It was meant for a floppy disc controller:

1. The DAI sets the port to mode $98, puts 1 on port B, raises C3 and C0, then waits a while for C5.
2. If C5 comes, it reads bytes from port A to $F800 onwards. It raises C2 to ask for a byte, waits for
   C7, reads, lowers C2, and waits for C7 to fall. C5 falling means that was the last one.
3. It then jumps to $F800.

The version 1.5 Arduino program answers this with four bytes, `CD 00 F0 C9`: `call $F000`, `ret`.
That starts the ROM. This is why the Arduino must be powered and waiting before the DAI is reset. If it was not,
`CALLM 61440` does the same job.

## The conversation

The ROM sets the 8255 at $FE00-$FE03 to mode $8A:

| Port | Direction | Use |
|---|---|---|
| A, $FE00 | to the Arduino | data byte |
| B, $FE01 | to the DAI | data byte |
| C, $FE02, bits 0-3 | to the Arduino | order |
| C, $FE02, bits 4-7 | to the DAI | answer |

| Order | Meaning | Order | Meaning |
|---|---|---|---|
| 1 | `DIR`; later, "byte sent" or "byte received" | 6 | `COPY` |
| 2 | `DELETE` | 7 | `RENAME` |
| 3 | `SAVE` | 9 | `ABOUTDOS` |
| 4 | `LOAD` | 14 | end of the name, parameter or file |
| 5 | `INDXAUTO` | 0 | none |

| Answer | Meaning |
|---|---|
| $10 | ready; later, "byte received" or "byte sent" |
| $20 | name or parameter taken; end of a line of text |
| $40 | a message follows; end of the directory |
| $80 | error while loading |

### One byte

    DAI to Arduino                          Arduino to DAI
    DAI      put byte on port A             Arduino  put byte on port B
    DAI      order bit 0 = 1                Arduino  answer $10 on
    Arduino  read it, answer $10 on         DAI      read it, order bit 0 = 1
    DAI      order bit 0 = 0                Arduino  answer $10 off
                                            DAI      order bit 0 = 0

In both directions each side waits for the other with no time limit, so if the Arduino stops, the DAI
hangs until reset. Interrupts are off during a transfer.

### Saving and loading

    DAI                                     Arduino
    order 3 (save) or 4 (load)
                                            answer $10
    file type byte, length, name
    order 14
                                            opens the file, answer $20
    order 0
    save: type byte, name, blocks           writes each byte to the card
    load: reads the same                    reads each byte from the card
    save: order 14                          closes the file

The name is sent twice when saving: once to choose the file, and again as the start of
its contents. The contents are exactly what would have gone on tape, with the lengths and checksums, apart from
the leader, the $55 flag byte and the trailer (see [Hardware.md](Hardware.md)). The ROM routines are the firmware's tape routines with the
part that writes or reads a byte replaced.

Two effects follow:

- After `RENAME` or `COPY` the name inside the file is the old one, and it is the one displayed when
  loading. The ROM no longer compares names for this reason.
- The errors are the tape ones, `LOADING ERROR 0` to `3`.

The Arduino adds an extension from the type byte:

| Type | Saved by | Extension |
|---|---|---|
| $30 | `SAVE` | .BAS |
| $31 | `W` in the utility | .BIN |
| $32 | `SAVEA` | .TAB |

With no name, the Arduino uses `AUTOn`, with separate counts for loading and saving held in
two small files on the card. `INDXAUTO` shows or sets them.

### Other commands

`DELETE`, `COPY`, `RENAME` and `INDXAUTO` all use `SendCommand`: order, wait for $10, send the rest of the line
without its spaces, order 14, wait for $20, then wait for $40 and print the one line reply.
`DIR` and `ABOUTDOS` send an order and print lines until the answer $40 comes with the end of a line. `DIR` pauses if
a key is pressed, until SPACE.

`TESTMEM` writes and checks every value in all memory from $02EC to $BFFF, so it destroys the program, and it assumes
a 48K machine.

## Checks made

- `sddos.asm` assembles to the published 2K image, byte for byte.
- The protocol above was read from that source and from the 1.5 Arduino program.
- Nothing was run on a DAI or an Arduino.

Sources: [DAI-SD-DOS repository](REFERENCE.md#dai-sd-dos-repository), and [SD-DOS Manual 1.5](REFERENCE.md#sd-dos-manual-15).
