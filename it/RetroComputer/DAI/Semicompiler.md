# Il semi-compilatore BASIC DAI

Fonte: [Documentazione del semi-compilatore BASIC DAI](REFERENCE.md#documentazione-del-semi-compilatore-basic-dai)

DAI BASIC non interpreta mai il testo digitato. Ogni riga viene tradotta una sola volta, quando viene
inserita, in un codice prefisso compatto. Il programma in memoria è quel codice; il testo viene scartato. `LIST`
ed `EDIT` traducono il codice di nuovo in testo. Il manuale di riferimento (pagina 1) chiama il
sistema un "quasi-interpreter" che comprime il sorgente in un codice "run-time" "in modo che la
Routine di Esecuzione abbia la minima quantità possibile di lavoro da svolgere".

Ogni sequenza di byte qui sotto è stata prodotta dal codice ROM reale: le ROM ricostruite sono state eseguite in un
piccolo emulatore 8080 (`emulator/`) e gli è stata data la riga mostrata. I numeri sono esadecimali dove
contrassegnati da `$` o mostrati come dump di byte.

## Cosa viene fatto e quando

| Lavoro | Quando digitato | Quando eseguito |
|---|---|---|
| Riconoscere le parole chiave, controllare la sintassi | sì | no |
| Controllare i tipi, inserire conversioni | sì | no |
| Ordinare gli operatori per priorità | sì | no |
| Convertire le costanti in binario | sì | no |
| Trovare le variabili per nome | sì | no |
| Trovare la riga indicata da un `GOTO` | no | sì, cercando ogni volta dalla prima riga |
| Trovare un elemento di array | no | sì |
| Accoppiare `FOR` con `NEXT` | no | sì |

## Dove si trova ogni cosa in memoria

    $013E   encode buffer, 128 bytes         a line is built here, then copied
    $029B   heapStart          \
    $029D   heapSize            |  two-byte
    $029F   programStart        |  pointers,
    $02A1   symbolTableStart    |  low byte
    $02A3   symbolTableEnd      |  first
    $02A5   screenBottom       /
    $0275   type of each initial letter A-Z  (set by IMP)

    heapStart ($02EC)  strings and arrays, fixed size (set by CLEAR, $0100 at power on)
    programStart       encoded lines in line number order, then a 0 byte
    symbolTableStart   variables, then a 0 byte (programEnd is the same pointer)
    symbolTableEnd     free memory
    screenBottom       screen memory, up to the top of RAM

Il programma e la tabella dei simboli sono adiacenti, quindi aggiungere una riga sposta verso l'alto la tabella dei simboli.
Questo è il motivo per cui le variabili sono riferite tramite il loro offset nella tabella e non tramite l'indirizzo.

## Formato di un programma

    length   line number      statement  statement ...
    1 byte   2 bytes, high    each starts with a token, $81-$BE
             byte first

- `length` conta i byte dopo se stesso. Una lunghezza pari a 0 termina il programma.
- Non c'è separatore tra le istruzioni. Un byte di $80 o superiore dopo un'istruzione è un altro
  token (`:` nel testo); uno più piccolo è la lunghezza della riga successiva.
- Una riga deve stare nel buffer di codifica di 128 byte, altrimenti si ottiene `LINE TOO COMPLEX`.

      110 GOTO 10                 05  00 6E  89 00 0A
      100 END                     03  00 64  84

### Comandi diretti

Una riga senza numero è codificata allo stesso modo ma senza la lunghezza e il numero di riga, seguita da uno
0, ed eseguita direttamente dal buffer di codifica. Un solo codificatore e una sola routine di esecuzione servono quindi per entrambi.

## La tabella delle parole chiave

`keywords.asm`, a $CBBF. Ogni voce è: lunghezza del nome, nome, byte di tipo, indirizzo di una routine di codifica
nel banco 3.

- I bit 0-5 del byte di tipo, più $80, sono il token.
- Il bit 7 significa che il comando può essere digitato direttamente, il bit 6 che può trovarsi in un programma. `NEW` è $81
  (solo diretto), `STOP` $43 (solo programma), `LIST` $D3 (entrambi).

Il commento nel listato originale ha i bit 6 e 7 invertiti. Il codificatore verifica con
$80 per un comando diretto e $40 per una riga di programma, e `33 NEW` viene rifiutato con
`COMMAND INVALID`.

Alcune parole chiave modificano il proprio token dopo aver letto altro, in modo che la routine di esecuzione
non debba guardare di nuovo:

| Token | Significato | Token | Significato |
|---|---|---|---|
| 87 / 88 | `RUN` / `RUN line` | A6 | `IF ... THEN statement` |
| 90 / 91 / 92 | `WAIT port` / `WAIT MEM` / `WAIT TIME` | A7 / A8 | `IF ... GOTO line` / `IF ... THEN line` |
| 93 / 94 / 95 | `LIST` / una riga / intervallo | AB / AC | `NEXT` / `NEXT variable` |
| A0 / A1 | `INPUT` / con un prompt | AE / AF | `ON ... GOTO` / `ON ... GOSUB` |
| A4 / A5 | `LET x=` / `x=` | B6 / B7 / B8 | `EDIT` / una riga / intervallo |

### Tutti i token

    81 NEW       82 CONT     83 STOP      84 END       85 RESTORE   86 RETURN
    87 RUN       88 RUN n    89 GOTO      8A GOSUB     8B LOAD      8C SAVE
    8D CHECK     8E OUT      8F POKE      90 WAIT      91 WAIT MEM  92 WAIT TIME
    93 LIST      94 LIST n   95 LIST n-m  96 SOUND     97 NOISE     98 ENVELOPE
    99 CURSOR    9A MODE     9B DOT       9C DRAW      9D FILL      9E COLORT
    9F COLORG    A0 INPUT    A1 INPUT ""  A2 DATA      A3 READ      A4 LET
    A5 (assign)  A6 IF THEN  A7 IF GOTO   A8 IF THEN n A9 REM       AA FOR
    AB NEXT      AC NEXT v   AD PRINT     AE ON GOTO   AF ON GOSUB  B0 DIM
    B1 *** error B2 UT       B3 CALLM     B4 CLEAR     B5 IMP       B6 EDIT
    B7 EDIT n    B8 EDIT n-m B9 SAVEA     BA LOADA     BB TALK      BC STEP
    BD TRON      BE TROFF

## Espressioni

Le espressioni sono memorizzate in ordine prefisso: operatore, poi operando sinistro, poi operando destro. Nessuna parentesi o
priorità è necessaria in fase di esecuzione. Il primo byte di ogni elemento dice cosa è:

| Primo byte | Elemento | Seguito da |
|---|---|---|
| `1.......` | operatore | il suo operando o i suoi operandi |
| `01......` | variabile | offset a 14 bit nella tabella dei simboli, byte alto per primo, con il bit 14 impostato |
| `001.....` ($20) | funzione | numero di funzione, poi i suoi argomenti |
| `000.....` | costante | $10 float, $14 intero, $15 esadecimale (4 byte ciascuno); $18 stringa quotata, $19 senza virgolette (lunghezza, testo) |

      10 A%=2+3*4      A5 40 02   A0  14 00 00 00 02  A3  14 00 00 00 03  14 00 00 00 04
                       let A%     +   2               *   3               4

$15 differisce da $14 solo perché `LIST` possa stampare di nuovo `#FF`.

### Numeri

- Intero: complemento a due a 32 bit, byte alto per primo.
- Float: quattro byte. Il primo contiene il segno (bit 7) e un esponente in complemento a due a 7 bit; gli altri
  tre sono una frazione da 0,5 fino a 1. 1.0 è `01 80 00 00`, 3.0 è `02 C0 00 00`, -14.0 è `84 E0 00 00`.
  Questo è il formato del chip matematico AMD 9511.

### Operatori

Un byte operatore è `1 tt ooooo`: `tt` è il tipo degli operandi, 00 float, 01 intero,
10 stringa, 11 logico.

| | Float | Int | String | | Float | Int | String |
|---|---|---|---|---|---|---|---|
| `+` | 80 | A0 | C0 | `>=` | 90 | B0 | D0 |
| `-` | 81 | A1 | | `>` | 91 | B1 | D1 |
| `/` | 82 | A2 | | `<>` | 92 | B2 | D2 |
| `*` | 83 | A3 | | `<=` | 93 | B3 | D3 |
| `^` | 84 | | | `<` | 94 | B4 | D4 |
| `IAND` | | A9 | | `=` | 95 | B5 | D5 |
| `IOR` | | AA | | parentesi | 9A | 9A | 9A |
| `IXOR` | | AC | | `+` unario | 9C | BC | |
| `SHL` | | AD | | `-` unario | 9D | BD | |
| `SHR` | | AE | | `INOT` | | BE | |
| `MOD` | | AF | | converti nell'altro | 9F in int | BF in float | |

`AND` è F8 e `OR` è F9. Le parentesi non fanno nulla durante l'esecuzione; il 9A viene conservato solo perché `LIST` possa
stamparle.

### Tipi

Il codificatore conosce il tipo di ogni cosa man mano, dal nome di una variabile, dalla tabella delle funzioni
o dalla forma di una costante. Se gli operandi differiscono inserisce una conversione:

      A!=B%+C!     A5 40 02   80   BF 40 1E   40 10        B% converted to float
      B%=3.7       A5 40 2D   9F   10 02 EC CC CD          3.7 converted to int, when run

`IAND`, `IOR`, `IXOR`, `SHL`, `SHR` e `MOD` sono sempre interi e `^` sempre float. Qualsiasi cosa che non può essere convertita dà
`TYPE MISMATCH` quando viene digitata.

Un numero senza suffisso come `1` è codificato come intero se in quel punto è atteso un intero, altrimenti come il valore predefinito impostato da `IMP`. Ecco perché `LIST` mostra `A=1` come `A=1.0`.

### Come viene prodotto l'ordine prefisso

`EncodeTerm` in `encodeexpressions.asm` lo fa in una sola passata:

1. Codifica un operando alla fine del buffer, ricordando dove è iniziato (`operatorPointer`).
2. Cerca l'operatore successivo. Se la sua priorità non è superiore a quella dell'operatore su cui si sta
   lavorando (`previousPriority`), restituisce.
3. Altrimenti codifica il suo operando destro chiamando se stessa, il che include eventuali operatori a priorità più alta.
4. Calcola i tipi. Sposta i byte dalla posizione ricordata di una posizione verso l'alto per fare spazio a una conversione,
   se necessaria, e poi al byte dell'operatore.

Il byte della tabella per un operatore è `ppp ooooo`, priorità poi operazione:

| Priorità | Operatori |
|---|---|
| 7 | `^` |
| 6 | `*` `/` `MOD` |
| 5 | `+` `-` |
| 4 | `SHL` `SHR` |
| 3 | `IAND` `IOR` `IXOR` |
| 2 | `=` `<>` `<` `>` `<=` `>=` |
| 1 | `AND` `OR` |

Conseguenze, ciascuna confermata codificandola:

- Le priorità uguali funzionano da sinistra a destra, comprese le potenze: `2^3^2` è (2^3)^2, 64.
- `AND` e `OR` hanno la stessa priorità, quindi `A=1 OR B=2 AND C=3` significa `(A=1 OR B=2) AND C=3`.
- Un segno appartiene all'operando che lo segue e viene applicato per primo: `-B^2` è (-B)^2. Poiché `^` non accetta una
  base negativa, con B=3 si ferma con `NUMBER OUT OF RANGE`. Scrivere `-(B^2)`.

## Variabili: la tabella dei simboli

Una voce viene creata la prima volta che un nome viene visto durante la codifica:

| Campo | Dimensione | Contenuto |
|---|---|---|
| Tipo e lunghezza | 1 | bit 4-5 tipo (0 float, 1 intero, 2 stringa), bit 6 array, bit 0-3 lunghezza del nome |
| Nome | 1-14 | senza `!` `%` `$`; i caratteri successivi vengono ignorati |
| Tipo e dimensione | 1 | stessi bit di tipo, i bit bassi sono la dimensione del valore: 4 o 2 |
| Valore | 4 o 2 | numero, o puntatore (byte basso per primo) alla stringa o array, 0 se nessuno |

      11 41 14 00 00 00 0E       A% = 14
      01 42 04 02 E0 00 00       B  = 3.5
      21 41 22 F1 02             A$ at $02F1
      41 51 42 F8 02             Q(), at $02F8

Un riferimento nel codice è l'offset dall'inizio della tabella al secondo byte di tipo:
`40 02` è A% qui sopra, `40 09` è B.

`A!`, `A%`, `A$` e `A()` sono quattro variabili diverse. Un nome non può iniziare con una parola chiave, quindi
`LETTER` e `IFX` sono errori di sintassi, né essere uguale a una funzione; `ABSX` e `TOTAL` sono consentiti.

Le voci non vengono mai rimosse una per una. Le righe digitate per errore lasciano le proprie: inserendo `120 PRIMT 3` si aggiunge una
variabile chiamata `PRIMT`. `RUN` imposta i valori a 0 ma conserva le voci.

## Stringhe e array: l'heap

Ogni blocco dell'heap inizia con una lunghezza di due byte, byte alto per primo, con il bit 15 impostato se è libero.

      00 04  41 42 43 44                 string "ABCD"
      00 53  02 03 04  (80 bytes)        DIM Q(3,4): 2 dimensions, limits 3 and 4, 4x5 values

Un puntatore a stringa punta al byte *basso* della lunghezza del blocco, che funge anche da byte di lunghezza proprio della stringa.
Questo limita anche le stringhe a 255 caratteri. Un puntatore ad array punta al numero di
dimensioni. L'elemento (i,j) è il numero i\*(limit2+1)+j, quattro byte ciascuno, o due per un puntatore a stringa.

Una richiesta prende il primo blocco libero abbastanza grande, unendo blocchi liberi vicini mentre cerca. I blocchi
in uso non vengono mai spostati, quindi l'heap può essere frammentato. Se nulla è abbastanza grande il risultato è
un errore di spazio esaurito; `CLEAR n` imposta un heap più grande.

## Operandi di ciascuna istruzione

`E` è un'espressione, `V` un riferimento a variabile, `n` un numero di riga di due byte.

| Istruzione | Dopo il token |
|---|---|
| `LET`, assegnazione | V E |
| `GOTO` `GOSUB` `RUN n` | n |
| `IF ... THEN n`, `IF ... GOTO n` | E n |
| `IF ... THEN statement` | E, lunghezza, prima istruzione. Eventuali altre sulla riga seguono normalmente |
| `ON ... GOTO`, `ON ... GOSUB` | E, conteggio, poi n per ciascuna |
| `FOR` | V, E da, E a, poi E step o $FF |
| `NEXT v` | V |
| `PRINT` | conteggio, poi per ciascun elemento: tipo ($00 $10 $20), E, e `;` (3B), `,` (2C) o $FF alla fine |
| `READ` `INPUT` | conteggio, V per ciascuno. Con un prompt: prima la stringa |
| `DIM` | conteggio, poi per ciascuno: V, numero di dimensioni, e per ciascuna dimensione il suo tipo e E |
| elemento di array, in qualsiasi espressione | V, numero di pedici, e per ciascuno il suo tipo e E |
| `DATA` `REM` | lunghezza, testo come digitato |
| `MODE` | $FF per 0, altrimenti 2\*(mode-1), più 1 per una modalità A: `MODE 5A` è 09 |
| `POKE` `OUT` `CURSOR` | E E |
| `DRAW` `FILL` / `DOT` | E E E E E / E E E |
| `COLORT` `COLORG` | E E E E |
| `SOUND` | $FF per `OFF`, o E canale, poi $FF per `OFF` o E E E E |
| `NOISE` | $FF per `OFF`, o E E |
| `ENVELOPE` | E, conteggio, poi E volume, E tempo, ... |
| `WAIT` `WAIT MEM` | E E, poi E o $FF |
| `WAIT TIME` `CLEAR` `TALK` | E |
| `CALLM` | E, poi V o $FF |
| `LOAD` `SAVE` | E (una stringa), o 19 00 se non c'è nome |
| `LIST` `EDIT` | nulla, n, o n n; 0000 per una fine mancante |

Il numero di riga di `GOTO` viene conservato come numero, non come indirizzo, quindi le righe possono essere aggiunte liberamente. Costa
una ricerca dall'inizio del programma a ogni salto (`FindLine`), quindi le subroutine chiamate
spesso vengono eseguite più velocemente vicino all'inizio.

### Funzioni

Il secondo byte dopo $20 è la posizione nella tabella dei nomi delle funzioni a $CFE6:

    00 ABS    01 ALOG   02 ASC    03 CHR$   04 CURX   05 CURY   06 EXP    07 FRAC
    08 FRE    09 FREQ   0A GETC   0B HEX$   0C INP    0D INT    0E LEFT$  0F LEN
    10 VARPTR 11 LOG    12 LOGT   13 XMAX   14 YMAX   15 MID$   16 PDL    17 PEEK
    18 PI     19 RIGHT$ 1A RND    1B SCRN   1C SGN    1D SPC    1E SQR    1F STR$
    20 TAB    21 VAL    22 SIN    23 COS    24 TAN    25 ASIN   26 ACOS   27 ATN

Ogni voce della tabella è: lunghezza del nome, nome, un byte con il tipo del risultato (quattro bit alti) e il
numero di argomenti (quattro bit bassi), poi un byte per argomento con il suo tipo nei quattro bit alti.
`VARPTR` usa il tipo 3, "una variabile", quindi il suo argomento è codificato come riferimento e non valutato.

## Esecuzione

`interpreter.asm` mantiene BC puntato al programma codificato per tutto il tempo.

1. Legge un byte. Se è minore di $80 è una lunghezza di riga: 0 significa stop, altrimenti annota la riga per
   i messaggi di errore e salta il suo numero.
2. Altrimenti è un token. Lo raddoppia per indicizzare `StatementTable` a $CF02 e chiama la routine.
3. La routine legge i propri operandi tramite BC e lascia BC sulla prossima istruzione. Carry impostato al
   ritorno chiede qualcosa di speciale: stop, fine o un programma appena caricato.
4. Controlla BREAK e ripete.

Le espressioni vengono eseguite da `expressions.asm`, che è ricorsivo. I bit alti del primo byte selezionano
operatore, variabile, funzione o costante, come nella tabella sopra. Per un operatore valuta entrambi gli operandi
chiamando se stesso e poi salta attraverso una tabella di routine matematiche. Un valore è conservato nell'accumulatore
matematico, e viene spinto solo se un operatore più profondo ne ha bisogno. Interi e float condividono la
routine; i bit di tipo scelgono la tabella. Le funzioni passano attraverso `FunctionTable`: se il bit 15 dell'indirizzo è impostato, il
primo argomento numerico viene valutato prima della chiamata.

### FOR e NEXT

`FOR` calcola in anticipo il numero di ripetizioni, (to - from) / step, e lo memorizza con
l'indirizzo della variabile e la posizione dopo il `FOR`. `NEXT` aggiunge lo step, conta all'indietro e salta alla posizione salvata.
Quindi cambiare la variabile di ciclo o il limite all'interno del ciclo non cambia quante volte viene eseguito. Il corpo viene eseguito sempre
almeno una volta. I cicli annidati salvano un frame di 16 byte nello stack, e un `FOR` che riutilizza una variabile scarta il suo vecchio frame.

## Recupero del testo

`lister.asm` inverte la codifica. `KeywordTextTable` a $CD8B ha tre byte per token: l'indirizzo della
parola chiave e un numero che seleziona come stampare gli operandi. Le espressioni vengono riportate all'ordine
infisso, con parentesi dai byte 9A. I nomi provengono dalla tabella dei simboli tramite
l'offset. Le conversioni non stampano nulla.

Il testo stampato è quindi rigenerato, con spaziatura standard, e non quello che è stato digitato. `EDIT`
elenca in un buffer, permette di modificarlo e lo codifica di nuovo riga per riga.

## Errori durante la digitazione

Se una riga di programma non si codifica, viene comunque memorizzata, come token B1 con il testo originale e un `?`
dove il codificatore si è fermato. Si elenca come `***`:

      120 PRIMT 3      0C 00 78  B1 08 "PRIMT ?3"

      120   *** PRIMT ?3
      SYNTAX ERROR

L'esecuzione di una tale riga dà `ERROR LINE RUN`; modificarla e rimuovere `***` e `?` la corregge.

`IMP` è diverso da tutti gli altri: agisce nel momento in cui viene codificato e può essere digitato solo direttamente.

## Una stranezza da conoscere

Il tipo atteso per un numero semplice è conservato in `requiredType` ($0290). `IF` non lo imposta, quindi
un numero nella condizione viene codificato secondo qualunque cosa sia stata codificata prima. La stessa riga può
quindi essere memorizzata in due modi:

      IF A=1 THEN 10      A8 95 40 02     10 01 80 00 00  00 0A     entered first
                          A8 95 40 02  BF 14 00 00 00 01  00 0A     after a line using integers

Entrambi danno lo stesso risultato, ma il secondo esegue una conversione ogni volta che viene eseguito, e si elencano come
`1.0` e `1`.

## Su nastro

`SAVE` cancella tutte le variabili e poi scrive due blocchi, il programma codificato e la tabella dei simboli. Entrambi sono necessari, poiché
il programma contiene solo offset nella tabella. I file sono di tipo $30 (`0`). Vedi [Hardware.md](Hardware.md) per il formato del nastro.

## Dove guardare nel sorgente

| Parte | File |
|---|---|
| Codificatore delle istruzioni | `bank3/encodestatements.asm` |
| Espressioni, numeri, variabili | `bank3/encodeexpressions.asm` |
| Parole chiave, token, tabella di dispatch | `fixed/keywords.asm` |
| Operatori e funzioni | `fixed/operators.asm` |
| Ciclo principale, memorizzazione delle righe | `fixed/interpreter.asm` |
| Ricerca riga, tabella dei simboli | `fixed/memory.asm` |
| Heap | `bank3/keytables.asm`, `fixed/strings.asm` |
| Valutatore | `bank0/expressions.asm` |
| FOR e NEXT | `bank0/loops.asm` |
| LIST | `bank0/lister.asm` |
