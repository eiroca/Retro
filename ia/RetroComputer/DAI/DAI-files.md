# Files de programma DAI

Fonte: [Documentation del files de programma DAI](REFERENCE.md#documentation-del-files-de-programma-dai)

Un file `.dai` contine le bytes de un registration de cassetta DAI. Files `.bas`, `.bin` e `.tab` sur le mesme sitos ha
le mesme structura; le extension solmente monstra le typo.

Verificate per leger 102 files ab `disks/games/`: cata checksum esseva correcte e nihil remaneva.

## Structura

    1 byte    type
    block     name
    block     second block
    block     third block

| Typo | Extension | Secunde blocco | Tertie blocco |
|---|---|---|---|
| $30 programma BASIC | `.bas` | Programma codificate, vide [Semicompiler.md](Semicompiler.md) | Tabula de symbolos |
| $31 codice de machina | `.bin` | Adresse de carga, duo bytes, basse primo | Le codice |
| $32 array | `.tab` | Un byte, typo de elemento. $10 integer, $20 string | Le elementos |

Cata blocco es:

    2 bytes   length, HIGH byte first
    1 byte    checksum of the two length bytes
    n bytes   data
    1 byte    checksum of the data

Un checksum comencia a $56. Pro cata byte: XOR lo in, pois rotar a sinistra un bit, bit 7 vadente a bit 0.

    def checksum(data):
        c = 0x56
        for b in data:
            c ^= b
            c = ((c << 1) | (c >> 7)) & 255
        return c

## Que non es in illo

Le leader, le byte de flag $55 e le trailer, que existe solmente sur cassetta. Files `.wav` ha illos, como sono.
`source/scripts/daitape.py` converte in ambe directiones, e tamben le compositos `.dtp`.

Un file BASIC es le programma codificate, non texto. Un file de codice de machina ha nulle adresse de comenciamento; le nomine o le notas con le
programma usualmente lo da, per exemplo `G7000`.

# Cassettas composite (`.dtp`)

Un cassetta integre, plure de iste registrationes e un capite de lo que on debe scriber pro comenciar los : `documents/tapes.md`.
