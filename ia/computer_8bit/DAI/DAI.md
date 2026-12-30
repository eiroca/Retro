# DAI Personal Computer

## Informationes technic

Fonte: [Documentation hardware de developmento DAI](REFERENCE.md#documentation-hardware-de-developmento-dai)

| | |
|---|---|
| Processator | 8080A a 2 MHz |
| RAM | 8K, 12K, 32K, 36K o 48K dynamic, plus 256 bytes static pro le pila |
| ROM | 24K: 8K fixe, 16K in quatro bancas commutabile de 4K |
| Mathematica | Soculo pro un AMD 9511, optional |
| Schermo | Logica proprie, lege le RAM principal. PAL, SECAM, NTSC o monitor per modulo plug-in. 16 colores |
| Sono | Intel 8253, tres oscillatores; generator de ruito; quatro controlos de volumine; stereo |
| Temporisatores, interruptiones, serial, claviero | Un chip, nominate TICC (TMS 5501) |
| Porta parallel | Intel 8255, exponite como le bus DCE |
| Altere | Duo interfacies de cassetta con controlo de motor, duo palettas con tres controlos cata un |

Tote le entrata e exito es mappate in memoria; le portas IN e OUT del 8080 non es usate pro ulle cosa intra le machina.

### Diagramma de blocos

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



Informationes hardware detaliate es in [Hardware.md](Hardware.md).

## Mappa de memoria

Informationes hardware detaliate es in [Hardware.md](Hardware.md#memoria).

| Typo | Adresse de memoria | Description |
|---|----------------|-------------|
| RAM | `0000-02EB` | reservate per DAI |
| RAM | `02EC-xxxx` | RAM libere |
| RAM | `xxxx-BFFF` | memoria video (modo 0) B350-BFFF |
| RAM | `C000-EFFF` | ROM  |
| ROM | `F000-F7FF` | Extension de ROM |
| RAM | `F800-F8FF` | Pila del CPU |
| Dispositivo | `F900-FFFF` | dispositivos mappate in memoria |

### Indice ROM
Le indice ROM del firmware 1.1 es documentate in [Firmware1.1.md](Firmware1.1.md).

## Dispositivos
Le detalios del registros de dispositivos, interruptiones e chronometria es in [Hardware.md](Hardware.md).

### I/O mappate in memoria
| Adresse de memoria | Description |
|----------------|-------------|
| `F900-FAFF` | de reserva |
| `FB00-FBFF` | chip mathematic AMD9511 (optional) |
| `FC00-FCFF` | temporisator programmable de intervallo 8253 |
| `FD00-FDFF` | dispositivos discrete |
| `FE00-FEFF` | 8255 PIO (bus DCE) |
| `FF00-FFFF` | temporisator + controllator de interruptiones 5501 (TICC) |

### Bus DCE
Le bus DCE es le bus de expansion del DAI, basate internamente sur un PIO 8255 mappate a `FE00-FEFF`. Illo offere le modo basic, pro un sol dispositivo, e le modo DCE, con portas predefinite pro adressar cartas sur le bus. Vide [Bus DCE](DCE.md) pro le modos de operation, le uso del portas, le pinout e le referentia al fonte.

### ROM KEN-DOS
| Adresse de memoria | Description |
|----------------|-------------|
| `F000-F8FF` | ROM KEN-DOS |
| `F900-FAFF` | Adresse de selection de heap/banca KEN-DOS |
| `AD50` | Initio de FAM (modo 0) de KEN-DOS |
| `AF50` | Initio de directorio (modo 0) de KEN-DOS |
| `F000` | Puntator al rutina de initialisation que permitte usar commandos KEN-DOS in programmas Basic |
| `FA50` | Initio del rutina de commutation de bancas de KEN-DOS |
| `01B0` | Buffer pro byte de selection de unitate |
| `0296` | Vector inswitch; 0 = RS232, 2 = puntator a op #02E0 |
| `0297-0298` | Puntator al tabula de commandos KEN-DOS |
| `02C5-02EB` | Puntator pro disco e/o cassetta. Non modifica iste adresses! |
| `F98C-F98D` | Sur iste adresse "10" es scribite durante le initio. Secunde byte pro tempore de accension del motor post le fin del accesso al disco. Es usate insimul con `#F9BC` como buffer de conto verso retro. |
| `FAFE-FAFF` | Puntatores de offset pro relocar le 1.5 Kbyte necesse al systema KEN-DOS como buffer pro FAM e directorio |

## Optiones de immagazinar
Le DAI cognosceva plure systemas de immagazinar files altere que le cassetta audio. Ecce un lista con un indication del tempores de accesso:

| Typo de immagazinar | tempore de immagazinar 10kByte | forma del commando |
| --- | --- | --- |
| Cassetta | ~160s | SAVE"filename" |
| MDCR | ~43s | CALLM#F000:REM com. |
| KEN DOS | \<3s | CALLM#F000:REM com. |
| DAI Floppy | ~13s | POKE :?"com.": POKE |
| VC-1541 | ~27s | commandos BASIC real |
| DAI-star | ? | commandos BASIC real |

Le DAI-star non esseva solmente un systema de floppy disk, ma un systema CP/M complete, con le functionalitate extra de acter como servitor de files DAI.

Fonte: DAInamic 26 & 30 (1985)  
Riferimento: [Pagina DAI de Electrickery](REFERENCE.md#pagina-dai-de-electrickery)

SD-DOS substitue le registrator de cassetta con un carta SD connectite al bus DCE; vide [SD-DOS.md](SD-DOS.md).

## Software

- [Semicompiler.md](Semicompiler.md) describe le semi-compilator BASIC DAI e le formato del programmas codificate.
- [DAI-files.md](DAI-files.md) describe le files de programma DAI e le cassettas composite.

## Documentation

Le documentation fornite con le DAI es listate in [REFERENCE.md](REFERENCE.md#documentation-dai).
