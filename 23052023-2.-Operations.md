# Disponibilità
Si evidenzia che la disponibilità implica che un sistema sia attivo, funzionante e utilizzabile. 
### Importanza della disponibilità
La ragione per cui la disponibilità è importante dipende dal contesto e può riguardare fattori come il denaro, la sicurezza e le informazioni. Tuttavia, non tutti i sistemi richiedono un'alta disponibilità a causa di vincoli reali come l'importanza del sistema stesso o il costo associato. Alcuni dei motivi per cui i sistemi possono diventare non disponibili includono bug del software, sovraccarico dei componenti, disastri naturali, guasti hardware e attacchi di utenti malintenzionati.

## Alta disponibilità
La disponibilità dei sistemi e di come creare sistemi altamente disponibili. Si analizzano i cinque motivi comuni per cui i sistemi possono diventare non disponibili: bug del software, sovraccarico dei componenti, disastri naturali, guasti hardware e utenti malintenzionati. Per ogni motivo, vengono presentate strategie per migliorare la disponibilità.

### Bug del software
Per affrontare i bug del software, si consiglia di implementare strategie di integrazione continua e distribuzione continua, che includono numerosi test e la distribuzione senza interrompere i server in esecuzione. Vengono menzionati i concetti di distribuzioni blu-green e canary come possibili approcci.
### Sovraccarico dei componenti
Per gestire il sovraccarico dei componenti, si suggerisce di ridimensionare il sistema in base alla quantità di traffico. Si fa riferimento all'utilizzo del ridimensionamento verticale o orizzontale a seconda delle esigenze.
### Interruzioni da natural disaster
Per prevenire interruzioni causate da disastri naturali, si consiglia di creare un ambiente in una regione geografica diversa. Questo ambiente può essere sempre attivo e sincronizzare una copia di sola lettura del database o può essere un piano di ripristino di emergenza.
### Guasti hardware
Per affrontare i guasti hardware, si consiglia di implementare la ridondanza, che prevede l'uso di componenti di backup per sostituire quelli guasti. Si menziona l'utilizzo di alimentatori ridondanti, dischi rigidi ridondanti e database ridondanti.
### Attacchi hacker
Per proteggersi dagli utenti malintenzionati e dagli attacchi denial of service, si suggerisce di ridurre la superficie di attacco attraverso l'uso di firewall e di bilanciatori di carico. Si menzionano anche servizi come Route 53 e CloudFront che possono aiutare a mitigare gli attacchi nel cloud.

Infine, viene presentato un esempio di progetto di sistema che mostra come aumentare la disponibilità attraverso l'aggiunta di server ridondanti e la creazione di un ambiente con mirroring in un data center diverso. Si discute anche della differenza tra un sito freddo, caldo e caldo nel contesto del ripristino di emergenza.

Si sottolinea che la progettazione di sistemi altamente disponibili richiede ulteriori considerazioni e pianificazioni, soprattutto per i siti critici e ad alto traffico.

### Disponibilità - Riassunto 
1. Don't over engineer. È necessario considerare i vincoli del mondo reale quando si progettano i sistemi.
2. Quando è necessaria un'elevata disponibilità, evitare i singoli punti di errore con la ridondanza. Ciò include a livello di componente e a livello di ambiente. Per componente intendo cose come server, database, ecc. E per ambiente intendo il sistema completo, quindi avere un mirror di quell'ambiente in esecuzione in un'altra posizione.
3. Il livello di disponibilità è una decisione aziendale, non tecnica.
4. Comprendi le percentuali. Ad esempio, vorrai conoscere la differenza tra il 99,95% e il 99,99% di uptime.

## Scalability
La scalabilità si riferisce alla capacità di un sistema di crescere in modo da mantenere le prestazioni sotto un carico di lavoro aggiuntivo. Un esempio di mancanza di scalabilità è un camioncino dei gelati che non può soddisfare la richiesta di centinaia di persone in fila. 
### Ridimensionamento
Il ridimensionamento può avvenire in due modi: ridimensionamento verticale (aumento delle risorse su un server esistente) e ridimensionamento orizzontale (aggiunta di server aggiuntivi per distribuire il carico). Netflix è un esempio di un sistema che scala aggiungendo nuovi server per gestire il traffico. Il ridimensionamento richiede un'infrastruttura tecnologica che supporti la distribuzione delle risorse e lo stato centralizzato. Il cloud computing semplifica il ridimensionamento automatico grazie a funzionalità offerte da piattaforme come AWS, Azure e Google Cloud. La creazione di sistemi scalabili senza il cloud può essere costosa. Il ridimensionamento consente di aggiungere risorse quando necessario e rimuoverle quando non più necessarie. La scalabilità migliora l'affidabilità del sistema.

## Security
La sicurezza è spesso trascurata o gestita in modo isolato dalla squadra degli ingegneri della sicurezza. Tuttavia, la sicurezza deve essere una responsabilità di tutti e gli ingegneri operativi svolgono un ruolo importante nel garantire la protezione dei sistemi. Alcuni dei problemi di sicurezza che devono affrontare includono la prevenzione degli attacchi denial of service distribuiti (DDoS) e la mitigazione degli attacchi web comuni come l'iniezione di SQL e il cross-site scripting.

Per mitigare gli attacchi DDoS, si possono adottare diverse best practice come l'utilizzo di edge locations per distribuire il traffico, l'implementazione di firewall per applicazioni web e l'uso di bilanciatori di carico per ridistribuire il carico tra i server. Ridurre al minimo la superficie di attacco e distribuire le risposte tramite edge caching sono obiettivi importanti. Gli attacchi web comuni possono essere affrontati tramite l'adozione di firewall per applicazioni web, che filtrano molte richieste prima che raggiungano l'applicazione.

Un altro problema di sicurezza che gli ingegneri operativi devono gestire è la gestione delle patch. Mantenere i server e il software aggiornati con le ultime patch è fondamentale per evitare vulnerabilità e attacchi. L'uso di strumenti di gestione della configurazione può semplificare la gestione delle patch e l'aggiornamento del software.

## Infrastructure as code
L'IaC è una tecnica che ci permette di definire l'infrastruttura in un formato testuale, come un linguaggio di programmazione o una notazione di configurazione come YAML o JSON.

L'uso dell'IaC ci consente di creare e gestire rapidamente e in modo prevedibile i sistemi, garantendo coerenza e facilitando la riproducibilità degli ambienti. Possiamo specificare come dovrebbe essere l'ambiente e utilizzare strumenti IaC per creare effettivamente quell'ambiente. Questo ci permette di apportare modifiche in modo coerente e controllato.

L'IaC serve anche come fonte canonica per i cambiamenti nell'ambiente, evitando modifiche manuali che potrebbero causare incoerenze. Inoltre, l'infrastruttura come codice ci consente di controllare e versionare i cambiamenti, facilitando il rollback in caso di problemi.

L'uso dell'IaC porta a una maggiore coerenza, risparmio di tempo e denaro. Ci permette di gestire sistemi complessi e di implementare modifiche in modo efficiente. Esistono vari strumenti IaC disponibili, sia di terze parti come Chef, Puppet e Ansible, sia forniti direttamente dai servizi cloud come CloudFormation di AWS, Deployment Manager di Google Cloud e i modelli di risorse di Azure.

L'IaC è diventato una parte essenziale della gestione dell'infrastruttura software moderna e gli ingegneri operativi devono comprenderne i concetti di base. I futuri corsi potrebbero approfondire ulteriormente questi strumenti, ma i principi fondamentali dell'IaC rimarranno gli stessi.

## Monitoraggio delle Prestazioni e delle Risorse
Anche le applicazioni più semplici sono composte da diverse parti mobili che generano una grande quantità di dati e registri. È fondamentale comprendere il funzionamento del sistema e identificare eventuali problemi di prestazioni. Il monitoraggio ci consente di valutare lo stato di salute del sistema e fornisce una base per miglioramenti futuri.

### Cos'è il monitoraggio?
Il monitoraggio è il processo di misurazione e valutazione delle prestazioni e delle risorse di un sistema. Consente di raccogliere dati quantitativi sulle diverse componenti del sistema e identificare eventuali problemi o aree di miglioramento.

### Cosa monitorare?
Durante il monitoraggio del sistema, è necessario prestare attenzione a diversi aspetti:

Prestazioni dell'applicazione: È importante capire come il codice dell'applicazione si comporta e identificare eventuali problemi di prestazioni. Uno strumento di monitoraggio delle prestazioni dell'applicazione (APM) può fornire una visione dettagliata delle attività del codice, come i metodi chiamati e le query SQL eseguite.

Prestazioni del server: È essenziale monitorare le risorse del server, come l'utilizzo della memoria, l'IO del disco e della rete, nonché i processi in esecuzione. Ci sono vari strumenti di monitoraggio del server disponibili, come New Relic, AppDynamics, Splunk e Nagios.

Risorse cloud: Se si utilizzano risorse cloud come AWS Lambda o Google Container Engine, è importante monitorarle per garantire prestazioni accettabili. I fornitori di servizi cloud offrono strumenti come CloudWatch di AWS e Stackdriver di Google per monitorare e gestire le risorse cloud.

Registri: La gestione centralizzata dei registri è fondamentale per ottenere una visione completa di ciò che accade nel sistema. Strumenti come Loggly, Splunk e Papertrail consentono di raccogliere e analizzare i registri per identificare avvisi, errori e minacce alla sicurezza.

### Avvisi
Una volta raccolti i dati e i registri del sistema, è possibile impostare avvisi per essere notificati in caso di condizioni anomale. Strumenti come PagerDuty e VictorOps aiutano a gestire il flusso di avvisi e garantire che le persone giuste siano coinvolte nella risoluzione dei problemi.

In conclusione, il monitoraggio è essenziale per comprendere e migliorare le prestazioni del sistema. Utilizzando gli strumenti appropriati per monitorare le prestazioni dell'applicazione, del server, delle risorse cloud e per gestire i registri e gli avvisi, sarà possibile prendere decisioni informate e affrontare prontamente eventuali problemi che possono sorgere.

## System Performance
Le prestazioni di un sistema sono la velocità e l'efficienza con cui il sistema risponde alle richieste degli utenti. È fondamentale per gli ingegneri operativi comprendere e migliorare le prestazioni di un'applicazione web. In questa lezione, discuteremo delle operazioni di monitoraggio delle prestazioni e di come identificare e risolvere i problemi di prestazioni.

### Perché le prestazioni sono importanti?
Le prestazioni sono cruciali perché gli utenti di oggi hanno grandi aspettative in termini di velocità di caricamento e reattività delle applicazioni. Siti e servizi come Google, Netflix e Amazon hanno instillato negli utenti un'aspettativa di prestazioni elevate. Se un'applicazione è lenta nel rispondere alle richieste degli utenti, è probabile che gli utenti perdano interesse e abbandonino il sito. Pertanto, migliorare le prestazioni del sistema è fondamentale per fornire un'esperienza utente positiva e mantenere gli utenti impegnati.

### Misurare le prestazioni del sistema
La misurazione delle prestazioni effettive del sistema è essenziale per identificare i problemi e apportare miglioramenti. Il monitoraggio delle prestazioni fornisce dati quantificabili che indicano il tempo richiesto per elaborare le richieste degli utenti. Senza dati concreti, la valutazione delle prestazioni è soggettiva e basata sulla percezione individuale. È necessario implementare soluzioni di monitoraggio per ottenere dati accurati sulle prestazioni del sistema.

### Impostare obiettivi di prestazioni
Oltre alla misurazione delle prestazioni effettive, è importante stabilire obiettivi di prestazioni per il sistema. Questi obiettivi dovrebbero essere definiti in base alle esigenze aziendali e alle aspettative degli utenti. Una volta definiti gli obiettivi, i dati raccolti dal monitoraggio possono essere utilizzati per identificare le aree di miglioramento e rimuovere eventuali colli di bottiglia.

### Individuare e risolvere i problemi di prestazioni
Ci sono diverse cause comuni di problemi di prestazioni del sistema, come il bilanciamento del carico inefficace, il codice dell'applicazione lento, le query di database inefficienti e l'utilizzo eccessivo delle risorse come CPU e memoria. È necessario esaminare attentamente l'architettura dell'applicazione e individuare le aree in cui si verificano i problemi di prestazioni. Gli strumenti di monitoraggio delle prestazioni come APM e servizi come PageSpeed Insights di Google possono aiutare nell'identificazione e nella risoluzione di questi problemi.
### Prossimi passi
1. Implementare uno strumento di monitoraggio delle prestazioni dell'applicazione (APM) per ottenere dati accurati sulle prestazioni del sistema.
2. Stabilire obiettivi di prestazioni in base alle esigenze aziendali e alle aspettative degli utenti.
3. Utilizzare gli strumenti di monitoraggio e analisi per identificare le cause dei problemi di prestazioni, come il bilanciamento del carico inefficiente, il codice lento dell'applicazione o le query di database inefficienti.
4. Effettuare le modifiche necessarie per migliorare le prestazioni del sistema, come ottimizzare il codice, migliorare il bilanciamento del carico e ottimizzare le query di database.
5. Ripetere il processo di monitoraggio e miglioramento delle prestazioni regolarmente per garantire che il sistema soddisfi gli obiettivi prestazionali stabiliti.


