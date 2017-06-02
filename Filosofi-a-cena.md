# Per collegamento ai Thread:

**Link:** [Thread](https://github.com/Vladian-Diac-JCMaxwell-4Bi/MultiThreading/wiki)
***


# Filosofi a cena
l problema dei filosofi a cena, altrimenti noto come problema dei cinque filosofi, è un esempio che illustra un comune problema di controllo della concorrenza in informatica. Si tratta di un classico problema di sincronizzazione fra processi paralleli. 

I concetti imparati con questo progetto sono: 

* uso di `wait()`

* uso di `notify()`

* uso di `notifyAll()`

* uso delle enumerazioni
# Approfondiamo il problema dei filosofi a cena

L'esempio fu descritto nel 1965 da **Edsger Dijkstra**, che se ne servì # per esporre un problema di sincronizzazione.

 Cinque filosofi siedono ad una tavola rotonda con un piatto di spaghetti davanti, una forchetta a destra e una forchetta a sinistra (bastoncini cinesi secondo un'altra versione). Ci sono dunque cinque filosofi, cinque piatti di spaghetti e cinque forchette.


 ![](https://upload.wikimedia.org/wikipedia/commons/thumb/7/7b/An_illustration_of_the_dining_philosophers_problem.png/220px-An_illustration_of_the_dining_philosophers_problem.png)


Si immagini che la vita di un filosofo consista di periodi alterni di mangiare e pensare, e che ciascun filosofo abbia bisogno di due forchette per mangiare, ma che le **forchette vengano prese una per volta**.

 Dopo essere riuscito a prendere **due forchette** il filosofo mangia per un po', poi lascia le forchette e ricomincia a pensare. **Il problema** consiste nello sviluppo di un algoritmo che impedisca lo stallo (**deadlock**) o la morte d'inedia (**starvation**). 

Il **deadlock** può verificarsi se ciascuno dei filosofi tiene in mano una forchetta senza mai riuscire a prendere l'altra. 

Il **filosofo F1** aspetta di prendere la forchetta che ha in mano il **filosofo F2**, che aspetta la forchetta che ha in mano il **filosofo F3**, e così via in un circolo vizioso. La **situazione di starvation** può verificarsi indipendentemente dal **deadlock** se uno dei filosofi non riesce mai a prendere entrambe le forchette.

![](https://upload.wikimedia.org/wikipedia/it/8/8b/Filosofi_e_forchette.png)



La presa di forchette è analoga al blocco di risorse limitate nella programmazione reale, situazione nota con il nome di "**concorrenza**". 

Bloccare una risorsa è una tecnica comune per garantirne l'accesso da parte di un programma solo o di una sola porzione di programma alla volta. Se la risorsa richiesta da un programma **è già stata bloccata**, il programma **aspetta** fino a quando la **risorsa** si **sblocca**. Se il blocco **coinvolge**più di una risorsa, è possibile che in alcune circostanze si verifichi un **deadlock**.




***

###  Ora visto che abbiamo parlato di **deadlock** e **starvation**, spieghiamo **cosa sono**:
* ### DeadLock:

In informatica il **deadlock** è una situazione in cui due o più processi o azioni si **bloccano** a **vicenda**, aspettando che uno esegua una certa azione che serve all'altro e viceversa. 

Un esempio è rappresentato da due persone che vogliono disegnare. Per disegnare hanno a disposizione solo **una riga** e **una matita**. **Per disegnare hanno bisogno di entrambe**. Potendo prendere un **solo oggetto per volta**, se uno prende la matita e l'altro prende la riga, e se entrambi aspettano che l'altro gli dia l'oggetto che ha in mano, i due generano un **deadlock**.

Per comprendere meglio il seguente ragionamento, basta osservare l'immagine sottostante:

![](http://denninginstitute.com/itcore/processes/Traffic.gif)

**Non** tutte le macchine possono passare **contemporaneamente** all'incrocio, proprio per questo dovrà passarne **una** alla volta e gli altri **dovranno aspettare** che la macchina che ha iniziato ad occupare l'incrocio passi.

* ### Starvation:

In informatica, per **starvation** (termine inglese che tradotto letteralmente significa **inedia**) si intende l'impossibilità perpetua, da parte di un processo pronto all'esecuzione, **di ottenere le risorse sia hardware sia software di cui necessita per essere eseguito.**

# Uso della funzione wait()


La funzione `wait()` fa in modo che un thread  lasci il monitor, mettendosi in attesa finché qualche un thread non richiama la funzione `notify()` o `notifiAll()` lasciando spazio libero ad un altro Thread.

Un **esempio** che possiamo fare per comprendere meglio la sua funzione, può essere:

**Si riceve una chiamata, si risponde e mentre si parla con l'altra interlocutore qualcun'altro prova a chiamarci.** 

**Vedendo che non riesce a far partire la chiamata, la persona rispettiva aspetterà finché noi non abbiamo finito la chiamata rispettiva, mettendosi in uno stato di `wait()`**


**Implementazione esercizio:**

<code> public synchronized void aspettaFORCHETTE() {

            try {
                wait(); //si mette in attesa che qualcuno al tavolo finisca di usare le forchette
            } catch (InterruptedException ex) {
                Logger.getLogger(Tavola.class.getName()).log(Level.SEVERE, null, ex);
            }
            // qualcuno al tavolo ha smesso di usare le forchette e il filosofo esce dall'attesa    
    }

</code>


# Uso della funzione notify()

Il comando `notify()` richiama il Thread in stato di `wait()` , **avvisandolo** che può rientrare per completare la sua azione.

**Esempio:**

<code>
public synchronized void NotifyThread()
{

    //codice da eseguire

    notify();
}
</code>


**P.s: Da notare che si usa l'implementazione di Synchronized**

# Uso della funzione notifyAll()

Il comando `notifyAll()` , invece a differenza del semplice  `notify()` **richiama tutti i Thread** in attesa, facendoli rimettere in coda in base al Thread che potrà avere accesso alla risorsa. L'unico problema è che non si può decidere l'ordine di esecuzione dei Thread dopo il richiamo.


Implementazione nel codice:

<code>
public synchronized void posaFORCHETTE (int Sinistra) {

        int Destra = Sinistra + 1;
        
        if (Destra == posti) {
            Destra = 0;
        }
        
        // filosofo ripone le forchette sul tavolo
        forchetta[Sinistra] = true; //posa la forchetta Sinistra
        forchetta[Destra] = true; //posa la forchetta Destra
        
        // System.out.println("F[" + Sinistra + "]: HA FINITO DI MANGIARE");
        // notifica a tutti i filosofi in attesa che lui ha riposto le forchette sul tavolo e quindi sono nuovamente disponibili (collaborazione)
        notifyAll();
        
    }
    
}

</code>

# Variabili enum

Le variabili di tipo **Enum** definiscono un tipo di dati che può assumere un insieme limitato e fissato di valori.

In genere è preferibile definire un'enumerazione direttamente all'interno di uno spazio dei nomi in modo che tutte le classi nello spazio dei nomi possano accedervi con la stessa facilità. Tuttavia, un'enumerazione può anche essere annidata all'interno di una classe o di uno struct.


***

### Implementazione nell'esercizio:

<code>

public enum Azione {

        PENSA                   (0),
        vuolePRENDEREforchette  (1),
        ASPETTAforchette        (2),
        MANGIA                  (3),
        seNEandatoVIA           (4);

        private final int idx;      // per ogni COSTANTE c'e' una varibile "idx"
    
        //costruttore
        private Azione (int idx) {
            this.idx = idx;
        }

</code>


Possiamo notare come ad ogni elemento è stato assegnato una numerazione specifica **"ID"**

### Switch-case per il controllo di enum (filosofi a cena):

<code>

switch (STAfacendo){

                case PENSA:
                    
                    // filosofo ci pensa un po' su... ma non troppo 100ms
                    try { TimeUnit.MILLISECONDS.sleep(100); } catch (InterruptedException e) {}
                    
                    // adesso e' ora di mangiare!
                    STAfacendo = Tavola.Azione.vuolePRENDEREforchette;
                    break;

                case vuolePRENDEREforchette:

                    // il filosofo vuole prendere sia la forchetta alla sua sinistra che alla sua destra
                    if (tavolo.prendiFORCHETTE(id)) {
                    // se disponibili prende entrambi
                        System.out.println("F[" + id + "] ha PRESO le forchette");
                        STAfacendo = Tavola.Azione.MANGIA;
                    } else {
                        // se entrambe forchette non sono disponibili
                        // non ne prende nessuna e si mette ad aspettare
                        System.out.println("F[" + id + "] NON ha trovato almeno una delle forchette");
                        STAfacendo = Tavola.Azione.ASPETTAforchette;
                    }
                    break;

                case ASPETTAforchette:
                    // si mette ad aspettare che quelli che stanno mangiando finiscano e lo avvertano
                    tavolo.aspettaFORCHETTE();
                    STAfacendo = Tavola.Azione.vuolePRENDEREforchette;
                    break;

                case MANGIA:

                    // ci mettono piu' a mangiare che a pensare.... che strani filosofi...
                    try { TimeUnit.MILLISECONDS.sleep(200); } catch (InterruptedException e) {}

                    // ha finito di mangiare
                    mangiato++;
                    System.out.println("F[" + id + "] ha FINITO di MANGIARE la portata N. " + mangiato);
                    tavolo.posaFORCHETTE(id);

                    // siamo in italia... almeno 3 portate...
                    if(mangiato == 3) { 
                        //anche il dolce era buono... ora di andare a fare la pennichella
                        STAfacendo = Tavola.Azione.seNEandatoVIA;
                        System.out.println("F[" + id + "] si ALZA da TAVOLA");
                    } // finalmente sazio!  Filosofo si alza...
                    else { STAfacendo = Tavola.Azione.PENSA; } // non ancora sazio... rimane a tavola
                    break;

                default:
                    System.out.println("ERROR: non mi dovrei trovare qui MAI!!");
                    return;

            }

</code>



***



# Fonti:

Vari post pubblicati in forum di programmazione.