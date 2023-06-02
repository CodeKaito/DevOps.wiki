# Azure Overview
Microsoft Azure è una completa raccolta di servizi online che consente alle organizzazioni di sviluppare, ospitare e distribuire applicazioni senza la necessità di una propria infrastruttura fisica. Azure opera nei data center di Microsoft in tutto il mondo, accessibili tramite Internet. Offre una vasta gamma di servizi per il calcolo, lo storage e la rete.

## Cosa offre Azure
Per quanto riguarda il calcolo, Azure fornisce macchine virtuali (VM) come Infrastructure-as-a-Service (IaaS), consentendo la migrazione di applicazioni esistenti verso il cloud. Azure App Service, un'offerta Platform-as-a-Service (PaaS), semplifica l'hosting di applicazioni web e mobili astrando l'infrastruttura sottostante. Azure supporta la containerizzazione attraverso Azure Container Instances e Azure Kubernetes Service, facilitando il deployment e la gestione di applicazioni multi-container. Azure Functions offre un ambiente di esecuzione serverless per singole funzioni.

Per lo storage, Azure offre Blob storage per dati non strutturati, Azure File Storage per lo storage gerarchico dei file e Azure Data Lake Storage Gen2 per applicazioni di analisi dati. Fornisce diverse opzioni per i database, tra cui Azure SQL Database per database relazionali e Azure Database per MySQL, MariaDB e PostgreSQL per database open source. Azure Synapse Analytics è una scelta adatta per i data warehouse, mentre Cosmos DB offre un database NoSQL scalabile a livello globale. Azure Cache for Redis viene utilizzato per una memorizzazione cache efficiente dei dati.

I servizi di rete di Azure includono reti virtuali (VNets) per la connessione e l'isolamento delle VM, il collegamento tra più VNets attraverso VNet peering e opzioni di connettività sicura come VPN e Azure ExpressRoute per la connessione a reti locali. Inoltre, Azure comprende una vasta gamma di servizi in aree come l'intelligenza artificiale (AI) e il DevOps.

Sfruttando Azure, le organizzazioni possono evitare l'onere della gestione della propria infrastruttura fisica, ottimizzare i costi pagando solo per l'effettivo utilizzo e scalare facilmente le risorse in base alle esigenze. Con le sue diverse offerte per calcolo, storage e rete, Azure offre agli sviluppatori e alle imprese flessibilità e scalabilità nelle implementazioni delle applicazioni.

## The Azure Portal
1. Accedi al portale di Azure su portal.azure.com.
2. Naviga alla sezione "Macchine virtuali" utilizzando la casella di ricerca o selezionando "Macchine virtuali" dal menu a sinistra.
3. Fai clic sul pulsante "Aggiungi" per creare una nuova macchina virtuale.
4. Seleziona l'abbonamento appropriato in cui desideri creare la VM.
5. Scegli o crea un gruppo di risorse per contenere la VM. I gruppi di risorse vengono utilizzati per raggruppare risorse correlate.
6. Fornisci un nome per la macchina virtuale.
7. Seleziona la regione in cui desideri eseguire la VM. Scegli una regione più vicina ai tuoi utenti per una migliore performance.
8. Scegli un'opzione di zona di disponibilità se desideri garantire la disponibilità in caso di interruzioni di Azure. Seleziona una zona disponibile (1, 2 o 3).
9. Seleziona l'immagine della VM, che determina il sistema operativo per la VM. Puoi scegliere tra una varietà di immagini di Linux e Windows.
10. Scegli la dimensione della VM in base alle tue esigenze e al tuo budget. Azure offre una gamma di opzioni con diverse capacità di CPU, memoria e storage.
11. Crea un account amministratore per la VM. Puoi scegliere di utilizzare una password o una chiave pubblica SSH per l'autenticazione.
12. Configura le regole delle porte in ingresso per consentire l'accesso alla VM da Internet. Scegli le porte necessarie in base alle esigenze della tua applicazione.
13. Rivedi e modifica le impostazioni aggiuntive come dischi e opzioni di rete, se necessario.
14. Fai clic su "Rivedi + Crea" per convalidare le impostazioni e procedere.
15. Una volta che la convalida ha avuto successo, fai clic su "Crea" per creare la VM.
16. Attendi il completamento del processo di creazione della VM. Potrebbe richiedere del tempo.
17. Una volta creata la VM, puoi accedere ai suoi dettagli e gestirla dal portale di Azure. Puoi trovare informazioni come lo stato e l'indirizzo IP pubblico.
18. Per eliminare la VM e le risorse associate, vai al gruppo di risorse che contiene la VM.
19. Seleziona il gruppo di risorse, fai clic su "Elimina gruppo di risorse", inserisci il nome del gruppo di risorse e fai clic su "Elimina".

## Azure CLI
1. Fare clic sull'icona della Cloud Shell accanto alla barra di ricerca nel portale di Azure.
2. Consentire la creazione di un account di archiviazione per la VM della Cloud Shell, se richiesto.
3. Selezionare la modalità di shell preferita tra PowerShell e Bash (utilizzeremo Bash nell'esempio).
4. Copiare e incollare il comando "git clone" per scaricare i file di un sito web di esempio nella finestra della Cloud Shell.
5. Utilizzare il comando "cd" per spostarsi nella directory creata dopo il download dei file.
6. Creare un'app Web Azure App Service utilizzando il comando "az webapp up". Specificare la regione desiderata con l'opzione "--location" e il nome dell'app con l'opzione "--name". Utilizzare l'opzione "--html" per indicare che si sta creando un sito web HTML statico. Premere Invio per eseguire il comando.
7. Attendere il completamento della distribuzione dell'app Web. Verrà visualizzato un URL per accedere al sito web.
8. Verificare che il sito web funzioni correttamente visitando l'URL fornito.
9. Per eliminare l'app Web e le risorse associate, utilizzare il comando "az group delete --name" seguito dal nome del gruppo di risorse. Confermare l'eliminazione digitando "y" quando richiesto.

## Azure Virtual Machine Availability and Scalability Solutions
Le macchine virtuali (VM) sono una parte essenziale dell'infrastruttura delle organizzazioni, offrendo il controllo sul software e sui sistemi operativi. Sono particolarmente utili per migrare i server esistenti nel cloud. L'alta disponibilità è fondamentale per le applicazioni critiche, e Microsoft offre servizi per raggiungere questo obiettivo.

I set di disponibilità raggruppano le VM per gestire le interruzioni programmate e non programmate. Le interruzioni programmate avvengono durante gli aggiornamenti dell'infrastruttura, mentre le interruzioni non programmate sono causate da guasti hardware. I domini di aggiornamento e i domini di errore vengono utilizzati per gestire rispettivamente le interruzioni programmate e non programmate. I domini di aggiornamento controllano il riavvio delle VM durante la manutenzione programmata, mentre i domini di errore forniscono fonti di alimentazione separate e switch di rete per limitare le interruzioni causate da guasti hardware.

Le zone di disponibilità sono un'alternativa ai set di disponibilità, offrendo zone fisicamente separate all'interno di una regione di Azure. La distribuzione di repliche di VM in diverse zone di disponibilità aumenta la resilienza delle applicazioni. Tuttavia, anche con le zone di disponibilità, possono comunque verificarsi interruzioni regionali. Per mitigare questo rischio, la distribuzione dei backup delle VM in un'altra regione offre una ridondanza aggiuntiva. È importante prendere in considerazione le coppie regionali di Azure nella scelta di una regione di backup.

La scalabilità è importante per gestire picchi di domanda. La scalabilità verticale comporta l'aumento delle dimensioni di una singola VM, mentre la scalabilità orizzontale comporta l'aggiunta di più VM. Per scalare in modo orizzontale, le applicazioni dovrebbero essere progettate per essere eseguite su più macchine identiche e utilizzare uno spazio di archiviazione dati esterno condiviso. I set di scalabilità vengono utilizzati per la scalabilità orizzontale, distribuendo le VM tra domini di errore e domini di aggiornamento. Possono aumentare o diminuire automaticamente il numero di VM in base a regole e metriche definite.

I set di scalabilità possono avere limiti impostati sulla scalabilità, come un numero massimo e minimo di VM. Possono essere distribuiti in una singola zona (set di scalabilità zonale) o tra zone di disponibilità (set di scalabilità regionale) per una maggiore disponibilità e scalabilità.

In sintesi, le macchine virtuali offrono il controllo sul software e sui sistemi operativi. I set di disponibilità e le zone di disponibilità garantiscono un'alta disponibilità, con le zone di disponibilità che offrono una maggiore resilienza rispetto ai guasti dei data center e regionali. I set di scalabilità consentono la scalabilità orizzontale, regolando automaticamente il numero di VM in base a regole e metriche definite. La combinazione di set di scalabilità e zone di disponibilità offre la massima disponibilità e scalabilità.