# MANUALE OPERATIVO DI KEN-DOS 

Copyright by MIPI - 1983

## Indice
1. Installazione
2. Hardware
3. Mappa di memoria
4. Comandi
  

### Installazione
Per far funzionare KEN-DOS è necessario collegare due punti sulla scheda madre principale tramite il filo fornito con il pacchetto di sistema KEN-DOS. 
Il pin 49 del bus X deve essere collegato al pin 8 del bus DCE, instradando così la linea di hold verso il bus DCE.
Questa linea di hold abilita l'handshaking. 
Senza questa modifica sarebbe impossibile far funzionare KEN-DOS in modalità a doppia densità.

#### Alcuni consigli per eseguire il collegamento
Rimuovere tutti i cavi, i connettori, ecc... dal pannello posteriore del PC. 
Rimuovere il contenitore del DAI-PC. Per farlo, estrarre i quattro pin neri sul lato destro e sinistro del contenitore. 
Appoggiare entrambi i pollici sulla tastiera e piegare le dita su entrambi i lati sotto il bordo del contenitore bianco del DAI-PC. 
Tirare delicatamente il contenitore verso l'alto e spingerlo all'indietro. 
Fare attenzione a non danneggiare i ganci del connettore del bus DCE. 
Togliere il fondo del contenitore estraendo i pin neri (nelle versioni più recenti del DAI-PC questi pin sono stati sostituiti da dadi e bulloni di plastica).
Appoggiare con cura la scheda principale con il lato componenti rivolto verso il basso su una superficie morbida. Mettere qualcosa sotto il lato in cui si trova la scheda video per evitare che venga danneggiata. 

#### Saldatura del filo
Esaminare attentamente la figura 1

Prendere il filo fornito con il pacchetto KEN-DOS e spellare 1 mm di isolamento e stagnare la punta. 
Mettere un po' di stagno fresco anche sul pin 49 del bus X e sul pin 8 del bus DCE. 
Saldare con cura un lato del filo sul pin 49 del bus X. 
Tirare il filo ben teso oltre la base del trasformatore di alimentazione fino al pin 8 del bus DCE. Tenere il collegamento il più corto possibile.
Tagliare il filo, lasciando 2 mm di lunghezza extra e spellare 1 mm di isolamento.
Stagnare questo punto e saldarlo con cura al pin 8 del bus DCE. Il collegamento è ora realizado. 
Controllare attentamente che non vi siano cortocircuiti o gocce di stagno eventualmente cadute, ecc... 
Quando si è certi che tutto sia in ordine, rimontare la scheda principale sul fondo del contenitore.
Ora installare la scheda EPROM fornita sul connettore del bus X, con gli zoccoli EPROM rivolti verso la tastiera. Notare che la scheda EPROM viene installata inclinata all'indietro. NON APPLICARE FORZA.
Prestare attenzione che i pin del connettore del bus X siano esattamente allineati con il connettore della scheda EPROM. Controllare anche il lato posteriore. 
Rimettere la parte superiore del contenitore. 
Dopo aver ricollegato i cavi al pannello posteriore, accendere il computer. Se tutto funziona normalmente, probabilmente 
 avete fatto un buon lavoro. (Eseguire alcuni programmi per esserne certi) 
Se il PC non fa nulla o non si comporta come dovrebbe, riaprire il contenitore e controllare di nuovo la presenza di cortocircuiti. Controllare di nuovo di aver saldato il filo sui pin giusti. Se non si trova nulla che non vada, scollegare il filo saldato tra i connettori. Rimuovere anche la scheda EPROM. 
Se il computer continua a non funzionare normalmente, il problema deve essere altrove. Se il PC funziona bene con il filo scollegato, ricollegarlo nel modo corretto e riprovare. Il problema potrebbe essere nella scheda EPROM. 

#### Prova del sistema
Spegnere il computer e collegare l'unità disco al bus DCE sul pannello posteriore del DAI-PC. 
Il connettore del cavo dell'unità disco si inserisce nel connettore del bus DCE in un solo modo. La tacca sul cavo dell'unità disco deve essere rivolta verso l'alto. 
Ora accendere il computer. Lo schermo visualizza il messaggio "KEN-DOS V3.1" oppure è visibile solo il cursore. Potreste anche vedere un messaggio di errore con "BREAK". 
Se vedete una delle cose menzionate prima, potete essere certi che l'auto-start funziona correttamente. 
Spegnere il computer e l'unità disco. Inserire un dischetto vergine nell'unità 0 (l'unità a sinistra). Accendere prima l'unità disco e poi il computer. Sullo schermo appare "KEN-DOS V3.1".
Il sistema KEN-DOS è ora pronto per la prova. 

Con il sistema ancora acceso e un dischetto nell'unità 0, inserire "INIT0" e premere il tasto return. Dopo qualche istante appare il messaggio "TRACKS" sullo schermo. Ora inserire "40" oppure "80" a seconda delle unità installate e premere return. Il sistema visualizza la DATA corrente che in questo caso sarà '000080'. È possibile inserire la data corretta premendo la barra spaziatrice e digitando la data corrente 'DDMMYY' oppure semplicemente premendo 'RETURN', nel qual caso non verrà inserted alcuna data. 
Quindi inserire "FORMAT" e premere di nuovo return. 
Se tutto va bene, sullo schermo apparirà uno "0" ogni secondo circa. Se dopo un'attesa piuttosto lunga appare un "5", qualcosa non va nel sistema. Se dovesse capitare, consultare la sezione "TROUBLE-SHOOTING". 
Se avete installato unità a 40 tracce, appariranno 40 "0" sullo schermo.
Con unità a 80 tracce, verranno visualizzate due righe di 40 zeri ciascuna. 
Quando il comando FORMAT è terminato, il cursore riapparirà. 
Inserire "DIR0" e premere return. Sullo schermo verranno visualizzate le informazioni riguardanti il dischetto presente nell'unità 0. 
Quando si preme la barra spaziatrice si sentirà lo scatto dell'unità e il led rosso sul frontale si accenderà. 
Premere return e poi inserire "TEST0". Se sullo schermo non appare alcun messaggio di errore, l'unità 0 funziona bene. 
Se avete installato unità a doppia faccia o più di un'unità a faccia singola, dovrete ripetere tutti i passaggi della prova. 
Quando si emette un comando, habrá bisogno di sostituire lo "0" con il numero dell'unità che si desidera provare. Consultare la sezione 'DRIVE-INIT' nella parte hardware di questo manuale per vedere come KEN-DOS numera le unità. 

Dopo aver completato tutte le prove, il sistema è pronto. 

### Hardware
L'hardware del sistema KEN-DOS è composto da due parti: 
1. Scheda EPROM con il software di sistema in EPROM 
2. Unità disco con scheda controller, alimentatore, contenitore e unità (opzionale)

#### Scheda EPROM
Sulla scheda c'è posto per un massimo di 96 Kbyte di EPROM suddivisi su 6 EPROM. 
La EPROM più piccola è la 2716 (2 Kb), la più grande è la 27128 (16 Kb). 
Se viene installata quest'ultima, un ponticello deve essere tagliato, mentre un altro deve essere collegato (vedere fig. 2/3). 
La scheda EPROM è normalmente configurata per accettare tutti i tipi di EPROM tranne la 27128. 
Le EPROM sulla scheda sono collocate nell'area di memoria #F000-#F7FF.
KEN-DOS usa inoltre un heap all'indirizzo #F900-#FAFF.
All'accensione le routine di commutazione dei banchi vengono scritte in quest'area di memoria. Si consiglia di non usare quest'area di memoria. 
Se lo si fa, si corre il rischio che il sistema si "blocchi", il che causerà certamente la perdita di tutti i dati in memoria. 
I banchi di memoria vengono commutati all'indirizzo #F900. Per poter passare a un altro banco di memoria è necessario scrivere uno zero nella locazione #0296. Se non lo si fa e si tenta di commutare i banchi, il sistema si blocca. Questo problema può essere evitato accendendo il computer senza accendere l'unità disco. 
Il sistema operativo risiede nelle EPROM 1, 2 e 3. In realtà la EPROM 3 è riservata a un BIOS CP/M che sarà disponibile a breve. 
Gli altri zoccoli sono a disposizione dell'utente. È quindi possibile mettere software usati frequentemente nelle EPROM, che può poi essere indirizzato tramite il comando "BANK". In questo modo è possibile, ad es., caricare ed eseguire DNA entro 1 secondo! I programmi Basic possono essere messi anche nelle EPROM, ma occupano relativamente molta memoria. 

Gli zoccoli EPROM sono numerati come segue:
- EPROM 1 inizia con 00
- EPROM 2 inizia con 01
- EPROM 4 inizia con 03
- EPROM 5 inizia con 04
- EPROM 6 inizia con 05

Lo zoccolo più a destra è il n. 1 e quello più a sinistra è il n. 6 (fig. 2). 
I numeri di banco aumentano di "8" ogni 256 byte. La EPROM n. 1 inizia con 00 (banco 1). 
Il secondo banco è 00 + 8 = 08 ecc...

Se si desidera leggere dal banco 4, che si trova nella EPROM 1, è necessario scrivere uno "0" nella locazione di memoria #0296. Poi scrivere #18 nella locazione di memoria #F900 (03+8+8+8=27 o #18).
Per tornare a KEN-DOS, scrivere "0" in #F900 e "2" in #0296.
Sulle schede EPROM rev. 2.0 è possibile usare lo zoccolo 6 per un dispositivo di lettura/scrittura. Tra gli zoccoli 5 e 6 si trovano due piccoli punti vicini, a uno dei quali è instradato il segnale R/W. Collegando questi due punti e tagliando una pista sul lato posteriore della scheda (vedere fig. 1, 2 W e X), è possibile collocare una RAM statica 6116 nello zoccolo 6. 
È quindi possibile leggere e scrivere all'indirizzo #F700-#F7FF.
Per abilitare un'operazione di scrittura, è necessario prima emettere un comando assembler "DI" (disabilita interrupt). 
Se non lo si fa, si verificherà uno stack-overflow. 

È prevista sulla scheda EPROM la possibilità per gli utenti di installare un beep da tastiera. Questo darà un feedback acustico 
quando un tasto è stato accettato dal computer. 
Una nota applicativa che descrive completamente questa funzione seguirà a breve.

#### L'unità disco
L'unità disco alloggia la scheda controller. Tutti i segnali di controllo tra computer e unità disco e tutto il trasferimento dei dati è gestito da questo dispositivo VLSI.
Il controller usato dal sistema KEN-DOS è in grado di trasferire dati tra dischetto e memoria principale a una velocità di 250 Kbit al secondo, usando la tecnica MFM. I dati vengono controllati per errori CRC. 
Il controller può gestire un massimo di 4 unità a doppia faccia. 
Il sistema operativo KEN-DOS considera le unità a doppia faccia come due unità a faccia singola. Quattro unità a doppia faccia vengono quindi gestite come 8 unità a faccia singola.
Le unità sono numerate come segue: unità (0/1), (2/3), (4/5), (6/7). 
Se avete installato due unità a faccia singola, potete leggerle o scrivervi come unità 0 e unità 2. 

Se avete unità a doppia faccia, potete riferirvi ad esse come:
- unità logica 0 e 1 (fisicamente la prima unità)
- unità logica 2 e 3 (fisicamente la seconda unità)

Il sistema viene fornito completo di connettori per due unità. 
Se quattro unità devono essere collegate al sistema, è necessario inserire un connettore a "T" sul cavo. 

Il controller può gestire sia unità a 40 che a 80 tracce. Il software supporta entrambi i formati. Anche se probabilmente non causerà alcun danno, non consigliamo di collegare entrambi i tipi di unità allo stesso controller contemporaneamente. 
Con unità a 80 tracce è possibile (usando un programma di utilità) leggere dischetti a 40 tracce. Il contrario non è possibile. 
La directory di entrambi i formati può essere letta su entrambi i sistemi. 

Sono state previste sul controller predisposizioni per supportare il collegamento di unità da 8". Queste unità possono essere usate solo in modalità a densità singola. 
Per ulteriori informazioni su questo argomento, fare riferimento alla nota applicativa sulle unità da 8". 

#### Il dischetto floppy
I dischetti floppy usati sono del tipo soft-sectored e vengono formattati a 5 settori per traccia. Questo rende possibile memorizzare:
- 400 Kbyte di dati per lato del disco usando unità a 80 tracce e
- 200 Kbyte per lato usando unità a 40 tracce. 

In un sistema con due unità a 80 tracce a doppia faccia è possibile memorizzare 1600 Kbyte (1,6 Mbyte) di dati. 
Per leggere 400 Kbyte di dati in un ciclo sequenziale, KEN-DOS impiega solo 32 secondi. È abbastanza veloce per grafica animata o videoscrittura con overlay (paginazione). 
Le prime 3 tracce di un disco sono riservate.
La traccia zero per la directory e le tracce 2 e 3 per le sottodirectory. 
Il settore 5 della traccia 2 è usato dal comando "TEST". 
Ciò significa che l'utente ha accesso a 400 meno 15 Kbyte di memoria. 
La directory sui dischi a doppia densità consente 128 voci. 
Usando le sottodirectory questo può essere aumentato. 
La lunghezza massima di un file è 250 Kbyte. 
Un file può essere sovrascritto anche se il nuovo file è più grande del vecchio. 
Per i file sequenziali KEN-DOS usa l'"allocazione dinamica dei file". 
I file ad accesso casuale devono essere creati in anticipo e hanno una lunghezza specifica. 
È tuttavia possibile rendere un file ad accesso casuale più grande di quanto creato inizialmente. 
Ciò influenza il tempo di accesso, anche se sarà appena percettibile. 
Per gestire tutto quanto sopra, KEN-DOS usa una "file allocation map (FAM)". Questa mappa si trova sulla traccia zero e occupa 512 byte. 
La directory principale occupa 4 blocchi da 1 Kbyte ciascuno.


#### Alimentatore
L'alimentatore è dimensionato per fornire una potenza adeguata per almeno 3 unità disco. Se l'utente desidera installare 4 unità slim-line in un unico mobile, sarà necessario montare una ventola sul retro del mobile per evitare problemi di calore. 
Può verificarsi uno stack-overflow, causato da picchi sulla rete di alimentazione. 
Si consiglia di applicare un filtro di rete. 
Senza filtro di rete si corre il rischio di perdere dati. 


#### Le unità
Possono essere usate tutte le unità compatibili SHUGART, purché il tempo di spostamento traccia su traccia sia di 6 ms o inferiore. 
Con tempi di spostamento più lunghi le unità possono essere usate comunque (con prestazioni di sistema ridotte), ma è necessario apportare una modifica al sistema operativo.

### Mappa di memoria
Indirizzi in esadecimale.

| Indirizzo | Nota |
|---------|------|
| `#0000` | Heap di sistema DAI |
| `#02EC` | inizio della RAM libera |
| `#AD50` | inizio di FAM (modo 0) |
| `#AF50` | inizio della directory (modo 0) |
| `#B350` | fondo dello schermo (modo 0) |
| `#C000` | inizio delle ROM BASIC |
| `#F000` | inizio KEN-DOS |
| `#F800` | inizio dello stack DAI |
| `#F900` | inizio dell'indirizzo di selezione heap/banco KEN-DOS |
| `#FA50` | inizio della routine di commutazione dei banchi KEN-DOS |
| `#FB00` | |
| `#FFFF` | FINE |


#### Indirizzi importanti

| Indirizzo | Modo |
|---------|------|
| `#01B0` | Buffer per il byte di selezione unità |
| `#0296` | Vettore inswitch; 0 = RS232, 2 = puntatore a op #02E0 |
| `#0297`-`#0298` | Puntatore alla tabella dei comandi KEN-DOS |
| `#02C5`-`#02EB` | Puntatore per disco e/o cassetta. Non modificare questi indirizzi! |
| `#F000` | Puntatore alla routine di inizializzazione che abilita l'uso dei comandi KEN-DOS nei programmi Basic |
| `#F98C`-`#F98D` | Su questo indirizzo viene scritto "10" durante l'avvio. Secondo byte per il tempo di accensione del motore dopo la fine dell'accesso al disco. Viene usato insieme a `#F9BC` come buffer di conteggio alla rovescia. |
| `#FAFE` | Puntatori di offset per riallocare i 1,5 Kbyte necessari al sistema KEN-DOS come buffer per FAM e directory |

  
Di solito questo buffer si sposta con la parte inferiore della memoria schermo nelle varie modalità schermo. 
Questo buffer può essere sovrascritto, ad es., da "EDIT".
Mettendo un valore di offset in questi indirizzi (il contenuto è normalmente `#0000`), l'utente stesso può determinare dove inizia il buffer. 

La formula è: `D=B-KB-O`
- `D`=indirizzo di destinazione del buffer 
- `B`=indirizzo di fondo dello schermo (contenuto di `#02A5`) 
- `KB`=1,5 Kbyte (#600) 
- `O`=valore di offset in `#FAFE`/`#FAFF` 

FORMAT, BACK-UP, COMPAC, COPY e i buffer RND usano parti di memoria come specificato di seguito:

- `#8000-#B350` Inizio del buffer FORMAT 
- `#0B00-#B350` Inizio del buffer BACKUP, COPY e COMPAC
- `#9950-#AD50` Inizio del buffer RND (5 buffer da 1 Kb ciascuno). Se si usa 1 buffer, l'indirizzo di inizio sarà #AD50-#400; usando 2 buffer l'indirizzo di inizio sarà #AD50-#800; ecc...


### Comandi
#### Informazioni generali
KEN-DOS ha due tipi di comandi. 
Il primo tipo può essere usato solo in modalità diretta, il secondo tipo può essere usato sia in modalità diretta che nei programmi. 
Il primo tipo di comando ha un "*" dietro il nome del comando nella tabella dei comandi KEN-DOS. 

La maggior parte dei comandi usa un nome di file.
Questo nome di file può essere usato in notazione abbreviata ponendo una "/" dietro il nome. Il DOS cerca solo un nome che corrisponda alla parte prima della "/".
In scrittura su disco viene creato un nuovo file se non si trova alcuna corrispondenza nel nome. Se il nome contiene una "/" KEN-DOS crea un nuovo file senza "/".
Se sono presenti più file sul disco con gli stessi caratteri iniziali nel nome, il DOS troverà solo il primo.
Si consiglia di usare questa notazione abbreviata con cautela. 

Esempio: `DLOAD1 "KENDOS"` può essere scritto come `DLOAD1 "KEN/"`

In entrambi i casi verrà caricato il file KENDOS, tranne quando è presente sul disco un altro file che inizia con "KEN" e viene prima di KENDOS nella directory.

Le unità vengono generalmente selezionate ponendo il numero dell'unità dietro il comando. Con i comandi base "LOAD, SAVE, LOADA, SAVEA, R, W" il numero dell'unità deve essere prima del nome del file. Questo è quanto previsto dalla struttura del DAI-basic. 

Esempio: la sintassi corretta è `LOAD"1KENDOS"` e non `LOAD1"KENDOS"`. 

Se nei comandi disco un numero viene posto prima del nome del file, KEN-DOS assumerà che questo numero sia un numero di unità. 

Esempio: `DLOAD1"2KENDOS"` significa che il file 'KENDOS' verrà caricato dall'unità 2 e non dall'unità 1. 

Se è stata selezionata un'unità per le operazioni di lettura/scrittura, rimarrà selezionata finché non viene specificata un'altra unità in un'operazione di lettura o scrittura. 

Esempio: `LOAD"3KENDOS"` seguito, ad es., da `SAVE"KENDOS"` scriverà il file 'KENDOS' sull'unità 3.

NOTA. Questo vale solo per i comandi DAI e non per i comandi KEN-DOS.

I comandi devono essere inseriti senza spazi tra il comando e i dati che seguono. 

Esempio: `DLOAD1"KENDOS"` è corretto, ma `DLOAD1 "KENDOS"` no. 

I diversi tipi di file sono determinati secondo il concetto DAI. 
BAS=$30, UTY=$31, ARY=$32, SRC=$33, RND=$34, TCXT=$35 mand DBS=$36. 

Nei programmi BASIC i comandi KEN-DOS vengono selezionati secondo 
il protocollo DCR: `CALLM#F000:REM (KEN-DOS command)`

Se si verifica una segnalazione di errore, provare sempre di nuovo gli stessi comandi. 

### Tabella dei comandi
Le parentesi '()' non hanno alcun significato.

- (D) significa NUMERO DI UNITÀ salvo diversa indicazione
- (N) significa NOME 
- (S) significa INDIRIZZO DI INIZIO 
- (E) significa INDIRIZZO DI FINE 

| Comando | Sintassi | Parametri | Descrizione |
|---------|--------|------------|-------------|
| BACKUP | BACKUP(D)"(D)" | | Copia tutti i dati dall'unità (D) all'unità (D) |
| BANK | BANK (n) | | Ottiene i dati dal banco n e li mette in memoria (avvio opzionale). Vedere note | 
| BAS * | BAS | | Viene usato per ricollocare un Basic in memoria. Può anche essere usato per cambiare i puntatori del Basic |
| BUF | BUF(n)"(d)"| n = numero di buffer 1-5, d=SET (inizializza buffer-n) CLR (cancella buffer-n) PRT (stampa buffer-n) EDT (modifica buffer-n) | Viene usato per creare, eliminare, modificare o editare i buffer disco |
| CAS | CAS | | Assegna il sistema a lettura/scrittura su cassetta |
| CLOSE | CLOSE(D)"(N)" | | Chiude il file specificato per la scrittura |
| CLR | CLR(d) | | Cambia lo stato di protezione del disco |
| CODE * | CODE | | Inserimento del codice di blocco o del codice master. Il codice master consente l'apertura di tutti i 'blocchi', tranne quelli sui dischi bloccati su un altro sistema |
| COM | COMD of COM(D)"(S)(N)"| S=(+) il file può essere eseguito (++) esecuzione automatica (&) il file è un file di comandi ( )lo stato in questione viene eliminato | Crea file di auto-start e file COM. Legge i nomi dei file di comando dal disco e li mette nella tabella estesa dei comandi (solo i primi tre caratteri) |
| COMPAC | COMPAC(D)"(D)" | | Copia tutti i file, tranne quelli eliminati, dall'unità (D) all'unità (D) |
| COPY | COPY(D)"(N),(D)"| N=BAS,UTY,ARY,SRC,RND,TXT,DBS o N=nome file. Questi tipi di file sono nomi riservati e non devono quindi mai essere usati come nome di file | Copia i file dall'unità (D) all'unità (D) oppure copia tutti i file di un tipo specifico |
| CPM * | CPM | | Assegna il sistema a 'CP/M' |
| CREATE | CREATE(D)"(N),(f),n" | f=tipo di file: BAS,ARY,UTY,SRC,RND,TXT,DBS. n=numero di blocchi da 1 Kbyte | Crea un nuovo file o ingrandisce uno esistente |
| DATE * | DATE | | Inserimento della data. Visualizza il contenuto del buffer della data. La data può essere inserita dopo aver premuto la barra spaziatrice |
| DCR * | DCR | | Assegna il sistema a DCR-TOS |
| DELETE | DELETE(D)"(N)" | | Elimina il file |
| DIR * | DIR(D) o DIR(D)"A" o DIR(D)"P" | A=mostra tutte le informazioni riguardanti il file, P=mostra la sottodirectory (per uso futuro), Barra spaziatrice: scorrimento, Cursore-S: carica file, Cursore-D: carica ed esegui file, Return: ritorno alla modalità comando | Visualizza la directory del disco (D) su schermo/stampante |
| DISK | DISK | | Assegna il sistema a lettura/scrittura su disco |
| DLOAD | DLOAD(D)"(N),(S)" | | Legge un file BAS o un file UTY. Aggiungendo una '%' al nome del file (N%) si abilita la scrittura dei dati nella memoria schermo |
| DNA * | DNA | | Salta al programma 'DNA'. CALLM12000 non necessario |
| DSAVE | DSAVE(D)"(N)" o DSAVE(D)"(N),(S),(E)" | Salva il file o crea un nuovo file. File Basic senza (S) e (E). Un nome file con '!' chiude il file |
| FIND | FIND(n)"($)" o FIND"($),(S),(E)" | ($)=stringa da cercare, n=numero di buffer | Cerca una stringa nel buffer o in memoria. Se l'indirizzo di fine contiene '%' (E%) l'indirizzo della stringa o il messaggio 'non trovato' non vengono visualizzati. In entrambi i casi #F800=0 o 1. 0 non trovato 1 trovato. Indirizzo della stringa in #F801/#F802. |
| FORMAT | FORMAT(D) | | Formatta il dischetto nell'unità (D) |
| FWP * | FWP | | Salta al programma FWP. UT,Z3,G400 non necessari |
| GET | GET(D)"N,n,nn" |n=numero di record da 1-256, nn=numero di buffer da 1-5. I buffer devono essere creati in anticipo con il comando 'BUF' | Legge il record (n) dal file (N). Mette i dati nel buffer (nn) |
| HELP | HELP | | Visualizza il menu con la sintassi di alcuni comandi |
| INIT * | INIT(D) | | Inizializza le unità. Init è seguito da 'Tracks:'. Si consiglia di inserire il numero di tracce (80/40). La data può essere inserita successivamente (vedere DATE). Devono essere inizializzate tutte le unità collegate |
| KEY | KEY o KEY"?" o KEY"(D)(N)" | la funzione KEY viene eseguita, *=funzione Cursore-su='HELP' (D)(N): funzione Cursore-su='SAVE' (D=n. unità, N=nome file) | Crea un tasto funzione per 'HELP' o 'SAVE' |
| KILL | KILL(D)"N" | Uccide un file. Il file deve avere lo stato di eliminato. Utile per liberare spazio su disco |
| LIB * | LIB o LIB1 | | Visualizza la tabella dei comandi. LIB = visualizza i comandi KEN-DOS, LIB1 = visualizza i comandi estesi (file COM) |
| LOAD | LOAD"(D)(N)" | | Legge un file Basic |
| LOADA | LOADA"(D)(N)" | | Legge un array |
| LOCK | LOCK(D) o LOCK(D)"(N)"| | Aggiunge un codice a un disco o a un file. Questo codice di blocco impedisce la lettura o la scrittura a meno che non venga inserita la password corretta |
| LPRINT | LPRINT(n) o LPRINT"(S),(E) | n=numero di buffer | Invia i dati dal buffer alla porta RS232. Se l'indirizzo di fine (E) è seguito da '$' allora preleva dalla porta RS232 e memorizza in memoria |
| MANUAL * | MANUAL(D) | | Lettura/scrittura manuale di settori o tracce |
| NAME | NAME(D) | | Assegna un nome a un disco; max 31 caratteri |
| OPEN | OPEN(D)"(N)" | | Apre il file per la scrittura |
| PRT | PRT(D) | | Protegge il disco da 'FORMAT' |
| PUT | PUT(D)"N,n,nn" | | Scrive il buffer (nn) nel numero di record (n) nel file (N) |
| R | R (D)(N) | | Legge un file UTY. (N%) abilita la scrittura dei dati nella memoria schermo |
| RCAS | RCAS | | Abilita lettura da cassetta; scrittura su disco |
| RENAME | RENAME(D)"(N),(N)" | Rinomina il file |
| RESTORE | RESTORE(D)"(N)" | | Ripristina un file eliminato |
| SAVE | SAVE"(D)(N)"| | Salva un file Basic. Se il nome del file non esiste, crea un nuovo file. (N!)=chiude il file dopo la scrittura |
| SAVEA | SAVEA"(D)(N)" | | Salva un array | 
| SPL * | SPL | | Salta al programma SPL |
| SWAP | SWAP(n) | n=numero di buffer | Scambia i dati tra il buffer disco 1 e il buffer disco n |
| TEST * | TEST(D) | | Controlla il funzionamento dell'unità (D). KEN-DOS scrive e legge dall'unità selezionata. I dati vengono scritti nel settore 5 della traccia 2 e poi letti e confrontati |
| TIME | TIME(D) | | Visualizza l'ora sullo schermo o scrive l'ora su disco |
| UNLOCK | UNLOCK(D) o UNLOCK(D)"(N)" | | Sblocca un disco o un file |
| VERIFY | VERIFY(D) o VERIFY(D)"(N)" | | Verifica i dati sul disco nell'unità (D) o i dati del file (N) sul disco nell'unità (D) |
| VOICE | VOICE"($)" | | Invia la stringa di dati al sintetizzatore vocale |
| W | W(S) (E) (D)(N) | | Salva un file UTY. (N!) chiude il file |
| WCAS | WCAS | | Abilita scrittura su cassetta; lettura da disco |


| Indirizzo | Parametro | Nota |
|---------|-----------|------|
| `#F000` | (S) | |
| `#F002` | (L) | |
| `#F004` | indirizzo di esecuzione o 0 | |
| `#F006` | 0:BAS; 1=UTY;# FF=nessun dato | Solo nel banco di avvio uno '0' o '1'. Nel banco successivo sempre '#FF' |
| `#F007` | numero del banco successivo; 0=fine | |
| `#F008` | 0=nessuna esecuzione; 1=esecuzione | |
| `#F00A` | lunghezza totale del file Basic | |
| `#F00C` | lunghezza totale del buffer di testo | |

| BANK(n) | numero del banco di inizio |
|---------|----------------|
| n=1 | #4 |
| n=2 | #3 |
| n=3 | #5 |
| n=4 | #14 |
| n=5 | #13 |
| n=6 | #15 |
| n=7 | #24 |
| n=8 | #23 |
| n=9 | #25 |

Per maggiori dettagli vedere la sezione 'Hardware'.
