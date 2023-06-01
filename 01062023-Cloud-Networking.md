# Introduction to cloud network terminology
Ogni volta che ti muovi verso destra le responsabilità diventano del software.
On-Premises IT: Tutto a carico dell'azienda.
Colocation:
Hosting:
IaaS:
PaaS: Dati ed applicazioni a carico del client.
SaaS: Solo i dati sono a carico del client, per esempio SAP.

## VPC
E' il network virtuale, si possono creare molteplici subnet e si possono intercedere fra loro.
Dentro la VPC esistono subnet pubbliche e subnet private, vengono considerate come WLAN.

Una VPC offre un ambiente virtuale privato e personalizzabile all'interno di un servizio di cloud computing, consentendo di creare e gestire la propria rete virtuale con controllo completo sulla configurazione e la sicurezza.

VPC (Virtual Private Cloud) è un servizio di rete offerto da alcuni fornitori di cloud computing, come Amazon Web Services (AWS). Una VPC consente di creare una rete virtuale isolata all'interno dell'infrastruttura cloud del fornitore. Questa rete virtuale funziona come una versione virtuale di una rete di computer tradizionale e offre controllo completo sulla configurazione e la gestione della rete.

Con una VPC, puoi creare e gestire i tuoi componenti di rete, come subnet, routing tables, indirizzi IP e connessioni VPN, all'interno dell'ambiente cloud. Una VPC ti consente di definire la topologia di rete, di configurare le regole di sicurezza e di isolare le risorse all'interno della tua rete virtuale.

Le VPC offrono diversi vantaggi, tra cui:

1. Isolamento: Una VPC fornisce un ambiente isolato e sicuro all'interno del cloud pubblico, consentendo di separare le risorse di rete e proteggere i dati sensibili.

2. Controllo completo: Puoi definire e personalizzare la configurazione di rete, compresi gli indirizzi IP, le subnet e le regole di sicurezza.

3. Connessioni private: Le VPC possono essere connesse alle tue reti locali tramite connessioni VPN o connessioni dedicate, consentendo una connettività sicura tra i tuoi ambienti on-premise e il cloud.

4. Scalabilità: Puoi espandere o ridurre la dimensione della tua VPC in base alle tue esigenze, consentendo una maggiore flessibilità nell'allocazione delle risorse di rete.

Ogni subnet dentro la VPC viene associata al routing table oltre ai private gateway.

## Security group
Segrerare il traffico tramite security Group, ad una determina subnet ci può accedere solo a chi è permesso.
Una security group è un componente fondamentale della sicurezza di una VPC o di un ambiente di cloud computing. Consente di definire e gestire le regole di sicurezza per il traffico di rete verso le risorse, garantendo un controllo granulare e una protezione adeguata delle applicazioni e dei dati all'interno della VPC.

Una security group è un meccanismo di sicurezza utilizzato all'interno di una Virtual Private Cloud (VPC) o di un ambiente di cloud computing per controllare il traffico di rete verso le risorse. Una security group agisce come un firewall virtuale che definisce le regole di sicurezza per il traffico in ingresso e in uscita per le istanze o le risorse all'interno di una VPC.

In pratica, una security group determina quali tipi di traffico di rete sono consentiti o bloccati per una risorsa specifica, come un'istanza di server o un gruppo di server, in base alle regole di sicurezza configurate. Queste regole possono essere basate su protocolli di rete, porte di comunicazione, indirizzi IP o altre caratteristiche del traffico.

Le security group operano a livello di istanza o risorsa e possono essere associate a una o più risorse all'interno della VPC. Le regole definite all'interno di una security group si applicano a tutte le risorse associate ad essa.

Le security group sono flessibili e consentono di configurare regole di sicurezza specifiche per soddisfare le esigenze dell'applicazione o dell'ambiente. Ad esempio, è possibile consentire l'accesso alle porte web (HTTP e HTTPS) solo da determinati indirizzi IP, o consentire solo il traffico SSH da indirizzi IP autorizzati.

## Load Balancer
Un load balancer (bilanciamento del carico) è un componente di rete o di un'infrastruttura di cloud computing che distribuisce in modo equo il carico di lavoro tra più server o risorse. Il suo obiettivo principale è quello di ottimizzare le prestazioni, aumentare l'affidabilità e garantire la scalabilità delle applicazioni e dei servizi online.

Quando viene utilizzato un load balancer, il traffico di rete in ingresso viene distribuito tra più server di destinazione in base a determinati algoritmi o regole configurate. Ciò consente di bilanciare il carico di lavoro tra i server e garantire che nessun server venga sovraccaricato, riducendo così i tempi di risposta e migliorando l'efficienza complessiva del sistema.

I load balancer possono operare a diversi livelli nel modello di rete, come il livello di trasporto (TCP/UDP), il livello applicazione (HTTP/HTTPS) o il livello di contenuto (ad esempio, bilanciatori di carico HTTP che possono analizzare i contenuti delle richieste per prendere decisioni sul routing).

Oltre al bilanciamento del carico, i load balancer possono fornire anche altre funzionalità, come la gestione delle sessioni, la persistenza delle connessioni, la scalabilità automatica, il monitoraggio delle risorse e la gestione delle operazioni di failover in caso di guasti di uno o più server.

L'utilizzo di un load balancer è particolarmente vantaggioso in ambienti ad alta disponibilità e ad alto traffico, in cui è necessario garantire una distribuzione equa del carico di lavoro e una gestione efficiente delle risorse.

## Elastic Load Balancer
Elastic Load Balancer (ELB) è un servizio di bilanciamento del carico fornito da Amazon Web Services (AWS). È progettato per distribuire automaticamente il traffico di rete in entrata tra più istanze di Amazon EC2 (Elastic Compute Cloud) o altri servizi AWS.

L'ELB offre una soluzione scalabile e altamente disponibile per gestire il traffico delle applicazioni, migliorando le prestazioni, la resilienza e la sicurezza. Alcune caratteristiche principali dell'ELB includono:

1. Bilanciamento del carico: L'ELB distribuisce il traffico in modo automatico e intelligente tra le istanze di EC2 o altri endpoint, assicurando che nessuna istanza venga sovraccaricata e consentendo una migliore scalabilità orizzontale.

2. Alta disponibilità: L'ELB è in grado di rilevare le istanze non disponibili e di reindirizzare il traffico alle istanze in funzione. Ciò garantisce che le applicazioni siano sempre accessibili anche in caso di guasto di una o più istanze.

3. Sicurezza: L'ELB supporta la crittografia SSL/TLS per proteggere il traffico di rete tra gli utenti e le applicazioni. Inoltre, è possibile configurare i gruppi di sicurezza per controllare l'accesso alle istanze dietro l'ELB.

4. Monitoraggio e scalabilità: L'ELB offre funzionalità di monitoraggio delle prestazioni e delle metriche di utilizzo. In base al carico di lavoro, è possibile configurare l'autoscaling per aggiungere o rimuovere automaticamente le istanze dietro l'ELB in base alle esigenze di traffico.

5. Supporto per diversi tipi di bilanciamento del carico: L'ELB offre diversi tipi di bilanciamento del carico, come il bilanciamento del carico del livello di applicazione (ALB) che supporta funzionalità avanzate per il routing del traffico basato su URL, cookie e altri criteri.

L'utilizzo di un Elastic Load Balancer semplifica la distribuzione delle applicazioni su più istanze, fornisce una maggiore disponibilità e scalabilità, e riduce la complessità della gestione del traffico di rete.

## Application Load Balancer
Un Application Load Balancer (ALB) è un tipo di bilanciatore di carico fornito da Amazon Web Services (AWS) che opera a livello di applicazione (Layer 7) del modello OSI. È progettato specificamente per distribuire il traffico delle applicazioni in ingresso su più destinazioni, come istanze di Amazon EC2, container, indirizzi IP o funzioni Lambda.

L'Application Load Balancer offre funzionalità avanzate per il routing e la gestione del traffico a livello di applicazione, fornendo maggiore flessibilità e controllo rispetto ai bilanciatori di carico tradizionali. Alcune caratteristiche chiave dell'ALB includono:

1. Routing a livello 7: L'ALB può instradare il traffico in base a vari parametri, tra cui il percorso dell'URL, l'intestazione host, gli header HTTP, le stringhe di query e altro ancora. Ciò consente configurazioni di routing sofisticate, come il routing basato sul percorso o il reindirizzamento del traffico verso diversi gruppi di destinazione in base a condizioni specifiche.

2. Routing basato sul contenuto: L'ALB supporta decisioni di routing basate sul contenuto delle richieste HTTP, consentendo instradamenti intelligenti in base a pattern o criteri specifici all'interno del payload della richiesta.

3. Terminazione SSL/TLS: L'ALB può gestire la crittografia e la decrittografia SSL/TLS, scaricando il carico di lavoro di crittografia dai target di backend. Supporta inoltre la configurazione di certificati SSL e delle relative politiche di sicurezza per la comunicazione sicura con i client.

4. Gruppi di destinazione e monitoraggio della disponibilità: L'ALB utilizza gruppi di destinazione per raggruppare e gestire i target di backend. Esegue regolarmente controlli di disponibilità sui target per garantire che siano disponibili e funzionanti correttamente, instradando automaticamente il traffico solo verso i target sani.

5. Algoritmi di bilanciamento del carico: L'ALB supporta vari algoritmi di bilanciamento del carico, tra cui round robin, least outstanding requests e IP hash, consentendo di scegliere l'algoritmo appropriato in base alle esigenze dell'applicazione.

6. Supporto per WebSockets e HTTP/2: L'ALB può gestire connessioni WebSockets e traffico HTTP/2, consentendo una comunicazione in tempo reale ed efficiente tra client e applicazioni.

L'Application Load Balancer fornisce funzionalità avanzate di routing e bilanciamento del carico a livello di applicazione, rendendolo adatto per architetture moderne e applicazioni basate su microservizi implementate su AWS. Aiuta a distribuire il traffico in modo efficiente, migliorare la disponibilità delle applicazioni e migliorare le prestazioni e la scalabilità complessive delle applicazioni.

## Network Load Balancer
Il Network Load Balancer (NLB) è un tipo di bilanciatore di carico fornito da Amazon Web Services (AWS) che opera a livello di trasporto (Layer 4) del modello OSI. È progettato per distribuire il traffico delle connessioni TCP e UDP in ingresso su più destinazioni, come istanze di Amazon EC2, indirizzi IP o funzioni Lambda.

Il Network Load Balancer offre funzionalità avanzate per il bilanciamento del carico a livello di rete, fornendo alta disponibilità, prestazioni elevate e scalabilità orizzontale. Alcune caratteristiche chiave del NLB includono:

1. Bilanciamento del carico a livello di trasporto: Il NLB distribuisce il traffico in base agli indirizzi IP di origine, di destinazione e ai numeri di porta, consentendo di bilanciare il carico su più destinazioni a livello di trasporto.

2. Bilanciamento del carico su più zone di disponibilità: Il NLB supporta la distribuzione del traffico su diverse zone di disponibilità all'interno di una regione AWS, migliorando la disponibilità delle applicazioni.

3. Adattabilità delle destinazioni: Il NLB può gestire milioni di connessioni simultanee, fornendo prestazioni elevate e scalabilità per le applicazioni ad alto traffico.

4. Monitoraggio della disponibilità delle destinazioni: Il NLB effettua regolarmente controlli di disponibilità sulle destinazioni per garantire che siano sane e funzionanti correttamente, instradando automaticamente il traffico solo verso le destinazioni disponibili.

5. Supporto per connessioni persistente: Il NLB supporta connessioni persistente, consentendo a un client di mantenere la connessione con lo stesso target di destinazione per la durata della sessione.

6. Indirizzo IP statico: Il NLB fornisce un indirizzo IP statico per il bilanciatore di carico, che rimane lo stesso anche durante la scalabilità o la sostituzione delle istanze di destinazione. Ciò semplifica l'integrazione con applicazioni che richiedono indirizzi IP statici.

Il Network Load Balancer è particolarmente adatto per applicazioni che richiedono un alto throughput e una latenza ridotta, come le applicazioni web, i servizi di streaming, i giochi online e le applicazioni IoT. Offre prestazioni elevate, affidabilità e scalabilità per gestire il traffico di rete in modo efficiente e bilanciare il carico su più destinazioni.

## Benefits of the cloud
I benefici del networking nel cloud si riferiscono alle vantaggi che le organizzazioni ottengono nell'utilizzare soluzioni di rete basate sul cloud per supportare le loro operazioni e le esigenze di connettività. Alcuni dei principali vantaggi del cloud networking includono:

1. Scalabilità: Le soluzioni di networking basate sul cloud consentono di scalare facilmente le risorse di rete in base alle esigenze aziendali. È possibile aggiungere o rimuovere capacità di rete in modo rapido e flessibile senza dover effettuare investimenti hardware significativi. Ciò consente alle organizzazioni di adattarsi rapidamente alle fluttuazioni del traffico di rete e di gestire carichi di lavoro in crescita senza interruzioni o degradazione delle prestazioni.

2. Affidabilità: Le infrastrutture di networking cloud sono progettate per essere altamente affidabili. I fornitori di servizi cloud implementano soluzioni di ridondanza e tolleranza ai guasti per garantire che la rete rimanga disponibile anche in caso di problemi hardware o interruzioni. Le reti cloud distribuite globalmente consentono di raggiungere livelli di affidabilità molto elevati, riducendo al minimo i tempi di inattività.

3. Flessibilità geografica: Il networking nel cloud consente di connettere facilmente sedi aziendali distanti geograficamente o di estendere la rete aziendale su scala globale. Le organizzazioni possono creare reti virtuali che coprono più regioni o paesi e collegare facilmente le loro risorse e applicazioni in modo sicuro e affidabile. Ciò facilita la collaborazione tra team distribuiti geograficamente e consente di raggiungere i clienti in tutto il mondo con prestazioni elevate.

4. Sicurezza avanzata: Le soluzioni di networking cloud offrono opzioni avanzate di sicurezza per proteggere le reti e i dati aziendali. I fornitori di servizi cloud implementano misure di sicurezza robuste, come firewall virtuali, monitoraggio del traffico, crittografia dei dati e gestione delle identità e degli accessi. Inoltre, le reti cloud consentono di isolare le risorse e le applicazioni critiche all'interno di reti virtuali private, garantendo che solo gli utenti autorizzati possano accedere a tali risorse.

5. Gestione semplificata: Il networking nel cloud semplifica la gestione delle reti aziendali. Le organizzazioni possono utilizzare strumenti centralizzati per configurare, monitorare e gestire le reti virtuali e le risorse di rete. Questo riduce la complessità operativa e consente di implementare facilmente politiche di rete, regole di sicurezza e altre configurazioni senza la necessità di interventi manuali su dispositivi hardware.

6. Costi ridotti: Utilizzare soluzioni di networking basate sul cloud può comportare un risparmio significativo sui costi rispetto alle infrastrutture tradizionali. Le organizzazioni possono evitare di investire in hardware di rete costoso e di dover gestire l'infrastruttura fisica. Invece, possono pagare solo per le risorse di rete effettivamente utilizzate e beneficiare di modelli di pricing flessibili, come il pay-as-you-go.

In generale, il cloud networking offre alle organizzazioni una maggiore agilità, flessibilità e scalabilità nella gestione delle reti, consentendo loro di concentrarsi sulle proprie attività principali senza dover affrontare le complessità dell'infrastruttura di rete tradizionale.

# 