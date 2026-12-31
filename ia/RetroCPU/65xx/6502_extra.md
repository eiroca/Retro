# Instructiones extra del serie de CPU 65XX

Autore: Adam Vardy (abe0084@infonet.st-johns.nf.ca) - 22, Aug. 1995... 27, Sept. 1996

Referentias:
* [Extra Instructions Of The 65XX Series CPU](http://www.ffd2.com/fridge/docs/6502-NMOS.extra.opcodes)
* Joel Shepherd. "Extra Instructions" COMPUTE!, October 1983.
* Jim Butterfield. "Strange Opcodes" COMPUTE, March 1993.
* Raymond Quirling. "6510 Opcodes" The Transactor, March 1986.
* John West, Marko Mäkelä. '64doc' file, 1994/06/03.

Le sequente es un lista de opcodes extra 65XX/85XX. Le codices de operation del CPU 6502 cabe in un singule byte; inter le 256 combinationes possibile, solmente 151 es «legal». Iste texto describe le altere 256-151= 105 codices de operation. Iste opcodes non es generalmente recognoscite como parte del insimul de instructiones del 6502. Illes es etiam appellate opcodes non definite, opcodes non documentate, opcodes non standard o opcodes non official. In le «Commodore 64 Programmer's Reference Guide» lor valores hexadecimal es simplemente marcate como expansion futur. Iste lista de opcodes esseva compilate con adjuta de «The Complete Inner Space Anthology» per Karl J. H. Hildon.

A vices, io alsi includeva un nome alternative inter parenteses.

Tote le valores de opcode es date in hexadecimal. Iste valores hexadecimal es listate immediatemente a dextra de ulle exemplo de codice. Le litteras minuscule trovate in iste exemplos representa le digitos hex que tu debe fornir como le valor byte immediat del instruction o como le adresse de destination o fonte del instruction. Assi, valores immediat e adresses de pagina zero es appellate 'ab'. Pro le modo de adressamento absolute, le duo bytes de un adresse absolute es appellate 'cd' e 'ab'.

Le tempos de execution pro tote le opcodes es date a ultra dextra de ulle exemplo de codice. Un numero del opcodes describite ci combina le operation de duo instructiones regular del 6502. Tu pote referer a un libro super le insimul de instructiones del 6502 pro plus de information, como qual flags un instruction particular affice.


### ASO (SLO)
(Sub-instructiones: ORA, ASL)

Iste opcode applica ASL sur le contento de un loco de memoria e pois applica OR al resultato con le accumulator.

| Exemplo    | Equivalente |
| ---------- | ---------- |
| ASO $C010  | ASL $C010 <br/> ORA $C010 |

Modos supportate:

| Instruction  | OpCodes  | Ciclos |
| ------------ | -------- | ------:|
| ASO abcd     | 0F cd ab | 6 |
| ASO abcd, X  | 1F cd ab | 7 |
| ASO abcd, Y  | 1B cd ab | 7 |
| ASO ab       | 07 ab    | 5 |
| ASO ab, X    | 17 ab    | 6 |
| ASO (ab, X)  | 03 ab    | 8 |
| ASO (ab), Y  | 13 ab    | 8 |


### RLA
(Sub-instructiones: AND, ROL)

RLA applica ROL sur le contento de un loco de memoria e pois applica AND al resultato con le accumulator.

| Exemplo    | Equivalente |
| ---------- | ---------- |
| RLA $FC, X | ROL $FC, X <br/> AND $FC, X |

Modos supportate:

| Instruction | OpCodes  | Ciclos |
| ----------- | -------- | ------:|
| RLA abcd    | 2F cd ab | 6 |
| RLA abcd, X | 3F cd ab | 7 |
| RLA abcd, Y | 3B cd ab | 7 |
| RLA ab      | 27 ab    | 5 |
| RLA ab, X   | 37 ab    | 6 |
| RLA (ab, X) | 23 ab    | 8 |
| RLA (ab),Y  | 33 ab    | 8 |


### LSE (SRE)
(Sub-instructiones: EOR, LSR)

LSE applica LSR sur le contento de un loco de memoria e pois applica EOR al resultato con le accumulator.

| Exemplo    | Equivalente |
| ---------- | ---------- |
| LSE $C100, X | LSR $C100, X <br/> EOR $C100, X |

Modos supportate:

| Instruction  | OpCodes  | Ciclos |
| ------------ | -------- | ------:|
| LSE abcd     | 4F cd ab | 6 |
| LSE abcd, X  | 5F cd ab | 7 |
| LSE abcd, Y  | 5B cd ab | 7 |
| LSE ab       | 47 ab    | 5 |
| LSE ab, X    | 57 ab    | 6 |
| LSE (ab, X)  | 43 ab    | 8 |
| LSE (ab), Y  | 53 ab    | 8 |


### RRA
(Sub-instructiones: ADC, ROR)

RRA applica ROR sur le contento de un loco de memoria e pois applica ADC al resultato con le accumulator.

| Exemplo    | Equivalente |
| ---------- | ---------- |
| RRA $030C  | ROR $030C <br/> ADC $030C |

Modos supportate:

| Instruction  | OpCodes  | Ciclos |
| ------------ | -------- | ------:|
| RRA abcd     | 6F cd ab | 6 |
| RRA abcd, X  | 7F cd ab | 7 |
| RRA abcd, Y  | 7B cd ab | 7 |
| RRA ab       | 67 ab    | 5 |
| RRA ab, X    | 77 ab    | 6 |
| RRA (ab, X)  | 63 ab    | 8 |
| RRA (ab), Y  | 73 ab    | 8 |


## AXS (SAX)
(Sub-instructiones: STA, STX)

AXS face AND del contento del registros A e X (sin cambiar le contento de niun del duo registros) e salva le resultato in memoria. AXS non affice ulle flag in le registro de stato del processador.

| Exemplo    | Equivalente |
| ---------- | ---------- |
| AXS $FE    | STX $FE <br/> PHA <br/> AND $FE <br/> STA $FE <br/> PLA |

Modos supportate:

| Instruction  | OpCodes  | Ciclos |
| ------------ | -------- | ------:|
| AXS abcd     | 8F cd ab | 4 |
| AXS ab       | 87 ab    | 3 |
| AXS ab, Y    | 97 ab    | 4 |
| AXS (ab, X)  | 83 ab    | 6 |


### LAX
(Sub-instructiones: LDA, LDX)

Iste opcode carga ambe le accumulator e le registro X con le contento de un loco de memoria.

| Exemplo      | Equivalente |
| ------------ | ---------- |
| LAX $8400, Y | LDA $8400, Y <br/> LDX $8400, Y |

Modos supportate:

| Instruction  | OpCodes  | Ciclos |
| ------------ | -------- | ------:|
| LAX abcd     | AF cd ab | 4  |
| LAX abcd, Y  | BF cd ab | 4* |
| LAX ab       | A7 ab    | 3  |
| LAX ab, Y    | B7 ab    | 4  |
| LAX (ab, X)  | A3 ab    | 6  |
| LAX (ab), Y  | B3 ab    | 5* |

    * add 1 if page boundary is crossed

### DCM (DCP)
(Sub-instructiones: CMP, DEC)

Iste opcode applica DEC sur le contento de un loco de memoria e pois applica CMP al resultato con le registro A.

Modos supportate:

| Instruction  | OpCodes  | Ciclos |
| ------------ | -------- | ------:|
| DCM abcd     | CF cd ab | 6 |
| DCM abcd, X  | DF cd ab | 7 |
| DCM abcd, Y  | DB cd ab | 7 |
| DCM ab       | C7 ab    | 5 |
| DCM ab, X    | D7 ab    | 6 |
| DCM (ab, X)  | C3 ab    | 8 |
| DCM (ab), Y  | D3 ab    | 8 |

Exemplo:

| Exemplo      | Equivalente |
| ------------ | ---------- |
| DCM $FF      | DEC $FF <br/> CMP $FF |


### INS (ISC)
(Sub-instructiones: SBC, INC)

Iste opcode applica INC sur le contento de un loco de memoria e pois aplica SBC subtrahente le resultato del registro A.

Modos supportate:

| Instruction  | OpCodes  | Ciclos |
| ------------ | -------- | ------:|
| INS abcd     | EF cd ab | 6 |
| INS abcd, X  | FF cd ab | 7 |
| INS abcd, Y  | FB cd ab | 7 |
| INS ab       | E7 ab    | 5 |
| INS ab, X    | F7 ab    | 6 |
| INS (ab, X)  | E3 ab    | 8 |
| INS (ab), Y  | F3 ab    | 8 |

Exemplo:

| Exemplo      | Equivalente |
| ------------ | ---------- |
| INS $FF      | INC $FF <br/> SBC $FF |


### ALR
Iste opcode face AND del contento del registro A con un valor immediat e pois applica LSR sur le resultato.

Un singule modo supportate:

| Instruction  | OpCodes  | Ciclos |
| ------------ | -------- | ------:|
| ALR #ab      | 4B ab    | 2 |

Exemplo:

| Exemplo      | Equivalente |
| ------------ | ---------- |
| ALR #$FE     | AND #$FE <br/> LSR A |


### ARR
Iste opcode face AND del contento del registro A con un valor immediat e pois applica ROR sur le resultato.

Un singule modo supportate:

| Instruction  | OpCodes  | Ciclos |
| ------------ | -------- | ------:|
| ARR #ab      | 6B ab    | 2 |

Ecce un exemplo de como tu poterea scriber lo in un programma.

| Exemplo      | Equivalente |
| ------------ | ---------- |
| ARR #$7F     | AND #$7F <br/> ROR A |


### XAA
XAA transfere le contento del registro X al registro A e pois face AND del registro A con un valor immediat.

Un singule modo supportate:

| Instruction  | OpCodes  | Ciclos |
| ------------ | -------- | ------:|
| XAA #ab      | 8B ab    | 2 |

Exemplo:

| Exemplo      | Equivalente |
| ------------ | ---------- |
| XAA #$44     | TXA <br/> AND #$44 |


### OAL
Iste opcode face OR del registro A con #$EE, AND le resultato con un valor immediat, e pois salva le resultato in ambe A e X.

Un singule modo supportate:

| Instruction  | OpCodes  | Ciclos |
| ------------ | -------- | ------:|
| OAL #ab      | AB ab    | 2 |

Ecce un exemplo de como tu poterea usar iste opcode:

| Exemplo      | Equivalente |
| ------------ | ---------- |
| OAL #$AA     | ORA #$EE <br/> AND #$AA <br/> TAX |


### SAX
SAX face AND del contento del registros A e X (lassante le contento de A intacte), subtrahe un valor immediat, e pois salva le resultato in X. ... Pauc punctos pote esser facite super le action de subtraher un valor immediat. Lo travalia exactemente como le instruction CMP, salvo que CMP non salva in ulle registro le resultato del subtraction que lo exeque. Iste operation de subtraction non es afficite per le stato del flag Carry, ben que lo affice le flag Carry. Lo non affice le flag de Overflow.

Un singule modo supportate:

| Instruction  | OpCodes  | Ciclos |
| ------------ | -------- | ------:|
| SAX #ab      | CB ab    | 2 |

Exemplo:

| Exemplo      | Equivalente |
| ------------ | ---------- |
| SAX #$5A     | STA $02 <br/> TXA <br/> AND $02 <br/> SEC <br/> SBC #$5A <br/> TAX <br/> LDA $02 |

Nota: Le loco de memoria $02 non esserea alterate per le opcode SAX.


### NOP
NOP exeque nulle operation. Opcodes: 1A, 3A, 5A, 7A, DA, FA.
Require 2 ciclos pro exequer se.


### SKB
SKB es le abbreviation de «skip next byte» (salta le byte sequente).
Opcodes: 80, 82, C2, E2, 04, 14, 34, 44, 54, 64, 74, D4, F4.
Require 2, 3, o 4 ciclos pro exequer se.

Le opcode 89 es un altere instruction SKB. Require 2 ciclos pro exequer se.

### SKW
SKW salta le parola sequente (duo bytes).
Opcodes: 0C, 1C, 3C, 5C, 7C, DC, FC.
Require 4 ciclos pro exequer se.

Pro esser vertiginosemente precise, SKW in facto exeque un operation de lectura. Es solmente que le valor lecte non es immagazinate in ulle registro. In ultra, le opcode 0C usa le modo de adressamento absolute. Le duo bytes que lo seque forma le adresse absolute. Tote le altere opcodes SKW usa le modo de adressamento absolute, indexate con X. Si un limite de pagina es transversate, le tempore de execution de un de iste opcodes SKW es augmentate a 5 ciclos de clock.

--------------------------------------------------------------------------

Le sequente opcodes esseva discoperite e nominate exclusivemente per le autor.
(O assi se pensava antea.)

### HLT
HLT face planter le microprocessador. Quando iste opcode es executate, le execution del programma cessa. Nulle interruptor de hardware se executara. Le autor ha characterisate iste instruction como un instruction de halt pois que isto es le explanation le plus directe pro le comportamento de iste opcode. Solmente un reset reinitia le execution. Iste opcode lassa nulle tracia de ulle operation executate! Nulle registro afficite.

Opcodes: 02, 12, 22, 32, 42, 52, 62, 72, 92, B2, D2, F2.


### TAS
(Sub-instructiones: STA, TXS)

Iste opcode face AND del contento del registros A e X (sin cambiar le contento de niun del duo registros) e transfere le resultato al puntator de pila. Pois lo face AND de iste resultato con le contento del byte alte del adresse de destination del operando +1 e salva iste resultato final in memoria.

Un singule modo supportate:

| Instruction  | OpCodes  | Ciclos |
| ------------ | -------- | ------:|
| TAS abcd, Y  | 9B cd ab | 5 |

Ecce un exemplo de como tu poterea usar iste opcode:

| Exemplo      | Equivalente |
| ------------ | ---------- |
| TAS $7700, Y | STX $02 <br/> PHA <br/> AND $02 <br/> TAX <br/> TXS <br/> AND #$78 <br/> STA $7700, Y <br/> PLA <br/> LDX $02 |

Nota: Le loco de memoria $02 non esserea alterate per le opcode TAS.

In alto io usava le phrase 'le byte alte del adresse de destination del operando +1'. Per 'adresse de destination' io intende le adresse non indexate, illo specificate explicitamente in le operando. Le byte alte es pois le secunde byte post le opcode (ab). Assi nos abbreviara iste phrase a AB+1.


### SAY
Iste opcode face AND del contento del registro Y con <ab+1> e salva le resultato in memoria.

Un singule modo supportate:

| Instruction  | OpCodes  | Ciclos |
| ------------ | -------- | ------:|
| SAY abcd, X  | 9C cd ab | 5 |

Exemplo:

| Exemplo      | Equivalente |
| ------------ | ---------- |
| SAY $7700, X | PHA <br/> TYA <br/> AND #$78 <br/> STA $7700, X <br/> PLA |


### XAS
Iste opcode face AND del contento del registro X con <ab+1> e salva le resultato in memoria.

Un singule modo supportate:

| Instruction  | OpCodes  | Ciclos |
| ------------ | -------- | ------:|
| XAS abcd, Y  | 9E cd ab | 5 |

Exemplo:

| Exemplo      | Equivalente |
| ------------ | ---------- |
| XAS $6430, Y | PHA <br/> TXA <br/> AND #$65 <br/> STA $6430, Y <br/> PLA |


### AXA
Iste opcode salva in memoria le resultato de A AND X AND le byte alte del adresse de destination del operando +1.

Modos supportate:

| Instruction  | OpCodes  | Ciclos |
| ------------ | -------- | ------:|
| AXA abcd, Y  | 9F cd ab | 5 |
| AXA (ab), Y  | 93 ab    | 6 |

Exemplo:

| Exemplo      | Equivalente |
| ------------ | ---------- |
| AXA $7133, Y | PHA <br/> STX $02 <br/> AND $02 <br/> AND #$72 <br/> STA $7133, Y <br/> PLA LDX $02 |

Nota: Le loco de memoria $02 non esserea alterate per le opcode AXA.


Le sequente notas se applica al quatro opcodes supra: TAS, SAY, XAS, AXA.

Nulle de iste opcodes affice le accumulator, le registro X, le registro Y, o le registro de stato del processador!

Le autor non ha ulle explanation pro le complexitate de iste instructiones. Es difficile comprehender como le microprocessador pote gerer le convolute sequentia de eventos que pare occurrer durante le execution de un de iste opcodes. Un explanation partial pro lo que eveni es que iste instructiones pare esser corruptiones de altere instructiones. Per exemplo, le opcode SAY esserea un del modos de adressamento del instruction standard STY (absolute, indexate con X) si non esseva pro le facto que le operation normal de iste instruction es impedite in iste caso particular.

Un irregularitate discoperite es que interdum le valor actual es immagazinate in memoria, e le parte AND con <ab+1> cade (ex. SAY se face un ver STY). Isto eveni multo rarmente. Le comportamento pare esser connectite con le pantalla video. Per exemplo, illo non pare jammais occurrer si o le pantalla es blanc o le modo 2MHz del C128 es activate.

ADVERTENTIA: Si le adresse de destination transversa un limite de pagina a causa de indexation, le instruction pote non immagazinar al adresse intendite. Pote finir immagazinante in pagina zero, o in un altere adresse (pagina=valor immagazinate). Apparentemente certe registros interne 65XX es substituite. Le systema complete sub iste comportamento erratic es multo complexe e strange.


### ANC
(Sub-instructiones: AND, ROL)

ANC face AND del contento del registro A con un valor immediat e pois move le bit 7 de A in le flag Carry. Iste opcode travalia basicmente identicamente a AND #immed, salvo que le flag Carry es ponite al mesme stato al qual le flag Negative es ponite.

Un singule modo supportate:

| Instruction  | OpCodes  | Ciclos |
| ------------ | -------- | ------:|
| ANC #ab      | 2B ab    | 2 |
| ANC #ab      | 0B ab    |   |


### LAS
Iste opcode face AND del contento de un loco de memoria con le contento del registro puntator de pila e salva le resultato in le accumulator, in le registro X, e in le puntator de pila. Flags afficite: N Z.

Un singule modo supportate:

| Instruction  | OpCodes  | Ciclos |
| ------------ | -------- | ------:|
| LAS abcd, Y  | BB cd ab | 4* |

### OPCODE EB
Le opcode EB pare travaliar exactemente como SBC #immediate. Require 2 ciclos.

------

Iste lista es un lista complete e total de tote le opcodes non documentate, usque al ultime valor hex. Illo forni information complete e complete e alsi corrige alcun information incorrecte trovate in altere locos. Le opcodes MKA e MKX (alsi cognoscite como TSTA e TSTX) como describite in «The Complete Commodore Inner Space Anthology» non existe. Etiam, il es erroneemente indicate ci que le instructiones ASO, RLA, LSE, RRA ha un modo de adressamento immediat. (RLA #ab esserea ANC #ab.)

Le opcode ARR travalia de un modo plus complexe de illo que es actualmente describite in le lista supra. Ecce un breve rundown super isto. Le sequente presuppone que le flag decimal es clar. Tu vide, le sub-instruction pro ARR ($6B) es in facto ADC ($69), non AND. Ben que ADC non es executate, alcun del mechanismos de ADC es evidente. Como ADC, ARR affice le flag de overflow. Le sequente effectos occurre post le AND ma ante le ROR. Le flag V es ponite al resultato de exclusive OR de bit 7 con bit 6. A diferencia de ROR, bit 0 non va in le flag Carry. Le stato de bit 7 es excambiate con le flag Carry. Bit 0 es perdite. Tote isto pote parer strange, ma illo ha senso si tu considera le probabile operationes interne de ADC mesme.

Le opcodes SKB 82, C2, E2 pote esser HLTs. Pois que solmente un fonte affirma isto, e nulle altere fontes corrobora isto, isto debe esser ver sur multo pauc machinas. Sur tote le alteres, iste opcodes sempre exeque nulle operation.

LAS es suspecte. Iste opcode es possibilemente non fide.

> OPCODE BIT-PATTERN: 10x0 1011

Ora es le tempore de discuter XAA ($8B) e OAL ($AB). Un bon grado de controversia ha ambiate iste duo opcodes. Il ha duo bon rationes pro isto:
  1. Illes es bastante strange in operation.
  2. Illes travalia differentemente sur machinas different. Multo variabile.

Ecce le operation basic: OAL

Iste opcode face OR del registro A con #xx, AND le resultato con un valor immediat, e pois salva le resultato in ambe A e X.

Sur mi 128, xx pote esser EE, EF, FE, o FF. Iste possibilitates pare depender de tres factores: le registro X, PC, e le instruction previe executate. Le bit 0 es ORate ab x, e alsi ab PCH. Re XAA, sur mi 128 iste opcode pare travaliar exactemente como describite in le lista.

Sur mi 64, OAL produce tote sorta de valores pro xx: 00, 04, 06, 80, etc... Un scenario approximative que io elaborava pro explicar isto es ci. Le valor constante EE dispare totemente. In vice de OR con EE, le accumulator es ORate con certe bits de X e alsi ORate con certe bits de un altere «registro» (natura incognite, sia lo le bus de datos, sia alco altere). Totevia, si OAL es precedite per certe altere instructiones como NOP, le valor constante EE reappara e le previe non eveni.

Sur mi 64, XAA travalia assi. Durante que X es transferite a A, le bit 0 e le bit 4 non es transferite. In vice, iste bits es ANDate con illos ab A, e le resultato es immagazinate in A.

Pote haber multe variationes in le comportamento de ambe opcodes. XAA #$00 o OAL #$00 es probabilemente bastante fide in ulle caso. Pare clar que le chip video (i.e. VIC-II) porta responsabilitate pro un micre parte del anomalia, al minus. Ultra isto, le problema es incognite.

Un idea que io lassa cader in le aere super proque le duo opcodes se comporta como illes se comporta es iste observation. Durante que altere opcodes como 4B e 6B exeque AND como lor prime passo, 8B e AB non lo face. Forsan iste differentia causa un conflicto interne in le microprocessador. Ultra esser subjecte a «ruito», le operationes base actual non varia.

Tote le opcodes in iste lista (al minus usque al linea divisori) usa le convention de nomination del libro CCISA Anthology. Il ha un altere convention de nomination usate, per exemplo in le prime numero de C=Hacking. Le sol assemblator que io cognosce que supporta opcodes non documentate es Power Assembler. E illo usa le mesme conventiones de nomination como ci.

Un nota super un altere thema. Un micre error ha essite signalate in le 64 Programmers Reference Guide con le lista del insimul de instructiones. In le ultime linea, in le ultime columna del duo instructiones AND e ORA deberea haber un asterisco, como il ha con ADC. Illo es le modo de adressamento indirect,Y. In un altere tabella plure paginas plus avante, information correcte es date.

(Un correction: Il habeva un error in iste documento originalmente. Un modo de adressamento pro LAX esseva date como LAX ab,X. Illo deberea haber essite LAX ab,Y (B7). Nota alsi que Power Assembler apparentemente ha iste mesme error, forsan pois que ambe illo e iste documento deriva primo ab le mesme fonte re iste opcodes. Codificar LAX $00,X es acceptate e produce le output B7 00)
