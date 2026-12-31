# The DAI BASIC semi-compiler

Source: [DAI BASIC semi-compiler documentation](REFERENCE.md#dai-basic-semi-compiler-documentation)

DAI BASIC never interprets the text you type. Each line is translated once, when it is entered,
into a compact prefix code. The program in memory is that code; the text is discarded. `LIST`
and `EDIT` translate the code back into text. The reference manual (page 1) calls the
system a "quasi-interpreter" that compresses source into a "run-time" code "so that the
Execution Routine has the smallest possible amount of work left to do".

Every byte sequence below was produced by the real ROM code: the rebuilt ROMs were run in a
small 8080 emulator (`emulator/`) and given the line shown. Numbers are hexadecimal where
marked `$` or shown as byte dumps.

## What is done when

| Work | When typed | When run |
|---|---|---|
| Recognise keywords, check syntax | yes | no |
| Check types, insert conversions | yes | no |
| Order operators by priority | yes | no |
| Convert constants to binary | yes | no |
| Find variables by name | yes | no |
| Find the line a `GOTO` names | no | yes, searching from the first line each time |
| Find an array element | no | yes |
| Pair `FOR` with `NEXT` | no | yes |

## Where things are in memory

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

The program and the symbol table sit against each other, so adding a line moves the symbol table up.
This is why variables are referred to by their offset in the table and not by address.

## Format of a program

    length   line number      statement  statement ...
    1 byte   2 bytes, high    each starts with a token, $81-$BE
             byte first

- `length` counts the bytes after itself. A length of 0 ends the program.
- There is no separator between statements. A byte of $80 or more after a statement is another
  token (`:` in the text); a smaller one is the length of the next line.
- A line must fit the 128-byte encode buffer, otherwise `LINE TOO COMPLEX`.

      110 GOTO 10                 05  00 6E  89 00 0A
      100 END                     03  00 64  84

### Direct commands

A line with no number is encoded in the same way but without the length and line number, followed by a
0, and run straight from the encode buffer. One encoder and one execution routine therefore serve both.

## The keyword table

`keywords.asm`, at $CBBF. Each entry is: name length, name, type byte, address of an encoding
routine in bank 3.

- Bits 0-5 of the type byte, plus $80, are the token.
- Bit 7 means the command may be typed directly, bit 6 that it may be in a program. `NEW` is $81
  (direct only), `STOP` $43 (program only), `LIST` $D3 (both).

The comment in the original listing has bits 6 and 7 the wrong way round. The encoder tests with
$80 for a direct command and $40 for a program line, and `33 NEW` is refused with
`COMMAND INVALID`.

Some keywords adjust their token after reading further, so that the execution
routine need not look again:

| Token | Meaning | Token | Meaning |
|---|---|---|---|
| 87 / 88 | `RUN` / `RUN line` | A6 | `IF ... THEN statement` |
| 90 / 91 / 92 | `WAIT port` / `WAIT MEM` / `WAIT TIME` | A7 / A8 | `IF ... GOTO line` / `IF ... THEN line` |
| 93 / 94 / 95 | `LIST` / one line / range | AB / AC | `NEXT` / `NEXT variable` |
| A0 / A1 | `INPUT` / with a prompt | AE / AF | `ON ... GOTO` / `ON ... GOSUB` |
| A4 / A5 | `LET x=` / `x=` | B6 / B7 / B8 | `EDIT` / one line / range |

### All tokens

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

## Expressions

Expressions are stored in prefix order: operator, then left operand, then right operand. No brackets or
priorities are needed at run time. The first byte of each item says what it is:

| First byte | Item | Followed by |
|---|---|---|
| `1.......` | operator | its operand or operands |
| `01......` | variable | 14-bit offset into the symbol table, high byte first, with bit 14 set |
| `001.....` ($20) | function | function number, then its arguments |
| `000.....` | constant | $10 float, $14 integer, $15 hex (4 bytes each); $18 quoted string, $19 unquoted (length, text) |

      10 A%=2+3*4      A5 40 02   A0  14 00 00 00 02  A3  14 00 00 00 03  14 00 00 00 04
                       let A%     +   2               *   3               4

$15 differs from $14 only so that `LIST` can print `#FF` again.

### Numbers

- Integer: 32-bit two's complement, high byte first.
- Float: four bytes. The first holds the sign (bit 7) and a 7-bit two's complement exponent; the other
  three are a fraction from 0.5 up to 1. 1.0 is `01 80 00 00`, 3.0 is `02 C0 00 00`, -14.0 is `84 E0 00 00`.
  This is the format of the AMD 9511 maths chip.

### Operators

An operator byte is `1 tt ooooo`: `tt` is the type of the operands, 00 float, 01 integer,
10 string, 11 logical.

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

`AND` is F8 and `OR` is F9. Brackets do nothing when run; the 9A is kept only so that `LIST` can print
them.

### Types

The encoder knows the type of everything as it goes, from the name of a variable, the function table
or the form of a constant. If the operands differ it inserts a conversion:

      A!=B%+C!     A5 40 02   80   BF 40 1E   40 10        B% converted to float
      B%=3.7       A5 40 2D   9F   10 02 EC CC CD          3.7 converted to int, when run

`IAND`, `IOR`, `IXOR`, `SHL`, `SHR` and `MOD` are always integer and `^` always float. Anything that cannot be converted is
`TYPE MISMATCH` when typed.

An undecorated number such as `1` is encoded as an integer if an integer is expected at that
point, otherwise as the default set by `IMP`. That is why `LIST` shows `A=1` as `A=1.0`.

### How prefix order is produced

`EncodeTerm` in `encodeexpressions.asm` does it in one pass:

1. Encode an operand at the end of the buffer, remembering where it began (`operatorPointer`).
2. Look up the next operator. If its priority is not higher than that of the operator being
   worked on (`previousPriority`), return.
3. Otherwise encode its right operand by calling itself, which takes in any higher priority operators.
4. Work out the types. Move the bytes from the remembered place up by one to make room for a conversion,
   if needed, and then for the operator byte.

The table byte for an operator is `ppp ooooo`, priority then operation:

| Priority | Operators |
|---|---|
| 7 | `^` |
| 6 | `*` `/` `MOD` |
| 5 | `+` `-` |
| 4 | `SHL` `SHR` |
| 3 | `IAND` `IOR` `IXOR` |
| 2 | `=` `<>` `<` `>` `<=` `>=` |
| 1 | `AND` `OR` |

Consequences, each confirmed by encoding it:

- Equal priorities work left to right, including powers: `2^3^2` is (2^3)^2, 64.
- `AND` and `OR` have the same priority, so `A=1 OR B=2 AND C=3` means `(A=1 OR B=2) AND C=3`.
- A sign belongs to the operand after it and is applied first: `-B^2` is (-B)^2. As `^` does not accept a
  negative base, with B=3 it stops with `NUMBER OUT OF RANGE`. Write `-(B^2)`.

## Variables: the symbol table

An entry is made the first time a name is seen while encoding:

| Field | Size | Contents |
|---|---|---|
| Type and length | 1 | bits 4-5 type (0 float, 1 int, 2 string), bit 6 array, bits 0-3 length of name |
| Name | 1-14 | without `!` `%` `$`; later characters are ignored |
| Type and size | 1 | same type bits, low bits are the size of the value: 4 or 2 |
| Value | 4 or 2 | number, or pointer (low byte first) to the string or array, 0 if none |

      11 41 14 00 00 00 0E       A% = 14
      01 42 04 02 E0 00 00       B  = 3.5
      21 41 22 F1 02             A$ at $02F1
      41 51 42 F8 02             Q(), at $02F8

A reference in the code is the offset from the start of the table to the second type byte:
`40 02` is A% above, `40 09` is B.

`A!`, `A%`, `A$` and `A()` are four different variables. A name may not begin with a keyword, so
`LETTER` and `IFX` are syntax errors, nor be the same as a function; `ABSX` and `TOTAL` are allowed.

Entries are never removed one by one. Mistyped lines leave theirs behind: entering `120 PRIMT 3` adds a
variable called `PRIMT`. `RUN` sets values to 0 but keeps the entries.

## Strings and arrays: the heap

Each heap block begins with a two-byte length, high byte first, with bit 15 set if it is free.

      00 04  41 42 43 44                 string "ABCD"
      00 53  02 03 04  (80 bytes)        DIM Q(3,4): 2 dimensions, limits 3 and 4, 4x5 values

A string pointer points at the *low* byte of the block length, which doubles as the string's own
length byte. This also limits strings to 255 characters. An array pointer points at the number of
dimensions. Element (i,j) is number i\*(limit2+1)+j, four bytes each, or two for a string pointer.

A request takes the first free block large enough, joining neighbouring free blocks as it looks. Blocks
in use are never moved, so the heap can be fragmented. If nothing fits the result is
an out of space error; `CLEAR n` sets a larger heap.

## Operands of each statement

`E` is an expression, `V` a variable reference, `n` a two-byte line number.

| Statement | After the token |
|---|---|
| `LET`, assignment | V E |
| `GOTO` `GOSUB` `RUN n` | n |
| `IF ... THEN n`, `IF ... GOTO n` | E n |
| `IF ... THEN statement` | E, length, first statement. Any further ones on the line follow as normal |
| `ON ... GOTO`, `ON ... GOSUB` | E, count, then n for each |
| `FOR` | V, E from, E to, then E step or $FF |
| `NEXT v` | V |
| `PRINT` | count, then for each item: type ($00 $10 $20), E, and `;` (3B), `,` (2C) or $FF at the end |
| `READ` `INPUT` | count, V for each. With a prompt: the string first |
| `DIM` | count, then for each: V, number of dimensions, and for each dimension its type and E |
| array element, in any expression | V, number of subscripts, and for each its type and E |
| `DATA` `REM` | length, text as typed |
| `MODE` | $FF for 0, otherwise 2\*(mode-1), plus 1 for an A mode: `MODE 5A` is 09 |
| `POKE` `OUT` `CURSOR` | E E |
| `DRAW` `FILL` / `DOT` | E E E E E / E E E |
| `COLORT` `COLORG` | E E E E |
| `SOUND` | $FF for `OFF`, or E channel, then $FF for `OFF` or E E E E |
| `NOISE` | $FF for `OFF`, or E E |
| `ENVELOPE` | E, count, then E volume, E time, ... |
| `WAIT` `WAIT MEM` | E E, then E or $FF |
| `WAIT TIME` `CLEAR` `TALK` | E |
| `CALLM` | E, then V or $FF |
| `LOAD` `SAVE` | E (a string), or 19 00 if no name |
| `LIST` `EDIT` | nothing, n, or n n; 0000 for a missing end |

The `GOTO` line number is kept as a number, not an address, so lines can be added freely. It
costs a search from the start of the program on every jump (`FindLine`), so subroutines that are called
often run faster near the beginning.

### Functions

The second byte after $20 is the position in the function name table at $CFE6:

    00 ABS    01 ALOG   02 ASC    03 CHR$   04 CURX   05 CURY   06 EXP    07 FRAC
    08 FRE    09 FREQ   0A GETC   0B HEX$   0C INP    0D INT    0E LEFT$  0F LEN
    10 VARPTR 11 LOG    12 LOGT   13 XMAX   14 YMAX   15 MID$   16 PDL    17 PEEK
    18 PI     19 RIGHT$ 1A RND    1B SCRN   1C SGN    1D SPC    1E SQR    1F STR$
    20 TAB    21 VAL    22 SIN    23 COS    24 TAN    25 ASIN   26 ACOS   27 ATN

Each table entry is: length of name, name, a byte with the type of the result (high four bits) and the
number of arguments (low four), then one byte per argument with its type in the high four bits.
`VARPTR` uses type 3, "a variable", so its argument is encoded as a reference and not evaluated.

## Running

`interpreter.asm` keeps BC pointing at the encoded program throughout.

1. Read a byte. If it is less than $80 it is a line length: 0 means stop, otherwise note the line for
   error messages and skip its number.
2. Otherwise it is a token. Double it to index `StatementTable` at $CF02 and call the routine.
3. The routine reads its own operands through BC and leaves BC at the next statement. Carry set on
   return asks for something special: stop, end, or a program just loaded.
4. Check for BREAK, and repeat.

Expressions are run by `expressions.asm`, which is recursive. The top bits of the first byte select
operator, variable, function or constant, as in the table above. For an operator it evaluates both operands
by calling itself and then jumps through a table of maths routines. One value is kept in the maths
accumulator, and it is pushed only if a deeper operator needs it. Integers and floats share the
routine; the type bits pick the table. Functions go through `FunctionTable`: if bit 15 of the address is set, the
first numeric argument is evaluated before the call.

### FOR and NEXT

`FOR` works out the number of repeats in advance, (to - from) / step, and stores it with the
address of the variable and the position after the `FOR`. `NEXT` adds the step, counts down and jumps to the saved
position. So changing the loop variable or the limit inside the loop does not change how often it runs. The body always runs at
least once. Nested loops save a 16-byte frame on the stack, and a `FOR` that reuses a variable discards its old frame.

## Getting the text back

`lister.asm` reverses the encoding. `KeywordTextTable` at $CD8B has three bytes per token: the address of the
keyword and a number selecting how to print the operands. Expressions are turned back to
infix order, with brackets from the 9A bytes. Names come from the symbol table through the
offset. Conversions print nothing.

The text printed is therefore regenerated, with standard spacing, and not what was typed. `EDIT`
lists into a buffer, lets you change that, and encodes it again line by line.

## Errors while typing

If a program line will not encode, it is still stored, as token B1 with the original text and a `?`
where the encoder stopped. It lists as `***`:

      120 PRIMT 3      0C 00 78  B1 08 "PRIMT ?3"

      120   *** PRIMT ?3
      SYNTAX ERROR

Running such a line gives `ERROR LINE RUN`; editing it and removing the `***` and `?` corrects it.

`IMP` is different from all the rest: it acts at the moment it is encoded and can only be typed directly.

## A quirk worth knowing

The type expected for a plain number is held in `requiredType` ($0290). `IF` does not set it, so
a number in the condition is encoded according to whatever was encoded before it. The same line can
therefore be stored in two ways:

      IF A=1 THEN 10      A8 95 40 02     10 01 80 00 00  00 0A     entered first
                          A8 95 40 02  BF 14 00 00 00 01  00 0A     after a line using integers

Both give the same result, but the second does a conversion every time it runs, and they list as
`1.0` and `1`.

## On tape

`SAVE` clears all variables and then writes two blocks, the encoded program and the symbol table. Both are needed, as
the program contains only offsets into the table. Files are type $30 (`0`). See [Hardware.md](Hardware.md) for the tape format.

## Where to look in the source

| Part | File |
|---|---|
| Statement encoder | `bank3/encodestatements.asm` |
| Expressions, numbers, variables | `bank3/encodeexpressions.asm` |
| Keywords, tokens, dispatch table | `fixed/keywords.asm` |
| Operators and functions | `fixed/operators.asm` |
| Main loop, storing lines | `fixed/interpreter.asm` |
| Line search, symbol table | `fixed/memory.asm` |
| Heap | `bank3/keytables.asm`, `fixed/strings.asm` |
| Evaluator | `bank0/expressions.asm` |
| FOR and NEXT | `bank0/loops.asm` |
| LIST | `bank0/lister.asm` |
