# Cosa sono i containers?
I contenitori sono strumenti potenti nella tecnologia attuale, in grado di semplificare lo sviluppo e le operazioni, ridurre i costi aziendali e facilitare la vita degli sviluppatori, inoltre sono una tecnologia che consente di eseguire più istanze di sistemi operativi su una singola macchina in modo rapido e sicuro.
Tuttavia, richiedono una comprensione del nuovo paradigma e l'implementazione di un'architettura specifica per sfruttarne appieno le funzionalità.

I contenitori sono essenzialmente macchine virtuali leggere che utilizzano il kernel del sistema operativo Linux anziché virtualizzare un intero sistema operativo. Ciò consente di eseguire solo il software necessario, evitando l'uso eccessivo di risorse. Per garantire l'isolamento tra i contenitori e impedire l'interferenza tra di essi e con il sistema sottostante, il kernel di Linux è stato potenziato con funzionalità di sicurezza.

## Introduzione a Docker
Uno dei principali strumenti per lavorare con i contenitori è Docker, che semplifica la definizione, la gestione e l'utilizzo dei container Linux attraverso file di testo chiamati Dockerfile. Docker crea immagini a strati, in cui ciascun passaggio aggiunge o configura software specifico. Le immagini Docker possono essere eseguite in contenitori e replicati per creare sistemi distribuiti.

I contenitori possono essere collegati in rete per consentire la comunicazione tra di essi e la creazione di sistemi complessi composti da molteplici contenitori. L'implementazione dei contenitori può variare a seconda del sistema operativo, ma Docker è uno dei principali strumenti utilizzati.

È possibile eseguire contenitori Linux su Mac o Windows utilizzando una leggera VM Linux che ospita il kernel, offrendo i vantaggi dei container, anche se con una leggera penalizzazione delle prestazioni. Inoltre, Microsoft ha sviluppato i contenitori Windows per l'esecuzione di software Windows all'interno di contenitori. Tuttavia, l'esecuzione di contenitori Windows su Mac o Linux non è attualmente supportata.

