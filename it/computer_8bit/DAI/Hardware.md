# DAI Personal Computer: hardware

Fonte: [Documentazione hardware di sviluppo DAI](REFERENCE.md#documentazione-hardware-di-sviluppo-dai)

## Indice

- [Memoria](#memoria)
- [Dispositivi](#dispositivi)
- [Interrupt](#interrupt)
- [Tastiera](#tastiera)
- [Display](#display)
- [Suono e stereo](#suono-e-stereo)
- [Palette](#palette)
- [Cassetta](#cassetta)
- [Hardware generico](#hardware-generico)
- [Riferimenti](#riferimenti)
- [Confronto con il sito francese](#confronto-con-il-sito-francese)

## Memoria 

**Mappa di memoria**
| Tipo | Indirizzo | Contenuto |
|---|---|---|
| RAM | $0000-$003F | Punti di ingresso di interrupt e RST, impostati dalla ROM |
| RAM | $0040-$02EB | Variabili di sistema, vedi `include/system.inc` nello stesso posto |
| RAM | $02EC-$xxxx | Heap, programma BASIC, tabella dei simboli, libero |
| RAM | $xxxx-$BFFF | Schermo. $B350-$BFFF per il modo testo 0|
| ROM | $C000-$DFFF | ROM fissa |
| ROM | $E000-$EFFF | 4 banchi ROM commutabili: 0, 1, 2 o 3 |
| Dispositivo | $F000-$F7FF | ROM X-bus, per esempio SD-DOS. La scrittura qui segnala *stack overflow* |
| RAM | $F800-$F8FF | RAM statica per lo stack |
| Dispositivo | $F900-$FAFF | Di riserva |
| Dispositivo | $FB00-$FBFF | Dispositivi - chip matematico (AMD 9511) |
| Dispositivo | $FC00-$FCFF | Dispositivi - generatore di suono (8253) |
| Dispositivo | $FD00-$FDFF | Dispositivi - I/O discreti |
| Dispositivo | $FE00-$FEFF | Dispositivi - porta parallela / bus DCE (8255) |
| Dispositivo | $FF00-$FFFF | Dispositivi - TICC |



Ogni dispositivo decodifica solo il byte alto del proprio indirizzo, e alcuni bit bassi. Quindi $FFF3 è lo stesso registro di $FF03, e
$FE3E lo stesso di $FE02. Il firmware usa $FFF0-$FFFD per TICC, dove RM dà $FF00-$FF0D.

### Indirizzi della RAM

Ci sono tre banchi, A, B e C, da 4K o 16K ciascuno.

| Dimensione | B e C | A |
|---|---|---|
| 8K | $0000-$1FFF | |
| 12K | $1000-$2FFF | $0000-$0FFF |
| 32K | $0000-$7FFF | |
| 36K | $1000-$8FFF | $0000-$0FFF |
| 48K | $4000-$BFFF | $0000-$3FFF |

B contiene gli indirizzi pari e C quelli dispari, così la logica video può leggere 16 bit in una volta. A non può essere visualizzato. La
disposizione è impostata da una PROM e da un interruttore. La ROM trova la dimensione provando un byte ogni 4K (`FindTopOfMemory`).

### Indirizzi della ROM

#### Banchi ROM

I bit 7 e 6 sono il banco, 0-3 (`bank0.bin` a `bank3.bin`). Il bit 7 sceglie il chip (banchi 0 e 1, o 2 e 3) e il bit 6 la sua metà inferiore o superiore (SCH).

I bit 6 e 7 di $FD06 scelgono il banco a $E000. La porta non può essere letta in modo utile, quindi una copia è conservata a $0040.

| Banco | Contenuto | Chiamato con |
|---|---|---|
| 0 | Run time del BASIC, funzioni, LIST | chiamate ordinarie; è lo stato di riposo |
| 1 | Matematica, audio | `RST 4`, poi un byte |
| 2 | Schermo, editor | `RST 5`, poi un byte |
| 3 | Encoder, utilità | `RST 1`, poi un byte |

Il byte dopo `RST` è la metà bassa di un indirizzo in $E000-$E0FF, dove ogni banco ha una tabella
di salti. Il gestore commuta il banco, chiama, ricommuta e ritorna oltre il byte. Per `RST 4` viene prima aggiunto il valore a $00D4:
0 per la matematica software, $7B se all'azzeramento è stato trovato un 9511.

#### Moduli del firmware

| Indirizzo di memoria  | Descrizione |
|-----------------|-------------|
| ` C000 -  C6BF` | Utilità matematiche |
| ` C6C0 -  C718` | Commutazione dei banchi |
| ` C719 -  D100` | Gestore BASIC |
| ` D101 -  D194` | Gestore delle stringhe |
| ` D195 -  D23C` | Gestore dell'heap |
| ` D23D -  D8FA` | Gestore I/O |
| ` D8FB -  D9F4` | Gestore degli interrupt |
| ` D9F5 -  DAD3` | Gestore degli errori |
| ` DAD4 -  DDD0` | Routine di stampa |
| ` DDD1 -  DE01` | Routine di servizio di codifica |
| ` DE02 -  DEB4` | Utilità su byte singolo/doppio |
| ` DEB5 - 0ECAA` | Modulo di esecuzione/run-time BASIC |
| `0ECAB - 0EFFF` | Gestore delle liste |
| `1E000 - 1EE6D` | Pacchetto matematico |
| `1EE6E - 1EFFF` | Modulo sonoro |
| `2E000 - 2EBF3` | Pacchetto di pilotaggio dello schermo |
| `2EBF4 - 2EFFF` | Pacchetto dell'editor |
| `3E000 - 3E9FF` | Pacchetto di codifica |
| `3EA00 - 3EFFF` | Pacchetto di utilità |

## Dispositivi

### Chip matematico - AMD 9511 ($FB00)

$FB00 dati, $FB02 comando (scrittura) e stato (lettura). Il chip fa attendere il processore. Caricamenti e
memorizzazioni a 16 bit (`LHLD`, `SHLD`) non funzionano con esso (RM).

### Generatore di suono - Intel 8253 ($FC00)

| Indirizzo | Uso |
|---|---|
| $FC00 | Oscillatore 0. Cronometra anche le palette |
| $FC02 | Oscillatore 1 |
| $FC04 | Oscillatore 2 |
| $FC06 | Controllo |

Scrivere $36, $76 o $B6 in $FC06 per l'oscillatore 0, 1 o 2 (onda quadra, due byte), poi il byte basso e quello alto di
2.000.000 / frequenza al suo indirizzo. Il `FREQ` del BASIC fa la divisione. Intervallo da 31 Hz a 1 MHz. In alcuni punti RM numera gli oscillatori da 1 a 3.

### I/O dispositivi discreti ($FD00)

| Indirizzo di memoria | Modo  | bit | Descrizione |
|----------------|-------|-----|-------------|
| `FD00`         | lettura  |     | POR1 IN |
|                |       |   0 | nessuno |
|                |       |   1 | nessuno |
|                |       |   2 | PIPGE: Segnale di pagina |
|                |       |   3 | PIDTR: Uscita seriale pronta (DTR)|
|                |       |   4 | PIBU1: Pulsante sulla paletta 1 (1 = premuto) |
|                |       |   5 | PIBU2: Pulsante sulla paletta 2 (1 = premuto) |
|                |       |   6 | PIRPI: Dati casuali |
|                |       |   7 | PICAI: Dati di ingresso cassetta |
| `FD01`         | lettura  |     | PDLST: IN  Impulso singolo usato per attivare il circuito del timer della paletta |
| `FD04`         | scrittura |     | POR1:  OUT  |
|                |       | 0-3 | Volume oscillatore canale 0 |
|                |       | 4-7 | Volume oscillatore canale 1 |
| `FD05`         | scrittura |     | POR1:  OUT  |
|                |       | 0-3 | Volume oscillatore canale 2 |
|                |       | 4-7 | Volume generatore di rumore casuale |
| `FD06`         | scrittura |     | POR0:  OUT |
|                |       |   0 | POCAS: Dati di uscita cassetta |
|                |       | 1-3 | Selezione e abilitazione paletta |
|                |       |   4 | POCM1:  Controllo motore cassetta 1 (0 = in moto) |
|                |       |   5 | POCM2:  Controllo motore cassetta 2 (0 = in moto) |
|                |       | 6-7 | Commutazione dei banchi ROM |

Copie delle porte di uscita sono conservate dalla ROM, perché un programma che cambia un bit non deve disturbare gli
altri. Cambiare $FD06 da un programma in RAM senza ripristinare il banco manda in crash il BASIC.

**Selezione della paletta.** RM non concorda con se stesso: il testo dice che tre bit selezionano la paletta, la tabella ne dà due e un'abilitazione. SCH mostra il perché. I bit da 0 a 2 vanno tutti al selettore e il bit 3 è l'abilitazione, ma il bit 0 è anche l'uscita cassetta. La ROM fa lo stesso, scrivendo 0-5 nei bit 0-2 e impostando il bit 3.

**Pulsanti delle palette.** Il bit 4 è la paletta 1 e il bit 5 la paletta 2 (SCH, FM). RM li chiama destra e sinistra.

**Volumi.** SCH etichetta le due metà di $FD04 e $FD05 al contrario. La tabella sopra è quella che usa la ROM
(`bank1/sound.asm`) e che RM riporta.

### $FE00 porta parallela / bus DCE (8255)

$FE00, $FE01, $FE02 sono le porte A, B, C (chiamate 0, 1, 2 sul bus DCE). $FE03 è il controllo.

### $FF00 TICC

| Indirizzo | Modo | Uso |
|---|---|---|
| $FF00 | lettura | Ingresso seriale |
| $FF01 | lettura | Bit 0-6 colonne della tastiera; 7 è IN7 del bus DCE, unito al segnale di blanking di pagina da 20 ms |
| $FF02 | lettura | Quale interrupt è in attesa, come istruzione RST |
| $FF03 | lettura | Stato: 0 errore di frame, 1 overrun, 2 linea di ingresso, 3 byte ricevuto, 4 pronto per inviare, 5 interrupt in attesa, 6 primo bit di dati visto, 7 bit di start visto |
| $FF04 | scrittura | Comando: 0 reset, 1 invia break, 2 interrupt 7 da IN7 (1) o timer 5 (0), 3 abilitazione della conferma |
| $FF05 | scrittura | Baud rate |
| $FF06 | scrittura | Uscita seriale. Solo quando il bit 4 di stato è impostato |
| $FF07 | scrittura | Righe della tastiera |
| $FF08 | scrittura | Maschera degli interrupt |
| $FF09-$FF0D | scrittura | Timer da 1 a 5, in unità di 64 us, fino a 16 ms |

Baud rate: 110, 150, 300, 1200, 2400, 4800, 9600 sono $01, $02, $04, $08, $10, $20, $40 con due bit di stop.
Aggiungere $80 per uno. La ROM imposta $C0, 9600 baud, un bit di stop.

## Interrupt

TICC mette l'istruzione RST sul bus. La ROM copia un salto breve attraverso un indirizzo in RAM per ogni punto di ingresso, così possono essere
reindirizzati.

| RST | Sorgente | Vettore | Uso nel BASIC |
|---|---|---|---|
| 0 | Timer 1 | $0062 | Utilità, tracciamento |
| 1 | Timer 2 | $0064 | Non come interrupt: chiamata al banco 3 |
| 2 | Esterno | $0066 | Stack overflow |
| 3 | Timer 3 | $0068 | Inviluppi sonori, ogni 5,12 ms |
| 4 | Seriale ricevuto | $006A | Non come interrupt: chiamata al banco 1 |
| 5 | Seriale inviato | $006C | Non come interrupt: chiamata al banco 2 |
| 6 | Timer 4 | $006E | Tastiera. Il timer è 16,32 ms, scansionata ogni seconda volta |
| 7 | IN7 | $0070 | Orologio da 20 ms: `WAIT TIME` e il cursore |

**Stack overflow.** L'interrupt esterno è attivato da una **scrittura** in $F000-$F7FF, appena sotto lo stack, e il BASIC
segnala `STACK OVERFLOW`. La lettura non fa nulla, quindi una ROM lì funziona senza alcuna modifica. In SCH, il transistor T1 passa il segnale della
PROM di indirizzi (IC44 pin 9) solo mentre la linea di scrittura del processore è attiva. La RAM a quell'indirizzo richiederebbe una modifica.

Poiché RST 4 e 5 sono usati come chiamate, il BASIC non usa gli interrupt seriali. Esegue polling.

## Tastiera

56 tasti in 8 righe per 7 colonne, scansionati dalla ROM. Scrivere un bit a 1 in $FF07 per una riga e leggere $FF01; un tasto premuto dà un 1 nella sua colonna.

| Riga | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| 0 | 0 | 8 | return | H | P | X | up |
| 1 | 1 | 9 | A | I | Q | Y | down |
| 2 | 2 | : | B | J | R | Z | left |
| 3 | 3 | ; | C | K | S | [ | right |
| 4 | 4 | , | D | L | T | ^ | tab |
| 5 | 5 | - | E | M | U | space | ctrl |
| 6 | 6 | . | F | N | V | rept | break |
| 7 | 7 | / | G | O | W | char del | shift |

Le lettere senza shift sono maiuscole. CTRL è un blocco che le scambia. I codici provengono da tabelle a $E8C5
e $E8FD nel banco 3, tramite un puntatore, così un programma può fornirne di propri.

## Display

Lo schermo è una lista di righe, ciascuna con il proprio modo, letta dalla cima della RAM **verso il basso**. Su una macchina da 48K inizia a
$BFFF.

Ogni riga inizia con una parola di controllo di due byte:

| Byte | Bit | Significato |
|---|---|---|
| Indirizzo alto: modo | 0-3 | Altezza: (n+1) x 2 scansioni |
| | 4-5 | Punti in orizzontale: 0 = 88, 1 = 176, 2 = 352, 3 = 528 |
| | 6-7 | 0 = grafica a 4 colori, 1 = testo a 4 colori, 2 = grafica a 16 colori, 3 = testo a 16 colori |
| Indirizzo basso: colore | 0-3 | Colore |
| | 4-5 | Quale dei quattro registri di colore caricare con esso |
| | 6 | Se 0, *colore unitario*: una parola di dati è ripetuta lungo la riga |
| | 7 | 1 per cambiare il registro |

I dati seguono in coppie di byte, ogni coppia copre otto punti, prima il sinistro.

- **Grafica a 4 colori.** Un bit da ciascun byte forma un numero 0-3 per ogni punto, che sceglie un registro di colore.
- **Grafica a 16 colori.** Il byte di indirizzo basso dà due colori, sfondo nei bit 0-3 e primo piano nei 4-7. Quello alto
  sceglie tra essi per ogni punto. Un nuovo sfondo entra in vigore solo quando il suo primo piano viene usato per la prima volta, quello vecchio
  continua fino ad allora, così i colori possono incontrarsi all'interno di un campo.
- **Testo.** Il byte di indirizzo alto è il carattere. Quello basso seleziona i colori, per colonna di punti nel testo a 4 colori.

I caratteri provengono da una ROM che il processore non può vedere. Sono circa 6 x 9 in una cella di 8 x 16.

### Colori
![Tavolozza](../../../en/computer_8bit/DAI/img/palette.png)

    0 black         4 purple brown    8 grey          12 light blue
    1 dark blue     5 emerald green   9 middle blue   13 light green
    2 purple red    6 khaki brown    10 orange        14 light yellow
    3 red           7 mustard brown  11 pink          15 white

### Modi dello schermo creati dalla ROM

| Modo | Punti | Colori | Byte di RAM, solo grafica | Con quattro righe di testo (A) |
|---|---|---|---|---|
| 0 | 24 righe di 60 caratteri | | 3248 | |
| 1, 2 | 72 x 65 | 16, 4 | 1592 | 2144 |
| 3, 4 | 160 x 130 | 16, 4 | 6012 | 6564 |
| 5, 6 | 336 x 256 | 16, 4 | 23072 | 23624 |

Le dimensioni sono i valori di "primo byte libero" nelle tabelle dei modi della ROM (`bank2/screenvectors.asm`). L'hardware ha 88, 176 e 352 punti; la ROM lascia un margine.

Le righe di testo occupano 134 byte: parola di controllo e 66 caratteri, tre vuoti per lato. Su una macchina da 48K:

    control byte of line n (1-24)   $BFEF - (n-1) * $86
    colour byte of line n           the byte below
    character c (1-66) of a line    control byte - 2*c, and its colour byte below that

L'esempio in RM a pagina 23 moltiplica per il numero di riga dove dovrebbe essere uno in meno; la sua tabella a pagina 26 è corretta.

## Suono e stereo

Tre oscillatori e rumore, ciascuno con un volume a 4 bit, sono sommati per la televisione. Inviluppi, glissando e tremolo sono realizzati dall'interrupt del suono che riscrive i volumi e le frequenze.

Stereo, da SCH:

| Uscita | Contiene |
|---|---|
| Sinistra, pin 2 | Oscillatore 0, con oscillatore 1 e rumore a un livello inferiore |
| Destra, pin 3 | Oscillatore 2, con oscillatore 1 e rumore a un livello inferiore |
| Televisione | Sinistra + destra |

Quindi l'oscillatore 1 e il rumore sono al centro. Questa è la descrizione in RM sezione 4.4; la sezione 5.4 (0+1 a sinistra, 2+3 a destra) non corrisponde
al circuito. Gli oscillatori 0 e 2 si mixano attraverso resistenze da 3,3K, gli altri attraverso 5,6K.

Il bit 6 di $FD00 campiona il rumore ed è usato per i numeri casuali.

## Palette

Ogni paletta ha tre resistenze variabili da 200K e un pulsante. Per leggerne una (`RunPdl`):

1. Scrivere il numero 0-5, con il bit 3 impostato, in $FD06, mantenendo i bit del banco.
2. Impostare l'oscillatore 0 per contare alla rovescia una volta: $30 in $FC06, poi $FFFF in $FC00.
3. Leggere $FD01 per avviare.
4. Bloccare e leggere il conteggio finché non smette di cambiare. La quantità contata è la posizione.

I numeri 0-2 sono i potenziometri 1-3 della paletta 1, e 3-5 i potenziometri 1-3 della paletta 2 (SCH). Ogni potenziometro imposta la lunghezza di un impulso da un
timer 556, e l'oscillatore 0 conta durante l'impulso. Quindi il suono sull'oscillatore 0 è disturbato mentre si legge una paletta.

## Cassetta

Un bit in uscita (bit 0 di $FD06), uno in ingresso (bit 7 di $FD00), due relè. Tutta la temporizzazione è fatta dal processore con
gli interrupt disattivati.

Un bit è due cicli di lunghezza diversa. Un **1** è un ciclo lungo poi uno corto, uno **0** corto poi lungo. Il lettore confronta i due, quindi la velocità del nastro conta poco.

| | Semi-ciclo, conteggio a $02E6-$02EB | Tempo approssimativo |
|---|---|---|
| Leader | $24, $24 | 0,27 ms, tutti uguali |
| Dati, lungo | $3C | 0,45 ms |
| Dati, corto | $24 | 0,27 ms |
| Trailer | $18, poi $24 | 0,18 e 0,27 ms |

I tempi derivano dal conteggio dei cicli del processore, 15 per ogni conteggio. Danno circa 1,4 ms per bit, 700 bit al secondo.

    leader      2024 pairs of equal cycles, about 2 seconds, then one 1 bit
    $55         flag
    type        $30 BASIC program, $31 machine code, $32 array
    name        as a block
    blocks      a BASIC program has two: program, symbol table
    trailer

    block:      length, high byte first;  checksum of those two;  data;  checksum of the data

I byte sono inviati con il bit alto per primo. Un checksum parte da $56. Per ogni byte viene messo in XOR con il byte e
ruotato a sinistra di uno.

Le routine di lettura e scrittura sono chiamate tramite vettori a $02C5, così un altro supporto può sostituire il nastro; vedi [SD-DOS.md](SD-DOS.md).

I file delle registrazioni per gli emulatori sono descritti in [DAI-files.md](DAI-files.md).

**Livello di ingresso.** Vivien avverte di non alimentare l'ingresso cassetta dall'uscita audio di un computer a molto più di 1 volt: sopra circa 2 V
l'amplificatore (IC14) può essere distrutto. Le schede precedenti alla versione 7 necessitano di circa 1 V per funzionare, la versione 7 circa 0,2 V.

## Hardware generico

### Il video e l'8080 condividono la RAM

La PROM del "punto giallo" (IC99, 74S288, foglio 2) la ripartisce. I suoi ingressi sono la fase, un conteggio da 0 a 7 da IC85
(foglio 4), e se l'8080 vuole la RAM. In ogni gruppo di otto fasi, da 4 a 6 sono uguali sia che la voglia sia che no,
e spettano al video. Quelle dell'8080 vanno da 7 a 3 in senso circolare. Quindi l'8080 ha un turno in ogni gruppo, e attende uno o due cicli
per esso. Le ROM, l'I/O e la RAM dello stack non sono condivise, e non attendono.

Quanto attenda, in media, è stato calcolato dalla recensione di *Personal Computer World* di un DAI con BASIC V1.0 (i suoi benchmark,
cronometrati a mano). V1.0 e V1.1 impiegano lo stesso tempo nell'emulatore, al centesimo di secondo:

| | Rivista | Nessuna attesa | 2 cicli per ogni byte di RAM |
|---|---|---|---|
| Benchmark 1, interi | 0,68 s | 0,45 | 0,48 |
| Benchmark 1 | 0,93 | 0,63 | 0,66 |
| Benchmark 2 | 4,78 | 4,28 | 4,55 |
| Benchmark 8, senza il chip matematico | "otto volte" 2,14, 17,1 | 15,8 | |

Qualunque sia la durata, quelle della rivista sono circa un quarto di secondo più lunghe, che è la mano sul cronometro. Senza quello,
il benchmark 2 è giusto con 2 cicli. Questa è una stima, non una misurazione: il DAI della rivista aveva un chip matematico, che
fa alcune delle somme del benchmark 2. Il BASIC usa la RAM una volta ogni 36 cicli, quindi gira il 5% o 6% più lentamente. Un programma in RAM attende per ciascuno dei propri byte, quindi
può essere più lento di un terzo.

Un nastro reale conferma che la ROM non attende: nella registrazione descritta nella *Restauration Columbo* di Vivien i suoi bit sono lunghi da 58 a 73 campioni a 44,1kHz, 67 in media,
e contando i cicli della ROM a 2MHz si ottiene 67,4.

### All'accensione

Il processore parte da 0 ma l'hardware gli fa leggere da $C000: dopo un reset, due porte invert le due linee di indirizzo
più alte finché il processore stesso non produce per la prima volta un indirizzo da $8000 in su (SCH). La ROM poi imposta lo stack e gli interrupt, cerca il chip matematico, trova
la cima della RAM, imposta lo schermo, mostra il banner e prova il bus DCE per qualcosa da cui avviarsi. Attende un tasto. Se il primo
tasto proviene dall'ingresso RS232, quello diventa il dispositivo di ingresso.

### Connettori

Numerazione delle prese DIN a 6 pin da 240 gradi, guardando dentro la presa sul computer, e significato di ogni pin (RM):

| Pin | Cassetta | Paletta | Stereo |
|---|---|---|---|
| 1 | Uscita per registratore | +5V | |
| 2 | Motore | Pot 3 | Sinistra |
| 3 | Motore | Pot 2 | Destra |
| 4 | non usato | Pulsante | |
| 5 | Ingresso da registratore | Pot 1 | |
| 6 (centro) | Massa | Massa | Massa |

**RS232**, D femmina a 25 vie: 1 massa, 2 dati in uscita, 3 dati in ingresso, 4 ingresso pronto (alto = pronto; aperto = pronto), 5, 6 e 8 +12V attraverso 220 ohm, 7 massa. È
cablato come un terminale, quindi 2 e 3 possono richiedere incrocio. Dalla revisione 7 della scheda, i pin 23 e 24 portano i contatti del motore della cassetta 1 (SCH).

**Bus DCE**: vedi [DCE.md](DCE.md) per il pinout del connettore e le avvertenze sulle discrepanze tra il pinout scansionato e il connettore a 31 pin dello schema.

L'uscita televisiva è sul canale UHF 36.

# Riferimenti
Compilato dalle seguenti fonti, segnalate dove è importante:

- **RM**: il manuale di riferimento (PCRM.pdf), sezioni da 1 a 5.
- **FM**: la mappa di memoria del Manuale del firmware.
- **ROM**: ciò che fa il firmware V1.1, dal suo sorgente in `documents/reference/rom-source/`.
- **SCH**: gli schemi Indata, revisione 7.1 (1982), e il contenuto delle PROM di indirizzi, entrambi dal sito DAI di Bruno Vivien, elencati
  alla fine.

Niente qui è stato misurato su una macchina. Dove le fonti non concordano, lo si dice.

## Confronto con il sito francese

Confrontato con [Sito DAI di Bruno Vivien](REFERENCE.md#sito-dai-di-bruno-vivien).

| Argomento | Pagina | Risultato |
|---|---|---|
| Processore, dimensioni della memoria, RAM dello stack | `introduction.html`, `reparation.htm` | Concorda |
| Commutazione dei banchi ROM | `doctechnique/Selection_ROMS.html` | Concorda su $FD06. La sua riga finale nomina RST 1, 2 e 3; la ROM usa 1, 4 e 5 |
| Dispositivi su pagine intere, $F8 a $FF | `doctechnique/DecodageAdresse.html` | Concorda |
| $C000, $E000 e intervalli di RAM | PROM IC44, IC46 | Concorda |
| Indirizzi del testo sullo schermo | `Adresses_Octets_Controle_Couleur.pdf` | Concorda, confrontate le righe da 1 a 7 |
| Bit del nastro, checksum, vettori a $02C5 | `formatcassette.htm`, `AudioCassetteInterface/` | Concorda. Trailer aggiunto qui |
| Stack overflow | `TAC/StackOverflow.png`, foglio 1 dello schema | **Era sbagliato qui**: solo le scritture lo causano |
| Stereo, palette, avvio | Fogli 1, 5, 7, 8 dello schema | Domande aperte ora risolte |
| Pin del bus DCE | Foglio 1 dello schema | Differisce, vedi Connettori |

Non confrontato: il manuale di servizio, che è una scansione senza testo.
