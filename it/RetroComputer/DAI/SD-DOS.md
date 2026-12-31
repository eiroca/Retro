# SD-DOS: come funziona e come si collega al DAI

Fonte: [Documentazione DAI SD-DOS](REFERENCE.md#documentazione-dai-sd-dos)

SD-DOS, di Pierre Durant (2019-2020), sostituisce il registratore a cassetta con una scheda SD. Il sorgente della ROM
è `documents/reference/sddos/sddos.asm`; `make` lì costruisce `sddos.bin` e lo confronta con l'immagine pubblicata
della versione 1.0. Il manuale e il programma Arduino descrivono la versione 1.5; il progetto non pubblica sorgenti ROM
per quella versione, quindi tutto ciò che segue sulla 1.5 viene da quei due.

## Le due metà

| Parte | Dove | Compito |
|---|---|---|
| ROM, 2K | Zoccolo X-bus, $F000-$F7FF | Aggiunge comandi al BASIC, sostituisce le routine del nastro |
| Arduino Mega con lettore di schede | Porta DCE, cavo a 34 vie, pin 1 su pin 1 | Conserva il file system, risponde alla ROM |

Il DAI non sa nulla del formato della scheda. Invia un ordine, un nome e dei byte; l'Arduino fa il resto.

## Come entra nel BASIC

Il BASIC V1.1 ha tre caratteristiche che rendono possibile tutto ciò senza modificarne le ROM.

**Vettori in RAM.** Nastro e ingresso caratteri passano attraverso salti a $02C5-$02E2. `SelectSdCard` copia una
nuova tabella sopra di essi:

| Vettore | Ora va a |
|---|---|
| Scrittura: apri, blocco, chiudi | `SdWriteOpen`, `SdWriteBlock`, `SdWriteClose` |
| Lettura: apri, blocco, chiudi | `SdReadOpen`, `SdReadBlock`, `SdReadClose` |
| Verifica blocco | `SdCheckBlock` |
| Ingresso dispositivo (`DINC`, $02E0) | `InputHook` |

`SAVE`, `LOAD`, `SAVEA`, `LOADA` e il `R` e il `W` dell'utilità funzionano quindi senza saperlo. `TAP` rimette
i vettori propri del firmware ma conserva `InputHook`, così `SDC` funziona ancora.

**Un hook sulla digitazione.** `Initialise` imposta il bit 1 di `inputSwitch` ($0296), così ogni tasto viene prelevato attraverso
`InputHook`. Questi lascia passare il vecchio ingresso (tastiera, o RS232 a $02E3) e guarda
solo il RETURN quando il BASIC è in attesa di un comando. Poi cerca nelle proprie tabelle di comandi. Se la riga
è un comando SD-DOS viene eseguito, e il BASIC vede una riga vuota. In caso contrario, il BASIC vede il RETURN come al solito.

**La ricerca nella tabella propria del firmware.** I comandi sono nello stesso formato delle parole chiave del BASIC e vengono trovati
con lo stesso `FindKeyword`. $0297 punta alla tabella, e ogni tabella termina con l'indirizzo della successiva, o 0.
Un altro programma può aggiungere comandi collegando una tabella.

### Da un programma

Un comando SD-DOS in un programma va dopo `REM`, poiché il BASIC altrimenti non lo codificherebbe. Chiamare
$F003 (`RunRemCommand`) gli fa guardare l'istruzione successiva: se è un token REM ($A9), il suo testo viene eseguito come
comando. Se non viene trovato, il risultato è un errore di sintassi.

### Punti di ingresso

| Indirizzo | Nome | Uso |
|---|---|---|
| $F000 | `Initialise` | Avvia SD-DOS: `CALLM 61440` |
| $F003 | `RunRemCommand` | Esegue il comando nel successivo `REM` |
| $F006 | `OnErrorEnable` | Continua in un punto scelto dopo un errore |
| $F009 | `OnErrorDisable` | Di nuovo errori normali |
| $F00C | `SelectSdCard` | Come il comando `SDC` |
| $F00F | `SelectTape` | Come il comando `TAP` |
| $F012 | `CommandCls` | Cancella lo schermo |

### RAM usata

| Indirizzo | Uso |
|---|---|
| $01B0 | Colonna in cui inizia il parametro. È dentro il buffer di codifica del BASIC |
| $0297 | Indirizzo della prima tabella di comandi |
| $0299 | Puntatore allo stack mentre un comando è in esecuzione |
| $02C5-$02E5 | Vettori, e il vettore di ingresso salvato |

## Avvio automatico

All'azzeramento il firmware chiama `DceInitialise` ($EF90, banco 3), che cerca qualcosa da cui avviarsi
sulla porta DCE. Era destinato a un controller di floppy disk:

1. Il DAI imposta la porta in modo $98, mette 1 sulla porta B, alza C3 e C0, poi attende un po' C5.
2. Se arriva C5, legge byte dalla porta A a partire da $F800. Alza C2 per chiedere un byte, attende
   C7, legge, abbassa C2, e attende che C7 scenda. C5 che scende significa che quello era l'ultimo.
3. Poi salta a $F800.

Il programma Arduino versione 1.5 risponde con quattro byte, `CD 00 F0 C9`: `call $F000`, `ret`.
Questo avvia la ROM. Per questo l'Arduino deve essere alimentato e in attesa prima che il DAI venga azzerato. In caso contrario,
`CALLM 61440` fa lo stesso lavoro.

## La conversazione

La ROM imposta l'8255 a $FE00-$FE03 in modo $8A:

| Porta | Direzione | Uso |
|---|---|---|
| A, $FE00 | verso l'Arduino | byte di dati |
| B, $FE01 | verso il DAI | byte di dati |
| C, $FE02, bit 0-3 | verso l'Arduino | ordine |
| C, $FE02, bit 4-7 | verso il DAI | risposta |

| Ordine | Significato | Ordine | Significato |
|---|---|---|---|
| 1 | `DIR`; poi, "byte inviato" o "byte ricevuto" | 6 | `COPY` |
| 2 | `DELETE` | 7 | `RENAME` |
| 3 | `SAVE` | 9 | `ABOUTDOS` |
| 4 | `LOAD` | 14 | fine del nome, del parametro o del file |
| 5 | `INDXAUTO` | 0 | nessuno |

| Risposta | Significato |
|---|---|
| $10 | pronta; poi, "byte ricevuto" o "byte inviato" |
| $20 | nome o parametro preso; fine di una riga di testo |
| $40 | segue un messaggio; fine della directory |
| $80 | errore durante il caricamento |

### Un byte

    DAI to Arduino                          Arduino to DAI
    DAI      put byte on port A             Arduino  put byte on port B
    DAI      order bit 0 = 1                Arduino  answer $10 on
    Arduino  read it, answer $10 on         DAI      read it, order bit 0 = 1
    DAI      order bit 0 = 0                Arduino  answer $10 off
                                            DAI      order bit 0 = 0

In entrambe le direzioni ciascun lato attende l'altro senza limite di tempo, quindi se l'Arduino si ferma, il DAI
resta bloccato fino all'azzeramento. Gli interrupt sono disattivati durante un trasferimento.

### Salvataggio e caricamento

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

Il nome viene inviato due volte durante il salvataggio: una per scegliere il file, e di nuovo come inizio del
suo contenuto. Il contenuto è esattamente quello che sarebbe andato sul nastro, con le lunghezze e i checksum, a parte
il leader, il byte di flag $55 e il trailer (vedi [Hardware.md](Hardware.md)). Le routine della ROM sono le routine del nastro del firmware con
sostituita la parte che scrive o legge un byte.

Ne seguono due effetti:

- Dopo `RENAME` o `COPY` il nome dentro il file è quello vecchio, ed è quello visualizzato durante il
  caricamento. Per questo la ROM non confronta più i nomi.
- Gli errori sono quelli del nastro, da `LOADING ERROR 0` a `3`.

L'Arduino aggiunge un'estensione dal byte di tipo:

| Tipo | Salvato da | Estensione |
|---|---|---|
| $30 | `SAVE` | .BAS |
| $31 | `W` nell'utilità | .BIN |
| $32 | `SAVEA` | .TAB |

Senza nome, l'Arduino usa `AUTOn`, con conteggi separati per caricamento e salvataggio conservati in
due piccoli file sulla scheda. `INDXAUTO` li mostra o li imposta.

### Altri comandi

`DELETE`, `COPY`, `RENAME` e `INDXAUTO` usano tutti `SendCommand`: ordine, attesa di $10, invio del resto della riga
senza gli spazi, ordine 14, attesa di $20, poi attesa di $40 e stampa della risposta su una riga.
`DIR` e `ABOUTDOS` inviano un ordine e stampano righe finché arriva la risposta $40 con la fine di una riga. `DIR` fa una pausa se
viene premuto un tasto, finché non si preme SPAZIO.

`TESTMEM` scrive e verifica ogni valore in tutta la memoria da $02EC a $BFFF, quindi distrugge il programma, e presume
una macchina da 48K.

## Verifiche effettuate

- `sddos.asm` si assembla nell'immagine pubblicata da 2K, byte per byte.
- Il protocollo sopra è stato letto da quel sorgente e dal programma Arduino 1.5.
- Nulla è stato eseguito su un DAI o su un Arduino.

Fonti: [Repository DAI-SD-DOS](REFERENCE.md#repository-dai-sd-dos), e [Manuale SD-DOS 1.5](REFERENCE.md#manuale-sd-dos-15).
