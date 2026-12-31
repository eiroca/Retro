# DAI program files

Source: [DAI program files documentation](REFERENCE.md#dai-program-files-documentation)

A `.dai` file holds the bytes of one DAI cassette recording. `.bas`, `.bin` and `.tab` files on the same sites have
the same layout; the extension only shows the type.

Checked by reading 102 files from `disks/games/`: every checksum was right and nothing was left over.

## Layout

    1 byte    type
    block     name
    block     second block
    block     third block

| Type | Extension | Second block | Third block |
|---|---|---|---|
| $30 BASIC program | `.bas` | Encoded program, see [Semicompiler.md](Semicompiler.md) | Symbol table |
| $31 machine code | `.bin` | Load address, two bytes, low first | The code |
| $32 array | `.tab` | One byte, element type. $10 integer, $20 string | The elements |

Each block is:

    2 bytes   length, HIGH byte first
    1 byte    checksum of the two length bytes
    n bytes   data
    1 byte    checksum of the data

A checksum starts at $56. For each byte: exclusive OR it in, then rotate left one bit, bit 7 going to bit 0.

    def checksum(data):
        c = 0x56
        for b in data:
            c ^= b
            c = ((c << 1) | (c >> 7)) & 255
        return c

## What is not in it

The leader, the $55 flag byte and the trailer, which exist only on tape. `.wav` files have those, as sound.
`source/scripts/daitape.py` converts either way, and `.dtp` composites too.

A BASIC file is the encoded program, not text. A machine code file has no start address; the name or the notes with the
program usually give it, for example `G7000`.

# Composite tapes (`.dtp`)

A whole tape, several of these records and a header of what to type to start them : `documents/tapes.md`.
