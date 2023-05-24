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
