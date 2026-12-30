# DAI Personal Computer: hardware

Fonte: [Documentation hardware de developmento DAI](REFERENCE.md#documentation-hardware-de-developmento-dai)

## Indice

- [Memoria](#memoria)
- [Dispositivos](#dispositivos)
- [Interruptiones](#interruptiones)
- [Claviero](#claviero)
- [Schermo](#schermo)
- [Sono e stereo](#sono-e-stereo)
- [Palettas](#palettas)
- [Cassetta](#cassetta)
- [Hardware generic](#hardware-generic)
- [Referentias](#referentias)
- [Comparate con le sito francese](#comparate-con-le-sito-francese)

## Memoria 

**Mappa de memoria**
| Typo | Adresse | Contento |
|---|---|---|
| RAM | $0000-$003F | Punctos de entrata de interruption e RST, configurate per le ROM |
| RAM | $0040-$02EB | Variabiles de systema, vide `include/system.inc` in le mesme loco |
| RAM | $02EC-$xxxx | Heap, programma BASIC, tabula de symbolos, libere |
| RAM | $xxxx-$BFFF | Schermo. $B350-$BFFF pro modo de texto 0|
| ROM | $C000-$DFFF | ROM fixe |
| ROM | $E000-$EFFF | 4 bancas ROM commutabile: 0, 1, 2 o 3 |
| Dispositivo | $F000-$F7FF | ROM del X-bus, per exemplo SD-DOS. Scriber hic signala *overflow del pila* |
| RAM | $F800-$F8FF | RAM static pro le pila |
| Dispositivo | $F900-$FAFF | De reserva |
| Dispositivo | $FB00-$FBFF | Dispositivos - chip mathematic (AMD 9511) |
| Dispositivo | $FC00-$FCFF | Dispositivos - generator de sono (8253) |
| Dispositivo | $FD00-$FDFF | Dispositivos - I/O discrete |
| Dispositivo | $FE00-$FEFF | Dispositivos - porta parallel / bus DCE (8255) |
| Dispositivo | $FF00-$FFFF | Dispositivos - TICC |



Cata dispositivo decodifica solmente le byte superior de su adresse, e alicun bits basse. Assi $FFF3 es le mesme registro como $FF03, e
$FE3E le mesme como $FE02. Le firmware usa $FFF0-$FFFD pro TICC, ubi RM da $FF00-$FF0D.

### Adresses de RAM

Il ha tres bancas, A, B e C, de 4K o 16K cata un.

| Dimension | B e C | A |
|---|---|---|
| 8K | $0000-$1FFF | |
| 12K | $1000-$2FFF | $0000-$0FFF |
| 32K | $0000-$7FFF | |
| 36K | $1000-$8FFF | $0000-$0FFF |
| 48K | $4000-$BFFF | $0000-$3FFF |

B contine le adresses par e C le impares, assi le logica video pote leger 16 bits a un vice. A non pote esser monstrate. Le
disposition es determinate per un PROM e un commutator. Le ROM trova le dimension testante un byte cata 4K (`FindTopOfMemory`).

### Adresses de ROM

#### Bancas ROM

Le bits 7 e 6 es le banca, 0-3 (`bank0.bin` a `bank3.bin`). Le bit 7 elige le chip (bancas 0 e 1, o 2 e 3) e le bit 6 su medietate inferior o superior (SCH).

Le bits 6 e 7 de $FD06 elige le banca a $E000. Le porta non pote esser legite utilemente, dunque un copia es mantenite a $0040.

| Banca | Contento | Appellate con |
|---|---|---|
| 0 | Execution BASIC, functiones, LIST | appellationes ordinari; illo es le stato de reposo |
| 1 | Mathematica, sono | `RST 4`, pois un byte |
| 2 | Schermo, editor | `RST 5`, pois un byte |
| 3 | Codificator, utilitate | `RST 1`, pois un byte |

Le byte post le `RST` es le medietate basse de un adresse in $E000-$E0FF, ubi cata banca ha un tabula de saltos. Le gestor commuta le banca, appella, commuta retro e retorna post le byte. Pro `RST 4` le valor a $00D4 es addite prime: 0 pro mathematica in software, $7B si un 9511 esseva trovate al reset.

#### Modulos del firmware

| Adresse de memoria  | Description |
|-----------------|-------------|
| ` C000 -  C6BF` | Utilitates mathematic |
| ` C6C0 -  C718` | Commutation de bancas |
| ` C719 -  D100` | Gestor BASIC |
| ` D101 -  D194` | Gestor de textos |
| ` D195 -  D23C` | Gestor de heap |
| ` D23D -  D8FA` | Gestor I/O |
| ` D8FB -  D9F4` | Gestor de interruptiones |
| ` D9F5 -  DAD3` | Gestor de errores |
| ` DAD4 -  DDD0` | Rutinas de impression |
| ` DDD1 -  DE01` | Rutinas de servicio de codification |
| ` DE02 -  DEB4` | Utilitates de byte singule/duple |
| ` DEB5 - 0ECAA` | Modulo de execution/run-time BASIC |
| `0ECAB - 0EFFF` | Gestor de listas |
| `1E000 - 1EE6D` | Pacchetto mathematic |
| `1EE6E - 1EFFF` | Modulo sonor |
| `2E000 - 2EBF3` | Pacchetto de pilotamento del schermo |
| `2EBF4 - 2EFFF` | Pacchetto del editor |
| `3E000 - 3E9FF` | Pacchetto de codification |
| `3EA00 - 3EFFF` | Pacchetto de utilitate |

## Dispositivos

### Chip mathematic - AMD 9511 ($FB00)

$FB00 datos, $FB02 commando (scription) e stato (lectura). Le chip face attender le processator. Cargas e immagazinationes de 16 bits (`LHLD`, `SHLD`) non functiona con illo (RM).

### Generator de sono - Intel 8253 ($FC00)

| Adresse | Uso |
|---|---|
| $FC00 | Oscillator 0. Etiam temporisa le palettas |
| $FC02 | Oscillator 1 |
| $FC04 | Oscillator 2 |
| $FC06 | Controlo |

Scribe $36, $76 o $B6 a $FC06 pro le oscillator 0, 1 o 2 (unda quadrate, duo bytes), pois le byte basse e alte de
2,000,000 / frequentia a su adresse. Le `FREQ` de BASIC face le division. Intervallo 31 Hz a 1 MHz. RM numera le oscillatores 1 a 3 in
alicun locos.

### I/O de dispositivos discrete ($FD00)

| Adresse de memoria | Modo  | bit | Description |
|----------------|-------|-----|-------------|
| `FD00`         | lectura  |     | POR1 IN |
|                |       |   0 | nulle |
|                |       |   1 | nulle |
|                |       |   2 | PIPGE: Signal de pagina |
|                |       |   3 | PIDTR: Exito serial preste (DTR)|
|                |       |   4 | PIBU1: Boton sur paletta 1 (1 = premite) |
|                |       |   5 | PIBU2: Boton sur paletta 2 (1 = premite) |
|                |       |   6 | PIRPI: Datos aleatori |
|                |       |   7 | PICAI: Datos de entrata de cassetta |
| `FD01`         | lectura  |     | PDLST: IN  Impulsio singule usate pro activar le circuito temporisator del paletta |
| `FD04`         | scriptura |     | POR1:  OUT  |
|                |       | 0-3 | Volumine del oscillator canale 0 |
|                |       | 4-7 | Volumine del oscillator canale 1 |
| `FD05`         | scriptura |     | POR1:  OUT  |
|                |       | 0-3 | Volumine del oscillator canale 2 |
|                |       | 4-7 | Volumine del generator de ruito aleatori |
| `FD06`         | scriptura |     | POR0:  OUT |
|                |       |   0 | POCAS: Datos de exito de cassetta |
|                |       | 1-3 | Selection e activation del paletta |
|                |       |   4 | POCM1:  Controlo de motor de cassetta 1 (0 = in marcha) |
|                |       |   5 | POCM2:  Controlo de motor de cassetta 2 (0 = in marcha) |
|                |       | 6-7 | Commutation de bancas ROM |

Le ROM mantene copias del portas de exito, pois un programma que cambia un bit non debe perturbar le alteres. Cambiar $FD06 ab un programma in RAM sin restabilir le banca pote facer collider BASIC.

**Selection del paletta.** RM es in disaccordo con se mesme: le texto dice que tres bits selige le paletta, le tabula da duo e un activation. SCH monstra proque. Le bits 0 a 2 vade tote al selector e le bit 3 es le activation, ma le bit 0 es etiam le exito de cassetta. Le ROM face le mesme, scribente 0-5 al bits 0-2 e ponente le bit 3.

**Botones de paletta.** Le bit 4 es le paletta 1 e le bit 5 le paletta 2 (SCH, FM). RM los nomina dextera e sinistra.

**Volumines.** SCH etiquetta le duo medietates de $FD04 e $FD05 al inverso. Le tabula supra es lo que le ROM usa (`bank1/sound.asm`) e lo que RM dice.

### $FE00 porta parallel / bus DCE (8255)

$FE00, $FE01, $FE02 es le portas A, B, C (nominate 0, 1, 2 sur le bus DCE). $FE03 es controlo.

### $FF00 TICC

| Adresse | Modo | Uso |
|---|---|---|
| $FF00 | lectura | Entrata serial |
| $FF01 | lectura | Bits 0-6 columnas del claviero; 7 es IN7 del bus DCE, connectite al signalo de blanking de pagina de 20 ms |
| $FF02 | lectura | Qual interruption es pendente, como un instruction RST |
| $FF03 | lectura | Stato: 0 error de frame, 1 overrun, 2 linea de entrata, 3 byte recipite, 4 preste pro inviar, 5 interruption pendente, 6 prime bit de datos vidite, 7 bit de initio vidite |
| $FF04 | scriptura | Commando: 0 reset, 1 inviar break, 2 interruption 7 ab IN7 (1) o temporisator 5 (0), 3 activation de acknowledgment |
| $FF05 | scriptura | Velocitate de baud |
| $FF06 | scriptura | Exito serial. Solmente quando le bit 4 de stato es ponite |
| $FF07 | scriptura | Lineas del claviero |
| $FF08 | scriptura | Masca de interruptiones |
| $FF09-$FF0D | scriptura | Temporisatores 1 a 5, in unidades de 64 us, usque a 16 ms |

Velocitates de baud: 110, 150, 300, 1200, 2400, 4800, 9600 es $01, $02, $04, $08, $10, $20, $40 con duo bits de arresto.
Adde $80 pro un. Le ROM pone $C0, 9600 baud, un bit de arresto.

## Interruptiones

TICC pone le instruction RST sur le bus. Le ROM copia un salto curte a transverso de un adresse de RAM a cata puncto de entrata, assi illos pote esser redirigite.

| RST | Fonte | Vector | Uso in BASIC |
|---|---|---|---|
| 0 | Temporisator 1 | $0062 | Utilitate, traciamento |
| 1 | Temporisator 2 | $0064 | Non como interruption: appello al banca 3 |
| 2 | Externe | $0066 | Overflow del pila |
| 3 | Temporisator 3 | $0068 | Involuturas de sono, cata 5.12 ms |
| 4 | Serial recipite | $006A | Non como interruption: appello al banca 1 |
| 5 | Serial inviate | $006C | Non como interruption: appello al banca 2 |
| 6 | Temporisator 4 | $006E | Claviero. Le temporisator es 16.32 ms, scannate cata secunde vice |
| 7 | IN7 | $0070 | Horologio de 20 ms: `WAIT TIME` e le cursor |

**Overflow del pila.** Le interruption externe es activate per un **scription** a $F000-$F7FF, justo sub le pila, e BASIC
reporta `STACK OVERFLOW`. Le lectura face nihil, assi un ROM functiona ibi sin ulle modification. In SCH, le transistor T1 passa le
signalo del PROM de adresses (IC44 pin 9) solmente durante que le linea de scription del processator es active. RAM a iste adresse
require un modification.

Proque RST 4 e 5 es usate como appellos, BASIC non usa interruptiones serial. Illo verifica periodicamente.

## Claviero

56 claves in 8 lineas per 7 columnas, scannate per le ROM. Scribe un bit 1 a $FF07 pro un linea e lege $FF01; un clave premite da un 1 in su columna.

| Linea | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| 0 | 0 | 8 | retorno | H | P | X | supra |
| 1 | 1 | 9 | A | I | Q | Y | infra |
| 2 | 2 | : | B | J | R | Z | sinistra |
| 3 | 3 | ; | C | K | S | [ | dextera |
| 4 | 4 | , | D | L | T | ^ | tab |
| 5 | 5 | - | E | M | U | spatio | ctrl |
| 6 | 6 | . | F | N | V | rept | break |
| 7 | 7 | / | G | O | W | cancela char | shift |

Le litteras sin shift es majusculas. CTRL es un serratura que inversa isto. Le codices veni de tabulas a $E8C5
e $E8FD in le banca 3, per un punctator, assi un programma pote fornir le suos proprie.

## Schermo

Le schermo es un lista de lineas, cata un con su proprie modo, legite ab le alto del RAM **verso basso**. Sur un machina de 48K illo comencia a
$BFFF.

Cata linea comencia con un parola de controlo de duo bytes:

| Byte | Bits | Significato |
|---|---|---|
| Adresse alte: modo | 0-3 | Altitude: (n+1) x 2 scansiones |
| | 4-5 | Punctos horizontal: 0 = 88, 1 = 176, 2 = 352, 3 = 528 |
| | 6-7 | 0 = graphica de 4 colores, 1 = texto de 4 colores, 2 = graphica de 16 colores, 3 = texto de 16 colores |
| Adresse basse: color | 0-3 | Color |
| | 4-5 | Qual del quatro registros de color cargar con illo |
| | 6 | Si 0, *color unitari*: un parola de datos es repetite a transverso del linea |
| | 7 | 1 pro cambiar le registro |

Le datos seque in pares de bytes, cata par coperi octo punctos, sinistra prime.

- **Graphica de 4 colores.** Un bit de cata byte forma un numero 0-3 pro cata puncto, eliger un registro de color.
- **Graphica de 16 colores.** Le byte de adresse basse da duo colores, fundo in le bits 0-3 e primo plano in 4-7. Le alte
  elige inter illos pro cata puncto. Un nove fundo prende effecto solmente quando su primo plano es usate prime, le vetere
  continuante usque tunc, assi le colores pote incontrar se intra un campo.
- **Texto.** Le byte de adresse alte es le character. Le basse selige colores, per columna de punctos in texto de 4 colores.

Le characteres veni de un ROM que le processator non pote vider. Illos es circa 6 x 9 in un cella de 8 x 16.

### Colores
![Paletta](../../../en/computer_8bit/DAI/img/palette.png)

    0 black         4 purple brown    8 grey          12 light blue
    1 dark blue     5 emerald green   9 middle blue   13 light green
    2 purple red    6 khaki brown    10 orange        14 light yellow
    3 red           7 mustard brown  11 pink          15 white

### Modos de schermo facite per le ROM

| Modo | Punctos | Colores | Bytes de RAM, solmente graphica | Con quatro lineas de texto (A) |
|---|---|---|---|---|
| 0 | 24 lineas de 60 characteres | | 3248 | |
| 1, 2 | 72 x 65 | 16, 4 | 1592 | 2144 |
| 3, 4 | 160 x 130 | 16, 4 | 6012 | 6564 |
| 5, 6 | 336 x 256 | 16, 4 | 23072 | 23624 |

Le dimensiones es le valores de "prime byte libere" in le tabulas de modos del ROM (`bank2/screenvectors.asm`). Le hardware ha 88, 176 e 352 punctos; le ROM lassa un margine.

Le lineas de texto occupa 134 bytes: parola de controlo e 66 characteres, tres vacue a cata latere. Sur un machina de 48K:

    control byte of line n (1-24)   $BFEF - (n-1) * $86
    colour byte of line n           the byte below
    character c (1-66) of a line    control byte - 2*c, and its colour byte below that

Le exemplo in RM pagina 23 multiplica per le numero del linea ubi illo deberea esser un unitate minus; su tabula sur pagina 26 es correcte.

## Sono e stereo

Tres oscillatores e ruito, cata un con un volumine de 4 bits, es addite insimul pro le television. Involuturas, glissando e tremolo es facite per
le interruption de sono que rescribe le volumines e frequentias.

Stereo, ab SCH:

| Exito | Contine |
|---|---|
| Sinistra, pin 2 | Oscillator 0, con oscillator 1 e ruito a un nivello plus basse |
| Dextera, pin 3 | Oscillator 2, con oscillator 1 e ruito a un nivello plus basse |
| Television | Sinistra + dextera |

Assi le oscillator 1 e le ruito es in le medio. Isto es le description in RM section 4.4; section 5.4 (0+1 sinistra, 2+3 dextera) non corresponde
al circuito. Le oscillatores 0 e 2 misce se a transverso de resistentias de 3.3K, le alteres a transverso de 5.6K.

Le bit 6 de $FD00 monstra le ruito e es usate pro numeros aleatori.

## Palettas

Cata paletta ha tres resistentias variabile de 200K e un boton. Pro leer un (`RunPdl`):

1. Scribe le numero 0-5, con le bit 3 ponite, a $FD06, mantenente le bits de banca.
2. Pone le oscillator 0 a contar verso basso un vice: $30 a $FC06, pois $FFFF a $FC00.
3. Lege $FD01 pro initiar.
4. Fixa e lege le conto usque que illo cessa de cambiar. Le quantitate contate es le position.

Le numeros 0-2 es le potentiometros 1-3 del paletta 1, e 3-5 le potentiometros 1-3 del paletta 2 (SCH). Cata potentiometro determina le longitude de un pulso de un temporisator 556, e le oscillator 0
conta durante le pulso. Assi le sono sur le oscillator 0 es disturbate durante que un paletta es legite.

## Cassetta

Un bit de exito (bit 0 de $FD06), un de entrata (bit 7 de $FD00), duo relais. Tote le chronometria es facite per le processator con
interruptiones disactivate.

Un bit es duo cyclos de longitude differente. Un **1** es un cyclo longe pois un curte, un **0** curte pois longe. Le lector compara le duo, assi le velocitate del banda importa poc.

| | Medie cyclo, conto a $02E6-$02EB | Tempore approx. |
|---|---|---|
| Preambulo | $24, $24 | 0.27 ms, tote equal |
| Datos, longe | $3C | 0.45 ms |
| Datos, curte | $24 | 0.27 ms |
| Postambulo | $18, pois $24 | 0.18 e 0.27 ms |

Le tempores veni del conto de cyclos del processator, 15 pro cata conto. Isto da circa 1.4 ms per bit, 700 bits per secunda.

    leader      2024 pairs of equal cycles, about 2 seconds, then one 1 bit
    $55         flag
    type        $30 BASIC program, $31 machine code, $32 array
    name        as a block
    blocks      a BASIC program has two: program, symbol table
    trailer

    block:      length, high byte first;  checksum of those two;  data;  checksum of the data

Le bytes es inviate con le bit alte prime. Un checksum comencia a $56. Pro cata byte illo es combinate in OR exclusive con le byte e
rotante a sinistra per un.

Le rutinas de lectura e scriptura es appellate per vectores a $02C5, assi altere immagazinamento pote reimplaciar le banda; vide [SD-DOS.md](SD-DOS.md).

Le files de enregistramentos pro emulatores es describite in [DAI-files.md](DAI-files.md).

**Nivello de entrata.** Vivien averti contra alimentar le entrata de cassetta ab le exito audio de un computator a multo plus de 1 volt: supra circa 2 V
le amplificator (IC14) pote esser destruite. Placas ante version 7 necessita circa 1 V pro functionar, version 7 circa 0.2 V.

## Hardware generic

### Le video e le 8080 comparti le RAM

Le PROM de puncto jalne (IC99, 74S288, folio 2) lo distribue. Su entratas es le phase, un conto de 0 a 7 ab IC85
(folio 4), e si le 8080 vole le RAM. In cata gruppo de octo phases, 4 a 6 es le mesme si illo lo vole o non,
e es del video. Le del 8080 vade de 7 verso 3. Assi le 8080 recipe un torno in cata gruppo, e attende un cyclo o duo
pro illo. Le ROMs, le I/O e le RAM proprie del pila non es compartite, e non attende.

Quante illo attende, in media, esseva calculate ab le revision de *Personal Computer World* de un DAI con BASIC V1.0 (su benchmarks,
chronometrate manualmente). V1.0 e V1.1 prende le mesme tempore in le emulator, usque a un centesimo de secunda :

| | Revista | Sin attender | 2 cyclos pro cata byte de RAM |
|---|---|---|---|
| Benchmark 1, integros | 0.68 s | 0.45 | 0.48 |
| Benchmark 1 | 0.93 | 0.63 | 0.66 |
| Benchmark 2 | 4.78 | 4.28 | 4.55 |
| Benchmark 8, sin le chip mathematic | "octo vices" 2.14, 17.1 | 15.8 | |

Qualcunque que sia le duration, le del revista es circa un quarto de secunda plus longe, que es le mano sur le chronometro. Sin isto,
benchmark 2 es correcte con 2 cyclos. Isto es un estimation, non un mesuration : le DAI del revista habeva un chip mathematic, que
face alicun del summas de benchmark 2. BASIC usa le RAM un vice in 36 cyclos, assi illo functiona 5% o 6% plus lentemente. Un programma in RAM attende pro cata un de su proprie bytes, assi
illo pote esser un tertio plus lentemente.

Un banda real concorda que le ROM non attende : in le enregistramento describite in *Restauration Columbo* de Vivien su bits es 58 a 73 monstras longe a 44.1kHz, 67 in media,
e contante le cyclos del ROM a 2MHz da 67.4.

### Al accension

Le processator comencia a 0 ma le hardware le face recuperar ab $C000: post un reset, duo portas inverte le duo lineas de adresse superior usque que le processator mesme produce prime un adresse de $8000 o plus (SCH). Le ROM pois ordina le pila e interruptiones, cerca le chip mathematic, trova
le alto del RAM, appronta le schermo, monstra le banner, e proba le bus DCE pro alique ab que initiar. Illo attende un clave. Si le prime
clave veni del entrata RS232, illo deveni le dispositivo de entrata.

### Connectores

Numeration del socculos DIN de 6 pinos a 240 grados, reguardante in le socculo sur le computator, e le significato de cata pin (RM):

| Pin | Cassetta | Paletta | Stereo |
|---|---|---|---|
| 1 | Exito al registrator | +5V | |
| 2 | Motor | Pot 3 | Sinistra |
| 3 | Motor | Pot 2 | Dextera |
| 4 | non usate | Boton | |
| 5 | Entrata del registrator | Pot 1 | |
| 6 (centro) | Terra | Terra | Terra |

**RS232**, D femina de 25 vias: 1 terra, 2 datos exito, 3 datos entrata, 4 entrata preste (alte = preste; aperte = preste), 5, 6 e 8 +12V a transverso de 220 ohm, 7 terra. Illo es
cablate como un terminal, assi 2 e 3 pote necessitar esser cruciate. Ab revision 7 del placa, le pinos 23 e 24 porta le contactos de motor del cassetta 1 (SCH).

**Bus DCE**: vide [DCE.md](DCE.md) pro le pinout del connector e le precautiones sur le discrepantias inter le pinout scannate e le connector schematic de 31 pinos.

Le exito de television es sur le canal UHF 36.

# Referentias
Compilate ab iste fontes, marcate ubi illo importa:

- **RM**: le manual de referentia (PCRM.pdf), sectiones 1 a 5.
- **FM**: le mappa de memoria del Manual del Firmware.
- **ROM**: lo que le firmware V1.1 face, ab su codice fonte in `documents/reference/rom-source/`.
- **SCH**: le schemas Indata, revision 7.1 (1982), e le contentos del PROMs de adresses, ambe ab le sito DAI de Bruno Vivien, listate
  al fin.

Nihil hic esseva mesurate sur un machina. Ubi le fontes discorda, le texto lo indica.

## Comparate con le sito francese

Comparate con le [Sito DAI de Bruno Vivien](REFERENCE.md#sito-dai-de-bruno-vivien).

| Subjecto | Pagina | Resultato |
|---|---|---|
| Processator, dimensiones de memoria, RAM del pila | `introduction.html`, `reparation.htm` | Concorda |
| Commutation de bancas ROM | `doctechnique/Selection_ROMS.html` | Concorda sur $FD06. Su linea final nomina RST 1, 2 e 3; le ROM usa 1, 4 e 5 |
| Dispositivos sur paginas integre, $F8 a $FF | `doctechnique/DecodageAdresse.html` | Concorda |
| $C000, $E000 e intervallos de RAM | PROMs IC44, IC46 | Concorda |
| Adresses del texto sur le schermo | `Adresses_Octets_Controle_Couleur.pdf` | Concorda, lineas 1 a 7 comparate |
| Bits de banda, checksum, vectores a $02C5 | `formatcassette.htm`, `AudioCassetteInterface/` | Concorda. Postambulo addite hic |
| Overflow del pila | `TAC/StackOverflow.png`, schema folio 1 | **Esseva errate hic**: solmente scripturas lo causa |
| Stereo, palettas, initio | Schemas folios 1, 5, 7, 8 | Questiones aperte nunc respondite |
| Pinos del bus DCE | Schema folio 1 | Differe, vide Connectores |

Non comparate: le manual de servicio, que es un scan sin texto.
