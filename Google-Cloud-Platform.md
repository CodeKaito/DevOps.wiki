# Compute
I servizi di Compute sono utilizzati per eseguire il codice. 
> Ad esempio, potresti aver acquistato un software e avere bisogno dell'hardware per eseguirlo. Oppure potresti sviluppare il tuo software personalizzato e avere bisogno di macchine per compilarlo e testarlo. Qualsiasi progetto che richiede potenza di elaborazione e memoria può beneficiare di un servizio di Compute.

Quando la maggior parte delle persone pensa al cloud computing, pensa immediatamente alle macchine virtuali. È possibile configurare le macchine virtuali per fare praticamente tutto ciò che si desidera. Il servizio principale di Google per la creazione delle proprie macchine virtuali si chiama Compute Engine. Le macchine virtuali di Compute Engine possono eseguire sia Linux che Windows. Inoltre, sono disponibili molti tipi di macchine predefiniti, ognuno con diverse quantità di potenza di elaborazione e memoria. Le macchine general-purpose offrono il miglior rapporto prezzo-prestazioni, mentre le macchine ottimizzate offrono livelli più elevati di prestazioni per l'elaborazione, la memoria o la grafica. È anche possibile creare tipi di macchine personalizzati.

## Compute Engine
Compute Engine è un servizio "Infrastructure-as-a-Service". 
>È possibile avviare un'istanza Windows potente e installare SQL Server, oppure avviare un'istanza Linux più piccola e installare il server web Apache. Le possibilità sono praticamente infinite.

Ma cosa succede se si desidera spostare una parte dell'infrastruttura esistente? Fortunatamente, Google ha reso facile la migrazione. Se si utilizza attualmente VMware, è possibile utilizzare Google Cloud VMware Engine per eseguire qualsiasi VM esistente. Se si stanno eseguendo server bare metal o un altro tipo di VM, è possibile migrarli su Compute Engine utilizzando Migrate for Compute Engine. Questo servizio consente di spostare rapidamente e facilmente i carichi di lavoro. Crea una nuova istanza su GCP copiando i dati dalla VM originale. Una volta completato il trasferimento dei dati, l'istanza di GCP si riavvia e la migrazione è completa. Oltre a VMware e alle macchine fisiche, Migrate for Compute Engine supporta anche le VM in esecuzione su Amazon Web Services e Microsoft Azure.

## Google Kubernetes Engine
Google Kubernetes Engine (o GKE) viene utilizzato per eseguire container su Google. Facilita il deploy, la manutenzione e la scalabilità delle applicazioni containerizzate. Include anche funzionalità per il logging, il monitoraggio e la gestione della salute. 
>Alcune persone desiderano distribuire i loro container su più fornitori di cloud. A tal scopo, Google ha creato un prodotto chiamato Anthos. Con Anthos, è possibile eseguire molti container diversi su più posizioni. Ad esempio, è possibile eseguirne alcuni in locale, alcuni su GCP e altri su AWS. Anthos fornisce un'interfaccia di comando unificata che controlla e monitora tutto. Pertanto, se si sta creando un ambiente ibrido, potrebbe essere opportuno prendere in considerazione Anthos.

Sebbene Compute Engine (CE) e Google Kubernetes Engine (GKE) offrano molta potenza, richiedono anche un certo lavoro. È necessario predisporre le istanze, selezionare i tipi di macchine corretti e applicare gli ultimi aggiornamenti e patch di sicurezza. Se si conosce già tutto questo e non è un grosso problema. Ma spesso i clienti non conoscono e non si preoccupano di questo livello di dettaglio. Ecco dove entrano in gioco le opzioni "serverless" di Google.

## App Engine
Google offre un servizio "Platform-as-a-Service" chiamato App Engine. App Engine consente di eseguire applicazioni web e mobili senza doversi preoccupare dell'infrastruttura sottostante. È sufficiente caricare il codice e lasciare che GCP si occupi del resto. Fornirà e scalare automaticamente le risorse sottostanti in base al carico di lavoro. Quando non ci sono praticamente traffico, App Engine si ridimensiona per ridurre i costi. Quando l'applicazione inizia a ricevere molto traffico, si ridimensiona per gestire il carico. Compute Engine offre maggiore controllo e flessibilità, ma App Engine fornisce semplicità e facilità d'uso.

Allo stesso modo, Google offre una soluzione senza server per i container chiamata Cloud Run. Se si dispone di un'applicazione complessa che coinvolge molti container diversi, probabilmente è meglio continuare a utilizzare GKE. Ma se l'applicazione viene eseguita all'interno di un singolo container, Cloud Run è molto più facile da utilizzare. Basta caricare il proprio container e lasciare che Cloud Run lo distribuisca come servizio stateless con scalabilità automatica.

Quindi, App Engine è per l'esecuzione di applicazioni e Cloud Run è per l'esecuzione di container. Ma cosa succede se si desidera semplicemente chiamare una funzione semplice? Beh, c'è anche una terza opzione senza server per questo. Cloud Functions può creare piccole funzioni a scopo singolo che rispondono agli eventi. Ad esempio, è possibile configurare una Cloud Function per essere attivata ogni volta che viene caricato un file o ogni volta che viene modificato un database. Le Cloud Functions sono ideali per aggiungere una piccola funzionalità extra senza dover creare qualcosa di molto più complicato.

### Riassunto

- Se si desidera eseguire un'applicazione Windows, si dovrebbe scegliere Compute Engine.
- Se si desidera eseguire un'applicazione Java o Python, App Engine sarebbe probabilmente la scelta migliore.
- Per eseguire un singolo container, consiglierei Cloud Run.
- Per un'applicazione con più container, probabilmente si dovrebbe scegliere GKE.
- A meno che non si desideri anche distribuire i propri container su più fornitori di cloud, allora si sceglierebbe Anthos.
- E se si desidera semplicemente eseguire una funzione semplice ogni volta che si verifica un evento, Cloud Functions sarebbe lo strumento giusto.

# Storage
I servizi di archiviazione riguardano tutti la memorizzazione dei dati. Diversi tipi di dati richiedono diversi tipi di servizi. 
>Ad esempio, i dati possono essere suddivisi in due tipi principali: strutturati e non strutturati. 

## Structured & Non Structured Data 
I dati strutturati sono composti da tipi di dati e modelli chiaramente definiti. Si pensi a cose come nomi, date e numeri di carta di credito. I dati strutturati sono facili da cercare e di solito vengono conservati in un database relazionale. I dati non strutturati sono l'opposto. Sono più liberi e non hanno un'organizzazione evidente. Quindi pensiamo a cose come musica, foto e video.

Quando la maggior parte delle persone pensa all'archiviazione, probabilmente pensa ai file in un filesystem. Questo sarebbe un ottimo esempio di dati non strutturati. Se si desidera leggere e scrivere file nel cloud, è possibile utilizzare Google Cloud Storage. Cloud Storage è perfetto per servire pagine web, archiviare file di log o persino utilizzarlo come un lago dei dati. Un lago dei dati è essenzialmente un repository di dati grezzi che possono essere utilizzati per analisi o apprendimento automatico successivi. Fondamentalmente, è solo una collezione molto grande di dati non organizzati.

## Cloud Storage
Cloud Storage è veloce, sicuro, durevole e ha una capacità quasi illimitata. Poiché esistono diversi tipi di dati non strutturati, Cloud Storage offre diverse classi di archiviazione:

- L'archiviazione standard è la migliore per i dati a breve termine o a cui si accede frequentemente. Questa classe ha il costo più elevato, ma non ha un periodo minimo di archiviazione.
- L'archiviazione Nearline è la migliore quando si ha bisogno di conservare le cose per un periodo più lungo (almeno 30 giorni) e di accedervi meno frequentemente (ad esempio, una volta al mese o meno). I file archiviati in Nearline costano meno rispetto all'archiviazione standard.
- L'archiviazione Coldline è ancora più economica, ma ha un periodo minimo di archiviazione più lungo (90 giorni) e dovrebbe essere utilizzata solo per i file ai quali si accede al massimo quattro volte l'anno.
- L'archiviazione Archive è la più economica. È la scelta migliore quando si devono conservare i file per molto tempo per conformità normative. L'archiviazione di tipo Archive deve essere mantenuta per almeno 365 giorni e dovrebbe essere accessibile meno di una volta all'anno.

Tutte e quattro le classi di archiviazione offrono accesso immediato ai file. Questo è diverso da altri fornitori di cloud, dove l'archiviazione a costo più basso può richiedere ore per essere accessibile.

Mentre archivia i file, Cloud Storage non funziona esattamente come un tradizionale file system. È considerato "archiviazione oggetti". Quindi non ci sono directory effettive e tutto viene conservato all'interno di "bucket". Inoltre, non è possibile modificare o aggiornare una parte di un file. È possibile solo eliminarlo e ricrearlo. Se si ha bisogno di un accesso all'archiviazione a livello di blocco con una struttura gerarchica reale, è possibile utilizzare invece Filestore. Filestore può essere utilizzato per creare condivisioni di file compatibili con NFS che possono essere montate sulle proprie macchine virtuali e contenitori. Se si desidera semplicemente archiviare e condividere file, Cloud Storage è perfetto. Ma se si ha bisogno di un accesso a livello di blocco più basso o se si ha la necessità di aggiungere costantemente dati alla fine di un file, Firestore è una scelta molto migliore.

Ora, queste opzioni sono valide se si desidera semplicemente archiviare i dati in file. Ma cosa succede con i database? Bene, Google ha diversi servizi anche per quelli. Se si desidera archiviare dati strutturati all'interno di tabelle, colonne e righe organizzate (molto simile a un database SQL tradizionale), allora Cloud SQL potrebbe essere una buona scelta. È completamente gestito da Google, quindi è molto facile iniziare. E supporta i motori di database più comuni: MySQL, PostgreSQL e Microsoft SQL Server. Quindi, se si sta già utilizzando uno di quelli, è possibile passare facilmente a Cloud SQL e lasciare che Google si occupi dei dettagli. Cloud SQL è perfetto per archiviare dati che è necessario ordinare, trasformare e cercare.

Se per qualche motivo Cloud SQL non è abbastanza potente, Google offre qualcosa di ancora migliore: Cloud Spanner. Cloud Spanner è unico perché è un database relazionale altamente scalabile. È possibile ottenere prestazioni molto più elevate rispetto a Cloud SQL, ma ha un costo maggiore. Cloud Spanner è destinato alle aziende che hanno bisogno di un database multi-regionale estremamente potente in grado di gestire un elevato numero di operazioni di I/O.

Infine, se si ha la necessità di archiviare e lavorare con "Big Data" strutturati (ovvero set di dati estremamente grandi e complessi), allora BigQuery potrebbe essere la scelta migliore. BigQuery è il servizio di data warehouse di Google. Un data warehouse archivia dati da più fonti, inclusi lago dei dati e database, e può essere utilizzato per analizzare set di dati enormi e multidimensionali. I database sono ottimizzati per le transazioni, ma i data warehouse sono ottimizzati per l'analisi. BigQuery può elaborare petabyte di dati e si integra con molti altri servizi. Ad esempio, Looker (una soluzione di business intelligence) funziona con BigQuery per consentire di esplorare i dati e condividere informazioni in tempo reale.

Ovviamente, Google supporta anche database non relazionali o "NoSQL". I database NoSQL non utilizzano tabelle, colonne, righe o schemi per organizzare i dati e sono particolarmente utili per archiviare dati non strutturati. I database NoSQL supportano modelli di dati flessibili, scalano in modo orizzontale e offrono query incredibilmente veloci. Tuttavia, la ricerca, l'ordinamento e l'unione dei dati sono molto più limitati.

Ci sono tre opzioni principali qui, e includono:

- Firestore, che è ideale per la creazione di applicazioni client-side per dispositivi mobili e web.
- Firebase, che è il migliore per la sincronizzazione dei dati in tempo reale tra gli utenti, come nelle applicazioni di collaborazione.
- Bigtable, che è il migliore per eseguire carichi di lavoro analitici di grandi dimensioni.

### Riassunto

- Se si desidera archiviare file per la condivisione, probabilmente Cloud Storage sarà la scelta migliore.
- Se si desidera modificare e aggiornare i file, si potrebbe voler considerare l'utilizzo di Filestore.
- Per i database SQL ci sono tre scelte principali:
  - Cloud SQL è ottimo quando si ha bisogno di un MySQL, PostgreSQL o Microsoft SQL Server standard.
  - Cloud Spanner gestirà carichi di lavoro più grandi di quelli che Cloud SQL può gestire.
  - BigQuery è perfetto per creare un data warehouse per l'analisi.
- Ci sono anche tre scelte quando si tratta di database NoSQL:
  - Firestore è ottimo per le applicazioni più piccole (come web e mobile).
  - Firebase è migliore per insiemi di dati più grandi.
  - Bigtable è il migliore per eseguire carichi di lavoro analitici molto grandi.