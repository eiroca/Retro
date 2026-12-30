# DAI Personal Computer

## Informazioni tecniche

Fonte: [Documentazione hardware di sviluppo DAI](REFERENCE.md#documentazione-hardware-di-sviluppo-dai)

| | |
|---|---|
| Processore | 8080A a 2 MHz |
| RAM | 8K, 12K, 32K, 36K o 48K dinamica, più 256 byte statici per lo stack |
| ROM | 24K: 8K fissa, 16K in quattro banchi commutati da 4K |
| Matematica | Zoccolo per un AMD 9511, opzionale |
| Display | Logica propria, legge la RAM principale. PAL, SECAM, NTSC o monitor tramite modulo a innesto. 16 colori |
| Audio | Intel 8253, tre oscillatori; generatore di rumore; quattro controlli di volume; stereo |
| Timer, interrupt, seriale, tastiera | Un solo chip, chiamato TICC (TMS 5501) |
| Porta parallela | Intel 8255, portata all'esterno come bus DCE |
| Altro | Due interfacce a cassetta con controllo motore, due palette con tre controlli ciascuna |

Tutto l'input e l'output è mappato in memoria; le porte IN e OUT dell'8080 non sono usate per nulla all'interno della macchina.

### Diagramma a blocchi

    +--------+    +---------+    +-------------+    +---------+ 16 bits +---------+
    | 8080A  |--->| address |--->| RAM address |--->|   RAM   |-------->| video   |--> TV
    |        |    | routing |    | multiplexer |<-+ |  A B C  |         | and     |
    +--------+    +---------+    +-------------+  | +---------+         | chars   |
        |           |     |                       +---------------------|         |
        |        24K ROM  I/O select              video addresses       +---------+
        |                 |
    ====+=================+============== 8-bit data bus ========================
          |        |         |         |          |          |          |
        TICC     9511     cassettes  keyboard  paddles   8253+noise    8255
        RS232    socket    1 and 2   via TICC            sound        DCE bus



Le informazioni hardware dettagliate sono in [Hardware.md](Hardware.md).

## Mappa di memoria

Le informazioni hardware dettagliate sono in [Hardware.md](Hardware.md#memoria).

| Tipo | Indirizzo di memoria | Descrizione |
|---|---|---|
| RAM | `0000-02EB` | Riservata DAI |
| RAM | `02EC-xxxx` | RAM libera |
| RAM | `xxxx-BFFF` | memoria video (modo 0) B350-BFFF |
| RAM | `C000-EFFF` | ROM  |
| ROM | `F000-F7FF` | Estensione ROM |
| RAM | `F800-F8FF` | Stack della CPU |
| Dispositivo | `F900-FFFF` | dispositivi mappati in memoria |

### Indice ROM
L'indice ROM del firmware 1.1 è documentato in [Firmware1.1.md](Firmware1.1.md).

## Dispositivi
I registri dei dispositivi, gli interrupt e i dettagli di temporizzazione sono in [Hardware.md](Hardware.md).

### I/O mappate in memoria
| Indirizzo di memoria | Descrizione |
|----------------|-------------|
| `F900-FAFF` | di riserva |
| `FB00-FBFF` | chip matematico AMD9511 (opzionale) |
| `FC00-FCFF` | temporizzatore di intervallo programmabile 8253 |
| `FD00-FDFF` | dispositivi discreti |
| `FE00-FEFF` | 8255 PIO (bus DCE) |
| `FF00-FFFF` | timer + controller di interrupt 5501 (TICC) |

### Bus DCE
Il bus DCE è il bus di espansione del DAI, basato internamente su un PIO 8255 mappato a `FE00-FEFF`. Offre la modalità base, per un singolo dispositivo, e la modalità DCE, con porte predefinite per indirizzare le schede sul bus. Vedi [Bus DCE](DCE.md) per le modalità operative, l'uso delle porte, il pinout e il riferimento alla fonte.

### ROM KEN-DOS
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

## Opzioni di archiviazione
Il DAI conosceva diversi sistemi di archiviazione file oltre al nastro audio. Ecco un elenco con un'indicazione dei tempi di accesso:

| Tipo di archiviazione | tempo di archiviazione 10kByte | forma del comando |
| --- | --- | --- |
| Cassetta | ~160s | SAVE"filename" |
| MDCR | ~43s | CALLM#F000:REM com. |
| KEN DOS | \<3s | CALLM#F000:REM com. |
| DAI Floppy | ~13s | POKE :?"com.": POKE |
| VC-1541 | ~27s | comandi BASIC reali |
| DAI-star | ? | comandi BASIC reali |

Il DAI-star non era solo un sistema a floppy disk, ma un sistema CP/M completo, con la funzionalità aggiuntiva di agire come file server DAI.

Fonte: DAInamic 26 & 30 (1985)  
Riferimento: [Pagina DAI di Electrickery](REFERENCE.md#pagina-dai-di-electrickery)

SD-DOS sostituisce il registratore a cassetta con una scheda SD collegata al bus DCE; vedi [SD-DOS.md](SD-DOS.md).

## Software

- [Semicompiler.md](Semicompiler.md) descrive il semi-compilatore BASIC DAI e il formato codificato dei programmi.
- [DAI-files.md](DAI-files.md) descrive i file di programma DAI e i nastri compositi.

## Documentazione

La documentazione fornita con il DAI è elencata in [REFERENCE.md](REFERENCE.md#documentazione-dai).
