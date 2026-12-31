# Le semi-compilator BASIC DAI

Fonte: [Documentation del semi-compilator BASIC DAI](REFERENCE.md#documentation-del-semi-compilator-basic-dai)

DAI BASIC non interpreta unquam le texto que on scribe. Cata linea es traducite un vice, quando illo es entrate,
in un compacte codice de prefixo. Le programma in memoria es iste codice; le texto es discartate. `LIST`
e `EDIT` traduce le codice retro in texto. Le manual de referentia (pagina 1) appella le
systema un "quasi-interprete" que comprime le fonte in un codice "run-time" "de sorta que le
Execution Routine ha le minime quantitate possibile de labor remanente a facer".

Cata sequentia de bytes infra esseva producite per le ver codice ROM: le ROM reconstruite esseva executate in un
parve emulator 8080 (`emulator/`) e recipeva le linea monstrate. Numeros es hexadecimal ubi
marcate con `$` o monstrate como dumps de bytes.

## Que es facite quando

| Labor | Quando scribite | Quando executate |
|---|---|---|
| Recogniser parolas clave, verificar syntaxe | si | no |
| Verificar typos, inserer conversion | si | no |
| Ordinar operatores per prioritate | si | no |
| Converter constantes a binari | si | no |
| Cercar variabiles per nomine | si | no |
| Cercar le linea que un `GOTO` nomina | no | si, cercante ab le prime linea cata vice |
| Cercar un elemento de array | no | si |
| Appar `FOR` con `NEXT` | no | si |

## Ubi le cosas es in memoria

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

Le programma e le tabula de symbolos es adjacente le un al altere, dunque adder un linea move le tabula de symbolos a alto.
Ecce proque le variabiles es referite per lor offset in le tabula e non per adresse.

## Formato de un programma

    length   line number      statement  statement ...
    1 byte   2 bytes, high    each starts with a token, $81-$BE
             byte first

- `length` conta le bytes post se mesme. Un longitude de 0 termina le programma.
- Non ha separator inter statementos. Un byte de $80 o plus post un statemento es un altere
  token (`:` in le texto); un plus parve es le longitude del proxime linea.
- Un linea debe caber in le buffer de codification de 128 bytes, alteremente `LINE TOO COMPLEX`.

      110 GOTO 10                 05  00 6E  89 00 0A
      100 END                     03  00 64  84

### Commandos directe

Un linea sin numero es codificate in le mesme maniera ma sin le longitude e le numero de linea, sequite per un
0, e es executate directemente ab le buffer de codification. Assi un sol codificator e un sol rutina de execution servi ambes.

## Le tabula de parolas clave

`keywords.asm`, a $CBBF. Cata entrata es: longitude del nomine, nomine, byte de typo, adresse de un rutina de codification
in banca 3.

- Le bits 0-5 del byte de typo, plus $80, es le token.
- Le bit 7 significa que le commando pote esser scribite directemente, le bit 6 que illo pote esser in un programma. `NEW` es $81
  (solo directe), `STOP` $43 (solo programma), `LIST` $D3 (ambes).

Le commento in le lista original habe le bits 6 e 7 invertite. Le codificator testa con
$80 pro un commando directe e $40 pro un linea de programma, e `33 NEW` es refusate con
`COMMAND INVALID`.

Alcun parolas clave adjusta lor token post leger plus, de sorta que le rutina de execution
non debe reguardar de novo:

| Token | Signification | Token | Signification |
|---|---|---|---|
| 87 / 88 | `RUN` / `RUN line` | A6 | `IF ... THEN statement` |
| 90 / 91 / 92 | `WAIT port` / `WAIT MEM` / `WAIT TIME` | A7 / A8 | `IF ... GOTO line` / `IF ... THEN line` |
| 93 / 94 / 95 | `LIST` / one line / range | AB / AC | `NEXT` / `NEXT variable` |
| A0 / A1 | `INPUT` / with a prompt | AE / AF | `ON ... GOTO` / `ON ... GOSUB` |
| A4 / A5 | `LET x=` / `x=` | B6 / B7 / B8 | `EDIT` / one line / range |

### Omne tokens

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

## Expressiones

Expressiones es immagazinate in ordine de prefixo: operator, pois operando sinistre, pois operando dextre. Non es necessari parentheses o
prioritates in execution. Le prime byte de cata item dice que illo es:

| Prime byte | Item | Sequite per |
|---|---|---|
| `1.......` | operator | su operando o operandos |
| `01......` | variabile | offset de 14 bits in le tabula de symbolos, byte alte primo, con bit 14 ponite |
| `001.....` ($20) | function | numero de function, pois su argumentos |
| `000.....` | constante | $10 float, $14 integer, $15 hex (4 bytes cata); $18 stringa quotate, $19 non quotate (longitude, texto) |

      10 A%=2+3*4      A5 40 02   A0  14 00 00 00 02  A3  14 00 00 00 03  14 00 00 00 04
                       let A%     +   2               *   3               4

$15 differe de $14 solmente de sorta que `LIST` pote imprimer `#FF` de novo.

### Numeros

- Integer: complemento a duo de 32 bits, byte alte primo.
- Float: quatro bytes. Le prime contine le signo (bit 7) e un exponente in complemento a duo de 7 bits; le altere
  tres es un fraction de 0.5 usque a 1. 1.0 es `01 80 00 00`, 3.0 es `02 C0 00 00`, -14.0 es `84 E0 00 00`.
  Isto es le formato del chip mathematic AMD 9511.

### Operatores

Un byte de operator es `1 tt ooooo`: `tt` es le typo del operandos, 00 float, 01 integer,
10 string, 11 logic.

| | Float | Int | String | | Float | Int | String |
|---|---|---|---|---|---|---|---|
| `+` | 80 | A0 | C0 | `>=` | 90 | B0 | D0 |
| `-` | 81 | A1 | | `>` | 91 | B1 | D1 |
| `/` | 82 | A2 | | `<>` | 92 | B2 | D2 |
| `*` | 83 | A3 | | `<=` | 93 | B3 | D3 |
| `^` | 84 | | | `<` | 94 | B4 | D4 |
| `IAND` | | A9 | | `=` | 95 | B5 | D5 |
| `IOR` | | AA | | brackets | 9A | 9A | 9A |
| `IXOR` | | AC | | unary `+` | 9C | BC | |
| `SHL` | | AD | | unary `-` | 9D | BD | |
| `SHR` | | AE | | `INOT` | | BE | |
| `MOD` | | AF | | convert to the other | 9F to int | BF to float | |

`AND` es F8 e `OR` es F9. Le parentheses non face nihil quando executate; le 9A es retenite solmente de sorta que `LIST` pote imprimer
los.

### Typos

Le codificator cognosce le typo de omne cosa durante que illo procede, ab le nomine de un variabile, le tabula de functiones
o le forma de un constante. Si le operandos differe, illo inserta un conversion:

      A!=B%+C!     A5 40 02   80   BF 40 1E   40 10        B% converted to float
      B%=3.7       A5 40 2D   9F   10 02 EC CC CD          3.7 converted to int, when run

`IAND`, `IOR`, `IXOR`, `SHL`, `SHR` e `MOD` es sempre integer e `^` sempre float. Qualcunque cosa que non pote esser convertite es
`TYPE MISMATCH` quando scribite.

Un numero sin decoration como `1` es codificate como un integer si un integer es expectate a iste
puncto, alteremente como le predefinition ponite per `IMP`. Ecce proque `LIST` monstra `A=1` como `A=1.0`.

### Como le ordine de prefixo es producite

`EncodeTerm` in `encodeexpressions.asm` face isto in un sol passada:

1. Codificar un operando al fin del buffer, recordante ubi illo comenciava (`operatorPointer`).
2. Cercar le proxime operator. Si su prioritate non es plus alte que illo del operator super le qual on
   labora (`previousPriority`), retornar.
3. Alteremente codificar su operando dextre per appellar se mesme, lo que prende qualcunque operatores de prioritate plus alte.
4. Calcular le typos. Mover le bytes ab le loco recordate a alto per un pro facer spatio pro un conversion,
   si necessari, e pois pro le byte de operator.

Le byte de tabula pro un operator es `ppp ooooo`, prioritate pois operation:

| Prioritate | Operatores |
|---|---|
| 7 | `^` |
| 6 | `*` `/` `MOD` |
| 5 | `+` `-` |
| 4 | `SHL` `SHR` |
| 3 | `IAND` `IOR` `IXOR` |
| 2 | `=` `<>` `<` `>` `<=` `>=` |
| 1 | `AND` `OR` |

Consequentias, cata un confirmate per codificar lo:

- Prioritates equal labora de sinistra a dextra, includente potentias: `2^3^2` es (2^3)^2, 64.
- `AND` e `OR` ha le mesme prioritate, dunque `A=1 OR B=2 AND C=3` significa `(A=1 OR B=2) AND C=3`.
- Un signo pertine al operando post illo e es applicate primero: `-B^2` es (-B)^2. Como `^` non accepta un
  base negative, con B=3 illo stoppa con `NUMBER OUT OF RANGE`. Scriber `-(B^2)`.

## Variabiles: le tabula de symbolos

Un entrata es facite le prime vice que un nomine es vidite durante le codification:

| Campo | Dimension | Contento |
|---|---|---|
| Typo e longitude | 1 | bits 4-5 typo (0 float, 1 int, 2 string), bit 6 array, bits 0-3 longitude del nomine |
| Nomine | 1-14 | sin `!` `%` `$`; characteres posterior es ignorate |
| Typo e dimension | 1 | mesme bits de typo, bits basse es le dimension del valor: 4 o 2 |
| Valor | 4 o 2 | numero, o puntator (byte basse primo) al stringa o array, 0 si nulle |

      11 41 14 00 00 00 0E       A% = 14
      01 42 04 02 E0 00 00       B  = 3.5
      21 41 22 F1 02             A$ at $02F1
      41 51 42 F8 02             Q(), at $02F8

Un referentia in le codice es le offset ab le initio del tabula al secunde byte de typo:
`40 02` es A% supra, `40 09` es B.

`A!`, `A%`, `A$` e `A()` es quatro variabiles differente. Un nomine non pote comenciar con un parola clave, dunque
`LETTER` e `IFX` es errores de syntaxe, ni esser le mesme como un function; `ABSX` e `TOTAL` es permittite.

Entratas non es unquam removite un per un. Lineas mal scribite lassa le sues detra: entrar `120 PRIMT 3` adde un
variabile appellate `PRIMT`. `RUN` pone valores a 0 ma conserva le entratas.

## Stringas e arrays: le heap

Cata blocco de heap comencia con un longitude de duo bytes, byte alte primo, con bit 15 ponite si illo es libere.

      00 04  41 42 43 44                 string "ABCD"
      00 53  02 03 04  (80 bytes)        DIM Q(3,4): 2 dimensions, limits 3 and 4, 4x5 values

Un puntator de stringa puncta al byte *basse* del longitude del blocco, que tamben servi como le byte de longitude proprie del stringa.
Isto tamben limita stringas a 255 characteres. Un puntator de array puncta al numero de
dimensiones. Elemento (i,j) es numero i\*(limit2+1)+j, quatro bytes cata, o duo pro un puntator de stringa.

Un requesta prende le prime blocco libere satis grande, jungente bloccos libere vicin durante que illo cerca. Bloccos
in uso non es unquam movite, dunque le heap pote esser fragmentate. Si nihil cabe, le resultato es
un error de spatio exhaurite; `CLEAR n` pone un heap plus grande.

## Operandos de cata statemento

`E` es un expression, `V` un referentia de variabile, `n` un numero de linea de duo bytes.

| Statemento | Post le token |
|---|---|
| `LET`, assignation | V E |
| `GOTO` `GOSUB` `RUN n` | n |
| `IF ... THEN n`, `IF ... GOTO n` | E n |
| `IF ... THEN statement` | E, longitude, prime statemento. Qualcunque altere in le linea seque como normal |
| `ON ... GOTO`, `ON ... GOSUB` | E, conto, pois n pro cata un |
| `FOR` | V, E ab, E a, pois E passo o $FF |
| `NEXT v` | V |
| `PRINT` | conto, pois pro cata item: typo ($00 $10 $20), E, e `;` (3B), `,` (2C) o $FF al fin |
| `READ` `INPUT` | conto, V pro cata un. Con un prompt: le stringa primero |
| `DIM` | conto, pois pro cata un: V, numero de dimensiones, e pro cata dimension su typo e E |
| elemento de array, in qualcunque expression | V, numero de subscriptos, e pro cata un su typo e E |
| `DATA` `REM` | longitude, texto como scribite |
| `MODE` | $FF pro 0, alteremente 2\*(mode-1), plus 1 pro un modo A: `MODE 5A` es 09 |
| `POKE` `OUT` `CURSOR` | E E |
| `DRAW` `FILL` / `DOT` | E E E E E / E E E |
| `COLORT` `COLORG` | E E E E |
| `SOUND` | $FF pro `OFF`, o E canal, pois $FF pro `OFF` o E E E E |
| `NOISE` | $FF pro `OFF`, o E E |
| `ENVELOPE` | E, conto, pois E volumine, E tempore, ... |
| `WAIT` `WAIT MEM` | E E, pois E o $FF |
| `WAIT TIME` `CLEAR` `TALK` | E |
| `CALLM` | E, pois V o $FF |
| `LOAD` `SAVE` | E (un stringa), o 19 00 si nulle nomine |
| `LIST` `EDIT` | nihil, n, o n n; 0000 pro un fin mancante |

Le numero de linea de `GOTO` es retenite como un numero, non como un adresse, dunque lineas pote esser addite liberemente. Isto
costa un cerca ab le initio del programma a cata salto (`FindLine`), dunque subrutinas que es appellite
frequentemente curre plus rapido proxime al initio.

### Functiones

Le secunde byte post $20 es le position in le tabula de nomines de functiones a $CFE6:

    00 ABS    01 ALOG   02 ASC    03 CHR$   04 CURX   05 CURY   06 EXP    07 FRAC
    08 FRE    09 FREQ   0A GETC   0B HEX$   0C INP    0D INT    0E LEFT$  0F LEN
    10 VARPTR 11 LOG    12 LOGT   13 XMAX   14 YMAX   15 MID$   16 PDL    17 PEEK
    18 PI     19 RIGHT$ 1A RND    1B SCRN   1C SGN    1D SPC    1E SQR    1F STR$
    20 TAB    21 VAL    22 SIN    23 COS    24 TAN    25 ASIN   26 ACOS   27 ATN

Cata entrata de tabula es: longitude del nomine, nomine, un byte con le typo del resultato (quatro bits alte) e le
numero de argumentos (quatro basse), pois un byte per argumento con su typo in le quatro bits alte.
`VARPTR` usa typo 3, "un variabile", dunque su argumento es codificate como un referentia e non es evaluate.

## Execution

`interpreter.asm` mantene BC punctante al programma codificate durante toto.

1. Leger un byte. Si illo es minus que $80 illo es un longitude de linea: 0 significa stop, alteremente notar le linea pro
   messages de error e saltar su numero.
2. Alteremente illo es un token. Duplar lo pro indexar `StatementTable` a $CF02 e appellar le rutina.
3. Le rutina lege su proprie operandos per BC e lassa BC al proxime statemento. Carry ponite al
   retorno demanda qualcosa de special: stop, fin, o un programma justo cargate.
4. Verificar BREAK, e repeter.

Expressiones es executate per `expressions.asm`, que es recursive. Le bits de alto del prime byte selige
operator, variabile, function o constante, como in le tabula supra. Pro un operator illo evalua ambes operandos
per appellar se mesme e pois salta per un tabula de rutinas mathematic. Un valor es tenute in le
accumulator mathematic, e illo es pultiate solmente si un operator plus profunde lo require. Integers e floats participa le
routine; le bits de typo selige le tabula. Functiones va per `FunctionTable`: si bit 15 del adresse es ponite, le
prime argumento numeric es evaluate ante le appello.

### FOR e NEXT

`FOR` calcula le numero de repetitiones in avante, (to - from) / step, e lo immagazina con le
adresse del variabile e le position post le `FOR`. `NEXT` adde le passo, conta retro e salta al position
immagazinate. Assi cambiar le variabile de loop o le limite intra le loop non cambia quante vices illo curre. Le corpore curre sempre al
minus un vice. Loops annidate immagazina un frame de 16 bytes sur le stack, e un `FOR` que reusa un variabile discarta su frame vetere.

## Recuperar le texto

`lister.asm` reversa le codification. `KeywordTextTable` a $CD8B ha tres bytes per token: le adresse del
parola clave e un numero que selige como imprimer le operandos. Expressiones es retornate a
ordine infixe, con parentheses ab le bytes 9A. Nomines veni del tabula de symbolos per le
offset. Conversion non imprime nihil.

Le texto imprimite es dunque regenerate, con spatios standard, e non lo que esseva scribite. `EDIT`
lista in un buffer, permitte te cambiar illo, e lo codifica de novo linea per linea.

## Errores durante le inscription

Si un linea de programma non vole codificar, illo es tamen immagazinate, como token B1 con le texto original e un `?`
ubi le codificator stoppava. Illo lista como `***`:

      120 PRIMT 3      0C 00 78  B1 08 "PRIMT ?3"

      120   *** PRIMT ?3
      SYNTAX ERROR

Executar tal linea da `ERROR LINE RUN`; editar lo e remover le `***` e `?` lo corrige.

`IMP` es differente de tote le alteres: illo age al momento que illo es codificate e pote esser scribite solmente directemente.

## Un curiositate que vale cognoscer

Le typo expectate pro un numero simple es tenite in `requiredType` ($0290). `IF` non lo pone, dunque
un numero in le condition es codificate secundo qualcunque cosa que esseva codificate ante illo. Le mesme linea pote
ergo esser immagazinate in duo manieras:

      IF A=1 THEN 10      A8 95 40 02     10 01 80 00 00  00 0A     entered first
                          A8 95 40 02  BF 14 00 00 00 01  00 0A     after a line using integers

Ambes da le mesme resultato, ma le secunde face un conversion cata vice que illo curre, e illos lista como
`1.0` e `1`.

## Sur cassetta

`SAVE` rade tote le variabiles e pois scribe duo bloccos, le programma codificate e le tabula de symbolos. Ambes es necessari, pois
le programma contine solmente offsets in le tabula. Files es typo $30 (`0`). Vide [Hardware.md](Hardware.md) pro le formato de cassetta.

## Ubi cercar in le fonte

| Parte | File |
|---|---|
| Codificator de statementos | `bank3/encodestatements.asm` |
| Expressiones, numeros, variabiles | `bank3/encodeexpressions.asm` |
| Parolas clave, tokens, tabula de dispatch | `fixed/keywords.asm` |
| Operatores e functiones | `fixed/operators.asm` |
| Loop principal, immagazinar lineas | `fixed/interpreter.asm` |
| Cerca de lineas, tabula de symbolos | `fixed/memory.asm` |
| Heap | `bank3/keytables.asm`, `fixed/strings.asm` |
| Evaluator | `bank0/expressions.asm` |
| FOR e NEXT | `bank0/loops.asm` |
| LIST | `bank0/lister.asm` |
