# DAI Personal Computer

## Informationes technic

CPU: Intel 8080 2MHz

Le informationes hardware detaliate es in [Hardware.md](Hardware.md).

## Mappa de memoria

| Adresse de memoria | Description |
|----------------|-------------|
| `0000-BFFF` | RAM |
| `C000-DFFF` | ROM (non commutabile) |
| `E000-EFFF` | ROM (4 bancas commutabile) |
| `F000-F7FF` | Extension de ROM (optional); scriber hic signala stack overflow |
| `F800-F8FF` | Pila del CPU |
| `F900-FAFF` | de reserva |
| `FB00-FFFF` | dispositivos mappate in memoria |

### MODULOS DEL FIRMWARE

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

### RAM

| Adresse de memoria | Description |
|----------------|-------------|
| `0000-02EB` | Heap de systema DAI |
| `02EC-B350` | RAM libere (modo 0) |
| `B350-BFFF` | Memoria video (modo 0) |

### I/O mappate in memoria

Le detalios del registros de dispositivos, interruptiones e tempores es in [Hardware.md](Hardware.md).

#### Area I/O

| Adresse de memoria | Description |
|----------------|-------------|
| `F900-FAFF` | de reserva |
| `FB00-FBFF` | Chip mathematic AMD9511 (optional) |
| `FC00-FCFF` | Temporisator programmabile de intervallo 8253 |
| `FD00-FDFF` | Dispositivos discretos |
| `FE00-FEFF` | 8255 PIO (bus DCE) |
| `FF00-FFFF` | temporisator + controllator de interruptiones 5501 |

#### Dispositivos discretos

| Adresse de memoria | bit | Description |
|------------|-----|-------------|
| `FD00` | | POR1 IN |
| | 0 | nulle |
| | 1 | nulle |
| | 2 | PIPGE: Signal de pagina |
| | 3 | PIDTR: Preste pro exito serial|
| | 4 | PIBU1: Boton sur paletta 1 (1 = claudite) |
| | 5 | PIBU2: Boton sur paletta 2 (1 = claudite) |
| | 6| PIRPI: Datos aleatori |
| | 7 | PICAI: Datos de entrato de cassette |
| `FD01` | | PDLST:  IN  Impulsio singule usate pro activar le circuito temporisator del paletta |
| `FD04` | | POR1:   OUT  |
| | 0-3 | Volumen oscillator canale 0 |
| | 4-7 | Volumen oscillator canale 1 |
| `FD05` | | POR1:   OUT  |
| | 0-3 | Volumen oscillator canale 2 |
| | 4-7 | Volumen generator de ruito aleatori |
| `FD06` | | POR0:   OUT |
| | 0 | POCAS: Datos de exito de cassette |
| | 1-3 | Selection e activation de paletta (vide [Hardware.md](Hardware.md)) |
| | 4 | POCM1:  Controlo de motor de cassette 1 (0 = in marcha) |
| | 5 | POCM2:  Controlo de motor de cassette 2 (0 = in marcha)) |
| | 6-7 | Commutation de bancas ROM |

#### ROM KEN-DOS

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
| `02C5-02EB` | Puntator pro disco e/o cassette. Non modifica iste adresses! |
| `F98C-F98D` | Sur iste adresse "10" es scribite durante le initio. Secunde byte pro tempore de accension del motor post le fin del accesso al disco. Es usate insimul con `#F9BC` como buffer de conto verso retro. |
| `FAFE-FAFF` | Puntatores de offset pro relocar le 1,5 Kbyte necesse al systema KEN-DOS como buffer pro FAM e directorio |

## Indice ROM

Le indice ROM del firmware 1.1 es documentate in [Firmware1.1.md](Firmware1.1.md).

## Bus DCE

Le bus DCE es le bus de expansion del DAI, basate internamente sur un PIO 8255 mappate a `FE00-FEFF`. Illo offere le modo basic, pro un sol dispositivo, e le modo DCE, con portas predefinite pro adressar le cartas sur le bus. Vide [Bus DCE](DCE.md) pro le modos de operation, le uso del portas, le pinout e le referentia al fonte.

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

Le DAI-star non esseva solmente un systema de floppy disk, ma un systema CP/M complete, con le functionalitate extra de acter como file server DAI.

Fonte: DAInamic 26 & 30 (1985)  
Riferimento: [Pagina DAI de Electrickery](REFERENCE.md#pagina-dai-de-electrickery)

SD-DOS substitue le registrator de cassetta con un carta SD connectite al bus DCE; vide [SD-DOS.md](SD-DOS.md).

## Software

- [Semicompiler.md](Semicompiler.md) describe le semi-compilator BASIC DAI e le formato codificate de programmas.
- [DAI-files.md](DAI-files.md) describe le files de programma DAI e le cassettas composite.

## Documentation

Le documentation fornite con le DAI es listate in [REFERENCE.md](REFERENCE.md#documentation-dai).

## Graphica

### Paletta de colores
![Paletta](../../../en/computer_8bit/DAI/img/palette.png)

[Indice ROM](Firmware1.1.md)
