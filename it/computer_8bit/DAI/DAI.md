# DAI Personal Computer

## Informazioni tecniche

CPU: Intel 8080 2MHz

## Mappa di memoria

| Indirizzo di memoria | Descrizione |
|----------------|-------------|
| `0000-BFFF` | RAM |
| `C000-DFFF` | ROM (non commutabile) |
| `E000-EFFF` | ROM (4 banchi commutabili) |
| `F000-F7FF` | Estensione ROM (opzionale) |
| `F800-F8FF` | Stack della CPU |
| `F900-FFFF` | I/O |

### MODULI DEL FIRMWARE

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

### RAM

| Indirizzo di memoria | Descrizione |
|----------------|-------------|
| `0000-02EB` | Heap di sistema DAI |
| `02EC-B350` | RAM libera (modo 0) |
| `B350-BFFF` | memoria video (modo 0) |

### I/O mappate in memoria

#### Area I/O

| Indirizzo di memoria | Descrizione |
|----------------|-------------|
| `F900-FAFF` | di riserva |
| `FB00-FBFF` | chip matematico AMD9511 (opzionale) |
| `FC00-FCFF` | temporizzatore di intervallo programmabile 8253 |
| `FD00-FDFF` | dispositivi discreti |
| `FE00-FEFF` | 8255 PIO (bus DCE) |
| `FF00-FFFF` | timer + controller di interrupt 5501 |

#### Dispositivi discreti

| Indirizzo di memoria | bit | Descrizione |
|------------|-----|-------------|
| `FD00` | | POR1 IN |
| | 0 | nessuno |
| | 1 | nessuno |
| | 2 | PIPGE: Segnale di pagina |
| | 3 | PIDTR: Pronto per l'uscita seriale|
| | 4 | PIBU1: Pulsante sulla paletta 1 (1 = chiuso) |
| | 5 | PIBU2: Pulsante sulla paletta 2 (1 = chiuso) |
| | 6| PIRPI: Dati casuali |
| | 7 | PICAI: Dati di ingresso cassetta |
| `FD01` | | PDLST:  IN  Impulso singolo usato per attivare il circuito del timer della paletta |
| `FD04` | | POR1:   OUT  |
| | 0-3 | Volume oscillatore canale 0 |
| | 4-7 | Volume oscillatore canale 1 |
| `FD05` | | POR1:   OUT  |
| | 0-3 | Volume oscillatore canale 2 |
| | 4-7 | Volume generatore di rumore casuale |
| `FD06` | | POR0:   OUT |
| | 0 | POCAS: Dati di uscita cassetta |
| | 1 | PDLMSK: Selezione paletta |
| | 2 | PDPNA:  Abilitazione paletta |
| | 3 | PIDTR: Pronto per l'uscita seriale|
| | 4 | POCM1:  Controllo motore cassetta 1 (0 = in moto) |
| | 5 | POCM2:  Controllo motore cassetta 2 (0 = in moto)) |
| | 6-7 | Commutazione dei banchi ROM |

#### ROM KEN-DOS

| Indirizzo di memoria | Descrizione |
|----------------|-------------|
| `F000-F8FF` | ROM KEN-DOS |
| `F900-FAFF` | Indirizzo di selezione heap/banco KEN-DOS |
| `AD50` | Inizio di FAM (modo 0) di KEN-DOS |
| `AF50` | Inizio della directory (modo 0) di KEN-DOS |
| `F000` | Puntatore alla routine di inizializzazione che abilita l'uso dei comandi KEN-DOS nei programmi Basic |
| `FA50` | Inizio della routine di commutazione dei banchi di KEN-DOS |
| `01B0` | Buffer per il byte di selezione unità |
| `0296` | Vettore inswitch; 0 = RS232, 2 = puntatore a op #02E0 |
| `0297-0298` | Puntatore alla tabella dei comandi KEN-DOS |
| `02C5-02EB` | Puntatore per disco e/o cassetta. Non modificare questi indirizzi! |
| `F98C-F98D` | Su questo indirizzo viene scritto "10" durante l'avvio. Secondo byte per il tempo di accensione del motore dopo la fine dell'accesso al disco. Viene usato insieme a `#F9BC` come buffer di conteggio alla rovescia. |
| `FAFE-FAFF` | Puntatori di offset per riallocare i 1,5 Kbyte necessari al sistema KEN-DOS come buffer per FAM e directory |

## Indice ROM ROM_Index

Indice ROM compilato da Colin Hards - DAInamic 18 (ottobre 1983)

__BANK 0: da #C000 a #EFFF__

| Indirizzo di memoria | Descrizione |
|----------------|-------------|
| `C000` | Punti di ingresso |
| `C035` | Inizializzazione del pacchetto |
| `C04B` | Carica (00D0/1) sullo stack e continua su questo indirizzo |
| `C05E` | Continua su (00D2/3) |
| `C06C` | Continua su (00D6/7) |
| `C073` | Continua su (00D2/3) |
| `C079` | Confronto in virgola mobile |
| `C0AC` | Confronto tra interi |
| `C0BB` | Incrementa il numero intero in memoria |
| `C0D5` | Decrementa il numero intero in memoria |
| `C0F3` | Incrementa il numero in virgola mobile in memoria |
| `C1FB` | Decrementa il numero in virgola mobile in memoria |
| `C21E` | Salva FPAC sullo stack |
| `C234` | Recupera FPAC dallo stack |
| `C249` | Inserisci un numero in virgola mobile in FPAC |
| `C361` | Converti un numero in virgola mobile per l'output |
| `C486` | Rende presentabile il numero FPT o INT |
| `C51A` | Sposta 11 byte una locazione di memoria più in alto |
| `C531` | Sposta i byte una locazione di memoria più in basso |
| `C573` | Inserisci un numero intero in FPAC |
| `C5B2` | Converti un numero intero per l'output |
| `C614` | Inserisci un numero esadecimale in IAC |
| `C653` | Converti IAC in esadecimale per l'output |
| `C6C0` | Riavvio matematico (RST 4) |
| `C6CF` | Commutazione dei banchi ROM |
| `C6F2` | Passa al banco ROM |
| `C6FD` | Riavvio dello schermo (RST 5) |
| `C70E` | Utilità/codifica (RST 1) |
| `C719` | Reset |
| `C7A8` | Dati della schermata di inizializzazione |
| `C7E0` | Parametri di inizializzazione |
| `C7FB` | Verifica dell'indirizzo RAM più alto |
| `C80C` | Parti da zero |
| `C918` | Codifica quando è indicato il numero di riga |
| `C957` | Errore durante la codifica di una riga memorizzata |
| `C9D1` | Inizializza i buffer del programma |
| `CA01` | Routine di gestione della memoria |
| `CA25` | Routine di arresto di emergenza (modi grafici) |
| `CA34` | Trova l'istruzione stringa BASIC nella tabella |
| `CB23` | HEAP vuoto |
| `CB9E` | Carica 0 in 4 locazioni di memoria consecutive |
| `CBBF` | Stringhe - comandi BASIC |
| `CD64` | basiccmd TALK |
| `CD8B` | Puntatori alle stringhe dei comandi BASIC |
| `CE70` | Stampa ',' |
| `CE75` | Stampa una stringa tra spazi |
| `CEB5` | Cambia la MODALITÀ dello schermo |
| `CEC6` | Imposta la dimensione dell'HEAP al valore predefinito |
| `CECF` | Stampa DAI PERSONAL COMPUTER a risoluzione media |
| `CEE4` | Seleziona il banco ROM 0, stampa un messaggio |
| `CEF9` | Stampa 'COMPUTER' sotto 'DAI PERSONAL' |
| `CF02` | Puntatori alle routine dei comandi BASIC |
| `CF86` | Stringhe degli operatori aritmetici e logici |
| `D101` | Reset del puntatore 0000H |
| `D106` | Aggiungi dati di stringa dopo la fine dell'altra stringa |
| `D121` | Confronta due stringhe |
| `D16D` | Trasferimento dei dati di stringa |
| `D195` | Organizza i buffer del programma |
| `D1DB` | Scansione della tastiera: controlla sorgente e ingresso |
| `D236` | Imposta il MSB del byte |
| `D23D` | basiccmd SAVE |
| `D270` | basiccmd LOAD |
| `D2A8` | Errore di caricamento |
| `D2B8` | Apri file su nastro |
| `D2C3` | basiccmd CHECK |
| `D2F1` | Scrivi blocco su nastro |
| `D30F` | Scrivi byte, aggiorna checksum |
| `D316` | Scrivi lunghezza del blocco, aggiorna checksum |
| `D325` | Avvia la lettura del file |
| `D340` | Leggi blocco |
| `D384` | Leggi byte, calcola checksum |
| `D38D` | Leggi lunghezza del nome |
| `D3A2` | Leggi e controlla nome del programma e tipo di file |
| `D3F4` | Leggi intestazione del file |
| `D40C` | Scrivi leader del file |
| `D422` | Scrivi coda (trailer) del file |
| `D42E` | Avvia i motori del registratore a cassetta |
| `D445` | Ferma i motori del registratore a cassetta |
| `D453` | Leggi bit |
| `D480` | Leggi leader |
| `D4D4` | Leggi byte |
| `D4ED` | Scrivi leader |
| `D509` | Scrivi byte |
| `D524` | Scrivi bit |
| `D53C` | Scrivi ciclo |
| `D550` | Scrivi bit di coda |
| `D560` | Inizializza i puntatori della tastiera |
| `D578` | Servizio di interrupt della tastiera (RST 6) |
| `D59A` | Scansiona la tastiera, memorizza il risultato |
| `D606` | Break |
| `D620` | Completamento della scansione della tastiera |
| `D632` | Ottieni il valore ASCII del tasto premuto |
| `D63F` | Ottieni il codice ASCII del tasto e memorizzalo |
| `D642` | Controlla se l'output va a RS232 |
| `D668` | Scrivi 2 blocchi + coda su nastro |
| `D68D` | Gestione del cursore |
| `D695` | Stampa carattere |
| `D69C` | Scansione della tastiera: controlla se il buffer ASCII è pieno |
| `D6A5` | Scansione della tastiera: controlla se ci sono nuovi ingressi |
| `D6BB` | Scansione della tastiera |
| `D6DA` | Attendi la barra spaziatrice |
| `D71A` | Ferma il caricamento dei programmi |
| `D720` | Avvia la scrittura del leader del file |
| `D72D` | Inizializza il generatore SOUND, GIC, avvia l'HEAP, trasferisci i dati CASSETTE |
| `D750` | Controlla il puntatore di break |
| `D755` | Interrupt SOUND (RST 3) |
| `D783` | Errore durante ropen |
| `D78A` | Controlla se LOAD durante l'esecuzione del programma |
| `D790` | Controlla lo spazio RAM libero |
| `D795` | Trasferisci i vettori CASSETTE |
| `D7A4` | Vettori di commutazione DISC/CASSETTE |
| `D7D8` | Scrivi blocco + coda su nastro |
| `D7DE` | Errore durante ropen |
| `D7EB` | Scrivi byte all'indirizzo di posizione del CURSOR e aggiorna la posizione del CURSOR |
| `D7F8` | SAVE: scrivi lunghezza del nome |
| `D7FF` | Inizializza il caricamento da nastro |
| `D81D` | basiccmd SAVEA |
| `D85E` | basiccmd LOADA |
| `D879` | Ingresso dal buffer di modifica |
| `D8A6` | Avvia il generatore SOUND |
| `D8C8` | Uscita verso il bus DCE |
| `D8E0` | Ingresso dal bus DCE |
| `D8FB` | Inizializza il sistema di interrupt |
| `D949` | Configura l'area dei vettori di interrupt |
| `D96B` | Routine del vettore di interrupt |
| `D973` | Aggiorna la maschera di interrupt TICC |
| `D9A9` | Interrupt di clock (RST 7) |
| `D9CD` | Ritorno generale dall'interrupt |
| `D9DB` | Abilita l'interrupt di clock |
| `D9E2` | Interrupt di stack (RST 2) |
| `D9F5` | Gestione degli errori |
| `DA0B` | Puntatori ai messaggi di errore |
| `DA3D` | Errore durante l'esecuzione del programma/degli ingressi |
| `DA50` | Stampa messaggio di errore |
| `DA64` | Errore quando non si esegue un programma |
| `DA75` | Stampa il numero di riga in cui si è verificato l'errore |
| `DA94` | Puntatori ai messaggi di errore |
| `DAD4` | Stampa messaggio |
| `DB32` | Stampa stringa |
| `DB44` | Stampa messaggio in forma di stringa |
| `DB6F` | Stringhe per i messaggi di corrispondenza |
| `DD1A` | Scansiona la tastiera e stampa i caratteri |
| `DD55` | Ottieni la coordinata X della posizione del CURSOR |
| `DD60` | Routine di output |
| `DD94` | Uscita verso RS232 |
| `DDB4` | Ingresso da RS232 |
| `DDBA` | Errore di trama RS232 |
| `DDD1` | Ottieni il carattere dalla riga, ignorando TAB + SPAZIO |
| `DDE0` | Ottieni il carattere dalla riga |
| `DE02` | Controlla se è un carattere maiuscolo |
| `DE09` | Controlla se il carattere è un numero o maiuscolo |
| `DE14` | Confronta (HL) e (DE) |
| `DE1A` | Calcola la lunghezza del blocco |
| `DE26` | Complemento a due dei dati a 16 bit |
| `DE30` | Calcola l'indirizzo di offset |
| `DE39` | Calcola l'indirizzo dopo la stringa |
| `DE41` | Routine di ritardo |
| `DE4F` | Trasferimento di blocco di dati |
| `DE7C` | Carica il banco con dati identici |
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
| `E13C` | Salva su soft break ?? |
| `E167` | Ripristina i puntatori per continuare |
| `E18F` | basiccmd DATA - REM |
| `E197` | basiccmd LIST |
| `E1AA` | basiccmd LIST |
| `E1B6` | basiccmd LIST |
| `E1F5` | Esegui il comando di modifica |
| `E253` | Modifica elenco |
| `E25C` | Modifica elenco |
| `E265` | Inizializza il buffer EDIT |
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
| `E8EE` | Tabella dei salti alle routine degli operatori INT/FPT |
| `E9D9` | Routine di calcolo dell'indirizzo di inizio |
| `E9F0` | Puntatori alle routine di indirizzo di inizio |
| `EB51` | Calcola lo spazio RAM libero |
| `EBC1` | Operazione paletta (?) |
| `ECCC` | Stampa istruzione dal token |
| `ECF8` | Puntatori alle routine di indirizzo di inizio |
| `EE8D` | Imposta la direzione di ingresso |
| `EFED` | Stampa stringa |
| `EFF5` | Stampa carattere |


__BANK 1: da #E000 a #EFFF__

| Indirizzo di memoria | Descrizione |
|----------------|-------------|
| `E000` | Punti di ingresso |
| `E0FE` | Moltiplicazione FPT |
| `E108` | Divisione FPT |
| `E126` | Memorizza i registri ABCD in RAM 00D5-00D8 |
| `E133` | Ripristina i registri ABCD dalla RAM 00D5-00D8 |
| `E16D` | Addizione tra interi |
| `E18D` | Sottrazione tra interi |
| `E1AC` | Moltiplicazione tra interi |
| `E22B` | Divisione tra interi |
| `E3CF` | Memorizza i registri BCDE in RAM 00D5-00D8 |
| `E855` | Potenza FPT |
| `EDAA` | Addizione FPT |
| `EDB4` | Sottrazione FPT |


__BANK 2: da #E000 a #EFFF__

| Indirizzo di memoria | Descrizione |
|----------------|-------------|
| `E000` | Punti di ingresso |
| `E030` | Parametri dello schermo MODALITÀ 0 |
| `E045` | Parametri dello schermo MODALITÀ 1/1A |
| `E05A` | Parametri dello schermo MODALITÀ 2/2A |
| `E06F` | Parametri dello schermo MODALITÀ 3/3A |
| `E084` | Parametri dello schermo MODALITÀ 4/4A |
| `E099` | Parametri dello schermo MODALITÀ 5/5A |
| `E0AE` | Parametri dello schermo MODALITÀ 4/6A |
| `E0C3` | Inizializza lo schermo |
| `E102` | Emette un carattere |
| `E13D` | Emette ritorno a capo |
| `E159` | Emette salto pagina |
| `E166` | Emette backspace |
| `E1A9` | Quando viene raggiunta la fine della riga |
| `E1CB` | Scorrimento |
| `E1FD` | Inizializza l'area dei caratteri dello schermo |
| `E21C` | Passa alla MODALITÀ a caratteri |
| `E237` | Imposta i colori del testo |
| `E254` | Imposta i parametri dei colori |
| `E267` | Carica i colori nell'area di intestazione/coda |
| `E279` | Imposta la posizione del cursore |
| `E2CC` | Richiedi posizione del cursore e dimensione dello schermo a caratteri |
| `E316` | Imposta la modalità del cursore |
| `E330` | Aggiorna i puntatori del cursore |
| `E344` | Cursore lampeggiante  |
| `E36B` | Carica la locazione dello schermo indicata dal cursore |
| `E38B` | Ottieni il carattere dalla riga |
| `E3D9` | Cambia MODALITÀ |
| `E407` | Configura l'area RAM dello schermo |
| `E545` | Carica i puntatori con i parametri dello schermo |
| `E59A` | Tabelle degli indirizzi di inizio dei parametri dello schermo |
| `E5A6` | Inizializza la routine di gestione della memoria |
| `E5FC` | Inizializza l'intestazione |
| `E687` | Posiziona il cursore all'inizio della riga |
| `E6A4` | Imposta i colori grafici |
| `E6F2` | (HL) = (HL) - (DE) |
| `E6FB` | Confronta DE - HL |
| `E701` | Aggiungi l'offset all'indirizzo |
| `E706` | Complemento a due dei dati a 16 bit |
| `E710` | Disegna un PUNTO sullo schermo |
| `E71B` | Disegna una linea sullo schermo |
| `E818` | Riempi un'area rettangolare dello schermo |
| `E884` | Richiedi colore del punto e dimensione dello schermo grafico |
| `EB46` | Calcola il numero di byte sulle righe estese |
| `EBF4` | Inizializza l'editor |
| `EC1E` | Esegui modifica |
| `EC4B` | Finestra su |
| `ECB3` | Finestra giù |
| `ECF8` | Finestra a destra |
| `ED50` | Finestra a sinistra |
| `ED88` | Cursore su |
| `EDAB` | Cursore giù |
| `EDD2` | Cursore a sinistra |
| `EDF6` | Cursore a destra |
| `EF4B` | Inserisci un carattere nel buffer |
| `EFCC` | Elimina un carattere dal buffer |


__BANK 3: da #E000 a #EFFF__

| Indirizzo di memoria | Descrizione |
|----------------|-------------|
| `E000` | Punti di ingresso |
| `E018` | Aggiorna il puntatore di ingresso |
| `E024` | Codifica gli ingressi senza numero di riga |
| `E04F` | Controlla se il carattere dopo basiccmd è ':' o ritorno a capo |
| `E09A` | Ottieni l'indirizzo dell'istruzione di codifica e vai lì |
| `E2E6` | Ottieni il carattere dalla riga, controlla se è un carattere maiuscolo |
| `E2F1` | Stringhe dei tipi di variabile |
| `E81F` | Imposta D in base al contenuto di A |
| `E859` | Controlla il terminatore dell'istruzione |
| `E8C5` | Tabella ASCII maiuscole |
| `E8FD` | Tabella ASCII minuscole |
| `E935` | Ottieni gli ingressi da tastiera o RS232 |
| `E93F` | Carica nel buffer il valore ASCII del tasto premuto |
| `EA00` | Avvia UTILITY |
| `EA0D` | Inizializza UTILITY |
| `EA62` | Errore |
| `EA74` | Ingresso da BASIC |
| `EA7D` | Parametri di inizializzazione  |
| `EA8E` | Tabella con i comandi UTILITY |
| `EAB3` | D - Visualizzazione  |
| `EADB` | Gestisci gli ingressi dopo un comando UT  |
| `EB15` | Converti il carattere ASCII in valore esadecimale  |
| `EB26` | L - Esamina |
| `EB41` | Imposta le finestre di ispezione, avvia l'ispezione  |
| `EB56` | Controllo Go/Look del ritorno a capo |
| `EB5D` | Riavvio 0 (RST 0) |
| `EC45` | Confronta DE con HL |
| `EC63` | Ripristina i registri della CPU |
| `EC7C` | Calcola DE - HL |
| `EC83` | M - Sposta |
| `ECBA` | Z - Reset |
| `ED01` | Stampa spazio |
| `ED06` | Scansiona la tastiera, stampa il carattere |

## Grafica

### Tavolozza dei colori
![Tavolozza](../../../en/computer_8bit/DAI/img/palette.png)

[Indice ROM](ROM_Index.md)
