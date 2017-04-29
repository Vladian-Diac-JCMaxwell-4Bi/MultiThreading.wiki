# MultiThreading TicTacToe
I concetti imparati in questa esercitazione sono l'utilizzo dei **MultiThread**.

Con utilizzo di **MultiThread** intendiamo l'esecuzione di più parti in maniera **indipendente** del codice, che lavorano ciascuno per conto loro, senza essere limitati dal resto del codice.

# I Thread 
Spesso si presenta il caso di voler eseguire più operazioni contemporaneamente , si ha cioè la necessità che una funzione del nostro programma venga svolta in parallelo alle altre . 

**Non ci serve un task diverso**, che anzi sarebbe controproducente in quanto, avendo dati separati, non consente un'agevole comunicazione con le altre funzioni . In questo modo abbiamo più operazioni che si svolgono contemporaneamente  e possono anche scambiarsi dati.

_**Quindi l'utilità è molto alta.**_

# Prevenire errori nei Thread 
Per poter prevenire errori complessi all'interno dei nostri Thread, possiamo usare <code> **@ovveride** </code>:


<code> **@Override** </code> nasce per soddisfare esigenze di pratiche di buona programmazione e facilitare il programmatore nel prevenire errori di difficile individuazione

# Creare e avviare un Thread
**Creare un Thread è molto semplice, per poterlo fare basta usare la seguente sintassi:**

<code>Thread tic = new Thread (new TicTacToe("TIC")) </code>

* In cui  **tic** sarà il nome del nostro nuovo Thread

* **TicTacToe** invece sarà è la nostra classe personale, che va cambiata in base al nome che gli diamo

* E **"TIC"** invece è il parametro o variabile che gli attribuiamo che può essere una Stringa o un intero ecc..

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

### Interrompere un Thread temporaneamente 
Può essere utile per qualcuno interrompere per un certo periodo di tempo il proprio Thread. Per fare ciò bisognerà importare la classe <code> import java.util.concurrent.TimeUnit; </code> che ci servirà dopo. E bisognerà usare nel Main la seguente forma: 

<code>
       TimeUnit.MILLISECONDS.sleep(1000) //ferma il thread corrente per 1000 millisecondi in questo caso 1 secondo
<code>