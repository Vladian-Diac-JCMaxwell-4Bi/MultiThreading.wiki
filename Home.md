# Per collegamento a Filosofi a Cena:

**Link:**  [Filosofi a cena](https://github.com/Vladian-Diac-JCMaxwell-4Bi/MultiThreading/wiki/Filosofi-a-cena)

***

# MultiThreading TicTacToe
I concetti imparati in questa esercitazione sono l'utilizzo dei **MultiThread**.

Con utilizzo di **MultiThread** intendiamo l'esecuzione di più parti in maniera **indipendente** del codice, che lavorano ciascuno per conto loro, senza essere limitati dal resto del codice.

# I Thread 
Spesso si presenta il caso di voler eseguire più operazioni contemporaneamente , si ha cioè la necessità che una funzione del nostro programma venga svolta in parallelo alle altre . 

**Non ci serve un task diverso**, che anzi sarebbe controproducente in quanto, avendo dati separati, non consente un'agevole comunicazione con le altre funzioni . In questo modo abbiamo più operazioni che si svolgono contemporaneamente  e possono anche scambiarsi dati.
### Spiegato in modo più facile: 

La parola riservata **synchronized**consente una accurata gestione dei metodi che possono essere richiamati contemporaneamente da più thread, quando si presenti la necessità di garantire un accesso sincronizzato ad eventuali risorse gestite da tali metodi. Quando un thread sta utilizzando un oggetto per mezzo di un metodo synchronized, tale oggetto viene bloccato (locked) per evitare altri accessi concorrenti.

_**Quindi l'utilità è molto alta.**_

# Prevenire errori nei Thread 
Per poter prevenire errori complessi all'interno dei nostri Thread, possiamo usare <code> **@ovveride** </code>:


<code> **@Override** </code> nasce per soddisfare esigenze di pratiche di buona programmazione e facilitare il programmatore nel prevenire errori di difficile individuazione

# Creare e avviare un Thread
**Creare un Thread è molto semplice, per poterlo fare basta usare la seguente sintassi:**

<code>Thread tic = new Thread (new TicTacToe("TIC")) </code>

* In cui  **tic** sarà il nome del nostro nuovo Thread

* **TicTacToe** invece sarà è la nostra classe personale, che va cambiata in base al nome che gli diamo

* E **"TIC"** invece è il parametro o variabile che gli attribuiamo..

**Per quanto riguarda l'avvio di un Thread usiamo il nome del nostro thread più l'aggiunta della dicitura _.start()_ come riportato nel seguente esempio:**

<code>tic.start();  </code>

In questo modo avviamo il nostro Thread, invece per fermarlo è più o meno simile, ma questo lo vediamo dopo.

# Fermare un Thread
Ora che abbiamo visto come creare (dichiarare) un thread, possiamo vedere come interromperlo, premetto che ci sono vari metodi per farlo.

### Interrompere un Thread usando interrupt()
Per usare il metodo <code>interrupt()</code> bisogna entrare nel main e usare la seguente sintassi:

`

        System.out.println("Main Thread iniziata...");
        
        // Posso creare un THREAD e avviarlo immediatamente
        Thread tic = new Thread (new TicTac(parametro));
        tic.start();
        tac.interrupt(); 
        System.out.println("Main Thread completata!");


`

In questo caso dichiariamo un nuovo Thread di nome tic, lo avviamo, e lo interrompiamo subito. Ovviamente bisognerà specificare in quale condizione chiudere il Thread. 

### Aspettare che un Thread finisca il suo lavoro

Possiamo anche aspettare che un Thread finisca il suo lavoro prima di interromperlo, per farlo bisogna usare <code> join() </code> ovviamente messo all'interno del main, come nel seguente caso:

![](http://i67.tinypic.com/9a7ot3.png)

Bisogna ricordarsi di usare le eccezioni per usare <code> join() </code> come nel caso di sopra

<code> 
try
 {
  t.join();
 }
 catch (InterruptedException exc)
 {
</code>

### Interrompere i Thread temporaneamente 
Può essere utile per qualcuno interrompere per un certo periodo di tempo il proprio Thread. Per fare ciò bisognerà importare la classe <code> import java.util.concurrent.TimeUnit; </code> che ci servirà dopo. E bisognerà usare nel Main la seguente forma: 

<code>
       TimeUnit.MILLISECONDS.sleep(1000) //ferma il thread corrente per 1000 millisecondi 
</code>

Anche per questo le eccezioni, possono ritornare utili per evitare il crash del programma e del Thread: 

<code>
try {  

 TimeUnit.MILLISECONDS.sleep(1000); 

        } catch (InterruptedException e) {   
      
           System.out.println(e);

        }
</code>


# Generazione Numeri Random
Ora che abbiamo capito il meccanismo del Thread, è stato utile imparare anche l'utilizzo dei metodi che ci permettano di generare numeri random. Ricordarsi di importare <code> import java.util.Random; </code>

### I vari casi:

<code> int Random = 100 + (Math.random() * 300; //sorteggia un numero casuale da 100 a 300 </code>

Qua abbiamo specificato il numero di partenza e quello finale, il nostro programma può sorteggiare un qualsiasi numero compreso tra quei due numeri. Si può anche non specificare il numero di partenza e farlo partire da zero. Basta togliere dall'esempio di prima la parte <code> 100 + </code> in tale modo lui partirà da zero.

# Variabile statica 
Come ultimo concetto appreso abbiamo trovato le **variabili statiche**.

Dichiara una variabli o un metodo "di classe". Il modificatore static, può essere utile nei casi in cui bisogna avere una variabile di una classe condivisa e visibile (utilizzabile) da tutte le proprie istanze. Quando si utilizza una variabile all'interno di una classe ogni istanza della classe (oggetto) riceve una copia della variabile, con static, invece, esiste una sola copia "globale" a tutte le istanze di una determinata classe. I metodi di classe sono analoghi alle variabili di classe ed è possibile accedervi usando direttamente la sintassi: NomeClasse.NomeMetodoStatico senza creare un'istanza della classe. In pratica, le variabile (o i metodi) definiti static sono un l'equivalente delle variabili globali (o delle funzioni) esistenti negli altri linguaggi di programmazione. I metodi static sono final per default.

static viene utilizzato, anche, per caricare una libreria dinamica (DLL) la prima volta che viene istanziata una classe.

Quasta parola chiave è anche utilizzata in fase di inclusione per importare elementi statici da un altro oggetto, tale operazione permette di accedere a membri e metodi statici senza dichiararne lo scopo.

# Output PROGRAMMA

![](http://i67.tinypic.com/2i9i9md.png)

# Come usare correttamente i Thread

I metodi  **synchronized**  sono utilizzati per fornire un meccanismo di sincronizzazione riguardante i metodi.
La definizione di un metodo sincronizzato avviene utilizzando la parola chiave **synchronized** nella sua dichiarazione:

Quando un thread richiama il metodo **synchronized** su un oggetto, tutti gli altri thread che richiamano quel metodo dopo sospendono la loro esecuzione fino a che non termina l’esecuzione del metodo (richiamato dal primo thread).

**Ogni thread**  attenderà la terminazione della chiamata del metodo **synchronized** effettuata dal thread che lo precede nel tempo.

### Spiegato in modo più facile

La parola riservata **synchronized** consente una accurata gestione dei metodi che possono essere richiamati contemporaneamente da più thread, quando si presenti la necessità di garantire un accesso sincronizzato ad eventuali risorse gestite da tali metodi. Quando un thread sta utilizzando un oggetto per mezzo di un metodo synchronized, tale oggetto viene bloccato (locked) per evitare altri accessi concorrenti.

**Esempio applicazione:** 

`  public synchronized void PROCEDURA()
      {
         //resto del nostro codice
      }`

# Differenze usando synchronized o non usandolo:

## Con synchronized (output) :
![](http://i68.tinypic.com/1e8miv.png)

## Senza synchronized (output) :
![](http://i66.tinypic.com/k320j9.png)


### Le differenze si possono percepire guardando attentamente le due immagini, siccome senza usare synchronized abbiamo un segno chiaro di conflitto tra i nostri Thread
# Fonti: 

Vari post pubblicati in forum di programmazione.