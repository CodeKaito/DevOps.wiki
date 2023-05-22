# What is DevOps?
DevOps come termine è la combinazione delle parole "sviluppo" e "operazioni". È iniziato come un modo per abbattere i silos che impedivano agli ingegneri di raggiungere i livelli di collaborazione necessari per muoversi rapidamente e rimanere stabili. L'obiettivo di DevOps è rimuovere le inefficienze esistenti durante la pipeline di sviluppo, distribuzione e operazioni, promuovendo al contempo una qualità superiore. 

I moderni sistemi software sono complessi e ci sono molti componenti che interagiscono. Quindi più cambiamenti vengono introdotti in qualsiasi parte del sistema, che si tratti di modifiche al codice, configurazione, infrastruttura, qualunque cosa, maggiori sono le possibilità che qualcosa si rompa.

Il team operativo è responsabile di garantire la stabilità, quindi ogni volta che riceve nuovo codice da distribuire in un ambiente di produzione, rischia di interrompere tale stabilità. In passato, c'era la percezione che la pipeline di sviluppo e distribuzione potesse rimanere stabile o muoversi rapidamente e queste due scelte non si escludono a vicenda.

### How DevOps works?
DevOps aiuta a fornire un modo migliore per esaminare la pipeline di sviluppo, distribuzione e operazioni. Lo fa promuovendo una cultura della collaborazione e promuovendo l'automazione di tutto ciò che ha senso.

### DevOps Phylosophy
La filosofia DevOps può aiutare in tutto questo, fornendo i principi necessari per esaminare la pipeline di sviluppo, implementazione e operazioni in modo olistico. Questo nuovo modo di vedere le cose aiuterà a identificare i vincoli sulla pipeline che ostacolano l'efficienza e aiuterà a identificare le aree in cui la qualità può essere migliorata.

DevOps non è un prodotto, non è un marchio, non è un titolo professionale o un team e in realtà non è niente. DevOps è una filosofia in continua evoluzione che fornisce alcuni principi, nonché alcuni esempi di comunità del mondo reale su come sviluppare, distribuire ed eseguire in modo efficiente sistemi software moderni e di alta qualità.

### Why Culture is Important to DevOps?
Affinché un'azienda possa supportare la filosofia DevOps, deve essere in grado di supportare cose come la cultura, l'automazione e la misurazione.. Questi due inquilini sono essenziali. Non utilizzando l'automazione dove ha senso, crei un vincolo sulla tua pipeline di sviluppo, implementazione e operazioni e probabilmente stai facendo molto più lavoro per i tuoi ingegneri del necessario.

la cultura richiede la rimozione dei silos a favore di un'alta collaborazione. È importante che tutti lavorino per raggiungere una serie di obiettivi comuni. Questo tipo di cambiamento culturale può mettere a disagio alcuni ingegneri, perché i loro ruoli potrebbero non essere definiti così chiaramente come una volta. Un alto livello di collaborazione al di fuori del silo può richiedere del tempo per abituarsi. Il risultato dell'abbattimento dei silos dovrebbe essere una cultura della responsabilità condivisa. Come minimo, i team devono collaborare continuamente.

## Why Automation is Important to DevOps?
La definizione del dizionario per l'automazione è la "tecnica, metodo o sistema di funzionamento o controllo di un processo con mezzi altamente automatici come dispositivi elettronici, riducendo al minimo l'intervento umano".

L'automazione fornisce un livello di coerenza, prevedibilità, scalabilità e qualità.
L'automazione può aiutarti a rimuovere o ridurre i vincoli nella pipeline, contribuendo nel contempo a garantire il rispetto degli standard di qualità.

In tutta la pipeline di sviluppo, distribuzione e operazioni, ci sono molti posti in cui utilizzare l'automazione. A partire dal lato di sviluppo della pipeline, vedrai comunemente che dopo il commit del codice in un repository condiviso viene creato automaticamente. Se la compilazione ha avuto successo, la suite di test viene eseguita automaticamente e gli eventuali errori vengono segnalati agli sviluppatori in modo che possano correggerli immediatamente.

Se il tuo codice compila e supera tutti i test, a questo punto dovrebbe essere creato un artefatto e utilizzato per il resto del processo. Un artefatto dovrebbe essere una sorta di pacchetto di installazione del sistema operativo per il tuo software. Ciò ti consentirà di installare facilmente il tuo software in modo prevedibile.

### CI/CD
La capacità di premere un pulsante e distribuire è chiamata "consegna continua" o CD e come CI, questo è qualcosa che impareremo di più nei corsi futuri.

### Infrastructure as Code - IAC
C'è molta automazione da fare dal lato delle operazioni. La necessità di poter applicare rapidamente i cambiamenti in un ambiente e di farlo in modo prevedibile e scalabile ha portato alla creazione di quella che viene chiamata "Infrastructure as Code". Infrastructure as Code, o IaC, consente agli ingegneri di specificare la configurazione dei server e dell'infrastruttura nel codice, quindi eseguire tale codice per creare o configurare un ambiente.

L'automazione dell'infrastruttura è diventata essenziale, soprattutto su larga scala.
Il monitoraggio della raccolta di tutte le statistiche che aiutano lo sviluppo, la sicurezza, le operazioni e il controllo qualità e avendole tutte in un'unica dashboard centrale, i decisori possono prendere decisioni più informate.

## Why metrics are important in DevOps?
Le metriche nel contesto di DevOps servono a valutare l'efficienza e la qualità del software prodotto.

### MTTR - Time to Recovery
La prima metrica è la frequenza delle distribuzioni, che valuta l'integrità della pipeline di sviluppo, distribuzione e operazioni. Si cerca di aumentare la frequenza delle distribuzioni fino a raggiungere una stabilità costante nel software in sviluppo. Successivamente, il tempo medio di ripristino (MTTR), che rappresenta il tempo medio necessario per risolvere un problema nell'ambiente di produzione.

### MTTD - Time to Discovery
Si parla anche del tempo medio di scoperta (MTTD), che indica quanto tempo ci vuole per scoprire i problemi. La disponibilità del sistema è un'altra metrica importante, in quanto fornisce informazioni sull'uptime dei componenti del software e aiuta a identificare le aree che richiedono attenzione.

La prestazione del servizio è una metrica che permette di valutare se i sistemi funzionano entro le soglie desiderate. I reclami dei clienti sono importanti da monitorare per identificare i problemi e implementare misure preventive.

Infine, il tempo di consegna rappresenta il tempo necessario per portare una richiesta di funzionalità al rilascio effettivo. Consegnare le funzionalità ai clienti il più rapidamente possibile senza compromettere la qualità è un obiettivo importante.

Tutte queste metriche dovrebbero essere esaminate nel contesto del sistema nel suo insieme e utilizzate per migliorare la pipeline software, senza essere usate come obiettivi arbitrari per criticare gli ingegneri.

## How DevOps can improve Lead Time
Il problema che DevOps risolve è mitigare le instabilità potenziali causate dai continui cambiamenti.

Gli sviluppatori creano cambiamenti. Nuove funzionalità, correzioni di bug, refactoring del codice, tutto ciò introduce potenziali instabilità, cosa che il team di operazioni vuole prevenire. Quindi come si bilancia il tutto? Creando un ambiente automatizzato che permetta di individuare potenziali problemi il più velocemente possibile. Gli errori accadranno. Tuttavia, se li si individua presto, si possono prevenire problemi nella produzione. Individuare gli errori in produzione è costoso. Individuare gli errori pochi minuti dopo che uno sviluppatore ha committato il proprio codice o addirittura prima che lo committi, non lo è.

Nel contesto dello sviluppo e del rilascio di software, il tempo di sviluppo è il tempo totale che ci vuole affinché un'idea vada da una richiesta al suo rilascio.

Quindi definiamo il nostro scenario e parliamo di come DevOps possa migliorare il tempo di sviluppo. Analizzeremo una società immaginaria chiamata Acme Products Unlimited, o APU, e come siano passati dai rilasci mensili del codice a rilasciare decine di volte al giorno. APU è il principale produttore di prodotti per il controllo dei parassiti. Hanno avuto alcuni problemi di qualità alcuni anni fa, ma questi sono stati risolti. Hanno creato un mercato online, che si è rivelato un grande successo. Il traffico continua ad aumentare e hanno problemi a mantenere il sito in funzione. Hanno una serie di funzionalità in attesa di essere sviluppate e rilasciate agli utenti, inclusa una chat per gli utenti in cui discutere ciò che funziona per loro. Vogliono anche rilasciare i loro ultimi dispositivi per la rilevazione e cattura degli uccelli fastidiosi.

Tuttavia, sono preoccupati di apportare qualsiasi modifica perché storicamente i rilasci hanno causato il blocco del sito per diverse ore. Il loro processo attuale prevede lo sviluppo per un paio di settimane e, dopo aver risolto tutti i conflitti di merging, consegnano il codice al team di controllo qualità (QA) per i test. Il team di QA restituisce un elenco di difetti dopo alcuni giorni di test,