# File di programma DAI

Fonte: [Documentazione dei file di programma DAI](REFERENCE.md#documentazione-dei-file-di-programma-dai)

Un file `.dai` contiene i byte di una registrazione su cassetta DAI. I file `.bas`, `.bin` e `.tab` sugli stessi siti hanno
lo stesso layout; l'estensione mostra solo il tipo.

Verificato leggendo 102 file da `disks/games/`: ogni checksum era corretto e non è rimasto nulla.

## Layout

    1 byte    type
    block     name
    block     second block
    block     third block

| Tipo | Estensione | Secondo blocco | Terzo blocco |
|---|---|---|---|
| $30 programma BASIC | `.bas` | Programma codificato, vedi [Semicompiler.md](Semicompiler.md) | Tabella dei simboli |
| $31 codice macchina | `.bin` | Indirizzo di caricamento, due byte, primo il basso | Il codice |
| $32 array | `.tab` | Un byte, tipo di elemento. $10 intero, $20 stringa | Gli elementi |

Ogni blocco è:

    2 bytes   length, HIGH byte first
    1 byte    checksum of the two length bytes
    n bytes   data
    1 byte    checksum of the data

Un checksum parte da $56. Per ogni byte: XOR esclusivo, poi rotazione a sinistra di un bit, il bit 7 va al bit 0.

    def checksum(data):
        c = 0x56
        for b in data:
            c ^= b
            c = ((c << 1) | (c >> 7)) & 255
        return c

## Cosa non c'è

Il leader, il byte di flag $55 e il trailer, che esistono solo su nastro. I file `.wav` hanno quelli, come suono.
`source/scripts/daitape.py` converte in entrambe le direzioni, e anche i compositi `.dtp`.

Un file BASIC è il programma codificato, non testo. Un file di codice macchina non ha un indirizzo di partenza; il nome o le note con il
programma di solito lo forniscono, per esempio `G7000`.

# Nastri compositi (`.dtp`)

Un intero nastro, diversi di questi record e un'intestazione di cosa digitare per avviarli : `documents/tapes.md`.
