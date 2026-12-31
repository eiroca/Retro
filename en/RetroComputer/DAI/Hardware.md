# DAI Personal Computer: hardware

Source: [DAI development hardware documentation](REFERENCE.md#dai-development-hardware-documentation)

## Index

- [Memory](#memory)
- [Devices](#devices)
- [Interrupts](#interrupts)
- [Keyboard](#keyboard)
- [Display](#display)
- [Sound and stereo](#sound-and-stereo)
- [Paddles](#paddles)
- [Cassette](#cassette)
- [Generic Hardware](#generic-hardware)
- [Reference](#reference)
- [Checked against the French site](#checked-against-the-french-site)

## Memory 

**Memory Map**
| Type | Address | Contents |
|---|---|---|
| RAM | $0000-$003F | Interrupt and RST entry points, set up by the ROM |
| RAM | $0040-$02EB | System variables, see `include/system.inc` in the same place |
| RAM | $02EC-$xxxx | Heap, BASIC program, symbol table, free |
| RAM | $xxxx-$BFFF | Screen. $B350-$BFFF for text mode 0|
| ROM | $C000-$DFFF | Fixed ROM |
| ROM | $E000-$EFFF | 4 switchable ROM banks: 0, 1, 2 or 3 |
| Device | $F000-$F7FF | X-bus ROM, for instance SD-DOS. Writing here signals *stack overflow* |
| RAM | $F800-$F8FF | Static RAM for the stack |
| Device | $F900-$FAFF | Spare |
| Device | $FB00-$FBFF | Devices - maths chip (AMD 9511) |
| Device | $FC00-$FCFF | Devices - sound generator (8253) |
| Device | $FD00-$FDFF | Devices - discrete I/O |
| Device | $FE00-$FEFF | Devices - parallel port / DCE bus (8255) |
| Device | $FF00-$FFFF | Devices - TICC |



Each device decodes only the top byte of its address, and a few low bits. So $FFF3 is the same register as $FF03, and
$FE3E the same as $FE02. The firmware uses $FFF0-$FFFD for TICC, where RM gives $FF00-$FF0D.

### RAM addresses

There are three banks, A, B and C, of 4K or 16K each.

| Size | B and C | A |
|---|---|---|
| 8K | $0000-$1FFF | |
| 12K | $1000-$2FFF | $0000-$0FFF |
| 32K | $0000-$7FFF | |
| 36K | $1000-$8FFF | $0000-$0FFF |
| 48K | $4000-$BFFF | $0000-$3FFF |

B holds even addresses and C odd, so the video logic can read 16 bits at once. A cannot be displayed. The
layout is set by one PROM and a switch. The ROM finds the size by testing one byte every 4K (`FindTopOfMemory`).

### ROM addresses

#### ROM banks

Bits 7 and 6 are the bank, 0-3 (`bank0.bin` to `bank3.bin`). Bit 7 picks the chip (banks 0 and 1, or 2 and 3) and bit 6 its lower or upper half (SCH).

Bits 6 and 7 of $FD06 choose the bank at $E000. The port cannot usefully be read, so a copy is kept at $0040.

| Bank | Contents | Called with |
|---|---|---|
| 0 | BASIC run time, functions, LIST | ordinary calls; it is the resting state |
| 1 | Maths, sound | `RST 4`, then a byte |
| 2 | Screen, editor | `RST 5`, then a byte |
| 3 | Encoder, utility | `RST 1`, then a byte |

The byte after the `RST` is the low half of an address in $E000-$E0FF, where each bank has a table
of jumps. The handler switches bank, calls, switches back and returns past the byte. For `RST 4` the value at $00D4 is
added first: 0 for software maths, $7B if a 9511 was found at reset.

#### Firmware modules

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

## Devices

### Math Chip - AMD 9511 ($FB00)

$FB00 data, $FB02 command (write) and status (read). The chip makes the processor wait. 16-bit loads and
stores (`LHLD`, `SHLD`) do not work with it (RM).

### Sound Generator - Intel 8253 ($FC00)

| Address | Use |
|---|---|
| $FC00 | Oscillator 0. Also times the paddles |
| $FC02 | Oscillator 1 |
| $FC04 | Oscillator 2 |
| $FC06 | Control |

Write $36, $76 or $B6 to $FC06 for oscillator 0, 1 or 2 (square wave, two bytes), then the low and high byte of
2,000,000 / frequency to its address. BASIC's `FREQ` does the division. Range 31 Hz to 1 MHz. RM numbers the oscillators 1 to 3 in
places.

### Discrete Devices I/O ($FD00)

| Memory Address | Mode  | bit | Description |
|----------------|-------|-----|-------------|
| `FD00`         | read  |     | POR1 IN |
|                |       |   0 | none |
|                |       |   1 | none |
|                |       |   2 | PIPGE: Page signal |
|                |       |   3 | PIDTR: Serial output ready (DTR)|
|                |       |   4 | PIBU1: Button on paddle 1 (1 = pressed) |
|                |       |   5 | PIBU2: Button on paddle 2 (1 = pressed) |
|                |       |   6 | PIRPI: Random data |
|                |       |   7 | PICAI: Cassette input data |
| `FD01`         | read  |     | PDLST: IN  Single pulse used to trigger paddle timer circuit |
| `FD04`         | write |     | POR1:  OUT  |
|                |       | 0-3 | Volume oscillator channel 0 |
|                |       | 4-7 | Volume oscillator channel 1 |
| `FD05`         | write |     | POR1:  OUT  |
|                |       | 0-3 | Volume oscillator channel 2 |
|                |       | 4-7 | Volume random noise generator |
| `FD06`         | write |     | POR0:  OUT |
|                |       |   0 | POCAS: Cassette data output |
|                |       | 1-3 | Paddle select and enable |
|                |       |   4 | POCM1:  Cassette 1 motor control (0 = run) |
|                |       |   5 | POCM2:  Cassette 2 motor control (0 = run) |
|                |       | 6-7 | ROM bank switching |

Copies of the output ports are kept by the ROM, as a program changing one bit must not disturb the
others. Changing $FD06 from a program in RAM without restoring the bank will crash BASIC.

**Paddle select.** RM disagrees with itself: the text says three bits select the paddle, the table gives two and an
enable. SCH shows why. Bits 0 to 2 all go to the selector and bit 3 is the enable, but bit 0 is the cassette
output as well. The ROM does the same, writing 0-5 to bits 0-2 and setting bit 3.

**Paddle buttons.** Bit 4 is paddle 1 and bit 5 paddle 2 (SCH, FM). RM calls them right and left.

**Volumes.** SCH labels the two halves of $FD04 and $FD05 the other way round. The table above is what the ROM
uses (`bank1/sound.asm`) and what RM says.

### $FE00 parallel port / DCE bus (8255)

$FE00, $FE01, $FE02 are ports A, B, C (called 0, 1, 2 on the DCE bus). $FE03 is control.

### $FF00 TICC

| Address | Mode | Use |
|---|---|---|
| $FF00 | read | Serial input |
| $FF01 | read | Bits 0-6 keyboard columns; 7 is IN7 of the DCE bus, joined to the 20 ms page blanking signal |
| $FF02 | read | Which interrupt is pending, as an RST instruction |
| $FF03 | read | Status: 0 frame error, 1 overrun, 2 input line, 3 byte received, 4 ready to send, 5 interrupt pending, 6 first data bit seen, 7 start bit seen |
| $FF04 | write | Command: 0 reset, 1 send break, 2 interrupt 7 from IN7 (1) or timer 5 (0), 3 acknowledge enable |
| $FF05 | write | Baud rate |
| $FF06 | write | Serial output. Only when status bit 4 is set |
| $FF07 | write | Keyboard rows |
| $FF08 | write | Interrupt mask |
| $FF09-$FF0D | write | Timers 1 to 5, in units of 64 us, up to 16 ms |

Baud rates: 110, 150, 300, 1200, 2400, 4800, 9600 are $01, $02, $04, $08, $10, $20, $40 with two stop bits.
Add $80 for one. The ROM sets $C0, 9600 baud, one stop bit.

## Interrupts

TICC puts the RST instruction on the bus. The ROM copies a short jump through a RAM address to each entry point, so they can be
redirected.

| RST | Source | Vector | Use in BASIC |
|---|---|---|---|
| 0 | Timer 1 | $0062 | Utility, tracing |
| 1 | Timer 2 | $0064 | Not as an interrupt: call to bank 3 |
| 2 | External | $0066 | Stack overflow |
| 3 | Timer 3 | $0068 | Sound envelopes, every 5.12 ms |
| 4 | Serial received | $006A | Not as an interrupt: call to bank 1 |
| 5 | Serial sent | $006C | Not as an interrupt: call to bank 2 |
| 6 | Timer 4 | $006E | Keyboard. Timer is 16.32 ms, scanned every second time |
| 7 | IN7 | $0070 | 20 ms clock: `WAIT TIME` and the cursor |

**Stack overflow.** The external interrupt is triggered by a **write** to $F000-$F7FF, just below the stack, and BASIC
reports `STACK OVERFLOW`. Reading does nothing, so a ROM works there without any change. In SCH, transistor T1 passes the address
PROM's signal (IC44 pin 9) only while the processor's write line is active. RAM at that address would need a modification.

Because RST 4 and 5 are used as calls, BASIC does not use serial interrupts. It polls.

## Keyboard

56 keys in 8 rows by 7 columns, scanned by the ROM. Write a 1 bit to $FF07 for a row and read $FF01; a pressed key gives a 1 in its column.

| Row | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| 0 | 0 | 8 | return | H | P | X | up |
| 1 | 1 | 9 | A | I | Q | Y | down |
| 2 | 2 | : | B | J | R | Z | left |
| 3 | 3 | ; | C | K | S | [ | right |
| 4 | 4 | , | D | L | T | ^ | tab |
| 5 | 5 | - | E | M | U | space | ctrl |
| 6 | 6 | . | F | N | V | rept | break |
| 7 | 7 | / | G | O | W | char del | shift |

Unshifted letters are capitals. CTRL is a lock which swaps that. Codes come from tables at $E8C5
and $E8FD in bank 3, through a pointer, so a program can supply its own.

## Display

The screen is a list of lines, each with its own mode, read from the top of RAM **downwards**. On a 48K machine it starts at
$BFFF.

Each line begins with a two byte control word:

| Byte | Bits | Meaning |
|---|---|---|
| High address: mode | 0-3 | Height: (n+1) x 2 scans |
| | 4-5 | Dots across: 0 = 88, 1 = 176, 2 = 352, 3 = 528 |
| | 6-7 | 0 = 4 colour graphics, 1 = 4 colour text, 2 = 16 colour graphics, 3 = 16 colour text |
| Low address: colour | 0-3 | Colour |
| | 4-5 | Which of the four colour registers to load with it |
| | 6 | If 0, *unit colour*: one data word is repeated across the line |
| | 7 | 1 to change the register |

Data follows in pairs of bytes, each pair covering eight dots, left first.

- **4 colour graphics.** One bit from each byte makes a number 0-3 for each dot, choosing a colour register.
- **16 colour graphics.** The low address byte gives two colours, background in bits 0-3 and foreground in 4-7. The high
  one chooses between them for each dot. A new background takes effect only when its foreground is first used, the old one
  continuing until then, so colours can meet inside a field.
- **Text.** The high address byte is the character. The low one selects colours, per dot column in 4 colour text.

Characters come from a ROM the processor cannot see. They are about 6 x 9 in a cell of 8 x 16.

### Colours
![Palette](img/palette.png)

    0 black         4 purple brown    8 grey          12 light blue
    1 dark blue     5 emerald green   9 middle blue   13 light green
    2 purple red    6 khaki brown    10 orange        14 light yellow
    3 red           7 mustard brown  11 pink          15 white

### Screen modes made by the ROM

| Mode | Dots | Colours | Bytes of RAM, graphics only | With four text lines (A) |
|---|---|---|---|---|
| 0 | 24 lines of 60 characters | | 3248 | |
| 1, 2 | 72 x 65 | 16, 4 | 1592 | 2144 |
| 3, 4 | 160 x 130 | 16, 4 | 6012 | 6564 |
| 5, 6 | 336 x 256 | 16, 4 | 23072 | 23624 |

The sizes are the "first free byte" values in the ROM's mode tables (`bank2/screenvectors.asm`). The hardware has 88, 176 and 352 dots; the ROM leaves a margin.

Text lines take 134 bytes: control word and 66 characters, three blank at each side. On a 48K machine:

    control byte of line n (1-24)   $BFEF - (n-1) * $86
    colour byte of line n           the byte below
    character c (1-66) of a line    control byte - 2*c, and its colour byte below that

The example in RM page 23 multiplies by the line number where it should be one less; its table on page 26 is right.

## Sound and stereo

Three oscillators and noise, each with a 4-bit volume, are added together for the television. Envelopes, glissando and tremolo are done by
the sound interrupt rewriting the volumes and frequencies.

Stereo, from SCH:

| Output | Contains |
|---|---|
| Left, pin 2 | Oscillator 0, with oscillator 1 and noise at a lower level |
| Right, pin 3 | Oscillator 2, with oscillator 1 and noise at a lower level |
| Television | Left + right |

So oscillator 1 and the noise are in the middle. This is the account in RM section 4.4; section 5.4 (0+1 left, 2+3 right) does not match
the circuit. Oscillator 0 and 2 mix through 3.3K resistors, the others through 5.6K.

Bit 6 of $FD00 samples the noise and is used for random numbers.

## Paddles

Each paddle has three 200K variable resistors and a button. To read one (`RunPdl`):

1. Write the number 0-5, with bit 3 set, to $FD06, keeping the bank bits.
2. Set oscillator 0 to count down once: $30 to $FC06, then $FFFF to $FC00.
3. Read $FD01 to start.
4. Latch and read the count until it stops changing. The amount counted is the position.

Numbers 0-2 are pots 1-3 of paddle 1, and 3-5 pots 1-3 of paddle 2 (SCH). Each pot sets the length of a pulse from a 556 timer, and oscillator 0
counts during the pulse. So sound on oscillator 0 is disturbed while a paddle is read.

## Cassette

One bit out (bit 0 of $FD06), one in (bit 7 of $FD00), two relays. All timing is done by the processor with
interrupts off.

A bit is two cycles of different length. A **1** is a long cycle then a short one, a **0** short then long. The reader compares the two, so tape speed matters little.

| | Half cycle, count at $02E6-$02EB | Approx. time |
|---|---|---|
| Leader | $24, $24 | 0.27 ms, all equal |
| Data, long | $3C | 0.45 ms |
| Data, short | $24 | 0.27 ms |
| Trailer | $18, then $24 | 0.18 and 0.27 ms |

The times are from counting processor cycles, 15 for each count. That gives about 1.4 ms a bit, 700 bits a second.

    leader      2024 pairs of equal cycles, about 2 seconds, then one 1 bit
    $55         flag
    type        $30 BASIC program, $31 machine code, $32 array
    name        as a block
    blocks      a BASIC program has two: program, symbol table
    trailer

    block:      length, high byte first;  checksum of those two;  data;  checksum of the data

Bytes are sent high bit first. A checksum starts at $56. For each byte it is exclusive ORed with the byte and
rotated left by one.

The reading and writing routines are called through vectors at $02C5, so other storage can replace tape; see [SD-DOS.md](SD-DOS.md).

Files of recordings for emulators are described in [DAI-files.md](DAI-files.md).

**Input level.** Vivien warns against feeding the cassette input from a computer's audio output at much over 1 volt: above about 2 V
the amplifier (IC14) can be destroyed. Boards before version 7 need about 1 V to work, version 7 about 0.2 V.

## Generic Hardware

### The video and the 8080 share the RAM

The yellow spot PROM (IC99, 74S288, sheet 2) shares it out. Its inputs are the phase, a count of 0 to 7 from IC85
(sheet 4), and whether the 8080 wants the RAM. In each group of eight phases, 4 to 6 are the same whether it wants it or not,
and are the video's. The 8080's go from 7 round to 3. So the 8080 gets a turn in every group, and waits a cycle or two
for it. The ROMs, the I/O and the stack's own RAM aren't shared, and don't wait.

How long it waits, on average, was worked out from *Personal Computer World*'s review of a DAI with BASIC V1.0 (its benchmarks,
timed by hand). V1.0 and V1.1 take the same time in the emulator, to a hundredth of a second :

| | Magazine | No waits | 2 cycles for each byte of RAM |
|---|---|---|---|
| Benchmark 1, integers | 0.68 s | 0.45 | 0.48 |
| Benchmark 1 | 0.93 | 0.63 | 0.66 |
| Benchmark 2 | 4.78 | 4.28 | 4.55 |
| Benchmark 8, without the maths chip | "eight times" 2.14, 17.1 | 15.8 | |

Whatever the length, the magazine's are about a quarter of a second longer, which is the hand on the stopwatch. Without that,
benchmark 2 is right with 2 cycles. This is an estimate, not a measurement : the magazine's DAI had a maths chip, which
does some of benchmark 2's sums. BASIC uses RAM once in 36 cycles, so it runs 5% or 6% slower. A program in RAM waits for each of its own bytes, so
it can be a third slower.

A real tape agrees that the ROM doesn't wait : in the recording described in Vivien's *Restauration Columbo* its bits are 58 to 73 samples long at 44.1kHz, 67 on average,
and counting the ROM's cycles at 2MHz gives 67.4.

### At power on

The processor starts at 0 but the hardware makes it fetch from $C000: after a reset, two gates invert the top two
address lines until the processor itself first produces an address of $8000 or more (SCH). The ROM then sets the stack and interrupts, looks for the maths chip, finds
the top of RAM, sets up the screen, shows the banner, and tries the DCE bus for something to boot from. It waits for a key. If the first
key comes from the RS232 input, that becomes the input device.

### Connectors

Numbering of the 6-pin 240 degree DIN sockets, looking into the socket on the computer, and the meaning of each pin (RM):

| Pin | Cassette | Paddle | Stereo |
|---|---|---|---|
| 1 | Output to recorder | +5V | |
| 2 | Motor | Pot 3 | Left |
| 3 | Motor | Pot 2 | Right |
| 4 | not used | Button | |
| 5 | Input from recorder | Pot 1 | |
| 6 (centre) | Ground | Ground | Ground |

**RS232**, 25-way female D: 1 ground, 2 data out, 3 data in, 4 ready input (high = ready; open = ready), 5, 6 and 8 +12V through 220 ohm, 7 ground. It is
wired as a terminal, so 2 and 3 may need crossing. From board revision 7, pins 23 and 24 carry the motor contacts of cassette 1 (SCH).

**DCE bus**: see [DCE.md](DCE.md) for the connector pinout and the caveats about discrepancies between the scanned pinout and the 31-pin schematic connector.

The television output is on UHF channel 36.

# Reference
Compiled from these sources, marked where it matters:

- **RM**: the reference manual (PCRM.pdf), sections 1 to 5.
- **FM**: the Firmware Manual memory map.
- **ROM**: what the V1.1 firmware does, from its source in `documents/reference/rom-source/`.
- **SCH**: the Indata schematics, revision 7.1 (1982), and the contents of the address PROMs, both from Bruno Vivien's DAI site, listed
  at the end.

Nothing here was measured on a machine. Where the sources disagree it says so.

## Checked against the French site

Compared with [Bruno Vivien DAI site](REFERENCE.md#bruno-vivien-dai-site).

| Subject | Page | Result |
|---|---|---|
| Processor, memory sizes, stack RAM | `introduction.html`, `reparation.htm` | Agrees |
| ROM bank switching | `doctechnique/Selection_ROMS.html` | Agrees on $FD06. Its closing line names RST 1, 2 and 3; the ROM uses 1, 4 and 5 |
| Devices on whole pages, $F8 to $FF | `doctechnique/DecodageAdresse.html` | Agrees |
| $C000, $E000 and RAM ranges | PROMs IC44, IC46 | Agrees |
| Addresses of text on the screen | `Adresses_Octets_Controle_Couleur.pdf` | Agrees, lines 1 to 7 compared |
| Tape bits, checksum, vectors at $02C5 | `formatcassette.htm`, `AudioCassetteInterface/` | Agrees. Trailer added here |
| Stack overflow | `TAC/StackOverflow.png`, schematic sheet 1 | **Was wrong here**: only writes cause it |
| Stereo, paddles, start up | Schematic sheets 1, 5, 7, 8 | Open questions now answered |
| DCE bus pins | Schematic sheet 1 | Differs, see Connectors |

Not compared: the service manual, which is a scan without text.

