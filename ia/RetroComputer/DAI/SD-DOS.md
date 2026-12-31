# SD-DOS: como illo functiona e como illo se connecta al DAI

Fonte: [Documentation DAI SD-DOS](REFERENCE.md#documentation-dai-sd-dos)

SD-DOS, per Pierre Durant (2019-2020), reimplacia le registrator de cassetta con un carta SD. Le codice fonte del ROM
es `documents/reference/sddos/sddos.asm`; `make` ibi construe `sddos.bin` e lo verifica contra le imagine publicate
del version 1.0. Le manual e le programma Arduino describe le version 1.5; le projecto publica nulle codice fonte del ROM pro iste version, assi toto lo que es infra circa 1.5 veni de illos duo.

## Le duo medietates

| Parte | Ubi | Tarea |
|---|---|---|
| ROM, 2K | Soculo X-bus, $F000-$F7FF | Adde commandos a BASIC, reimplacia le rutinas del banda |
| Arduino Mega con lector de cartas | Porta DCE, cablo de 34 vias, pin 1 a pin 1 | Contine le systema de files, responde al ROM |

Le DAI sape nihil sur le formato del carta. Illo invia un ordine, un nomine e bytes; le Arduino face le resto.

## Como illo entra in BASIC

BASIC V1.1 ha tres characteristicas que rende isto possibile sin cambiar su ROMs.

**Vectores in RAM.** Le entrata de banda e de characteres passa per saltos a $02C5-$02E2. `SelectSdCard` copia un
nove tabula super illos:

| Vector | Ora vade a |
|---|---|
| Scriptura: aperir, bloco, clauder | `SdWriteOpen`, `SdWriteBlock`, `SdWriteClose` |
| Lectura: aperir, bloco, clauder | `SdReadOpen`, `SdReadBlock`, `SdReadClose` |
| Verification de bloco | `SdCheckBlock` |
| Entrata de dispositivo (`DINC`, $02E0) | `InputHook` |

`SAVE`, `LOAD`, `SAVEA`, `LOADA` e le `R` e `W` del utilitate functiona dunque sin saper lo. `TAP` repone
le vectores proprie del firmware ma retene `InputHook`, assi que `SDC` ancora functiona.

**Un hook super le entrata de claves.** `Initialise` pone le bit 1 de `inputSwitch` ($0296), assi cata clave es recuperate per
`InputHook`. Isto passa le vetere entrata a transverso (claviero, o RS232 a $02E3) e reguarda
solmente RETURN quando BASIC attende un commando. Illo pois cerca su proprie tabulas de commandos. Si le linea
es un commando SD-DOS illo es executate, e BASIC vide un linea vacue. Si non, BASIC vide RETURN como usualmente.

**Le recerca de tabulas proprie del firmware.** Le commandos es in le mesme formato como le parolas clave de BASIC e es trovate
con le mesme `FindKeyword`. $0297 puncta al tabula, e cata tabula termina con le adresse del sequente, o 0.
Un altere programma pote adder commandos per ligar un tabula.

### Ab un programma

Un commando SD-DOS in un programma vade post `REM`, proque BASIC non lo codifica alteremente. Appellar
$F003 (`RunRemCommand`) lo face reguardar al statement sequente: si illo es un token REM ($A9), su texto es executate como un
commando. Si illo non es trovate, le resultato es un error de syntaxe.

### Punctos de entrata

| Adresse | Nomine | Uso |
|---|---|---|
| $F000 | `Initialise` | Initia SD-DOS: `CALLM 61440` |
| $F003 | `RunRemCommand` | Executa le commando in le `REM` sequente |
| $F006 | `OnErrorEnable` | Continua a un loco eligite post un error |
| $F009 | `OnErrorDisable` | Errores normal de novo |
| $F00C | `SelectSdCard` | Como le commando `SDC` |
| $F00F | `SelectTape` | Como le commando `TAP` |
| $F012 | `CommandCls` | Netta le schermo |

### RAM usate

| Adresse | Uso |
|---|---|
| $01B0 | Columna ubi le parametro comencia. Isto es intra le buffer de codification de BASIC |
| $0297 | Adresse del prime tabula de commandos |
| $0299 | Punctator del pila durante que un commando se executa |
| $02C5-$02E5 | Vectores, e le vector de entrata salvate |

## Initio automatic

Al reset le firmware appella `DceInitialise` ($EF90, banca 3), que cerca alique ab que initiar
sur le porta DCE. Illo esseva intendite pro un controllator de disco floppy:

1. Le DAI pone le porta al modo $98, pone 1 sur le porta B, eleva C3 e C0, pois attende un poco C5.
2. Si C5 veni, illo lege bytes ab le porta A a $F800 in avante. Illo eleva C2 pro demandar un byte, attende
   C7, lege, bassa C2, e attende que C7 cade. Le cadita de C5 significa que ille esseva le ultime.
3. Illo pois salta a $F800.

Le programma Arduino version 1.5 responde a isto con quatro bytes, `CD 00 F0 C9`: `call $F000`, `ret`.
Isto initia le ROM. Isto es proque le Arduino debe esser alimentate e attendente ante que le DAI es resetate. Si illo non lo esseva,
`CALLM 61440` face le mesme tarea.

## Le conversation

Le ROM pone le 8255 a $FE00-$FE03 al modo $8A:

| Porta | Direction | Uso |
|---|---|---|
| A, $FE00 | verso le Arduino | byte de datos |
| B, $FE01 | verso le DAI | byte de datos |
| C, $FE02, bits 0-3 | verso le Arduino | ordine |
| C, $FE02, bits 4-7 | verso le DAI | responsa |

| Ordine | Significato | Ordine | Significato |
|---|---|---|---|
| 1 | `DIR`; postea, "byte inviate" o "byte recipite" | 6 | `COPY` |
| 2 | `DELETE` | 7 | `RENAME` |
| 3 | `SAVE` | 9 | `ABOUTDOS` |
| 4 | `LOAD` | 14 | fin del nomine, parametro o file |
| 5 | `INDXAUTO` | 0 | nulle |

| Responsa | Significato |
|---|---|
| $10 | preste; postea, "byte recipite" o "byte inviate" |
| $20 | nomine o parametro prendite; fin de un linea de texto |
| $40 | un message seque; fin del directorio |
| $80 | error durante le carga |

### Un byte

    DAI to Arduino                          Arduino to DAI
    DAI      put byte on port A             Arduino  put byte on port B
    DAI      order bit 0 = 1                Arduino  answer $10 on
    Arduino  read it, answer $10 on         DAI      read it, order bit 0 = 1
    DAI      order bit 0 = 0                Arduino  answer $10 off
                                            DAI      order bit 0 = 0

In ambe directiones cata latere attende le altere sin limite de tempore, assi si le Arduino cessa, le DAI
se blocca usque al reset. Le interruptiones es disactivate durante un transferimento.

### Salvar e cargar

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

Le nomine es inviate duo vices quando se salva: un vice pro eliger le file, e de novo como le initio de
su contento. Le contento es exactemente lo que vade sur le banda, con le longitudes e checksums, excepte
le preambulo, le byte de bandiera $55 e le postambulo (vide [Hardware.md](Hardware.md)). Le rutinas del ROM es le rutinas de banda del firmware con le
parte que scribe o lege un byte reimplaciate.

Duo effectos seque:

- Post `RENAME` o `COPY` le nomine intra le file es le ancian, e illo es le que se monstra quando
  se carga. Le ROM non compara plus nomines pro iste ration.
- Le errores es le del banda, `LOADING ERROR 0` a `3`.

Le Arduino adde un extension ab le byte de typo:

| Typo | Salvate per | Extension |
|---|---|---|
| $30 | `SAVE` | .BAS |
| $31 | `W` in le utilitate | .BIN |
| $32 | `SAVEA` | .TAB |

Sin nomine, le Arduino usa `AUTOn`, con contos separate pro carga e salvar tenite in
duo parve files sur le carta. `INDXAUTO` los monstra o los pone.

### Altere commandos

`DELETE`, `COPY`, `RENAME` e `INDXAUTO` usa tote `SendCommand`: ordine, attende $10, invia le resto del linea
sin su spatios, ordine 14, attende $20, pois attende $40 e imprime le responsa de un linea.
`DIR` e `ABOUTDOS` invia un ordine e imprime lineas usque que le responsa $40 veni con le fin de un linea. `DIR` pausa si
un clave es premite, usque SPACE.

`TESTMEM` scribe e verifica cata valor in tote le memoria ab $02EC a $BFFF, assi illo destrue le programma, e illo assume
un machina de 48K.

## Verificationes facite

- `sddos.asm` se assembla al imagine publicate de 2K, byte per byte.
- Le protocollo supra esseva legite ab ille fonte e ab le programma Arduino 1.5.
- Nihil esseva executate sur un DAI o un Arduino.

Fontes: [Repository DAI-SD-DOS](REFERENCE.md#repository-dai-sd-dos), e [Manual SD-DOS 1.5](REFERENCE.md#manual-sd-dos-15).
