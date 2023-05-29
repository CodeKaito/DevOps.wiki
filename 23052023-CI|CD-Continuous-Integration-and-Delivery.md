# What is CI?
L'integrazione continua è un processo ed è supportata da persone e software.
Parte del processo di integrazione continua consiste nel creare e testare ogni commit per verificare che tutto funzioni correttamente.
Sono la costruzione e il test che rendono davvero preziosa l'integrazione continua. Il workflow è qualcosa del genere.

Una volta che tutti i test hanno esito positivo, possono eseguire il commit del codice al controllo della versione. A questo punto, un processo automatizzato, solitamente un server di integrazione continua, acquisirà tali modifiche, costruirà il progetto ed eseguirà il test.

## Creating a Development Environment
Un ambiente di sviluppo che rispecchia la produzione aiuta a ridurre i bug.

## Why testing is important?
Tutto il codice dovrebbe essere considerato non funzionante fino a prova contraria, perché non possiamo presumere che il codice funzioni correttamente.
Prima vengono eseguiti i test utili, prima vengono rilevati i problemi. Come minimo, quando si tratta di integrazione continua, dovremmo eseguire i nostri test unitari e di integrazione.

### Unit test
I test unitari sono il livello di test più granulare poiché testano una singola unità di codice. Sono responsabili di determinare se classi, funzioni e metodi si comportano nel modo previsto. I test unitari devono essere veloci in modo da poter fornire agli sviluppatori un feedback immediato. Se uno sviluppatore esegue gli unit test prima e dopo aver apportato modifiche, saprà se una modifica apportata ha causato l'interruzione di qualcosa.

E la seconda ragione è che stiamo cercando di determinare se la logica nel codice funziona correttamente. Quindi, a questo livello di test, assumeremo che le risorse esterne abbiano funzionato correttamente. Queste cose saranno testate a un livello superiore.

Quindi il test a questo livello fornisce un livello di fiducia che le singole funzioni stanno facendo quello che dovrebbero.

### Code Linter
I code linter sono strumenti di valutazione della qualità e possono aiutare a migliorare la qualità del codice identificando problemi noti.

## Database Schema Changes
Quando si scrive o si modifica il codice per un'applicazione, spesso il database dovrà essere modificato per supportare quel codice.
Quando apporti una modifica al codice che dipende dalle modifiche allo schema del database, devi essere in grado di testare tali modifiche.
Ciò significa che devi essere in grado di applicare le modifiche allo schema a tutti i database utilizzati per il test e, infine, per la produzione.

### ORM
ORM è un mapper relazionale a oggetti, il che significa che ti consente di rappresentare il tuo database con le classi nel tuo codice. Usando un ORM, puoi mantenere la tua logica nel codice e averne la versione. E avendo anche le migrazioni dello schema nel codice, ottieni lo stesso vantaggio.

Un ORM e le migrazioni dello schema devono essere abbinati a una strategia per garantire che possiamo fornire e mitigare continuamente il rischio di rottura delle cose. 

### Requisiti ORM
1. Il database dovrebbe essere versionato. Gli strumenti creano una sorta di tabella delle migrazioni che terrà traccia delle modifiche già applicate. 
2. Ogni modifica dello schema dovrebbe essere la propria migrazione. Una migrazione piena di numerose modifiche rende difficile isolare i problemi che dovessero sorgere durante il processo di migrazione.
3. Le modifiche dovrebbero essere non distruttive. Ad esempio, invece di rinominare le colonne, aggiungi una nuova colonna, popolala con i dati di quella vecchia e fai in modo che il tuo codice continui a leggere la vecchia colonna ma scriva su entrambe.
4. E' possibile modificare l'applicazione in modo che utilizzi la nuova colonna. E una volta che tutto sembra a posto, puoi rimuovere quello vecchio.
5. Dobbiamo assicurarci che le colonne appena create utilizzino sane default. Ciò che intendo con questo è che se hai una nuova colonna non annullabile in una tabella esistente con dati già presenti, devi prima assicurarti di impostare un valore per tutti i record esistenti prima di cambiarlo in non annullabile.

>Esempio:
Controlliamo un esempio con Django. Trasformeremo un campo del nome completo in due colonne, un nome e un cognome. Qui nell'interfaccia utente, puoi vedere che abbiamo questo campo del nome completo, ma il gioco è fatto. Quindi, nel codice, aggiungerò questi due campi, nome e cognome. E poi eseguirò il comando per eseguire effettivamente la migrazione. Successivamente applicherò le migrazioni con il comando migrate e ora se esaminiamo nuovamente l'interfaccia utente, abbiamo due nuovi campi, ma sono vuoti. Successivamente, inserirò una migrazione vuota e servirà come punto di ingresso per popolare il campo del nome e del cognome. Quindi eseguirò il comando Crea migrazione per aggiungere una migrazione vuota. E ora incollerò il mio codice pre-scritto in questa migrazione. Ora, una volta eseguita la migrazione e se guardiamo indietro all'interfaccia utente, vedrai che è popolata nelle nostre nuove colonne.

In questo modo, se qualcosa è andato storto durante il processo di migrazione, possiamo mantenere il nostro codice in esecuzione perché non abbiamo ancora rimosso nulla.

## Summarize
L'integrazione continua è una pratica che mira a risolvere i problemi di combinazione di diverse componenti software. La sua importanza deriva dalla necessità di consegnare il software agli utenti finali il più rapidamente possibile, suddividendo il lavoro in piccoli pezzi e coinvolgendo diversi sviluppatori o team. I conflitti di unione, i conflitti di dipendenza e i conflitti logici sono alcuni dei problemi comuni che possono sorgere durante l'integrazione. L'uso di un sistema di controllo delle versioni e di processi automatizzati di compilazione e test del software sono fondamentali per l'integrazione continua. Un server di integrazione continua come Jenkins può aiutare a facilitare il processo. L'obiettivo dell'integrazione continua è mantenere il codice nella linea principale in uno stato eseguibile, risolvendo tempestivamente i problemi che si presentano.

***


# What is Continuous Delivery?
La Continuous Delivery, anche nota come CD, è un modo per creare software in modo che possa essere distribuito in un ambiente specifico ogni volta che lo si desidera. Consiste nell'implementare il software in produzione con un solo comando o un pulsante. 

La Continuous Delivery richiede una serie di test automatizzati, come i test di accettazione, per garantire che il software soddisfi i requisiti e mantenga la funzionalità esistente. 
Se i test automatizzati vengono superati, il software può essere distribuito in un ambiente di test e successivamente sottoposto a test manuali prima di essere distribuito in produzione. 

L'obiettivo della consegna continua è creare un processo di distribuzione prevedibile e noioso, in modo da garantire la massima qualità del software e migliorare la velocità di consegna delle funzionalità agli utenti finali. 

### Benefici della Continuous Delivery
La consegna continua offre benefici come una maggiore qualità del software, un tempo di ciclo più rapido, una migliore gestione delle risorse, un rischio di implementazione ridotto e cicli di feedback più rapidi dai clienti. 

La distribuzione continua è simile alla consegna continua, ma implica l'automazione della distribuzione del software in produzione una volta superati tutti i test. La scelta tra consegna continua e distribuzione continua dipende dalle esigenze aziendali. Per iniziare con la consegna continua, sono disponibili vari strumenti che possono essere adattati alle specificità dell'applicazione, del linguaggio di programmazione, dei framework utilizzati e dell'ambiente di produzione.

## Coding for Continuous Delivery
La consegna continua è un modo per creare software distribuibile in modo costante. Ciò richiede che il codice sia scritto in modo modulare e supporti funzionalità alternative, come i "feature toggles", per gestire le modifiche e le nuove funzionalità. 

L'inversione del controllo è un meccanismo per aumentare la modularità del codice, consentendo la sostituzione di componenti con altri che condividono la stessa interfaccia. Questo rende il codice più testabile e facilita l'implementazione di nuovi moduli. 

Le pratiche di codifica sicura sono importanti per evitare vulnerabilità. Alcune delle principali vulnerabilità secondo OWASP includono problemi di iniezione, autenticazione debole, gestione delle sessioni e cross-site scripting.

### Injection Issues
I problemi di iniezione assumono forme diverse, tuttavia, l'essenza rimane la stessa. Se un utente malintenzionato può inserire un codice o un comando in un campo di input e far eseguire il tuo codice, allora è un passo avanti nell'ottenere un accesso che non dovrebbe avere. Ecco un esempio di SQL injection. Puoi vedere che l'SQL viene costruito dinamicamente e accetta l'input da un utente e lo aggiunge a quel comando SQL.

Se il tuo codice accetta l'input di un utente non attendibile, questo input potrebbe provenire da qualsiasi luogo, un parametro URL, un post-body, un valore di cookie, ecc., allora devi considerare quell'input come dannoso. Se un utente può manipolare il valore in qualsiasi modo, quel valore deve essere trattato come dannoso e dovrai disinfettare l'input.

## Architecting for Continuous Delivery
Monoliti e microservizi e come la loro architettura influisce sulla consegna continua delle applicazioni. 

Un monolite è un'applicazione che contiene tutti i moduli necessari, mentre i microservizi sono servizi discreti che comunicano tramite API. 

### Monolite
I monoliti possono diventare problematici quando diventano troppo grandi e complessi, rallentando i test e le distribuzioni. Inoltre, possono causare il blocco della tecnologia e ostacolare lo sviluppo del software moderno. 

### Microservizi
D'altra parte, i microservizi offrono maggiore modularità e facilitano la distribuzione continua, consentendo a diversi team di lavorare in parallelo. Tuttavia, i microservizi possono diventare scatole nere e richiedono un'attenta gestione delle API per evitare interruzioni. 

### Soluzione
Non c'è un'architettura perfetta, ma è importante considerare la scalabilità, la tracciabilità e l'adattabilità alle future modifiche. I monoliti sono una scelta ragionevole finché non raggiungono i limiti di scalabilità, mentre i microservizi possono aiutare a suddividere l'applicazione in servizi gestibili. Nella prossima lezione, parleremo delle scelte infrastrutturali tra server mutabili e server immutabili.

## Mutable vs. Immutable Servers
Due modelli di gestione dei server: mutabili e immutabili. 

### Mutable version
Nel modello mutabile, i server vengono configurati utilizzando strumenti di gestione della configurazione, consentendo di gestire facilmente le modifiche e garantendo una configurazione coerente. Tuttavia, ci sono alcune sfide, come risolvere eventuali problemi in caso di fallimento di un aggiornamento o una distribuzione.

Mentre un server immutabile offre vantaggi significativi, ci sono anche casi in cui un server mutabile può essere preferibile:

1. Flessibilità: Un server mutabile consente modifiche e aggiornamenti direttamente nel sistema operativo o nelle applicazioni in esecuzione. Questo può essere vantaggioso quando è necessario apportare modifiche rapide o applicare patch senza dover creare un nuovo server.

2. Adattabilità: Un server mutabile può essere facilmente personalizzato per soddisfare esigenze specifiche. È possibile configurare l'ambiente esattamente come richiesto, aggiungendo o rimuovendo componenti a seconda delle esigenze specifiche dell'applicazione o dell'ambiente di sviluppo.

3. Costi di implementazione: Un server mutabile può richiedere meno sforzo iniziale per essere configurato e messo in funzione rispetto a un server immutabile. La creazione di un'infrastruttura completamente immutabile può richiedere un investimento più significativo in termini di tempo e risorse.

4. Aggiornamenti incrementali: Con un server mutabile, è possibile applicare aggiornamenti e patch incrementali senza dover ricreare completamente il server. Questo può essere utile quando si desidera mantenere il server attivo e operativo senza dover effettuare una sostituzione completa.

5. Migrazione graduale: In alcuni scenari, una transizione completa a un ambiente immutabile potrebbe non essere praticabile o vantaggiosa. Un server mutabile offre la possibilità di una migrazione graduale, consentendo di apportare modifiche e miglioramenti step by step senza interrompere completamente l'ambiente esistente.

È importante considerare il contesto specifico e le esigenze dell'ambiente quando si valuta se utilizzare un server mutabile o immutabile. Entrambi gli approcci hanno vantaggi e limitazioni, e la scelta dipenderà dalle esigenze di scalabilità, sicurezza, flessibilità e facilità di gestione dell'infrastruttura.

### Immutable version
Il modello immutabile rappresenta l'evoluzione della gestione della configurazione. Una volta che un server raggiunge uno stato noto, viene creata un'immagine del server che viene utilizzata per distribuzioni future. Ciò offre maggiore fiducia e facilità di ridimensionamento. Inoltre, le modifiche possono essere facilmente reversibili utilizzando immagini precedenti del server. Sebbene ci siano alcune sfide come tempi di compilazione più lunghi e la necessità di utilizzare strumenti aggiuntivi per la cottura e la distribuzione delle immagini, il modello immutabile offre una configurazione consolidata e testata.

1. Il codice e il sistema operativo vengono testati insieme e una volta che funzionano la configurazione rimane quella.
2. Quando la configurazione di un server raggiunge uno stato noto, viene creata un'immagine del server che viene utilizzata per distribuzioni future.
3. Il server immutabile garantisce fiducia e sicurezza in quanto, essendo immutabili non si possono fare modifiche, se hai bisogno di fare una modifica, crei un'altro server.
4. Ha la peculiarità di essere anche scalabile, In quanto è possibile creare nuove istanze del server con la stessa configurazione e distribuire il carico.

Entrambi i modelli sono validi, a condizione che si utilizzino server Phoenix, che possono essere riprodotti facilmente. Tuttavia, sì preferisce il modello immutabile perché il codice e il sistema operativo vengono testati insieme e una volta che funzionano, la configurazione rimane costante. Questo richiede un po' di tempo aggiuntivo nella fase di distribuzione iniziale per creare le immagini del server, ma le modifiche successive e il ridimensionamento sono più semplici.

## Deployment methods
Due strategie di distribuzione: blu-verde e canary. 

### Blu-Green Strategy
La strategia blu-verde prevede l'utilizzo di due ambienti, blu e verde, con un meccanismo di routing per dirigere il traffico. È possibile distribuire nuove versioni nell'ambiente blu e, se tutto funziona correttamente, passare il traffico da verde a blu. Questa strategia consente di scambiare gli ambienti con un interruttore e facilita il rollback in caso di problemi.

Nel caso della distribuzione blu-verde con Amazon Web Services (AWS), viene utilizzato un sistema di bilanciamento del carico elastico collegato a due gruppi di server, blu e verde. Le istanze creano un tag per identificare le macchine da aggiornare. È possibile passare dall'ambiente verde a quello blu e viceversa.

### Canary Strategy
La strategia delle distribuzioni canary prevede di distribuire l'ultima versione del software a un gruppo limitato di utenti, selezionati in modo casuale o basati su attributi specifici. L'obiettivo è rilevare eventuali problemi in modo tempestivo. Monitorando le metriche dei canary rispetto a una linea di base, è possibile valutare il loro stato e decidere se incrementare l'implementazione o rimuovere i server canary.

Queste strategie sono finalizzate a ridurre al minimo i tempi di inattività durante la distribuzione del software.

## Continuous Delivery Tools
La Continuous Delivery non riguarda solo gli strumenti, ma anche le persone e le pratiche coinvolte.

Alcuni server di automazione usati per la Continuous Delivery.
### Jenkins
Jenkins è un server di automazione open source che supporta numerosi plug-in.
### Travis CI
Travis CI offre un'interfaccia pulita e facile da usare, con una versione ospitata gratuita per progetti open source. 
### GoCD
GoCD è un altro server di distribuzione continua open source con una pipeline intuitiva. TeamCity è un server proprietario con molte funzionalità integrate, consigliato per lo sviluppo di Windows. L'autore suggerisce di cercare un server di automazione estendibile tramite plugin.

Strumenti di gestione della configurazione. 
### Ansible
Ansible è un preferito per le attività basate su Linux e permette di definire attività in un playbook YAML. 
### Chef
Chef è basato su Ruby e utilizza un DSL Ruby per scrivere attività. Puppet consente di specificare lo stato desiderato del server o dell'infrastruttura. PowerShell DSC è uno strumento di configurazione dello stato desiderato di Microsoft per l'ambiente Windows.

Server Immutabili
### Packer di HashiCorp
Packer di HashiCorp consente di creare diverse immagini macchina da una singola configurazione. 
### Spinnaker
Spinnaker, reso open source da Netflix, consente di cucinare e distribuire immagini di macchine.

Inoltre alcuni container usati come server immutabili: LXC, Docker e Rocket.

## Summarize
1. se hai intenzione di fornire il codice regolarmente durante il giorno, deve essere in grado di funzionare, anche se alcune funzionalità non sono complete.

2. le pratiche di codifica modulare renderanno il codice più facile da testare e mantenere.

3. la sicurezza deve essere considerata durante l'intero ciclo di vita del software.

4. inizia quasi tutto il nuovo sviluppo come un monolite.

5. eseguire gradualmente il refactoring di monoliti troppo grandi in microservizi.

6. i server immutabili sono fantastici, tuttavia anche i server mutabili possono funzionare purché tu stia attento a garantire che non siano server a fiocco di neve.

7. ci sono molte opzioni per distribuzioni con tempi di inattività ridotti o nulli, come blu, verde e canary.

8. l'elenco di strumenti esistenti in DevOps e lo spazio Continuous Delivery è più lungo della Grande Muraglia cinese. Beh, non proprio, ma è piuttosto lungo.

9. il tuo processo CD dovrebbe rendere le tue uscite così noiose che potresti anche non sapere che le nuove modifiche sono state implementate.

10. infine, tutte le aziende considerate unicorni utilizzano pratiche di consegna continua e non è un segreto il motivo.
