# MANUAL OPERATIVE DE KEN-DOS 

Copyright per MIPI - 1983

## Indice
1. Installation
2. Hardware
3. Mappa de memoria
4. Commandos
  

### Installation
Pro facer functionar KEN-DOS, es necesse connecter duo punctos sur le placa matre per medio del filo fornite con le pacchetto de systema KEN-DOS. 
Le pin 49 del bus X debe esser connectite al pin 8 del bus DCE, assi routante le linea de hold verso le bus DCE.
Iste linea de hold habilita le handshaking. 
Sin iste modification, il essera impossibile facer functionar KEN-DOS in modo a duple densitate.

#### Alcun consilios pro facer le connexion
Remove toto le cablos, connectores, etc... del pannello posterior de tu PC. 
Remove le involucro de tu DAI-PC. Isto se accomplie removente le quatro clavos nigre sur le latere dextra e sinistre del involucro. 
Pone ambe le pollices sur le claviero e plica le apices del digitos sur ambe lateres sub le bordo del involucro blanc de DAI-PC. 
Trahe delicatemente le involucro verso le alto e pousse lo verso le retro. 
Face attention a non damnificar le uncos del connecteur del bus DCE. 
Remove le fundo del involucro removente le clavos nigre (con versiones plus nove de DAI-PC iste clavos ha essite reimplacite per dados e bulones de plastica). 
Pone con cura le placa matre con le latere de componentes verso le basso sur un superficie molle. Pone alco sub le latere ubi se trova le placa video pro evitar que illo se damni. 

#### Saldatura del filo
Examina attentivemente le figura 1

Prende le filo fornite con tu pacchetto KEN-DOS e spelia 1 mm de isolation e pone alco de stagno sur le apice. 
Pone alco de stagno nove tamben sur le pin 49 del bus X e sur le pin 8 del bus DCE. 
Salda con cura un latere del filo sur le pin 49 del bus X. 
Trahe le filo ben tense ultra le base del transformator de alimentation usque al pin 8 del bus DCE. Tene le connexion le plus curte possibile.
Taglia le filo, lassante 2 mm de longor extra e remove 1 mm de isolation.
Pone alco de stagno sur iste puncto e salda lo con cura al pin 8 del bus DCE. Le connexion es ora facite. 
Controla attentivemente si ha cortocircuitos o guttas de stagno que tu pote haber versate, etc... 
Quando tu es convincite que toto es in ordine, remonta le placa matre sur le fundo del involucro.
Ora installa le placa EPROM fornite sur le connecteur del bus X, con le socculos EPROM voltate verso le claviero. Nota que le placa EPROM es installate obliquemente verso le retro. NON APPLICA FORTA.
Face attention que le pines del connecteur del bus X sia exactemente in linea con le connecteur sur le placa EPROM. Reguarda tamben le latere posterior. 
Reimplace le parte superior del involucro. 
Post haber reconnectite le cablos al pannello posterior, accende tu computator. Si toto functiona normalmente, tu ha probabilemente facite un bon laboro. (Executa alcun programmas pro esser secur) 
Quando tu PC face nihil del toto o non se comporta como illo deberea, re-aperi le involucro e controla de novo cortocircuitos. Controla de novo si tu ha saldate le filo sur le pines juste. Si tu non trova alco que non deberea esser assi, disconecte le filo que tu ha saldate inter le connectores. Remove tamben le placa EPROM. 
Si tu computator ancora non functiona normalemente, le problema debe esser alibi. Si tu PC functiona ben con le filo disconectite, reconnecte lo in le modo correcte e tenta de novo. Le problema pote esser in le placa EPROM. 

#### Prova del systema
Extingue tu computator e connecte le unitate de disco al bus DCE sur le pannello posterior de tu DAI-PC. 
Le connecteur del cablo del unitate de disco se inserta in le connecteur del bus DCE in un sol modo. Le entalio sur le cablo del unitate de disco debe esser voltate verso le alto. 
Ora accende tu computator. Le schermo monstra le message "KEN-DOS V3.1" o solmente le cursor es visibile. Tu pote mesmo vider un message de error con "BREAK". 
Si tu vide un del cosas mentionate antea, tu pote esser secur que le auto-start functiona correctemente. 
Extingue tu computator e unitate de disco. Pone un disco floppy vacue in unitate 0 (le unitate a sinistra). Accende primo le unitate de disco e pois tu computator. Sur le schermo appare "KEN-DOS V3.1".
Le systema KEN-DOS es ora preste pro le prova. 

Con le systema ancora accendite e un disco floppy in unitate 0, entra "INIT0" e preme le clave return. Post alcun momentos appare le message "TRACKS" sur le schermo. Ora entra "40" o "80" secundo le unitate(s) que tu ha installate e preme return. Le systema monstra le DATA currente que in iste caso essera '000080'. Tu pote entrar le data correcte premente le barra spatiator e scribente le data currente 'DDMMYY' o simplimente percutiente 'RETURN', in qual caso nulle data essera Entrate. 
Pois entra "FORMAT" e preme return de novo. 
Si toto va ben, tu videra un "0" apparer sur le schermo cata secunda o assi. Si un "5" appare post un attenta bastante longe, alco es errate con le systema. Si isto eveni, consulta le section "TROUBLE-SHOOTING". 
Si tu ha installate unitates a 40 tracias, 40 "0" apparera sur le schermo.
Con unitates a 80 tracias, duo lineas de 40 zeros cadun essera monstrate. 
Quando le commando FORMAT es finite, le cursor reapparera. 
Entra "DIR0" e preme return. Sur le schermo essera monstrate informationes re le disco floppy que tu ha in unitate 0. 
Quando tu preme le barra spatiator tu audira le unitate cliccar e le LED rubie sur le frontale s'allumera. 
Preme return e pois entra "TEST0". Si nulle message de error appare sur le schermo, unitate 0 functiona ben. 
Si tu ha installate unitate(s) a duple facie o plus de un unitate a singule facie, tu debera repetar tote le passos del prova. 
Quando tu emette un commando, tu debera reimplaciar le "0" con le numero del unitate que tu vole provar. Consulta le section 'DRIVE-INIT' in le parte hardware de iste manual pro vider como KEN-DOS numera le unitates. 

Post haber completate tote le provas, le systema es preste. 

### Hardware
Le hardware del systema KEN-DOS consiste de duo partes: 
1. Placa EPROM con le software de systema in EPROM 
2. Unitate de disco con placa controllator, alimentation, involucro e unitates (optional)

#### Placa EPROM
Sur le placa il ha loco pro un maximo de 96 Kbyte de EPROM dividite sur 6 EPROMs. 
Le plus micre EPROM es le 2716 (2Kb), le plus grande es le 27128 (16Kb) EPROM. 
Si le ultime es installate, un ponticello debe esser tagliate, durante un altere debe esser connectite (vide fig. 2/3). 
Le placa EPROM es normalmente configurate pro acceptar tote le typos de EPROMs excepte 27128. 
Le EPROMs sur le placa es ponite in le area de memoria #F000-#F7FF.
KEN-DOS usa tamben un heap al adresse #F900-#FAFF.
Al accension le rutinas de commutation de bancas es scribite in iste area de memoria. Nos consilia de non usar iste area de memoria. 
Si tu lo face, tu corre le risco que le systema se "bloca", lo que certemente causara le perdita de tote le datos in memoria. 
Le bancas de memoria es commutate al adresse #F900. Pro poter commutar a un altere banca de memoria, un zero debe esser scribite in le location #0296. Si tu falle a lo facer e tenta commutar bancas, le systema se bloca. Tu pote evitar iste problema accendente le computator sin accender le unitate de disco. 
Le systema operative reside in EPROM 1, 2 e 3. In facto, EPROM 3 es reservate pro un bios CP/M que essera disponibile tosto. 
Le altere socculos es disponibile al usator. Illo es donc possibile ponar software sovente usate in EPROMs, que pote pois esser adressate per medio del commando "BANK". In iste modo il es possibile, e. g., cargar e exequer DNA intra 1 secunda! Programmas Basic pote tamben esser ponite in EPROMs, ma illos occupa relativemente multo memoria. 

Le socculos EPROM es numerate como seque:
- EPROM 1 initia con 00
- EPROM 2 initia con 01
- EPROM 4 initia con 03
- EPROM 5 initia con 04
- EPROM 6 initia con 05

Le socculo le plus a dextra es no. 1 e le plus a sinistre es no. 6 (fig. 2). 
Le numeros de banca augmenta de "8" cata 256 bytes. EPROM no. 1 initia con 00 (banca 1). 
Le secunde banca es 00 + 8 = 08 etc...

Si tu vole leger ab banca 4, que se trova in EPROM 1, tu debe scriber un "0" in le location de memoria #0296. Pois scribe #18 in le location de memoria #F900 (03+8+8+8=27 o #18).
Pro retornar a KEN-DOS, scribe "0" in #F900 e "2" in #0296.
Sur placas EPROM rev. 2.0 es possibile usar le socculo 6 pro un dispositivo de lectura/scriptura. Situate inter socculos 5 e 6 se trova duo micre punctos, proxime, a un del quales le signal R/W es routate. Connectente iste duo punctos e tagliante un pista sur le latere posterior del placa (vide fig. 1, 2 W e X), tu pote ponar un RAM static 6116 in socculo 6. 
Illo es pois possibile leger e scriber al adresse #F700-#F7FF.
Pro habilitar un operation de scriptura, tu debera primo immetter un commando assembler "DI" (disabilita interruptiones). 
Si tu falle a lo facer, un stack-overflow occurrera. 

Il ha essite previsto sur le placa EPROM le possibilitate pro le usatores de installar un beep de claviero. Isto dara un retroaction acoustic 
quando un clave ha essite acceptate per le computator. 
Un nota applicative describente completmente iste functionalitate sequera tosto.

#### Le unitate de disco
Le unitate de disco alloggia le placa controllator. Tote le signales de controlo inter computator e unitates de disco e tote le transfero de datos es gerite per iste dispositivo VLSI.
Le controllator usate per le systema KEN-DOS es capabile de transferer datos inter disco floppy e memoria principal a un velocitate de 250 Kbits per secunda, usante technica MFM. Le datos es controlate pro errores CRC. 
Le controllator pote gerer un maximo de 4 unitates a duple facie. 
Le systema operative KEN-DOS considera unitates a duple facie como duo unitates a singule facie. Quatro unitates a duple facie es donc gerite como 8 unitates a singule facie.
Le unitates es numerate como seque: unitate (0/1), (2/3), (4/5), (6/7). 
Si tu ha installate duo unitates a singule facie, tu pote leger ab illos o scriber a illos como unitate 0 e unitate 2. 

Si tu ha unitates a duple facie, tu pote referer te a illas como:
- unitate logic 0 e 1 (physicamente le prime unitate)
- unitate logic 2 e 3 (physicamente le secunde unitate)

Le systema es fornite complete con connectores pro duo unitates. 
Si quatro unitates debe esser connectite al systema, un connecteur a "T" debe esser pressate sur le cablo. 

Le controllator pote gerer ambe unitates a 40 e a 80 tracias. Le software supporta ambe formatos. Ben que illo probabilemente non causara alcun damno, nos non consilia connecter ambe typos de unitates al mesme controllator al mesme tempore. 
Con unitates a 80 tracias es possibile (usante un programma de utilitate) leger discos a 40 tracias. Le contrario non es possibile. 
Le directorio de ambe formatos pote esser legite sur ambe systemas. 

Es essite previsto sur le placa controllator predispositiones pro supportar le connexion de unitates de 8". Iste unitates pote solmente esser usate in modo a singule densitate. 
Pro plus informationes re iste subjecto, refere te al nota applicative re unitates de 8". 

#### Le disco floppy
Le discos floppy usate es del typo soft-sectored e es formattate a 5 sectores per tracia. Isto rende possibile reserva:
- 400 Kbyte de datos per latere de disco usante unitates a 80 tracias e
- 200 Kbyte per latere usante unitates a 40 tracias. 

In un systema con duo unitates a 80 tracias a duple facie tu pote reservar 1600 Kbyte (1,6 Mbyte) de datos. 
Pro leger 400 Kbyte de datos in un cyclo sequente, KEN-DOS require solmente 32 secundas. Isto es bastante rapide pro graphica animate o traitement de texto con overlay (pagination). 
Le prime 3 tracias de un disco es reservate.
Tracia zero pro le directorio e tracias 2 e 3 pro subdirectorios. 
Sector 5 de tracia 2 es usate per le commando "TEST". 
Isto significa que le usator ha accesso a 400 minus 15 Kbytes de reservation. 
Le directorio sur discos a duple densitate permitte 128 entranos. 
Usante subdirectorios isto pote esser augmentate. 
Le longor maxime de un archivo es 250 Kbyte. 
Un archivo pote esser suprascribite mesmo si le nove archivo es plus grande que le vetere. 
Pro archivos sequente KEN-DOS usa "allocation dynamic de archivos". 
Archivos a accesso aleatori debe esser create in anticipio e ha un longor specific. 
Es totevia possibile facer un archivo a accesso aleatori plus grande que initialmente create. 
Isto influentia le tempore de accesso, ben que isto sera difficilemente notabile. 
Pro gerer tote lo precedente, KEN-DOS usa un "file allocation map (FAM)". Iste mappa se trova sur tracia zero e occupa 512 bytes. 
Le directorio principal occupa 4 blocos de 1 Kbyte cadun.


#### Alimentation
Le alimentation es dimensionate pro fornir energia adequate pro al minus 3 unitates de disco. Quando le usator vole installar 4 unitates slim-line in un sol involucro, essera necesse montar un ventilator sur le retro del involucro pro evitar problemas de calor. 
Stack-overflow pote occurrer, causate per picos sur le rete de alimentation. 
Nos consilia applicar un filtro de rete. 
Sin filtro de rete tu corre le risco de perder datos. 


#### Le unitates
Tote le unitates compatibel con SHUGART pote esser usate, provide que le tempore de displaciamento tracia a tracia es 6 ms o minus. 
Con plus longe tempores de displaciamento le unitates pote tamben esser usate (con prestationes de systema reducite), ma un modification in le systema operative debe esser facite.

### Mappa de memoria
Adresses in hexadecimal.

| Adresse | Nota |
|---------|------|
| `#0000` | Heap de systema DAI |
| `#02EC` | initio de RAM libere |
| `#AD50` | initio de FAM (modo 0) |
| `#AF50` | initio de directorio (modo 0) |
| `#B350` | fundo del schermo (modo 0) |
| `#C000` | initio del ROMs BASIC |
| `#F000` | initio KEN-DOS |
| `#F800` | initio de pila DAI |
| `#F900` | initio de adresse de selection de heap/banca KEN-DOS |
| `#FA50` | initio de rutina de commutation de bancas KEN-DOS |
| `#FB00` | |
| `#FFFF` | FIN |


#### Adresses importante

| Adresse | Modo |
|---------|------|
| `#01B0` | Buffer pro byte de selection de unitate |
| `#0296` | Vector inswitch; 0 = RS232, 2 = puntator a op #02E0 |
| `#0297`-`#0298` | Puntator al tabula de commandos KEN-DOS |
| `#02C5`-`#02EB` | Puntator pro disco e/o cassette. Non modifica iste adresses! |
| `#F000` | Puntator al rutina de initialisation que permitte usar commandos KEN-DOS in programmas Basic |
| `#F98C`-`#F98D` | Sur iste adresse "10" es scribite durante le initio. Secunde byte pro tempore de accension del motor post le fin del accesso al disco. Es usate insimul con `#F9BC` como buffer de conto verso retro. |
| `#FAFE` | Puntatores de offset pro relocar le 1,5 Kbyte necesse al systema KEN-DOS como buffer pro FAM e directorio |

  
De ordinario iste buffer se displica con le parte inferior del memoria de schermo in varie modos de schermo. 
Iste buffer pote esser suprascribite, e. g., per "EDIT".
Ponente un valor de offset in iste adresses (le contento es normalmente `#0000`), le usator mesme pote determinar ubi initia le buffer. 

Le formula es: `D=B-KB-O`
- `D`=adresse de destination del buffer 
- `B`=adresse de fundo del schermo (contento de `#02A5`) 
- `KB`=1,5 Kbyte (#600) 
- `O`=valor de offset in `#FAFE`/`#FAFF` 

FORMAT, BACK-UP, COMPAC, COPY e le buffers RND usa partes de memoria como specificate hic infra:

- `#8000-#B350` Initio de buffer FORMAT 
- `#0B00-#B350` Initio de buffer BACKUP, COPY e COMPAC
- `#9950-#AD50` Initio de buffer RND (5 buffers de 1Kb cadun). Si 1 buffer es usate, alora le adresse de initio essera #AD50-#400; usante 2 buffers le adresse de initio essera #AD50-#800; etc...


### Commandos
#### Informationes general
KEN-DOS ha duo typos de commandos. 
Le prime typo pote solmente esser usate in modo directe, le secunde typo pote esser usate in modo directe e in programmas. 
Le prime typo de commando ha un "*" detra le nomine del commando in le tabula de commandos KEN-DOS. 

Le majoritate del commandos usa un nomine de archivo.
Iste nomine de archivo pote esser usate in notation abbreviate ponente un "/" detra le nomine. Le DOS cerca solmente un nomine que corresponde al parte ante le "/".
Sur scriptura a disco, un nove archivo es create si nulle correspondentia in le nomine es trovate. Si le nomine contine un "/", KEN-DOS crea un nove archivo sin "/".
Si plus archivos es presente sur le disco con le mesme prime characteres in lor nomine, le DOS trovara solmente le prime.
Nos consilia usar iste notation abbreviate con cura. 

Exemplo: `DLOAD1 "KENDOS"` pote esser scribite como `DLOAD1 "KEN/"`

In ambe casos le archivo KENDOS essera cargate, excepte quando un altere archivo initiante con "KEN" es presente sur le disco e veni ante KENDOS in le directorio.

Le unitates es generalmente seligite ponente le numero del unitate detra le commando. Con le commandos basic "LOAD, SAVE, LOADA, SAVEA, R, W" le numero del unitate debe esser ante le nomine de archivo. Isto es como usate per le structura de DAI-basic. 

Exemplo: le syntaxe correcte es `LOAD"1KENDOS"` e non `LOAD1"KENDOS"`. 

Si in commandos de disco un numero es ponite ante le nomine de archivo, KEN-DOS assumera que iste numero es un numero de unitate. 

Exemplo: `DLOAD1"2KENDOS"` significa que le archivo 'KENDOS' essera cargate ab unitate 2 e non ab unitate 1. 

Si un unitate ha essite seligite pro operationes de lectura/scriptura, illo remanera seligite usque un altere unitate es specificate in un operation de lectura o scriptura. 

Exemplo: `LOAD"3KENDOS"` sequite, e. g., per `SAVE"KENDOS"` scribera le archivo 'KENDOS' sur unitate 3.

NOTA. Isto se applica solmente al commandos DAI e non al commandos KEN-DOS.

Le commandos debe esser Entrate sin spatios inter le commando e le datos sequente. 

Exemplo: `DLOAD1"KENDOS"` es correcte, ma `DLOAD1 "KENDOS"` non. 

Le differentes typos de archivo es determinate secundo le concepto DAI. 
BAS=$30, UTY=$31, ARY=$32, SRC=$33, RND=$34, TCXT=$35 mand DBS=$36. 

In programmas BASIC le commandos KEN-DOS es seligite secundo 
le protocollo DCR: `CALLM#F000:REM (KEN-DOS command)`

Si un reporto de error occurre, tenta sempre de novo le mesme commandos. 

### Tabula de commandos
Le parenteses '()' non ha ulle signification.

- (D) significa NUMERO DE UNITATE salvo indication altrimente
- (N) significa NOMINE 
- (S) significa ADRESSE DE INITIO 
- (E) significa ADRESSE DE FIN 

| Commando | Syntaxe | Parametros | Description |
|---------|--------|------------|-------------|
| BACKUP | BACKUP(D)"(D)" | | Copia tote le datos ab unitate (D) a unitate (D) |
| BANK | BANK (n) | | Obtene datos ab banca n e pone los in memoria (execution optional). Vide notas | 
| BAS * | BAS | | Es usate pro relocar un Basic in memoria. Pote tamben esser usate pro cambiar puntatores de Basic |
| BUF | BUF(n)"(d)"| n = numero de buffer 1-5, d=SET (initia buffer-n) CLR (cancella buffer-n) PRT (imprime buffer-n) EDT (edita buffer-n) | Es usate pro crear, deler, cambiar o editar buffers de disco |
| CAS | CAS | | Assigna le systema a lectura/scriptura de cassette |
| CLOSE | CLOSE(D)"(N)" | | Claudi le archivo specificate pro scriptura |
| CLR | CLR(d) | | Cambia le stato de protection del disco |
| CODE * | CODE | | Entrata de codice de serratura o codice maestre. Le codice maestre permitte aperir tote le 'serraturas', excepte serraturas sur discos que ha essite serradas sur un altere systema |
| COM | COMD of COM(D)"(S)(N)"| S=(+) le archivo pote esser executate (++) execution automatic (&) le archivo es un archivo de commandos ( )le stato in question es delite | Crea archivos de auto-initio e archivos COM. Lege nomines de archivos de commandos ab disco e pone los in le tabula extense de commandos (solmente le prime tres characteres) |
| COMPAC | COMPAC(D)"(D)" | | Copia tote le archivos, excepte archivos delite, ab unitate (D) a unitate (D) |
| COPY | COPY(D)"(N),(D)"| N=BAS,UTY,ARY,SRC,RND,TXT,DBS o N=nomine de archivo. Iste typos de archivo es nomines reservate e non debe donc jammais esser usate como nomine de archivo | Copia archivos ab unitate (D) a unitate (D) o copia tote le archivos de un typo specific |
| CPM * | CPM | | Assigna le systema a 'CP/M' |
| CREATE | CREATE(D)"(N),(f),n" | f=typo de archivo: BAS,ARY,UTY,SRC,RND,TXT,DBS. n=numero de blocos de 1 Kbyte | Crea un nove archivo o augmenta un existente |
| DATE * | DATE | | Entrata de data. Monstra contento del buffer de data. Le data pote esser Entrate post haber premete le barra spatiator |
| DCR * | DCR | | Assigna le systema a DCR-TOS |
| DELETE | DELETE(D)"(N)" | | Delete archivo |
| DIR * | DIR(D) o DIR(D)"A" o DIR(D)"P" | A=monstra tote le informationes re le archivo, P=monstra subdirectorio (pro uso futur), Barra spatiator: scrollio, Cursor-S: carga archivo, Cursor-D: carga e executa archivo, Return: retorno al modo commando | Monstra directorio de disco (D) sur schermo/imprimitor |
| DISK | DISK | | Assigna le systema a lectura/scriptura de disco |
| DLOAD | DLOAD(D)"(N),(S)" | | Lege un archivo BAS o un archivo UTY. Addente un '%' al nomine de archivo (N%) habilita scriber datos in memoria de schermo |
| DNA * | DNA | | Salta al programma 'DNA'. CALLM12000 non necesse |
| DSAVE | DSAVE(D)"(N)" o DSAVE(D)"(N),(S),(E)" | Salva archivo o crea nove archivo. Archivos Basic sin (S) e (E). Nomine de archivo con '!' claudi le archivo |
| FIND | FIND(n)"($)" o FIND"($),(S),(E)" | ($)=texto a cercar, n=numero de buffer | Cerca un texto in buffer o in memoria. Si le adresse de fin contine '%' (E%) alora le adresse del texto o le message 'non trovate' non es monstrate. In ambe casos #F800=0 o 1. 0 non trovate 1 trovate. Adresse del texto in #F801/#F802. |
| FORMAT | FORMAT(D) | | Formatta disco in unitate (D) |
| FWP * | FWP | | Salta al programma FWP. UT,Z3,G400 non necesse |
| GET | GET(D)"N,n,nn" |n=numero de registration ab 1-256, nn=numero de buffer ab 1-5. Le buffers debe esser create in anticipio con le commando 'BUF' | Lege registration (n) ab archivo (N). Pone datos in buffer (nn) |
| HELP | HELP | | Monstra menu con syntaxe de alcun commandos |
| INIT * | INIT(D) | | Initialisa le unitates. Init es sequite per 'Tracks:'. Es consilibile entrar le numero de tracias (80/40). Le data pote esser Entrate hic (vide DATE). Tote le unitates connectite debe esser initialisate |
| KEY | KEY o KEY"?" o KEY"(D)(N)" | function KEY es executate, *=function Cursor in alto='HELP' (D)(N): function Cursor in alto='SAVE' (D=nr. de unitate, N=nomine de archivo) | Crea clave functional pro 'HELP' o 'SAVE' |
| KILL | KILL(D)"N" | Occide un archivo. Le archivo debe haber stato de deletion. Utile pro liberar spatio sur disco |
| LIB * | LIB o LIB1 | | Monstra tabula de commandos. LIB = monstra commandos KEN-DOS, LIB1 = monstra commandos extense (archivos COM) |
| LOAD | LOAD"(D)(N)" | | Lege archivo Basic |
| LOADA | LOADA"(D)(N)" | | Lege array |
| LOCK | LOCK(D) o LOCK(D)"(N)"| | Adde un codice a un disco o un archivo. Iste codice de serratura impedite lectura o scriptura a minus que le contrasigno correcte sia Entrate |
| LPRINT | LPRINT(n) o LPRINT"(S),(E) | n=numero de buffer | Invia datos ab buffer al porta RS232. Si le adresse de fin (E) es sequite per '$' alora preleva ab porta RS232 e reserva in memoria |
| MANUAL * | MANUAL(D) | | Lectura/scriptura manual de sectores o tracias |
| NAME | NAME(D) | | Nomina un disco; max 31 characteres |
| OPEN | OPEN(D)"(N)" | | Aperi archivo pro scriptura |
| PRT | PRT(D) | | Protege disco contra 'FORMAT' |
| PUT | PUT(D)"N,n,nn" | | Scribe buffer (nn) in numero de registration (n) in archivo (N) |
| R | R (D)(N) | | Lege archivo UTY. (N%) habilita scriber datos in memoria de schermo |
| RCAS | RCAS | | Habilita lectura de cassette; scriptura de disco |
| RENAME | RENAME(D)"(N),(N)" | Renomina archivo |
| RESTORE | RESTORE(D)"(N)" | | Restabli archivo delite |
| SAVE | SAVE"(D)(N)"| | Salva archivo Basic. Si le nomine de archivo non existe, crea un nove archivo. (N!)=claudi le archivo post le scriptura |
| SAVEA | SAVEA"(D)(N)" | | Salva array | 
| SPL * | SPL | | Salta al programma SPL |
| SWAP | SWAP(n) | n=numero de buffer | Scambia datos inter buffer de disco 1 e buffer de disco n |
| TEST * | TEST(D) | | Controla le functionamento de unitate (D). KEN-DOS scribe a e lege ab le unitate seligite. Datos es scribite in sector 5 de tracia 2 e pois legite e comparate |
| TIME | TIME(D) | | Monstra le hora sur schermo o scribe le hora sur disco |
| UNLOCK | UNLOCK(D) o UNLOCK(D)"(N)" | | De-serra disco o archivo |
| VERIFY | VERIFY(D) o VERIFY(D)"(N)" | | Verifica datos sur disco in unitate (D) o datos de archivo (N) sur disco in unitate (D) |
| VOICE | VOICE"($)" | | Invia texto de datos al synthetisator vocal |
| W | W(S) (E) (D)(N) | | Salva archivo UTY. (N!) claudi le archivo |
| WCAS | WCAS | | Habilita scriptura de cassette; lectura de disco |


| Adresse | Parametro | Nota |
|---------|-----------|------|
| `#F000` | (S) | |
| `#F002` | (L) | |
| `#F004` | adresse de execution o 0 | |
| `#F006` | 0:BAS; 1=UTY;# FF=nulle dato | Solmente in banca de initio un '0' o '1'. In banca sequente sempre '#FF' |
| `#F007` | numero de banca sequente; 0=fin | |
| `#F008` | 0=nulle execution; 1=execution | |
| `#F00A` | longor total del archivo Basic | |
| `#F00C` | longor total del buffer de texto | |

| BANK(n) | numero de banca de initio |
|---------|----------------|
| n=1 | #4 |
| n=2 | #3 |
| n=3 | #5 |
| n=4 | #14 |
| n=5 | #13 |
| n=6 | #15 |
| n=7 | #24 |
| n=8 | #23 |
| n=9 | #25 |

Pro plus detalios vide le section 'Hardware'.
