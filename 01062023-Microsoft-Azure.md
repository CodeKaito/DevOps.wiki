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

## Creating a Simple App
Il processo descritto prevede il deployment di un'applicazione di esempio .NET su Azure App Service utilizzando Azure CLI e Cloud Shell. Ecco una versione riassunta dei passaggi:

1. Accedere al portale di Azure e aprire il Cloud Shell.
2. Utilizzare il comando `dotnet new webapp -n MyFirstAzureWebApp -f net6.0 && cd MyFirstAzureWebApp` per scaricare l'applicazione di esempio .NET e navigare nella sua cartella.
3. Effettuare il deployment dell'applicazione su App Service utilizzando il comando `az webapp up --sku F1 --name <nome-app>`, dove `<nome-app>` deve essere sostituito con un nome univoco per l'applicazione.
4. Attendere il completamento del processo di deployment.
5. Accedere all'applicazione deployata utilizzando il link fornito, rimuovendo eventuali virgolette extra alla fine se necessario.
6. Per apportare modifiche all'applicazione, aprire l'editor in Cloud Shell e modificare il file desiderato, ad esempio `Index.cshtml`.
7. Salvare le modifiche e chiudere l'editor.
8. Utilizzare il comando `az webapp up` senza specificare lo SKU o il nome per aggiornare l'applicazione con le modifiche apportate.
9. Attendere il completamento del processo di aggiornamento.
10. Aggiornare la pagina web per visualizzare il messaggio aggiornato.

Seguendo questi passaggi, è possibile effettuare il deployment e l'aggiornamento di un'applicazione semplice utilizzando Azure CLI e Azure App Service.

## App Service Plans
Azure App Service fornisce un ambiente di esecuzione per le applicazioni web. Per utilizzarlo, devi creare un App Service Plan, che ti consente di scegliere il sistema operativo (Windows o Linux), la regione e il livello di prezzo.

Nel livello di prezzo, ci sono diverse opzioni tra cui scegliere. Per lo sviluppo e il testing, puoi utilizzare il livello gratuito se hai bisogno di 60 minuti CPU al giorno. Se hai bisogno di più tempo di CPU, dovrai passare a un piano a pagamento.

Il livello condiviso (Shared) ti fornisce fino a 240 minuti CPU al giorno e ti permette di condividere le risorse di calcolo con altri clienti di Azure. Ha anche un limite di 1 GB di RAM e 1 GB di storage. Puoi utilizzare un nome di dominio personalizzato con questo livello.

Se hai bisogno di più risorse, puoi optare per il livello di base (Basic), che offre macchine virtuali dedicate con diverse opzioni di CPU, memoria e 10 GB di storage.

Il livello standard (Standard) offre le stesse opzioni di CPU e memoria del livello di base, ma con 50 GB di storage e supporto per il ridimensionamento automatico. Puoi utilizzare fino a 10 istanze di macchine virtuali.

Il livello premium (Premium) offre opzioni con maggiore CPU, memoria e storage, e ti consente di utilizzare fino a 30 istanze di macchine virtuali nella maggior parte delle regioni di Azure.

Infine, il livello isolato (Isolated) offre un ambiente privato e dedicato con una rete virtuale separata. Puoi utilizzare fino a 100 istanze di macchine virtuali.

## Azure Archives and Storage
Se c'è bisogno di archiviare dati su Azure senza richiedere un database completo, Azure Storage offre una soluzione ideale. Fornisce un'opzione durevole e altamente disponibile per l'archiviazione ridondante dei dati. I dati vengono automaticamente crittografati per garantire la sicurezza e possono essere gestiti con un controllo di accesso dettagliato. Azure Storage è altamente scalabile e consente l'aggiunta di ulteriori dati senza la necessità di approvvigionare hardware aggiuntivo. Esiste un limite di 5 petabyte di spazio di archiviazione, ma è possibile richiedere supporto da Azure per necessità di spazio superiori. Il servizio di archiviazione su Azure è gestito, eliminando la necessità di occuparsi della manutenzione. Inoltre, è accessibile tramite il web.

Azure Storage supporta quattro tipi di dati: blobs, file, code e tabelle. Tutti questi tipi di dati possono essere archiviati all'interno di un singolo account di archiviazione, con una sezione separata dedicata a ciascuno di essi. Per quanto riguarda i blobs, è necessario creare un contenitore per organizzare i file prima di caricarli. Azure Files, invece, offre un'opzione di archiviazione file con una struttura gerarchica simile a un filesystem e compatibile con SMB, consentendo di spostare facilmente server file in locale su Azure.

Per quanto riguarda l'archiviazione blob, è un modo economico per memorizzare file come documenti, video o log. Azure Data Lake Storage Gen2 offre un'opzione per l'archiviazione blob gerarchica, che consente di organizzare i dati in modo più strutturato. Azure Storage offre inoltre diverse opzioni di accesso a livelli per ottimizzare i costi di archiviazione. Questi livelli includono l'archiviazione "calda" per i dati frequentemente accessibili, l'archiviazione "fredda" per i dati a cui si accede raramente e l'archiviazione a lungo termine per i dati a cui si accede estremamente di rado.

Per garantire la ridondanza dei dati, Azure Storage offre diverse opzioni di ridondanza, tra cui l'archiviazione con ridondanza locale, l'archiviazione con ridondanza di zona, l'archiviazione con ridondanza geografica e l'archiviazione con ridondanza geografica di sola lettura. Ogni opzione offre un livello diverso di protezione dei dati in caso di disastro o interruzione. L'archiviazione con ridondanza geografica di sola lettura, ad esempio, consente di leggere i dati da una seconda area in caso di disastro regionale. 

In sintesi, Azure Storage fornisce un'ampia gamma di funzionalità per l'archiviazione dei dati, garantendo la durabilità, la sicurezza e la scalabilità. Offre anche diverse opzioni di accesso e ridondanza per soddisfare le esigenze specifiche dell'utente.

## Azure Active Directory
Azure AD svolge il ruolo di sistema di gestione delle identità e degli accessi per gli ambienti IT. Supporta vari metodi di autenticazione, inclusi l'autenticazione a più fattori e le opzioni di autenticazione senza password. L'aggiornamento a Azure AD Premium sblocca funzionalità aggiuntive come l'accesso condizionale per l'applicazione di politiche basate su utenti e dispositivi. L'organizzazione degli utenti in gruppi e l'utilizzo di regole di appartenenza dinamiche semplifica la gestione e garantisce che gli utenti siano assegnati correttamente ai gruppi pertinenti.

Azure AD è un sistema di gestione delle identità e degli accessi che consente di concedere l'accesso alle persone necessarie in un ambiente IT. Può essere utilizzato per l'autenticazione Single Sign-On (SSO) tra ambienti locali e applicazioni cloud, inclusi Microsoft 365. Azure AD offre vari metodi di autenticazione, tra cui l'autenticazione a più fattori (MFA) e l'autenticazione senza password utilizzando dispositivi hardware e biometria. L'aggiornamento a Azure AD Premium offre funzionalità aggiuntive come l'accesso condizionale per l'applicazione di politiche di sicurezza basate su utenti e dispositivi. La gestione degli utenti tramite gruppi e l'utilizzo di regole di appartenenza dinamiche semplifica l'assegnazione corretta degli utenti ai gruppi pertinenti. Azure AD è un servizio gestito che evita la necessità di gestire l'infrastruttura sottostante.

### Azure AD Features
Azure Active Directory è un servizio complesso e ricco di funzionalità fornito da Microsoft. Nella lezione, vengono esaminate alcune delle sue caratteristiche chiave. La funzionalità Identity Protection esegue il rilevamento automatizzato dei rischi, come tentativi di accesso da indirizzi IP anonimi o posizioni inaspettate, e può intraprendere azioni come richiedere l'autenticazione multifattore o bloccare un tentativo di accesso rischioso. L'opzione di configurare manualmente i rischi rilevati o di utilizzare un sistema di gestione delle informazioni e degli eventi di sicurezza personalizzato è disponibile.

Il servizio Privileged Identity Management (PIM) è progettato per prevenire l'accesso non autorizzato agli account amministratori, che hanno accesso privilegiato. PIM limita l'accesso degli amministratori solo alle persone che ne hanno bisogno, impone requisiti aggiuntivi prima di consentire azioni privilegiate e mantiene una traccia delle attività degli amministratori. Le revisioni dell'accesso regolari sono consigliate per garantire che solo le persone autorizzate abbiano privilegi amministrativi.

PIM offre anche l'accesso appena-in-tempo per controllare l'uso degli account amministratore. Gli utenti idonei richiedono l'attivazione di un ruolo elevato, che può richiedere autenticazione multifattore e una motivazione per la richiesta. Se l'approvazione è richiesta, devono attendere l'attivazione da parte di un approvatore. L'attivazione ha una durata limitata e deve essere richiesta nuovamente al termine.

Azure AD offre anche la funzionalità External Identities per fornire accesso ospite a persone esterne all'organizzazione. Ciò consente agli utenti esterni di utilizzare le proprie identità attraverso un provider di identità separato, come il sistema di identità della propria organizzazione o piattaforme sociali come Facebook o Google. La funzionalità External Identities include la collaborazione B2B, la connessione diretta B2B e Azure AD B2C per supportare la collaborazione con partner, fornitori e clienti esterni.

In sintesi, Azure Active Directory offre una vasta gamma di funzionalità per la gestione dell'identità e l'accesso sicuro alle risorse, inclusi il rilevamento dei rischi, il controllo degli account amministratori e la gestione delle identità esterne.

### Azure AD Domain Services

Se si desidera migrare le applicazioni locali su Azure, un potenziale problema potrebbe sorgere se queste applicazioni utilizzano protocolli di autenticazione legacy, come NTLM o Kerberos. Esistono alcune soluzioni per affrontare questo problema. È possibile far autenticare gli utenti di Azure al proprio Active Directory locale, anche se probabilmente non è l'opzione ideale se si sta cercando di migrare su Azure.

Un'altra possibilità è eseguire i controller di dominio di Active Directory su Azure e replicarli con l'Active Directory locale. In questo modo, gli utenti di Azure possono autenticarsi ai controller di dominio in esecuzione su Azure anziché nell'ambiente locale. Il problema di questa soluzione è che si dovrebbe mantenere questi server applicando regolarmente patch e svolgendo altre attività di gestione, come il backup.

Un'alternativa è utilizzare Azure AD Domain Services (o Azure AD DS), che è un'implementazione gestita. Si occupa dell'esecuzione e della manutenzione dei controller di dominio.

Oltre al supporto dei protocolli di autenticazione legacy menzionati in precedenza, ecco alcune altre funzionalità offerte da Azure AD DS. Può supportare applicazioni che utilizzano LDAP, acronimo di Lightweight Directory Access Protocol, uno standard aperto comunemente utilizzato per accedere a directory come Active Directory.

Molte organizzazioni uniscono i propri computer Windows 10 a un dominio Active Directory. In questo modo, gli amministratori di sistema possono utilizzare le impostazioni di gruppo per mantenere tali computer in modo coerente. Ad esempio, possono creare una politica di gruppo che configura le stesse impostazioni di sicurezza per tutti i computer in quel dominio. Azure AD DS supporta sia l'unione dei computer a domini che l'applicazione delle impostazioni di gruppo.

## Manage Azure Costs and TCO Calculator
Se un'organizzazione sta considerando di migrare i propri carichi di lavoro IT da un data center in loco ad Azure, uno dei primi passi da compiere è confrontare i costi dei due ambienti. Questo compito può risultare sfidante poiché implica la determinazione dei costi dei servizi Azure e l'inclusione di tutte le spese correnti relative all'infrastruttura in loco, come hardware, software, elettricità, immobili e manodopera.

Fortunatamente, Microsoft offre uno strumento utile chiamato Total Cost of Ownership (TCO) Calculator. Esso utilizza le medie del settore per i costi in loco e le equivalenti tariffe in Azure. Il calcolatore funziona in tre fasi. In primo luogo, è necessario definire i carichi di lavoro, suddividendoli in categorie quali server, database, archiviazione e rete. In secondo luogo, è possibile regolare le assunzioni utilizzate dal TCO Calculator per riflettere circostanze specifiche, come la personalizzazione dei costi dell'elettricità. In terzo luogo, è possibile visualizzare il rapporto che consente di confrontare i costi nel periodo temporale scelto, che può variare da uno a cinque anni.

A titolo di esempio, supponiamo che un'organizzazione intenda migrare i seguenti carichi di lavoro su Azure: 20 server web in esecuzione su Hyper-V, due server SQL fisici e un terabyte di archiviazione. Il TCO Calculator, al quale è possibile accedere anche senza un abbonamento Azure, può essere utilizzato prima della migrazione.

Per iniziare, è necessario definire i carichi di lavoro. Nel caso del carico di lavoro "Server web", le informazioni da inserire riguardano l'attuale configurazione in loco, specificando server Windows in esecuzione su Hyper-V come macchine virtuali con una licenza Windows Datacenter. In questo esempio, ci sono 20 macchine virtuali con 8 core e 16 gigabyte di RAM per macchina virtuale. La preferenza di ottimizzazione è impostata su "CPU" per trovare una corrispondenza esatta con la configurazione specificata. Altre opzioni, come l'abilitazione della compatibilità con Windows Server 2008, sono necessarie solo se applicabili. In questo caso, viene definito solo un carico di lavoro.

Passando al carico di lavoro "Server SQL", sono presenti due server di database. Le opzioni predefinite corrispondono all'esempio, ma il numero di server viene regolato su 2, ognuno con 2 processori, 4 core per processore e 8 gigabyte di RAM. Il servizio Azure scelto è "SQL Database Managed Instance", con un requisito di 1000 gigabyte di archiviazione di backup.

Nella sezione archiviazione, la capacità è già impostata su un terabyte, ma vengono specificate ulteriori quantità per l'archiviazione di backup e di archivio. Nella sezione rete, la larghezza di banda in uscita è impostata su 10 terabyte, che rappresenta il trasferimento mensile di dati di questi carichi di lavoro nell'ambiente in loco.

Dopo aver completato le definizioni dei

 carichi di lavoro, è possibile regolare le assunzioni. Valute, copertura di Microsoft Software Assurance, costi dell'elettricità e costi del personale IT sono alcune delle variabili che possono essere modificate. Una volta finalizzate le assunzioni, si può procedere al passo successivo.

Il TCO Calculator mostra i potenziali risparmi di costi ottenibili mediante la migrazione dei carichi di lavoro su Azure. Vengono presentati i dettagli dei costi in loco rispetto ai costi in Azure, e se necessario, è possibile rivedere le assunzioni per affinare l'accuratezza dei costi in loco. Inoltre, è possibile regolare il periodo temporale per osservare i risparmi di costi su un periodo più breve.

## Azure Virtual Machines Scale Set
I set di scalabilità di macchine virtuali (VMSS) sono gruppi di macchine virtuali (VM) identiche e con bilanciamento del carico in Azure. Offrono vantaggi quali disponibilità elevata, gestione centralizzata e scalabilità. Le applicazioni in esecuzione su VMSS beneficiano della ridondanza e delle prestazioni migliorate. I servizi di bilanciamento del carico distribuiscono le richieste dell'applicazione tra le istanze nel set di scalabilità. La manutenzione e gli aggiornamenti possono essere eseguiti senza tempi di inattività distribuendo le richieste ad altre istanze disponibili.

VMSS semplifica la creazione e la gestione di più macchine virtuali con la stessa configurazione. Possono essere usati con i servizi di bilanciamento del carico di Azure per la distribuzione del traffico o con il gateway applicazione di Azure per la distribuzione avanzata di livello sette o la terminazione SSL. Le zone di disponibilità possono essere usate per garantire che le istanze siano distribuite nei data center di Azure.

Il vantaggio principale di VMSS è il ridimensionamento automatico basato sulla domanda di risorse. Man mano che la domanda aumenta, è possibile aggiungere istanze VM e, man mano che la domanda diminuisce, le istanze possono essere ridotte, riducendo al minimo i costi. VMSS può supportare fino a 1000 istanze di macchine virtuali con immagini di macchine virtuali fornite da Azure o 600 istanze con immagini personalizzate.

Rispetto ai gruppi manuali di macchine virtuali, VMSS offre scalabilità, bilanciamento del carico, distribuzione e monitoraggio automatizzati. La distribuzione di un set di scalabilità non comporta costi aggiuntivi oltre ai costi di istanza VM, bilanciamento del carico e archiviazione. Monitoraggio di Azure per macchine virtuali e Application Insights può essere usato per monitorare le prestazioni di VMSS e le informazioni dettagliate sull'applicazione.

Il ridimensionamento può essere eseguito in due modi: ridimensionamento verticale (ridimensionamento in su e in giù) e ridimensionamento in orizzontale (ridimensionamento in entrata e in uscita).

Il ridimensionamento verticale implica l'aggiornamento o il downgrade di una macchina virtuale esistente a una configurazione più potente o meno potente. In Azure, ciò significa ridimensionare la VM con più o meno risorse come RAM e CPU. Il ridimensionamento verticale richiede il riavvio della macchina virtuale.

Il ridimensionamento orizzontale, invece, gestisce l'aumento del carico aggiungendo o rimuovendo istanze di VM in un set di scalabilità mantenendo le stesse dimensioni di VM. Anziché aumentare le dimensioni delle macchine virtuali, si aumenta il numero di macchine virtuali nel set di scalabilità. Ciò è utile per i siti Web o le applicazioni Web rivolti al pubblico, consentendo di soddisfare la domanda senza causare interruzioni.

Microsoft consiglia il ridimensionamento orizzontale quando possibile. Offre flessibilità e scalabilità senza la necessità di riavviare la VM. Il ridimensionamento verticale può essere utile per scenari specifici, come il ridimensionamento dei server durante i fine settimana per risparmiare sui costi di calcolo.

### Tools
Gli strumenti di gestione della configurazione sono essenziali per la gestione delle configurazioni delle macchine virtuali (VM) e sono disponibili diversi strumenti popolari. Ansible è un motore di automazione che utilizza playbook e moduli per configurare le VM. Chef e Puppet sono piattaforme di automazione pronte per l'azienda che richiedono l'installazione di agenti sulle VM di destinazione per comunicare con i server centralizzati che contengono le configurazioni.

Cloud-INIT è uno strumento di personalizzazione delle macchine virtuali Linux utilizzato durante l'avvio iniziale per installare pacchetti, scrivere file e configurare utenti e sicurezza. Non richiede agenti o passaggi aggiuntivi.

L'estensione dello script personalizzato di Azure consente il download e l'esecuzione di script su macchine virtuali Linux e Windows. Viene comunemente utilizzato durante la creazione della macchina virtuale, ma può essere utilizzato anche in seguito.

Le estensioni delle macchine virtuali di Azure sono piccole applicazioni usate per le attività di configurazione e automazione successive alla distribuzione, ad esempio la configurazione delle macchine virtuali, l'installazione delle applicazioni e la distribuzione di soluzioni di monitoraggio e sicurezza.

PowerShell DSC (Desired State Configuration) è una piattaforma di gestione usata per specificare le configurazioni per i computer di destinazione. Assicura che le macchine virtuali rimangano configurate come richiesto installando il software e definendo la configurazione desiderata. In ogni macchina virtuale di destinazione deve essere distribuito un motore di Gestione configurazione locale (LCM), che comunica con un server di pull centrale per fornire le configurazioni e segnalare la conformità.

Questi strumenti forniscono varie opzioni per gestire e automatizzare in modo efficiente le configurazioni delle macchine virtuali in base a esigenze e requisiti specifici.

#### Per installare un IIS su una macchina, bisogna farlo da Azure, e non dalla VM stessa.

## Azure Compute Infrastructure
Garantire disponibilità e scalabilità elevate per le macchine virtuali comporta l'utilizzo di set di disponibilità, zone di disponibilità, backup a livello di area e set di scalabilità.

Le macchine virtuali (VM) sono parte integrante dell'infrastruttura organizzativa e offrono il controllo su software e sistemi operativi. L'elevata disponibilità è fondamentale per le applicazioni mission-critical e Microsoft fornisce servizi per raggiungere questo obiettivo. La disponibilità imposta le VM di gruppo per gestire i tempi di inattività pianificati e non pianificati, utilizzando i domini di aggiornamento per la manutenzione pianificata e i domini di errore per la protezione dai guasti hardware.

Per una protezione avanzata contro i guasti del data center, le zone di disponibilità offrono zone fisicamente separate all'interno di un'area di Azure. La distribuzione di più repliche di macchine virtuali in diverse zone di disponibilità garantisce un funzionamento continuo.

Nei casi che richiedono una maggiore disponibilità, è possibile utilizzare più regioni. Il backup delle macchine virtuali in un'altra area consente la sostituzione temporanea in caso di interruzione dell'area. Le coppie di aree geografiche di Azure devono essere prese in considerazione per l'archiviazione dei backup delle macchine virtuali, poiché Microsoft dà la priorità al ripristino nelle aree associate.

La scalabilità si ottiene attraverso il ridimensionamento verticale e orizzontale. Il ridimensionamento verticale comporta l'aumento delle dimensioni delle singole macchine virtuali, mentre il ridimensionamento orizzontale comporta l'aggiunta di più macchine virtuali. Per supportare il ridimensionamento orizzontale, le applicazioni devono essere stateless e archiviare i dati in un datastore esterno condiviso.

I set di scalabilità forniscono i mezzi per regolare automaticamente il numero di macchine virtuali in base a regole e metriche definite, ad esempio l'utilizzo della CPU o la memoria disponibile. È possibile impostare limiti per controllare il comportamento di scalabilità e i set di scalabilità possono essere distribuiti all'interno di una singola zona o tra zone di disponibilità per la massima disponibilità e scalabilità.

La combinazione di set di scalabilità con zone di disponibilità offre disponibilità e scalabilità ottimali per le macchine virtuali.

### Azure Backup and Azure Site Recovery
Backup e Site Recovery di Azure forniscono soluzioni complete per il backup, la continuità aziendale e il ripristino di emergenza, sia per gli ambienti Azure che locali.

Backup di Azure è una soluzione completa per la continuità aziendale e il ripristino di emergenza che funziona sia con risorse locali che di Azure. Offre diversi componenti per gestire vari scenari. Il backup delle macchine virtuali dell'infrastruttura distribuita come servizio di Azure esegue in modo specifico il backup delle macchine virtuali di Azure, mentre l'agente di backup di Azure supporta le macchine virtuali basate su cloud e locali, nonché i server fisici. System Center DPM è una soluzione di backup versatile in grado di gestire diversi carichi di lavoro ad eccezione di Oracle e il server di backup di Azure è simile ma non richiede una licenza di System Center né supporta il backup su nastro.

Per abilitare i backup, puoi usare un insieme di credenziali di Servizi di ripristino e impostare criteri di backup per tutte le macchine virtuali nella stessa area. L'archiviazione con ridondanza geografica è consigliata per l'insieme di credenziali per garantire la resilienza contro le interruzioni a livello di area. Per il backup dei dati locali, è possibile usare il servizio di importazione/esportazione di Azure per trasferire grandi quantità di dati tramite dischi fisici.

Il servizio Site Recovery si concentra sul ripristino rapido in caso di interruzioni eseguendo il failover in un'altra posizione. Supporta scenari di failover da Azure ad Azure, da locale ad Azure e da locale a sito secondario. Il processo prevede la configurazione di diversi componenti come configurazione, processo e server di destinazione master, nonché l'installazione del servizio Mobility o del provider di ripristino del sito, a seconda dello scenario e della piattaforma.

Sono disponibili diverse opzioni del punto di ripristino per il failover, tra cui Punto di ripristino più recente, Più recente elaborato, Più recente coerente con l'applicazione, Più recente elaborato su più macchine virtuali, Più recente coerente con più applicazioni su più macchine virtuali e punto di ripristino personalizzato, ciascuno con i propri compromessi tra l'obiettivo del tempo di ripristino e l'obiettivo del punto di ripristino.

### Designing Solutions for Serverless Computing
Funzioni di Azure e App per la logica di Azure sono soluzioni senza server che semplificano lo sviluppo eliminando i problemi relativi all'infrastruttura e consentendoti di concentrarti sulla scrittura di codice o sulla definizione visiva di flussi di lavoro per gestire eventi o trigger specifici.

L'elaborazione serverless è una tendenza popolare in cui l'infrastruttura viene sottratta e il provider di servizi la gestisce. Funzioni di Azure è un servizio senza server ampiamente utilizzato in Azure. Consente di scrivere codice che viene eseguito in risposta a eventi o trigger specifici. I trigger possono provenire da vari servizi di Azure come l'archiviazione BLOB, l'hub eventi o le richieste HTTP. Funzioni di Azure crea automaticamente binding di input per semplificare l'accesso ai dati del trigger.

È inoltre possibile creare le proprie associazioni di input e output utilizzando una sintassi dichiarativa. Ciò evita la necessità di scrivere codice per la connessione a origini dati o sink. Nei casi in cui sono necessari flussi di lavoro più complessi o per orchestrare più funzioni, Durable Functions, un'estensione di Funzioni di Azure, consente di creare funzioni dell'agente di orchestrazione per chiamate di funzioni sincrone e asincrone.

Funzioni di Azure usa principalmente il piano a consumo, in cui le risorse vengono allocate quando la funzione viene attivata e deallocate al termine. Questo modello si ridimensiona automaticamente per gestire carichi elevati e paghi solo per le risorse utilizzate durante l'esecuzione della funzione. Tuttavia, ci sono situazioni in cui è preferibile un piano di servizio app, ad esempio quando le funzioni devono essere eseguite continuamente, superare il tempo massimo di esecuzione o richiedere il supporto Linux.

App per la logica di Azure è un altro servizio senza server fornito da Microsoft. Ti consente di creare flussi di lavoro visivamente utilizzando trigger e azioni senza scrivere codice personalizzato. Le app per la logica sono integrate con vari servizi di Azure e connettori esterni, consentendo interazioni con diversi sistemi e servizi.

Le app per la logica possono essere usate per creare flussi di lavoro, ad esempio la copia di file da un contenitore di archiviazione BLOB a un altro. I trigger vengono definiti per monitorare gli eventi e le azioni vengono aggiunte per eseguire attività specifiche, come la copia del file. Le app per la logica possono connettersi a servizi di Azure, prodotti di terze parti e persino server locali.

### Designing an Azure Microsoft Compute Infrastructure
- Gli availability sets aiutano le applicazioni a sopravvivere a interruzioni pianificate e non pianificate raggruppando le VM e configurando i domini di aggiornamento e i domini di errore.
- I domini di aggiornamento raggruppano le VM per riavvii simultanei, con un valore predefinito di 5 domini di aggiornamento che possono essere personalizzati tra 2 e 20.
- I domini di errore proteggono le VM da interruzioni non pianificate all'interno dello stesso datacenter, con un massimo di 2 o 3 domini di errore a seconda della regione.
- Le availability zones offrono protezione contro le interruzioni dei datacenter posizionando le VM in zone fisicamente separate all'interno di una regione di Azure.
- Per proteggersi dalle interruzioni a livello regionale, è necessario utilizzare più regioni, tenendo conto delle coppie di regioni per la selezione della regione di backup.
- La scalabilità verticale prevede l'utilizzo di VM più grandi, mentre la scalabilità orizzontale prevede l'utilizzo di più VM. I set di scalabilità con metriche di autoscaling offrono scalabilità e disponibilità in tutte le availability zones.
- Azure IaaS VM Backup effettua il backup delle VM di Azure, mentre Azure Backup Agent supporta le VM basate su cloud, locali e i server fisici (solo Windows). I backup vengono archiviati in un Recovery Services vault.
- System Center DPM e Azure Backup Server possono effettuare il backup di qualsiasi cosa tranne Oracle, archiviando i backup in un Recovery Services vault o su un disco locale. DPM può anche archiviare i backup su nastro.
- Il Recovery Services vault è il modo più semplice per applicare una policy di backup a un gran numero di VM.
- Il servizio Site Recovery supporta scenari di failover: da Azure a Azure, da locale ad Azure e da locale a sito secondario. Per i server fisici o VMware, è necessario un Configuration server, un Process server e un master target server. Per Hyper-V, è necessario installare Azure Site Recovery Provider e l'agente di Recovery Services su ogni host o nodo cluster Hyper-V. Sono disponibili diversi punti di ripristino, con "Latest" come valore predefinito.
- Azure Functions è l'offerta serverless principale di Microsoft, basata sugli eventi e invocata tramite trigger specificati, con input e output configurati tramite bindings. Durable Functions consente la creazione di funzioni orchestrator.
- Azure Logic Apps è più semplice rispetto ad Azure Functions e non richiede la scrittura di codice. Viene invocato utilizzando trigger specificati.
- I container vengono utilizzati per implementare l'architettura a microservizi. Azure Container Instances è adatto a requisiti semplici, mentre Azure Kubernetes Service o Azure Service Fabric sono alternative consigliate.
- Azure API Management funge da gateway tra i client e i microservizi, gestendo compiti di gestione come sicurezza, monitoraggio, analisi e limitazione del traffico.
- Azure App Service Web Apps viene comunemente utilizzato per distribuire applicazioni web senza un'architettura a microservizi. I deployment slots consentono di avere più version

i dell'app in slot diversi e di scambiare lo slot di staging con quello di produzione quando si è pronti.
- Il miglioramento delle prestazioni delle app web può essere ottenuto tramite la scalabilità, la memorizzazione nella cache con Azure Redis Cache e l'utilizzo di una rete di distribuzione dei contenuti per servire contenuti statici agli utenti in diverse regioni geografiche.
- Per rendere un'app web altamente disponibile, viene distribuita una copia di backup nella regione associata e viene utilizzato Azure Traffic Manager per la gestione del routing durante un failover.
- Il livello di servizio Isolated è adatto per le app web che richiedono più di 20 istanze, un rapporto memoria-CPU elevato o isolamento di rete sicuro.
- Le API web possono essere ospitate creando un'API App in Azure App Service e vengono protette utilizzando Azure Active Directory o AAD B2C per le app web e mobili rivolte ai clienti. Il servizio di gestione delle API può anche fungere da gateway per le API.
- Azure Batch è consigliato per l'esecuzione di applicazioni HPC, che prevede il caricamento dell'applicazione e dei file di dati in Azure Storage, la creazione di un pool di nodi di calcolo, la creazione di un job e l'aggiunta di attività al job. Spesso è possibile utilizzare le VM a bassa priorità per risparmiare denaro.
- Progettare soluzioni Azure implica l'utilizzo di macchine virtuali, calcolo serverless e microservizi; progettare soluzioni web utilizzando Azure App Service e l'esecuzione di applicazioni intensive dal punto di vista del calcolo utilizzando Azure Batch.