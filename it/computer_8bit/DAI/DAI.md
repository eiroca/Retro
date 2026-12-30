# DAI Personal Computer

## Informazioni tecniche

CPU: Intel 8080 2MHz

Le informazioni hardware dettagliate sono in [Hardware.md](Hardware.md).

## Mappa di memoria

| Indirizzo di memoria | Descrizione |
|----------------|-------------|
| `0000-BFFF` | RAM |
| `C000-DFFF` | ROM (non commutabile) |
| `E000-EFFF` | ROM (4 banchi commutabili) |
| `F000-F7FF` | Estensione ROM (opzionale); la scrittura qui segnala stack overflow |
| `F800-F8FF` | Stack della CPU |
| `F900-FAFF` | di riserva |
| `FB00-FFFF` | dispositivi mappati in memoria |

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

I dettagli dei registri dei dispositivi, degli interrupt e dei tempi sono in [Hardware.md](Hardware.md).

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
| | 1-3 | Selezione e abilitazione paletta (vedi [Hardware.md](Hardware.md)) |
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

## Indice ROM

L'indice ROM del firmware 1.1 è documentato in [Firmware1.1.md](Firmware1.1.md).

## Bus DCE

Il bus DCE è il bus di espansione del DAI, basato internamente su un PIO 8255 mappato a `FE00-FEFF`. Offre la modalità base, per un singolo dispositivo, e la modalità DCE, con porte predefinite per indirizzare le schede sul bus. Vedi [Bus DCE](DCE.md) per le modalità operative, l'uso delle porte, il pinout e il riferimento alla fonte.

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

## Grafica

### Tavolozza dei colori
![Tavolozza](../../../en/computer_8bit/DAI/img/palette.png)

[Indice ROM](Firmware1.1.md)
