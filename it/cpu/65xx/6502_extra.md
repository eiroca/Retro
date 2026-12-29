# Istruzioni extra della serie CPU 65XX

Autore: Adam Vardy (abe0084@infonet.st-johns.nf.ca) - 22, Aug. 1995... 27, Sept. 1996

Riferimenti:
* [Extra Instructions Of The 65XX Series CPU](http://www.ffd2.com/fridge/docs/6502-NMOS.extra.opcodes)
* Joel Shepherd. "Extra Instructions" COMPUTE!, October 1983.
* Jim Butterfield. "Strange Opcodes" COMPUTE, March 1993.
* Raymond Quirling. "6510 Opcodes" The Transactor, March 1986.
* John West, Marko Mäkelä. '64doc' file, 1994/06/03.

Di seguito è riportato un elenco degli opcode extra 65XX/85XX. I codici operativi della CPU 6502 occupano un singolo byte; delle 256 combinazioni possibili, solo 151 sono «legali». Questo testo descrive gli altri 256-151= 105 codici operativi. Questi opcode non sono generalmente riconosciuti come parte del set di istruzioni del 6502. Sono anche detti opcode indefiniti, opcode non documentati, opcode non standard oppure opcode non ufficiali. Nella «Guida di riferimento del programmatore del Commodore 64» i loro valori esadecimali sono semplicemente indicati come espansione futura. Questo elenco di opcode è stato compilato con l'aiuto di «The Complete Inner Space Anthology» di Karl J. H. Hildon.

A volte ho incluso anche un nome alternativo tra parentesi.

Tutti i valori degli opcode sono indicati in esadecimale. Questi valori esadecimali sono elencati immediatamente a destra di ogni esempio di codice. Le lettere minuscole presenti in questi esempi rappresentano le cifre esadecimali che occorre fornire come valore del byte immediato dell'istruzione oppure come indirizzo di destinazione o di origine dell'istruzione. Pertanto i valori immediati e gli indirizzi di pagina zero sono indicati come 'ab'. Per la modalità di indirizzamento assoluto, i due byte di un indirizzo assoluto sono indicati come 'cd' e 'ab'.

I tempi di esecuzione di tutti gli opcode sono indicati all'estrema destra di ogni esempio di codice. Alcuni degli opcode descritti qui combinano l'operazione di due normali istruzioni 6502. È possibile consultare un libro sul set di istruzioni del 6502 per ulteriori informazioni, ad esempio su quali flag vengono interessati da una particolare istruzione.


### ASO (SLO)
(Sub-instructions: ORA, ASL)

Questo opcode applica ASL al contenuto di una locazione di memoria e poi applica OR al risultato con l'accumulatore.

| Esempio    | Equivalente |
| ---------- | ---------- |
| ASO $C010  | ASL $C010 <br/> ORA $C010 |

Modalità supportate:

| Istruzione  | OpCodes  | Cicli |
| ------------ | -------- | ------:|
| ASO abcd     | 0F cd ab | 6 |
| ASO abcd, X  | 1F cd ab | 7 |
| ASO abcd, Y  | 1B cd ab | 7 |
| ASO ab       | 07 ab    | 5 |
| ASO ab, X    | 17 ab    | 6 |
| ASO (ab, X)  | 03 ab    | 8 |
| ASO (ab), Y  | 13 ab    | 8 |


### RLA
(Sottoistruzioni: AND, ROL)

RLA applica ROL al contenuto di una locazione di memoria e poi applica AND al risultato con l'accumulatore.

| Esempio    | Equivalente |
| ---------- | ---------- |
| RLA $FC, X | ROL $FC, X <br/> AND $FC, X |

Modalità supportate:

| Istruzione | OpCodes  | Cicli |
| ----------- | -------- | ------:|
| RLA abcd    | 2F cd ab | 6 |
| RLA abcd, X | 3F cd ab | 7 |
| RLA abcd, Y | 3B cd ab | 7 |
| RLA ab      | 27 ab    | 5 |
| RLA ab, X   | 37 ab    | 6 |
| RLA (ab, X) | 23 ab    | 8 |
| RLA (ab),Y  | 33 ab    | 8 |


### LSE (SRE)
(Sottoistruzioni: EOR, LSR)

LSE applica LSR al contenuto di una locazione di memoria e poi applica EOR al risultato con l'accumulatore.

| Esempio    | Equivalente |
| ---------- | ---------- |
| LSE $C100, X | LSR $C100, X <br/> EOR $C100, X |

Modalità supportate:

| Istruzione  | OpCodes  | Cicli |
| ------------ | -------- | ------:|
| LSE abcd     | 4F cd ab | 6 |
| LSE abcd, X  | 5F cd ab | 7 |
| LSE abcd, Y  | 5B cd ab | 7 |
| LSE ab       | 47 ab    | 5 |
| LSE ab, X    | 57 ab    | 6 |
| LSE (ab, X)  | 43 ab    | 8 |
| LSE (ab), Y  | 53 ab    | 8 |


### RRA
(Sottoistruzioni: ADC, ROR)

RRA applica ROR al contenuto di una locazione di memoria e poi applica ADC al risultato con l'accumulatore.

| Esempio    | Equivalente |
| ---------- | ---------- |
| RRA $030C  | ROR $030C <br/> ADC $030C |

Modalità supportate:

| Istruzione  | OpCodes  | Cicli |
| ------------ | -------- | ------:|
| RRA abcd     | 6F cd ab | 6 |
| RRA abcd, X  | 7F cd ab | 7 |
| RRA abcd, Y  | 7B cd ab | 7 |
| RRA ab       | 67 ab    | 5 |
| RRA ab, X    | 77 ab    | 6 |
| RRA (ab, X)  | 63 ab    | 8 |
| RRA (ab), Y  | 73 ab    | 8 |


## AXS (SAX)
(Sottoistruzioni: STA, STX)

AXS esegue AND dei contenuti dei registri A e X (senza modificare il contenuto di nessuno dei due registri) e memorizza il risultato in memoria. AXS non altera alcun flag del registro di stato del processore.

| Esempio    | Equivalente |
| ---------- | ---------- |
| AXS $FE    | STX $FE <br/> PHA <br/> AND $FE <br/> STA $FE <br/> PLA |

Modalità supportate:

| Istruzione  | OpCodes  | Cicli |
| ------------ | -------- | ------:|
| AXS abcd     | 8F cd ab | 4 |
| AXS ab       | 87 ab    | 3 |
| AXS ab, Y    | 97 ab    | 4 |
| AXS (ab, X)  | 83 ab    | 6 |


### LAX
(Sottoistruzioni: LDA, LDX)

Questo opcode carica sia l'accumulatore sia il registro X con il contenuto di una locazione di memoria.

| Esempio      | Equivalente |
| ------------ | ---------- |
| LAX $8400, Y | LDA $8400, Y <br/> LDX $8400, Y |

Modalità supportate:

| Istruzione  | OpCodes  | Cicli |
| ------------ | -------- | ------:|
| LAX abcd     | AF cd ab | 4  |
| LAX abcd, Y  | BF cd ab | 4* |
| LAX ab       | A7 ab    | 3  |
| LAX ab, Y    | B7 ab    | 4  |
| LAX (ab, X)  | A3 ab    | 6  |
| LAX (ab), Y  | B3 ab    | 5* |

    * add 1 if page boundary is crossed

### DCM (DCP)
(Sottoistruzioni: CMP, DEC)

Questo opcode applica DEC al contenuto di una locazione di memoria e poi applica CMP al risultato con il registro A.

Modalità supportate:

| Istruzione  | OpCodes  | Cicli |
| ------------ | -------- | ------:|
| DCM abcd     | CF cd ab | 6 |
| DCM abcd, X  | DF cd ab | 7 |
| DCM abcd, Y  | DB cd ab | 7 |
| DCM ab       | C7 ab    | 5 |
| DCM ab, X    | D7 ab    | 6 |
| DCM (ab, X)  | C3 ab    | 8 |
| DCM (ab), Y  | D3 ab    | 8 |

Esempio:

| Esempio      | Equivalente |
| ------------ | ---------- |
| DCM $FF      | DEC $FF <br/> CMP $FF |


### INS (ISC)
(Sottoistruzioni: SBC, INC)

Questo opcode applica INC al contenuto di una locazione di memoria e poi applica SBC sottraendo il risultato dal registro A.

Modalità supportate:

| Istruzione  | OpCodes  | Cicli |
| ------------ | -------- | ------:|
| INS abcd     | EF cd ab | 6 |
| INS abcd, X  | FF cd ab | 7 |
| INS abcd, Y  | FB cd ab | 7 |
| INS ab       | E7 ab    | 5 |
| INS ab, X    | F7 ab    | 6 |
| INS (ab, X)  | E3 ab    | 8 |
| INS (ab), Y  | F3 ab    | 8 |

Esempio:

| Esempio      | Equivalente |
| ------------ | ---------- |
| INS $FF      | INC $FF <br/> SBC $FF |


### ALR
Questo opcode esegue AND del contenuto del registro A con un valore immediato e poi applica LSR al risultato.

Una sola modalità supportata:

| Istruzione  | OpCodes  | Cicli |
| ------------ | -------- | ------:|
| ALR #ab      | 4B ab    | 2 |

Esempio:

| Esempio      | Equivalente |
| ------------ | ---------- |
| ALR #$FE     | AND #$FE <br/> LSR A |


### ARR
Questo opcode esegue AND del contenuto del registro A con un valore immediato e poi applica ROR al risultato.

Una sola modalità supportata:

| Istruzione  | OpCodes  | Cicli |
| ------------ | -------- | ------:|
| ARR #ab      | 6B ab    | 2 |

Ecco un esempio di come si potrebbe scriverlo in un programma.

| Esempio      | Equivalente |
| ------------ | ---------- |
| ARR #$7F     | AND #$7F <br/> ROR A |


### XAA
XAA trasferisce il contenuto del registro X nel registro A e poi esegue AND del registro A con un valore immediato.

Una sola modalità supportata:

| Istruzione  | OpCodes  | Cicli |
| ------------ | -------- | ------:|
| XAA #ab      | 8B ab    | 2 |

Esempio:

| Esempio      | Equivalente |
| ------------ | ---------- |
| XAA #$44     | TXA <br/> AND #$44 |


### OAL
Questo opcode esegue OR del registro A con #$EE, AND del risultato con un valore immediato e poi memorizza il risultato sia in A sia in X.

Una sola modalità supportata:

| Istruzione  | OpCodes  | Cicli |
| ------------ | -------- | ------:|
| OAL #ab      | AB ab    | 2 |

Ecco un esempio di come si potrebbe usare questo opcode:

| Esempio      | Equivalente |
| ------------ | ---------- |
| OAL #$AA     | ORA #$EE <br/> AND #$AA <br/> TAX |


### SAX
SAX esegue AND dei contenuti dei registri A e X (lasciando intatto il contenuto di A), sottrae un valore immediato e poi memorizza il risultato in X. ... Si possono fare alcune considerazioni sull'azione di sottrarre un valore immediato. Funziona esattamente come l'istruzione CMP, tranne per il fatto che CMP non memorizza in alcun registro il risultato della sottrazione che esegue. Questa operazione di sottrazione non è influenzata dallo stato del flag Carry, anche se influenza il flag Carry. Non influenza il flag di Overflow.

Una sola modalità supportata:

| Istruzione  | OpCodes  | Cicli |
| ------------ | -------- | ------:|
| SAX #ab      | CB ab    | 2 |

Esempio:

| Esempio      | Equivalente |
| ------------ | ---------- |
| SAX #$5A     | STA $02 <br/> TXA <br/> AND $02 <br/> SEC <br/> SBC #$5A <br/> TAX <br/> LDA $02 |

Nota: la locazione di memoria $02 non verrebbe alterata dall'opcode SAX.


### NOP
NOP non esegue alcuna operazione. Opcode: 1A, 3A, 5A, 7A, DA, FA.
Richiede 2 cicli per l'esecuzione.


### SKB
SKB è l'abbreviazione di «skip next byte» (salta il byte successivo).
Opcode: 80, 82, C2, E2, 04, 14, 34, 44, 54, 64, 74, D4, F4.
Richiede 2, 3 o 4 cicli per l'esecuzione.

L'opcode 89 è un'altra istruzione SKB. Richiede 2 cicli per l'esecuzione.

### SKW
SKW salta la parola successiva (due byte).
Opcode: 0C, 1C, 3C, 5C, 7C, DC, FC.
Richiede 4 cicli per l'esecuzione.

Per essere vertiginosamente precisi, SKW esegue in effetti un'operazione di lettura. Solo che il valore letto non viene memorizzato in alcun registro. Inoltre, l'opcode 0C usa la modalità di indirizzamento assoluto. I due byte che lo seguono formano l'indirizzo assoluto. Tutti gli altri opcode SKW usano la modalità di indirizzamento assoluto indicizzato con X. Se viene superato un confine di pagina, il tempo di esecuzione di uno di questi opcode SKW viene aumentato a 5 cicli di clock.

--------------------------------------------------------------------------

I seguenti opcode sono stati scoperti e denominati esclusivamente dall'autore.
(Or so it was thought before.)

### HLT
HLT manda in crash il microprocessore. Quando questo opcode viene eseguito, l'esecuzione del programma si interrompe. Non verrà eseguito nemmeno alcun interrupt hardware. L'autore ha caratterizzato questa istruzione come un'istruzione di halt poiché questa è la spiegazione più diretta del comportamento di questo opcode. Solo un reset riavvia l'esecuzione. Questo opcode non lascia alcuna traccia di alcuna operazione eseguita! Nessun registro viene modificato.

Opcode: 02, 12, 22, 32, 42, 52, 62, 72, 92, B2, D2, F2.


### TAS
(Sottoistruzioni: STA, TXS)

Questo opcode esegue AND dei contenuti dei registri A e X (senza modificare il contenuto di nessuno dei due registri) e trasferisce il risultato nel puntatore di pila. Poi esegue AND di quel risultato con il contenuto del byte alto dell'indirizzo di destinazione dell'operando +1 e memorizza questo risultato finale in memoria.

Una sola modalità supportata:

| Istruzione  | OpCodes  | Cicli |
| ------------ | -------- | ------:|
| TAS abcd, Y  | 9B cd ab | 5 |

Ecco un esempio di come si potrebbe usare questo opcode:

| Esempio      | Equivalente |
| ------------ | ---------- |
| TAS $7700, Y | STX $02 <br/> PHA <br/> AND $02 <br/> TAX <br/> TXS <br/> AND #$78 <br/> STA $7700, Y <br/> PLA <br/> LDX $02 |

Nota: la locazione di memoria $02 non verrebbe alterata dall'opcode TAS.

Più sopra ho usato la frase «il byte alto dell'indirizzo di destinazione dell'operando +1». Per indirizzo di destinazione intendo l'indirizzo non indicizzato, quello specificato esplicitamente nell'operando. Il byte alto è quindi il secondo byte dopo l'opcode (ab). Quindi abbrevieremo questa frase in AB+1.


### SAY
Questo opcode esegue AND del contenuto del registro Y con <ab+1> e memorizza il risultato in memoria.

Una sola modalità supportata:

| Istruzione  | OpCodes  | Cicli |
| ------------ | -------- | ------:|
| SAY abcd, X  | 9C cd ab | 5 |

Esempio:

| Esempio      | Equivalente |
| ------------ | ---------- |
| SAY $7700, X | PHA <br/> TYA <br/> AND #$78 <br/> STA $7700, X <br/> PLA |


### XAS
Questo opcode esegue AND del contenuto del registro X con <ab+1> e memorizza il risultato in memoria.

Una sola modalità supportata:

| Istruzione  | OpCodes  | Cicli |
| ------------ | -------- | ------:|
| XAS abcd, Y  | 9E cd ab | 5 |

Esempio:

| Esempio      | Equivalente |
| ------------ | ---------- |
| XAS $6430, Y | PHA <br/> TXA <br/> AND #$65 <br/> STA $6430, Y <br/> PLA |


### AXA
Questo opcode memorizza in memoria il risultato di A AND X AND il byte alto dell'indirizzo di destinazione dell'operando +1.

Modalità supportate:

| Istruzione  | OpCodes  | Cicli |
| ------------ | -------- | ------:|
| AXA abcd, Y  | 9F cd ab | 5 |
| AXA (ab), Y  | 93 ab    | 6 |

Esempio:

| Esempio      | Equivalente |
| ------------ | ---------- |
| AXA $7133, Y | PHA <br/> STX $02 <br/> AND $02 <br/> AND #$72 <br/> STA $7133, Y <br/> PLA LDX $02 |

Nota: la locazione di memoria $02 non verrebbe alterata dall'opcode AXA.


Le seguenti note si applicano ai quattro opcode sopra elencati: TAS, SAY, XAS, AXA.

Nessuno di questi opcode altera l'accumulatore, il registro X, il registro Y o il registro di stato del processore!

L'autore non ha alcuna spiegazione per la complessità di queste istruzioni. È difficile comprendere come il microprocessore possa gestire la contorta sequenza di eventi che sembra verificarsi durante l'esecuzione di uno di questi opcode. Una spiegazione parziale di ciò che accade è che queste istruzioni sembrano essere corruzioni di altre istruzioni. Ad esempio, l'opcode SAY sarebbe stato una delle modalità di indirizzamento dell'istruzione standard STY (assoluto indicizzato con X) se non fosse per il fatto che il normale funzionamento di questa istruzione risulta compromesso in questo caso particolare.

Un'irregolarità scoperta è che a volte il valore effettivo viene memorizzato in memoria e la parte AND con <ab+1> decade (es. SAY diventa un vero STY). Questo accade molto raramente. Il comportamento sembra essere collegato al display video. Ad esempio, non sembra mai verificarsi se lo schermo è spento o se è abilitata la modalità 2MHz del C128.

ATTENZIONE: se l'indirizzo di destinazione supera un confine di pagina a causa dell'indicizzazione, l'istruzione potrebbe non memorizzare all'indirizzo previsto. Potrebbe finire per memorizzare in pagina zero, o in un altro indirizzo del tutto (pagina=valore memorizzato). Apparentemente alcuni registri interni 65XX vengono sovrascritti. L'intero schema alla base di questo comportamento erratico è molto complesso e strano.


### ANC
(Sottoistruzioni: AND, ROL)

ANC esegue AND del contenuto del registro A con un valore immediato e poi sposta il bit 7 di A nel flag Carry. Questo opcode funziona in modo praticamente identico ad AND #immed, tranne per il fatto che il flag Carry viene impostato allo stesso stato in cui è impostato il flag Negative.

Una sola modalità supportata:

| Istruzione  | OpCodes  | Cicli |
| ------------ | -------- | ------:|
| ANC #ab      | 2B ab    | 2 |
| ANC #ab      | 0B ab    |   |


### LAS
Questo opcode esegue AND del contenuto di una locazione di memoria con il contenuto del registro puntatore di pila e memorizza il risultato nell'accumulatore, nel registro X e nel puntatore di pila. Flag interessati: N Z.

Una sola modalità supportata:

| Istruzione  | OpCodes  | Cicli |
| ------------ | -------- | ------:|
| LAS abcd, Y  | BB cd ab | 4* |

### OPCODE EB
L'opcode EB sembra funzionare esattamente come SBC #immediate. Richiede 2 cicli.

------

Questo elenco è un elenco completo e totale di tutti gli opcode non documentati, fino all'ultimo valore esadecimale. Fornisce informazioni complete e approfondite e corregge anche alcune informazioni errate reperibili altrove. Gli opcode MKA e MKX (noti anche come TSTA e TSTX) descritti in «The Complete Commodore Inner Space Anthology» non esistono. Inoltre, lì è erroneamente indicato che le istruzioni ASO, RLA, LSE, RRA hanno una modalità di indirizzamento immediato. (RLA #ab sarebbe ANC #ab.)

L'opcode ARR funziona in modo più complesso di quanto effettivamente descritto nell'elenco sopra. Ecco una breve carrellata al riguardo. Quanto segue presuppone che il flag decimale sia a 0. Vedi, la sottoistruzione di ARR ($6B) è in effetti ADC ($69), non AND. Sebbene ADC non venga eseguita, alcuni dei meccanismi di ADC sono evidenti. Come ADC, ARR influenza il flag di overflow. I seguenti effetti si verificano dopo l'AND ma prima del ROR. Il flag V viene impostato al risultato dello XOR tra il bit 7 e il bit 6. A differenza di ROR, il bit 0 non va nel flag Carry. Lo stato del bit 7 viene scambiato con il flag Carry. Il bit 0 viene perso. Tutto questo può sembrare strano, ma ha senso se si considerano le probabili operazioni interne di ADC stesso.

Gli opcode SKB 82, C2, E2 potrebbero essere degli HLT. Poiché solo una fonte lo afferma e nessun'altra fonte lo conferma, deve essere vero solo su pochissime macchine. Su tutte le altre, questi opcode eseguono sempre nessuna operazione.

LAS è sospetto. Questo opcode è possibilmente inaffidabile.

> OPCODE BIT-PATTERN: 10x0 1011

Ora è il momento di discutere XAA ($8B) e OAL ($AB). Una discreta dose di polemica ha circondato questi due opcode. Ci sono due buone ragioni per questo:
  1. Sono piuttosto strani nel funzionamento.
  2. Funzionano in modo diverso su macchine diverse. Molto variabili.

Ecco il funzionamento di base: OAL

Questo opcode esegue OR del registro A con #xx, AND del risultato con un valore immediato e poi memorizza il risultato sia in A sia in X.

Sul mio 128, xx può essere EE, EF, FE o FF. Queste possibilità sembrano dipendere da tre fattori: il registro X, il PC e l'istruzione precedente eseguita. Il bit 0 viene posto in OR con x e anche con PCH. Quanto a XAA, sul mio 128 questo opcode sembra funzionare esattamente come descritto nell'elenco.

Sul mio 64, OAL produce ogni sorta di valori per xx: 00, 04, 06, 80, ecc... Uno scenario approssimativo che ho elaborato per spiegarlo è questo. Il valore costante EE scompare del tutto. Invece di fare OR con EE, l'accumulatore viene posto in OR con alcuni bit di X e anche con alcuni bit di un altro "registro" (natura sconosciuta, che sia il bus dati o qualcos'altro). Tuttavia, se OAL è preceduto da alcune altre istruzioni come NOP, il valore costante EE riappare e quanto detto prima non si verifica.

Sul mio 64, XAA funziona così. Mentre X viene trasferito in A, il bit 0 e il bit 4 non lo sono. Invece, questi bit vengono posti in AND con i corrispondenti bit di A e il risultato viene memorizzato in A.

Ci possono essere molte variazioni nel comportamento di entrambi gli opcode. XAA #$00 o OAL #$00 sono probabilmente abbastanza affidabili in ogni caso. Sembra chiaro che il chip video (cioè il VIC-II) sia responsabile almeno di una piccola parte dell'anomalia. Oltre a questo, la questione non è chiara.

Un'idea che butto lì a caso sul perché i due opcode si comportano come si comportano è questa osservazione. Mentre altri opcode come 4B e 6B eseguono AND come loro primo passo, 8B e AB non lo fanno. Forse questa differenza causa un qualche conflitto interno nel microprocessore. Oltre a essere soggetti a "rumore", le operazioni di base effettive non variano.

Tutti gli opcode in questo elenco (almeno fino alla linea di demarcazione) usano la convenzione di denominazione del libro CCISA Anthology. Esiste un'altra convenzione di denominazione usata, ad esempio nel primo numero di C=Hacking. L'unico assembler che conosco che supporta gli opcode non documentati è Power Assembler. E usa le stesse convenzioni di denominazione usate qui.

Una nota su un altro argomento. È stato segnalato un piccolo errore nella 64 Programmers Reference Guide nell'elenco del set di istruzioni. Nell'ultima riga, nell'ultima colonna delle due istruzioni AND e ORA dovrebbe esserci un asterisco, proprio come c'è con ADC. Quella è la modalità di indirizzamento indirect,Y. In un'altra tabella alcune pagine più avanti vengono fornite informazioni corrette.

(Correzione: in questo documento c'era originariamente un errore. Una modalità di indirizzamento per LAX era indicata come LAX ab,X. Sarebbe dovuta essere LAX ab,Y (B7). Si noti anche che Power Assembler apparentemente ha questo stesso errore, probabilmente perché sia esso sia questo documento derivano entrambi in primo luogo dalla stessa fonte per quanto riguarda questi opcode. Codificare LAX $00,X è accettato e produce l'output B7 00)
