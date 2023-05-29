# Cosa sono i containers?
I contenitori sono strumenti potenti nella tecnologia attuale, in grado di semplificare lo sviluppo e le operazioni, ridurre i costi aziendali e facilitare la vita degli sviluppatori, inoltre sono una tecnologia che consente di eseguire più istanze di sistemi operativi su una singola macchina in modo rapido e sicuro.
Tuttavia, richiedono una comprensione del nuovo paradigma e l'implementazione di un'architettura specifica per sfruttarne appieno le funzionalità.

I contenitori sono essenzialmente macchine virtuali leggere che utilizzano il kernel del sistema operativo Linux anziché virtualizzare un intero sistema operativo. Ciò consente di eseguire solo il software necessario, evitando l'uso eccessivo di risorse. Per garantire l'isolamento tra i contenitori e impedire l'interferenza tra di essi e con il sistema sottostante, il kernel di Linux è stato potenziato con funzionalità di sicurezza.

## Introduzione a Docker
Uno dei principali strumenti per lavorare con i contenitori è Docker, che semplifica la definizione, la gestione e l'utilizzo dei container Linux attraverso file di testo chiamati Dockerfile. Docker crea immagini a strati, in cui ciascun passaggio aggiunge o configura software specifico. Le immagini Docker possono essere eseguite in contenitori e replicati per creare sistemi distribuiti.

I contenitori possono essere collegati in rete per consentire la comunicazione tra di essi e la creazione di sistemi complessi composti da molteplici contenitori. L'implementazione dei contenitori può variare a seconda del sistema operativo, ma Docker è uno dei principali strumenti utilizzati.

È possibile eseguire contenitori Linux su Mac o Windows utilizzando una leggera VM Linux che ospita il kernel, offrendo i vantaggi dei container, anche se con una leggera penalizzazione delle prestazioni. Inoltre, Microsoft ha sviluppato i contenitori Windows per l'esecuzione di software Windows all'interno di contenitori. Tuttavia, l'esecuzione di contenitori Windows su Mac o Linux non è attualmente supportata.

## Perchè usare Containers?
I container sono un paradigma di sviluppo che offre vantaggi significativi rispetto alle macchine virtuali. Oltre alla maggiore velocità di esecuzione, i container semplificano e accelerano varie attività di sviluppo e operative, come il testing, il DevOps e la distribuzione continua. 

Il ciclo di feedback rapido consentito dai container favorisce una migliore scrittura del codice e riduce la risoluzione dei problemi legati alle differenze di ambiente. I container consentono anche di coinvolgere facilmente persone non tecniche nel testing del software. Nel contesto del DevOps, i container semplificano la distribuzione continua e consentono di effettuare aggiornamenti senza interrompere il servizio. 

### L'orchestrazione dei Container
Inoltre, l'orchestrazione dei container facilita la scalabilità dell'applicazione in base al traffico. Se l'applicazione è basata su microservizi, l'orchestrazione offre un controllo dettagliato sull'attivazione e la disattivazione dei servizi. Anche se richiede tempo e impegno iniziale per containerizzare un'applicazione e adattare i processi di sviluppo, i vantaggi a lungo termine includono una scrittura del codice migliorata, un feedback più ampio e una gestione semplificata delle applicazioni.

## Come funziona un Container?
Containerizzare un'app non è semplicemente scrivere un dockerfile, ma richiede la suddivisione dell'app in microservizi.
La containerizzazione richiede sia modifiche tecniche all'app che cambiamenti nel modo di lavorare del team.

### I microservizi dei Container
I microservizi sono parti indipendenti dell'app che comunicano tra loro tramite API. La containerizzazione semplifica la gestione dei microservizi e consente loro di trarre vantaggio dai container. I container devono essere senza stato ed effimeri, e i dati persistenti devono essere archiviati in volumi separati. La progettazione dell'app come microservizi containerizzati permette di scalare orizzontalmente i servizi per gestire un carico elevato. 

### 12-Factor Application
Inoltre, si menziona il framework 12-Factor Application come guida per la creazione di app containerizzate, che include principi come la gestione dei log, l'esposizione dei microservizi e il mantenimento dei servizi senza stato.

## Virtualizzazione vs Containerization
L'opzione di utilizzare la containirizzazione all'interno di una virtualizzazione può offrire diversi vantaggi rispetto all'uso esclusivo di una singola tecnologia di virtualizzazione o di sola containirizzazione. Ecco alcuni motivi per cui questa combinazione può essere preferibile:

1. Isolamento e flessibilità: La virtualizzazione fornisce un alto grado di isolamento tra le macchine virtuali (VM) consentendo l'esecuzione di diversi sistemi operativi. D'altra parte, la containirizzazione offre isolamento a livello di processo all'interno di un sistema operativo condiviso. Utilizzando entrambe le tecnologie, è possibile ottenere un isolamento più completo dei servizi e delle applicazioni, consentendo una maggiore flessibilità nella scelta di quali componenti eseguire all'interno di VM o container.

2. Ottimizzazione delle risorse: La virtualizzazione consente di utilizzare al meglio le risorse hardware, consentendo l'esecuzione di più VM su un singolo server fisico. Tuttavia, le VM richiedono un overhead aggiuntivo in termini di risorse di sistema. L'uso dei container all'interno delle VM permette di ottimizzare ulteriormente l'utilizzo delle risorse, consentendo l'esecuzione di più applicazioni all'interno di un singolo sistema operativo condiviso.

3. Velocità e leggerezza: I container sono noti per la loro leggerezza e avvio rapido. Utilizzando la virtualizzazione per ospitare i container, è possibile ottenere un avvio più veloce delle applicazioni e una maggiore efficienza nell'utilizzo delle risorse rispetto all'avvio di una VM completa. Ciò è particolarmente utile in scenari in cui è necessario ridurre il tempo di avvio e risposta delle applicazioni.

4. Gestione semplificata: La combinazione di virtualizzazione e containirizzazione può semplificare la gestione dell'infrastruttura. La virtualizzazione offre funzionalità di gestione centralizzata per le VM, consentendo il provisioning, la migrazione e il bilanciamento del carico. L'uso dei container all'interno delle VM permette di gestire in modo più granulare le applicazioni e i servizi, semplificando il rilascio, l'aggiornamento e la scalabilità delle singole componenti.

5. Ecosistema e supporto: Le tecnologie di virtualizzazione e containirizzazione sono ampiamente adottate e supportate dalla comunità e dalle aziende. Utilizzare entrambe le tecnologie offre la possibilità di sfruttare le risorse, gli strumenti e le best practice disponibili per entrambe le tecnologie, garantendo un ambiente più completo e supportato.

In definitiva, l'uso della containirizzazione all'interno di una virtualizzazione può offrire un ambiente più flessibile, efficiente e gestibile, consentendo di sfruttare al meglio le caratteristiche di entrambe le tecnologie. La scelta dipenderà dalle specifiche esigenze dell'applicazione, delle prestazioni, della sicurezza e della gestione dell'infrastruttura.

## Virtualizzazione
La virtualizzazione è una tecnologia che consente di creare e gestire risorse virtuali, come computer, server, dispositivi di rete o sistemi operativi, all'interno di un ambiente condiviso. In sostanza, la virtualizzazione consente di eseguire più istanze di sistemi operativi o applicazioni su un unico hardware fisico.

Nell'ambito della virtualizzazione, il software chiamato "hypervisor" o "Virtual Machine Monitor (VMM)" crea e gestisce le macchine virtuali (VM). Una VM è un'istanza isolata e autonoma di un sistema operativo che può eseguire applicazioni e processi come se fosse un computer fisico separato. L'hypervisor permette alle VM di condividere le risorse hardware del server fisico in modo efficiente, assegnando loro CPU, memoria, spazio di archiviazione e risorse di rete.

Ci sono due tipi principali di virtualizzazione:

1. Virtualizzazione del sistema: In questo tipo di virtualizzazione, l'intero sistema operativo, incluso il kernel, viene virtualizzato. Le VM create utilizzano un hypervisor di tipo 1 o "bare metal" che viene installato direttamente sull'hardware del server. Esistono anche hypervisor di tipo 2 o "hosted" che richiedono un sistema operativo ospite preinstallato. La virtualizzazione del sistema consente di eseguire diversi sistemi operativi su un unico server fisico.

2. Virtualizzazione dell'applicazione: Questo tipo di virtualizzazione consente di eseguire le applicazioni in ambienti virtualizzati, isolati dal sistema operativo ospite. I container sono una forma popolare di virtualizzazione dell'applicazione. Utilizzando tecnologie come Docker, è possibile creare, distribuire e gestire container leggeri che contengono tutte le dipendenze necessarie per l'esecuzione dell'applicazione. I container condividono il kernel del sistema operativo ospite, il che li rende più leggeri rispetto alle VM.

La virtualizzazione offre numerosi vantaggi, tra cui:

1. Consolidamento: Consente di eseguire più carichi di lavoro su un unico server fisico, riducendo così il numero di server richiesti e ottimizzando l'utilizzo delle risorse hardware.

2. Isolamento: Le VM sono isolate l'una dall'altra, fornendo una maggiore sicurezza e protezione. Un errore o un problema in una VM non influisce sulle altre VM o sul sistema ospite.

3. Scalabilità: È possibile aumentare o ridurre le risorse allocate alle VM in base alle esigenze di carico di lavoro, consentendo una scalabilità più flessibile.

4. Migrazione: Le VM possono essere facilmente spostate da un server fisico all'altro senza interruzioni di servizio, consentendo la migrazione dei carichi di lavoro tra server o la gestione del bilanciamento del carico.

5. Testing e sviluppo: La virtualizzazione offre un ambiente sicuro per testare nuove configurazioni di sistema, applicazioni o aggiornamenti software senza influire sulla produzione.

6. Ridondanza e ripristino di emergenza: Le VM possono essere replicate su server diversi, consentendo una rapida ripresa in caso di guasti hardware o problemi di disponibilità.

In definitiva, la virtualizzazione consente di ottenere un utilizzo efficiente delle risorse hardware, una maggiore flessibilità nell'esecuzione delle applicazioni e una gestione semplificata dell'infrastruttura informatica.

## Virtualizzazione vs Paravirtualizzazione
La differenza principale tra la virtualizzazione tradizionale e la paravirtualizzazione riguarda il modo in cui il sistema operativo all'interno della macchina virtuale interagisce con l'hardware fisico sottostante.

Nella virtualizzazione tradizionale, viene utilizzato un hypervisor di tipo 1 o "bare metal" che virtualizza completamente l'hardware del server. Le macchine virtuali (VM) eseguono sistemi operativi non modificati e interagiscono con l'hypervisor come se fosse un hardware fisico. L'hypervisor gestisce l'accesso all'hardware e fornisce l'astrazione necessaria per far sembrare che ogni VM abbia una propria istanza dedicata di risorse hardware, come CPU, memoria e dispositivi di archiviazione.

D'altra parte, la paravirtualizzazione coinvolge una collaborazione tra il sistema operativo all'interno della macchina virtuale e l'hypervisor. Nel caso della paravirtualizzazione, il sistema operativo ospite all'interno della VM è modificato per essere consapevole dell'esecuzione in un ambiente virtualizzato. Questo significa che il sistema operativo ospite utilizza interfacce specializzate, chiamate interfacce paravirtualizzate, per comunicare direttamente con l'hypervisor e accedere all'hardware sottostante. L'hypervisor fornisce le interfacce paravirtualizzate e coordina l'accesso alle risorse hardware da parte delle VM.

La paravirtualizzazione offre alcuni vantaggi rispetto alla virtualizzazione tradizionale:

1. Prestazioni: Poiché il sistema operativo ospite è consapevole dell'ambiente virtualizzato, può comunicare direttamente con l'hypervisor e accedere all'hardware in modo più efficiente. Ciò può portare a prestazioni superiori rispetto alla virtualizzazione tradizionale, soprattutto in carichi di lavoro intensivi.

2. Flessibilità: La paravirtualizzazione può consentire funzionalità avanzate come la migrazione delle VM in tempo reale e il bilanciamento del carico, poiché il sistema operativo ospite e l'hypervisor lavorano insieme per gestire queste operazioni.

3. Supporto di sistemi operativi legacy: Poiché la paravirtualizzazione richiede modifiche al sistema operativo ospite, può essere utilizzata per eseguire sistemi operativi legacy che non sono progettati per la virtualizzazione tradizionale.

4. Affidabilità e sicurezza: La collaborazione tra il sistema operativo ospite e l'hypervisor consente un maggiore controllo sulla sicurezza e la gestione delle risorse, migliorando l'affidabilità complessiva del sistema.

Tuttavia, la paravirtualizzazione presenta anche alcune limitazioni. Richiede la modifica del sistema operativo ospite per supportare le interfacce paravirtualizzate e quindi non è compatibile con tutti i sistemi operativi. Inoltre, richiede una maggiore coordinazione tra il sistema operativo ospite e l'hypervisor, che potrebbe comportare una complessità aggiuntiva nella gestione delle VM.

In sintesi, mentre la virtualizzazione tradizionale virtualizza completamente l'hardware del server per consentire l'esecuzione di sistemi operativi non modificati, la paravirtualizzazione richiede una collaborazione tra il sistema operativo ospite e l'hypervisor attraverso interfacce specializzate per ottenere prestazioni ottimizzate e funzionalità avanzate. La scelta tra virtualizzazione tradizionale e paravirtualizzazione dipende dalle esigenze specifiche dell'ambiente e dei carichi di lavoro.