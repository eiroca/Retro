# DAI bus DCE

![Real World Card Breadboard](https://electrickery.nl/comp/dai/rwcfcard.jpg)  
Tabula breadboard Real World. Le major parte del cartas usava un 8255 como logica basic.

Le bus DCE del computator DAI es lo que lo rende plus que un ordinari home computer. Le bus offere un maniera structurate de connecter periphericos al computator. Internamente le bus DCE es simplemente un chip 8255. Iste dispositivo offere duo portas I/O de 8 bits e duo de 4 bits. Duo modos de operation es possibile:

- modo basic

- modo DCE

In modo basic solo un dispositivo pote esser connectite. Le portas pote esser usate in qualcunque maniera que le designator desira. Iste modo es ideal pro simple programmatores de (E)PROM.

In modo DCE le uso del portas es predefinite.

- Porta A es un bus DATA bidirectional

- Porta B es un bus de adresses (4 bits pro selector un carta, 4 bits pro adressar intra un carta)

- Le parte inferior del porta C es usate como bus de controlo:

  - bit 0: expansion del bus (alterna cartas 0-15 con 16-31)

  - bit 1: pulso de scriptura

  - bit 2: pulso de lectura

  - bit 3: non usate

Le parte superior del porta C non es usate.

Le major parte del cartas usava un chip 8255 pro le decodification de adresses interne. Assi, pro usar le bus DCE on debeva initialisar un 8255, e pro le major parte del cartas sur le bus, un altere 8255!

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

Avvertimentos sur le connector ab le referentia hardware: in le pinout scannate del bus DCE le pinos 1, 3, 10 e 12 es modificate a mano, dunque verificar los ante de connecter qualcunque cosa; le pin 4 non es legibile in le scan. Le schema Indata numera le mesme signales pro un differente connector de 31 pinos: porta 0: 24, 26, 28, 30, 29, 27, 25, 23; porta 1: 12, 10, 8, 7, 9, 11, 13, 15; porta 2: 18, 17, 16, 14, 19, 20, 21, 22; -5V sur le pin 1, +12V sur le 2, terra sur le 6, +5V sur le 31. Le duo non concorda sur le pinos de alimentation, dunque determinar qual connector le machina ha ante de connecter qualcunque cosa.

Referentia: [Documentation hardware de developmento DAI](REFERENCE.md#documentation-hardware-de-developmento-dai)

Fonte: DAI Reference Manual, DAInamic 0/1 (1980) e un cartella Indata DAI.  
Riferimento: [Pagina DAI de Electrickery](REFERENCE.md#pagina-dai-de-electrickery)

[Retorno al DAI Personal Computer](DAI.md)
