# DAI Personal Computer

## Informationes technic

CPU: Intel 8080 2MHz

## Mappa de memoria

| Adresse de memoria | Description |
|----------------|-------------|
| `0000-BFFF` | RAM |
| `C000-DFFF` | ROM (non commutabile) |
| `E000-EFFF` | ROM (4 bancas commutabile) |
| `F000-F7FF` | Extension de ROM (optional) |
| `F800-F8FF` | Pila del CPU |
| `F900-FFFF` | I/O |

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
| | 1 | PDLMSK: Selection de paletta |
| | 2 | PDPNA:  Activation de paletta |
| | 3 | PIDTR: Preste pro exito serial|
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

## Indice ROM ROM_Index

Indice ROM compilate per Colin Hards - DAInamic 18 (octobre 1983)

__BANK 0: ab #C000 usque a #EFFF__

| Adresse de memoria | Description |
|----------------|-------------|
| `C000` | Punctos de entrato |
| `C035` | Initialisation del pacchetto |
| `C04B` | Carga (00D0/1) sur le pila e continua a iste adresse |
| `C05E` | Continua a (00D2/3) |
| `C06C` | Continua a (00D6/7) |
| `C073` | Continua a (00D2/3) |
| `C079` | Comparaison in virgula mobile |
| `C0AC` | Comparaison inter enteros |
| `C0BB` | Incrementa le numero integre in memoria |
| `C0D5` | Decrementa le numero integre in memoria |
| `C0F3` | Incrementa le numero in virgula mobile in memoria |
| `C1FB` | Decrementa le numero in virgula mobile in memoria |
| `C21E` | Salva FPAC sur le pila |
| `C234` | Recupera FPAC del pila |
| `C249` | Insere un numero in virgula mobile in FPAC |
| `C361` | Converte un numero in virgula mobile pro le exito |
| `C486` | Rende presentabile le numero FPT o INT |
| `C51A` | Move 11 bytes un location de memoria plus alte |
| `C531` | Move le bytes un location de memoria plus basse |
| `C573` | Insere un numero integre in FPAC |
| `C5B2` | Converte un numero integre pro le exito |
| `C614` | Insere un numero hexadecimal in IAC |
| `C653` | Converte IAC in hexadecimal pro le exito |
| `C6C0` | Reinitio mathematic (RST 4) |
| `C6CF` | Commutation de bancas ROM |
| `C6F2` | Commuta al banco ROM |
| `C6FD` | Reinitio del schermo (RST 5) |
| `C70E` | Utilitate/codification (RST 1) |
| `C719` | Reset |
| `C7A8` | Datos del schermo de initialisation |
| `C7E0` | Parametros de initialisation |
| `C7FB` | Controla le adresse RAM plus alte |
| `C80C` | Initia ab zero |
| `C918` | Codification quando es indicate le numero de linea |
| `C957` | Error durante le codification de un linea reservate |
| `C9D1` | Initialisa le buffers del programma |
| `CA01` | Rutina de gestion del memoria |
| `CA25` | Rutina de arresto de emergentia (modos graphic) |
| `CA34` | Trova le instruction BASIC texto in le tabula |
| `CB23` | HEAP vacue |
| `CB9E` | Carga 0 in 4 locationes de memoria consecutive |
| `CBBF` | Textos - commandos BASIC |
| `CD64` | basiccmd TALK |
| `CD8B` | Puntatores a textos de commandos BASIC |
| `CE70` | Imprime ',' |
| `CE75` | Imprime un texto inter spatios |
| `CEB5` | Cambia le MODO del schermo |
| `CEC6` | Imposta le dimension del HEAP al valor predefinite |
| `CECF` | Imprime DAI PERSONAL COMPUTER in resolution medie |
| `CEE4` | Selige le banco ROM 0, imprime un message |
| `CEF9` | Imprime 'COMPUTER' sub 'DAI PERSONAL' |
| `CF02` | Puntatores a rutinas de commandos BASIC |
| `CF86` | Textos de operatores arithmetic e logic |
| `D101` | Reset del puntator 0000H |
| `D106` | Adde datos de texto post le fin del altere texto |
| `D121` | Compara duo textos |
| `D16D` | Transfero de datos de texto |
| `D195` | Organisa le buffers del programma |
| `D1DB` | Scansion del claviero: Controla fonte e entrato |
| `D236` | Imposta le MSB del byte |
| `D23D` | basiccmd SAVE |
| `D270` | basiccmd LOAD |
| `D2A8` | Error de cargamento |
| `D2B8` | Aperi archivo sur nastro |
| `D2C3` | basiccmd CHECK |
| `D2F1` | Scribe bloco sur nastro |
| `D30F` | Scribe byte, actualisa checksum |
| `D316` | Scribe longor del bloco, actualisa checksum |
| `D325` | Initia le lectura del archivo |
| `D340` | Lege bloco |
| `D384` | Lege byte, calcula checksum |
| `D38D` | Lege longor del nomine |
| `D3A2` | Lege e controla nomine del programma e typo de archivo |
| `D3F4` | Lege cabecera del archivo |
| `D40C` | Scribe leader del archivo |
| `D422` | Scribe trailor del archivo |
| `D42E` | Initia le motores del registrator a cassette |
| `D445` | Stoppa le motores del registrator a cassette |
| `D453` | Lege bit |
| `D480` | Lege leader |
| `D4D4` | Lege byte |
| `D4ED` | Scribe leader |
| `D509` | Scribe byte |
| `D524` | Scribe bit |
| `D53C` | Scribe cyclo |
| `D550` | Scribe bits de trailor |
| `D560` | Initia le puntatores del claviero |
| `D578` | Servicio de interruption del claviero (RST 6) |
| `D59A` | Scande le claviero, reserva le resultato |
| `D606` | Break |
| `D620` | Completamento del scansion del claviero |
| `D632` | Obtene le valor ASCII del clave premete |
| `D63F` | Obtene le clave-ASCII e reserva lo |
| `D642` | Controla si le exito va a RS232 |
| `D668` | Scribe 2 blocos + trailor sur nastro |
| `D68D` | Gestion del cursor |
| `D695` | Imprime character |
| `D69C` | Scansion del claviero: Controla si le buffer ASCII es plen |
| `D6A5` | Scansion del claviero: Controla si ha nove entranos |
| `D6BB` | Scansion del claviero |
| `D6DA` | Attende le barra spatiator |
| `D71A` | Stoppa le cargamento del programmas |
| `D720` | Initia le scriptura del leader del archivo |
| `D72D` | Initialisa le generator SOUND, GIC, initia le HEAP, transferre datos CASSETTE |
| `D750` | Controla le puntator de break |
| `D755` | Interruption SOUND (RST 3) |
| `D783` | Fallimento durante ropen |
| `D78A` | Controla si LOAD durante execution del programma |
| `D790` | Controla le spatio RAM libere |
| `D795` | Transferre vectores CASSETTE |
| `D7A4` | Vectores de commutation DISC/CASSETTE |
| `D7D8` | Scribe bloco + trailor sur nastro |
| `D7DE` | Fallimento durante ropen |
| `D7EB` | Scribe byte al adresse de position del CURSOR e actualisa le position del CURSOR |
| `D7F8` | SAVE: scribe longor del nomine |
| `D7FF` | Initialisa le cargamento ab nastro |
| `D81D` | basiccmd SAVEA |
| `D85E` | basiccmd LOADA |
| `D879` | Entrato del buffer de edition |
| `D8A6` | Initia le generator SOUND |
| `D8C8` | Exito verso le bus DCE |
| `D8E0` | Entrato del bus DCE |
| `D8FB` | Initialisa le systema de interruptiones |
| `D949` | Configura le area de vectores de interruption |
| `D96B` | Rutina de vector de interruption |
| `D973` | Actualisa le masca de interruption TICC |
| `D9A9` | Interruption de horologio (RST 7) |
| `D9CD` | Retorno general del interruption |
| `D9DB` | Habilita le interruption de horologio |
| `D9E2` | Interruption de pila (RST 2) |
| `D9F5` | Gestion de errores |
| `DA0B` | Puntatores a messages de error |
| `DA3D` | Error durante execution del programma/entranos |
| `DA50` | Imprime message de error |
| `DA64` | Error quando non es in execution un programma |
| `DA75` | Imprime le numero de linea in que le error occurreva |
| `DA94` | Puntatores a messages de error |
| `DAD4` | Imprime message |
| `DB32` | Imprime texto |
| `DB44` | Imprime message in forma de texto |
| `DB6F` | Textos pro messages de correspondentia |
| `DD1A` | Scande le claviero e imprime characteres |
| `DD55` | Obtene le coordinata X del position del CURSOR |
| `DD60` | Rutina de exito |
| `DD94` | Exito verso RS232 |
| `DDB4` | Entrato de RS232 |
| `DDBA` | Error de trama RS232 |
| `DDD1` | Obtene character del linea, neglige TAB + SPACE |
| `DDE0` | Obtene character del linea |
| `DE02` | Controla si es un character majuscule |
| `DE09` | Controla si le character es un numero o majuscule |
| `DE14` | Compara (HL) e (DE) |
| `DE1A` | Calcula le longor del bloco |
| `DE26` | Complemento a duo del datos a 16 bits |
| `DE30` | Calcula le adresse de offset |
| `DE39` | Calcula le adresse post le texto |
| `DE41` | Rutina de demora |
| `DE4F` | Transfero de bloco de datos |
| `DE7C` | Carga le banco con datos identic |
| `DEB5` | basiccmd NEW |
| `DED5` | basiccmd CONT |
| `DEFE` | basiccmd STEP |
| `DF03` | basiccmd STOP |
| `DF0C` | basiccmd END |
| `DF15` | basiccmd IF |
| `DF20` | basiccmd IF |
| `DF2A` | basiccmd GOSUB |
| `DF4C` | basiccmd RETURN |
| `DF63` | basiccmd GOTO |
| `DF6A` | basiccmd ON |
| `DF71` | basiccmd ON |
| `DF9E` | basiccmd RUN |
| `DFBA` | basiccmd RUN |
| `DFC0` | basiccmd POKE |
| `DFC9` | basiccmd OUT |
| `DFD5` | basiccmd WAIT |
| `DFF7` | basiccmd WAIT mem |
| `E016` | basiccmd WAIT TIME |
| `E02B` | basiccmd FOR |
| `E0C5` | basiccmd NEXT |
| `E0E5` | basiccmd NEXT |
| `E13C` | Salva sur soft break ?? |
| `E167` | Restabli le puntatores pro continuar |
| `E18F` | basiccmd DATA - REM |
| `E197` | basiccmd LIST |
| `E1AA` | basiccmd LIST |
| `E1B6` | basiccmd LIST |
| `E1F5` | Executa le commando de edition |
| `E253` | Edition de lista |
| `E25C` | Edition de lista |
| `E265` | Initialisa le buffer EDIT |
| `E2B3` | basiccmd PRINT |
| `E2FC` | basiccmd INPUT |
| `E323` | basiccmd READ |
| `E401` | basiccmd RESTORE |
| `E45A` | basiccmd LET |
| `E4BC` | basiccmd SOUND  |
| `E50C` | basiccmd NOISE  |
| `E570` | basiccmd ENVELOPE |
| `E5B2` | basiccmd CURSOR |
| `E5BB` | basiccmd MODE |
| `E5C1` | basiccmd DOT |
| `E5CE` | basiccmd DRAW |
| `E5D7` | basiccmd FILL |
| `E60E` | basiccmd COLORT  |
| `E615` | basiccmd COLORG |
| `E62F` | basiccmd DIM |
| `E69E` | basiccmd UT |
| `E6A4` | basiccmd CALLM |
| `E6B5` | basiccmd CLEAR |
| `E6CE` | basiccmd TRON  |
| `E6D5` | basiccmd TROFF  |
| `E8EE` | Tabula de saltos al rutinas de operatores INT/FPT |
| `E9D9` | Rutinas de calculo del adresse de initio |
| `E9F0` | Puntatores al rutinas de adresse de initio |
| `EB51` | Calcula le spatio RAM libere |
| `EBC1` | Operation de paletta (?) |
| `ECCC` | Imprime instruction del token |
| `ECF8` | Puntatores al rutinas de adresse de initio |
| `EE8D` | Imposta le direction de entrato |
| `EFED` | Imprime texto |
| `EFF5` | Imprime character |


__BANK 1: ab #E000 usque a #EFFF__

| Adresse de memoria | Description |
|----------------|-------------|
| `E000` | Punctos de entrato |
| `E0FE` | Multiplication FPT |
| `E108` | Division FPT |
| `E126` | Reserva registros ABCD in RAM 00D5-00D8 |
| `E133` | Restabli registros ABCD del RAM 00D5-00D8 |
| `E16D` | Addition inter enteros |
| `E18D` | Subtraction inter enteros |
| `E1AC` | Multiplication inter enteros |
| `E22B` | Division inter enteros |
| `E3CF` | Reserva registros BCDE in RAM 00D5-00D8 |
| `E855` | Potentia FPT |
| `EDAA` | Addition FPT |
| `EDB4` | Subtraction FPT |


__BANK 2: ab #E000 usque a #EFFF__

| Adresse de memoria | Description |
|----------------|-------------|
| `E000` | Punctos de entrato |
| `E030` | Parametros del schermo MODO 0 |
| `E045` | Parametros del schermo MODO 1/1A |
| `E05A` | Parametros del schermo MODO 2/2A |
| `E06F` | Parametros del schermo MODO 3/3A |
| `E084` | Parametros del schermo MODO 4/4A |
| `E099` | Parametros del schermo MODO 5/5A |
| `E0AE` | Parametros del schermo MODO 4/6A |
| `E0C3` | Initialisa le schermo |
| `E102` | Exito un character |
| `E13D` | Exito retorno de carro |
| `E159` | Exito avanza de pagina |
| `E166` | Exito backspace |
| `E1A9` | Quando es attingite le fin del linea |
| `E1CB` | Scrollio |
| `E1FD` | Initialisa le area de characteres del schermo |
| `E21C` | Cambia al MODO a characteres |
| `E237` | Imposta le colores del texto |
| `E254` | Imposta le parametros de colores |
| `E267` | Carga le colores in le area de cabecera/trailor |
| `E279` | Imposta le position del cursor |
| `E2CC` | Demanda position del cursor e dimension del schermo a characteres |
| `E316` | Imposta le modo del cursor |
| `E330` | Actualisa le puntatores del cursor |
| `E344` | Cursor lampeggiante  |
| `E36B` | Carga le location del schermo indicate per le cursor |
| `E38B` | Obtene character del linea |
| `E3D9` | Cambia MODO |
| `E407` | Configura le area RAM del schermo |
| `E545` | Carga le puntatores con le parametros del schermo |
| `E59A` | Tabulas de adresses de initio del parametros del schermo |
| `E5A6` | Initialisa le rutina de gestion del memoria |
| `E5FC` | Initialisa le cabecera |
| `E687` | Positione le cursor al initio del linea |
| `E6A4` | Imposta le colores graphic |
| `E6F2` | (HL) = (HL) - (DE) |
| `E6FB` | Compara DE - HL |
| `E701` | Adde offset al adresse |
| `E706` | Complemento a duo del datos a 16 bits |
| `E710` | Disegna un PUNCTO sur le schermo |
| `E71B` | Disegna un linea sur le schermo |
| `E818` | Reple un area rectangular del schermo |
| `E884` | Demanda colore del puncto e dimension del schermo graphic |
| `EB46` | Calcula le numero de bytes sur le lineas extense |
| `EBF4` | Initialisa le editor |
| `EC1E` | Obedi le edition |
| `EC4B` | Finestra in alto |
| `ECB3` | Finestra in basso |
| `ECF8` | Finestra a dextra |
| `ED50` | Finestra a sinistra |
| `ED88` | Cursor in alto |
| `EDAB` | Cursor in basso |
| `EDD2` | Cursor a sinistra |
| `EDF6` | Cursor a dextra |
| `EF4B` | Insere un character in le buffer |
| `EFCC` | Delete un character del buffer |


__BANK 3: ab #E000 usque a #EFFF__

| Adresse de memoria | Description |
|----------------|-------------|
| `E000` | Punctos de entrato |
| `E018` | Actualisa le puntator de entrato |
| `E024` | Codifica le entranos sin numero de linea |
| `E04F` | Controla si le character post basiccmd es ':' o retorno de carro |
| `E09A` | Obtene le adresse del instruction de codification e va illac |
| `E2E6` | Obtene char. del linea, controla si es un char. majuscule |
| `E2F1` | Textos de typos de variabile |
| `E81F` | Imposta D secundo le contento de A |
| `E859` | Controla le terminator del declaration |
| `E8C5` | Tabula ASCII majuscule |
| `E8FD` | Tabula ASCII minuscule |
| `E935` | Obtene le entranos del claviero o RS232 |
| `E93F` | Carga in le buffer le valor ASCII del clave premete |
| `EA00` | Initia UTILITY |
| `EA0D` | Initialisa UTILITY |
| `EA62` | Error |
| `EA74` | Entrato de BASIC |
| `EA7D` | Parametros de initialisation  |
| `EA8E` | Tabula con commandos UTILITY |
| `EAB3` | D - Monstration  |
| `EADB` | Gere le entranos post un commando UT  |
| `EB15` | Converte character ASCII in valor hexadecimal  |
| `EB26` | L - Examine |
| `EB41` | Imposta le finestras de examine, initia le examine  |
| `EB56` | Controlo Go/Look pro retorno de carro |
| `EB5D` | Reinitio 0 (RST 0) |
| `EC45` | Compara DE con HL |
| `EC63` | Restabli le registros del CPU |
| `EC7C` | Calcula DE - HL |
| `EC83` | M - Move |
| `ECBA` | Z - Reset |
| `ED01` | Imprime spatio |
| `ED06` | Scande le claviero, imprime character |

## Graphica

### Paletta de colores
![Paletta](../../../en/computer_8bit/DAI/img/palette.png)

[Indice ROM](ROM_Index.md)
