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

### Primo passo dell'implementazione della metologia DevOps
Stabilire una linea di base per il tempo di consegna, il tempo di attività, la frequenza con cui venivano eseguite le distribuzioni, MTTD e MTTR.

### Secondo passo - Formazione di team
Formare team interfunzionali autonomi, team composti da sviluppatori, QA, sicurezza e ingegneri operativi. Non ci sarebbe più un modello di passaggio di consegne. Ciascuno dei team ha lavorato sul proprio prodotto dall'inizio alla fine. Se lo hai creato, lo hai eseguito in produzione. Ha chiesto ai suoi ingegneri di implementare un'integrazione continua completamente automatizzata e una pipeline di distribuzione continua.

### Terzo passo - Il testing
L'integrazione continua è stata implementata con Jenkins. Gli sviluppatori avrebbero archiviato il loro codice in un repository Git e Jenkins avrebbe acquisito tali modifiche. Costruirebbe il progetto e creerebbe un artefatto, quindi eseguirebbe tutti i test per assicurarsi che la compilazione abbia avuto successo e lo contrassegni come riuscito solo se tutto è passato. I membri del QA e della sicurezza hanno lavorato con l'intero team per ideare una serie completa di test, inclusi test di carico e audit di sicurezza.

### Quarto passo - La distribuzione
E' necessario utilizzare una funzionalità di commutazione per garantire che le funzionalità che non erano pronte per il rilascio non avrebbero avuto un impatto sul codice in esecuzione e sulla produzione, ma potessero comunque essere distribuite, consentendo così al ramo principale del repository di fungere da fonte canonica. E le distribuzioni avvenivano più volte al giorno, di solito senza alcun impatto sulla stabilità.

### Quinto passo - Il monitoraggio del server
Quando il carico del server sui server Web diventa troppo elevato, il ridimensionamento automatico aggiunge un nuovo server. Il nuovo server è un'immagine immutabile e precotta realizzata con Spinnaker. E quando il carico del server si esaurisce, il server appena creato viene terminato.

### Obiettivo finale del progetto
E' necessario implementare un processo di consegna continua completamente automatizzato. Ciò significa che non appena gli sviluppatori controllano il loro codice, il processo prende il sopravvento e garantisce che il codice soddisfi tutti i requisiti per essere di qualità di produzione. Quindi consente a una persona di implementare in qualsiasi ambiente con la semplice pressione di un pulsante. Per migliorare il lead time, è necessario rivedere l'intera pipeline di sviluppo, implementazione e operazioni. Devi esaminarlo attentamente e identificare dove si trovano i vincoli, quindi puoi iniziare a pianificare i modi per rimuovere o ridurre tali vincoli. Questo processo dovrebbe essere continuo finché non avrai raggiunto i tuoi obiettivi.

## How DevOps can Improve Stability
1. C'è un cambiamento nella cultura dell'azienda. Le operazioni non erano più il suo silo. Piuttosto, gli ingegneri operativi hanno lavorato con team interfunzionali di sviluppatori, QA e ingegneri della sicurezza, e tutti hanno lavorato per un obiettivo comune.

Questi team interfunzionali hanno permesso ad APU di integrare la qualità nel prodotto. 
> Se il membro delle operazioni nota che una recente modifica sta causando un picco del 30% nell'utilizzo della CPU su tutti i server delle applicazioni, può collaborare direttamente con lo sviluppatore per capire cosa è successo e come risolverlo.

> Se una particolare build non supera l'analisi del codice statico, l'ingegnere della sicurezza può aiutare lo sviluppatore a comprendere e correggere il codice prima che si avvicini alla produzione.

Poiché non ci sono più silos, le barriere alla risoluzione dei problemi sono state abbassate. Questa sorta di team interfunzionale consente il contributo e la collaborazione di tutte le discipline tecniche, consentendo un prodotto più sicuro, stabile e di qualità superiore. Pertanto, una maggiore collaborazione al di fuori del silo ha contribuito a migliorare la qualità del software, il che avrebbe avuto un notevole impatto sulla stabilità.

2. La seconda cosa che ha aiutato è stato l'uso delle metriche. Conoscere la linea di base per le prestazioni del sistema consente agli ingegneri di vedere se le loro modifiche hanno un impatto sul sistema. Ciò consente una maggiore stabilità perché sono in grado di determinare rapidamente se le modifiche stanno causando problemi.

Automatizzato tutto si creando un processo di integrazione continua, sono stati in grado di identificare i problemi prima che entrassero in produzione. Impedire che bug facilmente verificabili raggiungano il sito di produzione ha un evidente impatto positivo sulla stabilità.

Creando un'infrastruttura elastica, hanno avuto un enorme impatto sulla stabilità, perché ora il sito si ridimensionerebbe automaticamente per soddisfare le esigenze del traffico. Utilizzando un modello di server immutabile, hanno ridotto le instabilità garantendo che i server vengano sempre e solo sostituiti, mai modificati. E utilizzando un modello di implementazione blu-verde, hanno garantito una transizione graduale tra le modifiche.

### Obiettivo finale del DevOps engineer
DevOps spinge verso la qualità della cottura nel tuo software. Promuove anche l'automazione di cose come la gestione dell'infrastruttura, consentendo al tuo sito di ridimensionarsi per soddisfare la domanda senza intervento umano. E l'automazione delle distribuzioni le rende prevedibili e coerenti, tratti che tendono ad aiutare con la stabilità.

## How DevOps can Reduce Operational Costs
Le interruzioni di servizio possono diventare molto costose.
Se la disponibilità dei tuoi servizi influisce sui tuoi profitti, devi assicurarti che tali servizi siano il più stabili possibile. Abbiamo parlato di stabilità nella lezione precedente.
Un piano DevOps può migliorare la stabilità.

1. E' necessario realizzare un prodotto molto più stabile, partendo da una migliore qualità del codice e passando attraverso tutte le sue operazioni, che come abbiamo detto possono migliorare i costi operativi.

2. E' necessario migliorare i tempi di consegna implementando un sistema che consente più distribuzioni al giorno, semplificando così l'inserimento delle funzionalità in produzione. Se i tuoi utenti devono aspettare troppo a lungo per le funzionalità che desiderano, potrebbero iniziare a guardare i concorrenti.

3. E' necessario ridurre la quantità di tempo che gli ingegneri dedicavano a lavori non pianificati, consentendo di dedicare la maggior parte del tempo all'aggiunta di valore al software.

4. Infine è necessario ridurre o almeno avrebbero dovuto ridurre, la quantità di stress a cui erano sottoposti gli ingegneri.
