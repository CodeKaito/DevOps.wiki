# Introduction to Amazon Web Services (AWS)
## AWS Compute
AWS Compute comprende i servizi che sono al centro della piattaforma di cloud computing di Amazon Web Services. Compute Services ti consente di eseguire il tuo codice nel cloud, in server e container virtuali o con script senza server. Pensa a Compute Services come ai server nella tua configurazione on-premise. Qui è dove il codice viene memorizzato ed eseguito.

### EC2
EC2 è l'acronimo di Elastic Compute Cloud ed è il servizio che ti consente di avviare e arrestare rapidamente i server cloud più simili ai tuoi server on-premise, ogni server virtuale EC2, chiamato istanza EC2, è un computer in esecuzione nel cloud a cui hai pieno accesso e controllo.

Quando si avvia un'istanza, è possibile selezionare il tipo di istanza desiderato, la sua velocità, la sua capacità di archiviazione e memoria, il sistema operativo in esecuzione, il software fornito in bundle con essa e altro ancora.

EC2 addebita i costi in base al numero e al tipo di istanze EC2 che hai installato e in esecuzione. Ogni tipo di istanza EC2 ha un costo orario, che va da frazioni di centesimo a dollari all'ora, e fintanto che è in esecuzione addebiterà sul tuo account quel costo all'ora, indipendentemente dalla quantità di calcolo che sta facendo.

### Elastic
Elastic significa che le tue istanze sono facilmente attivabili o disattivabili, senza doversi preoccupare dei tuoi dati, delle tue reti o di qualsiasi altra cosa.

Le istanze EC2 sono dotate di una certa quantità di spazio di archiviazione e memoria incorporati, ma poiché le istanze possono essere attivate o disattivate in qualsiasi momento e porteranno con sé i propri dati locali, non dovresti mai trattare i dati sull'istanza EC2 come persistenti.

### Elastic Load Balancer - ELB
E' un servizio per gestire le istanze EC2, imposti una rete virtuale per tutte le tue istanze EC2 e instradi tutto il traffico che entra nella rete attraverso il Load Balancer. Il Load Balancer instraderà quel traffico alle varie istanze EC2, in modo che ognuna di esse abbia un carico più o meno uguale.

### Container Services - EC2
E' un servizio di orchestrazione dei container, è costruito sopra le istanze EC2, ma astrae i server virtuali e li tratta tutti come un singolo cluster, su cui puoi eseguire le tue applicazioni containerizzate.

### Elastic Beanstalk
è un modo per eseguire il tuo codice utilizzando EC2, Elastic Load Balancer e altri servizi AWS, ma senza dover eseguire tu stesso il provisioning di tali servizi. Carichi il tuo codice su Elastic Beanstalk e Beanstalk si occupa di distribuire il codice alle istanze EC2, eseguire un Load Balancer, avviare e collegare i volumi di storage e molto altro. Elastic Beanstalk rende la distribuzione del codice molto semplice per uno sviluppatore che potrebbe non voler prestare attenzione ai dettagli disordinati di come viene distribuito.

## AWS Storage and Database
I servizi di archiviazione dati AWS sono raggruppati in due gruppi di servizi principali: archiviazione AWS e database AWS.
### Storage Database
I principali servizi di storage AWS sono EBS, S3, EFS e Glacier:
EBS è Elastic Block Storage ed è proprio come il tuo disco rigido. S3 è l'acronimo di Simple Storage Service ed è specificamente progettato per l'archiviazione di file. EFS è Elastic File System ed è un file system basato su cloud creato da Amazon. E Glacier è solo Glacier, ed è una soluzione di backup e cold storage.

### Elastic Block Storage - EBS
L'archiviazione a blocchi si riferisce semplicemente all'archiviazione che si comporta come un disco rigido. Ottieni un blocco di archiviazione di una certa dimensione e non ha un formato particolare e puoi fare ciò che desideri con esso, come installare un database o un file system.

### Simple Storage Service - S3
Simple Storage Service è un sistema di archiviazione basato su oggetti. Il disco rigido del tuo computer viene fornito con un file system installato che crea una gerarchia di cartelle all'interno delle quali memorizzi i tuoi file e ogni file ha un nome e una posizione univoci all'interno del file system.
Per esempio: se disponi di un'app Web, potresti voler archiviare i dati degli utenti su EBS, mentre archivi le immagini per la tua app in S3.

### Elastic File System - EFS
A differenza di altri file system, che non sono progettati pensando al cloud, EFS semplifica il montaggio di un singolo volume su più istanze EC2.

### Glacier
Glacier, d'altra parte, è principalmente un servizio di backup dei dati. È davvero molto economico archiviare i tuoi dati su Glacier, ma è più difficile, più lento e più costoso caricarli o scaricarli.

### Database
I database sono un ottimo modo per archiviare i dati in testo semplice, ma generalmente non sono il modo migliore per archiviare file, documenti, supporti e simili.

### Amazon Relational Database Service - RDS
Offre un modo semplice e gestito da Amazon per eseguire database relazionali comuni, come MySQL o PostgreSQL
Invece di eseguire il software del database su un'istanza EC2 e ospitare il database stesso su un volume EBS associato, puoi semplicemente creare un database delle dimensioni e del tipo che desideri tramite RDS e Amazon si occuperà della gestione di tutti i dettagli sottostanti.

### Amazon Aurora
Amazon Aurora è un database compatibile con MySQL che Amazon ha progettato da zero per funzionare sui propri server Cloud.
È molto più veloce e affidabile rispetto all'esecuzione di MySQL tramite EC2 o RDS, ma anche più costoso. Puoi solo avviare database di grandi dimensioni, il che significa che Aurora è più appropriato per grandi applicazioni pronte per la produzione, non per applicazioni piccole, che devono essere eseguite localmente, perché è un software solo cloud o sono attualmente in fase di test.

### DynamoDB
DynamoDB è, come Aurora, un database basato su cloud creato da Amazon, tuttavia, a differenza di Aurora o RDS, Dynamo è un database NoSQL. Ciò significa che è possibile creare database basati su documenti, che non richiedono la rigidità dei tipi di dati richiesta da SQL.

### AWS ElastiCache 
Mentre le altre opzioni del database memorizzano i dati in archivi a lungo termine, come dischi rigidi o dischi a stato solido, ElastiCache funziona con due database che memorizzano le informazioni in memoria. La memoria è molto veloce da accedere ma non è persistente, il che la rende adatta per alcune applicazioni ma non per l'archiviazione di dati a lungo termine.
