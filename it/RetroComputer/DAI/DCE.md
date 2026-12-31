# DAI bus DCE

![Real World Card Breadboard](https://electrickery.nl/comp/dai/rwcfcard.jpg)  
Scheda breadboard Real World. La maggior parte delle schede usava un 8255 come logica di base.

Il bus DCE del computer DAI è ciò che lo rende più di un normale home computer. Il bus offre un modo strutturato per collegare periferiche al computer. Internamente il bus DCE è semplicemente un chip 8255. Questo dispositivo offre due porte I/O a 8 bit e due a 4 bit. Sono possibili due modalità di funzionamento:

- modalità base

- modalità DCE

In modalità base è possibile collegare un solo dispositivo. Le porte possono essere usate in qualsiasi modo il progettista desideri. Questa modalità è ideale per semplici programmatori di (E)PROM.

In modalità DCE l'uso delle porte è predefinito.

- La porta A è un bus DATA bidirezionale

- La porta B è un bus di indirizzi (4 bit per selezionare una scheda, 4 bit per indirizzare all'interno di una scheda)

- La parte inferiore della porta C è usata come bus di controllo:

  - bit 0: espansione bus (alterna schede 0-15 con 16-31)

  - bit 1: impulso di scrittura

  - bit 2: impulso di lettura

  - bit 3: non usato

La parte superiore della porta C non è usata.

La maggior parte delle schede usava un chip 8255 per la decodifica degli indirizzi interna. Quindi per usare il bus DCE bisognava inizializzare un 8255, e per la maggior parte delle schede sul bus, un altro 8255!

```
SIGNAL NAME  RWC pin  PC pin
P0B0           24       16   \
P0B1           26       14   |
P0B2           28       12   |
P0B3           30       10   | Databus
P0B4           29        9   | 
P0B5           27       11   |
P0B6           25       13   |
P0B7           23       15   /
P1B0           12       30   \
P1B1           10       31   | Card select
P1B2            8       32   |
P1B3            7       25   /
P1B4            9       24   \
P1B5           11       23   | Internal card addressing
P1B6           13       22   |
P1B7           15       21   /
P2B0           18       26     Bus expand
P2B1           17       27     Write
P2B2           16       28     Read
P2B3           14       29
P2B4           19       20
P2B5           20       19
P2B6           21       18
P2B7           22       17
EXINTR+         4        6     External Interrupt
IN7+            3        5     Parallel input Bit 7(aux. interrupt)
EXRESET         5        7     External Reset (Ground for Reset)
+12V            2        2
+5V            31        1
-5V             1        3
INTR            -       33     INTERRUPT PIN 14 OF CPU 8080
IN7+            -       34
NC              -        8     Not connected
GROUND          6        4
```

Avvertenze sul connettore dal riferimento hardware: nel pinout scansionato del bus DCE i pin 1, 3, 10 e 12 sono stati modificati a mano, quindi verificarli prima di collegare qualsiasi cosa; il pin 4 non è leggibile nella scansione. Lo schema Indata numera gli stessi segnali per un diverso connettore a 31 pin: porta 0: 24, 26, 28, 30, 29, 27, 25, 23; porta 1: 12, 10, 8, 7, 9, 11, 13, 15; porta 2: 18, 17, 16, 14, 19, 20, 21, 22; -5V sul pin 1, +12V sul 2, massa sul 6, +5V sul 31. I due connettori non concordano sui pin di alimentazione, quindi accertarsi di quale connettore disponga la macchina prima di collegare qualsiasi cosa.

Riferimento: [Documentazione hardware di sviluppo DAI](REFERENCE.md#documentazione-hardware-di-sviluppo-dai)

Fonte: DAI Reference Manual, DAInamic 0/1 (1980) e una cartella Indata DAI.  
Riferimento: [Pagina DAI di Electrickery](REFERENCE.md#pagina-dai-di-electrickery)

[Ritorno al DAI Personal Computer](DAI.md)
