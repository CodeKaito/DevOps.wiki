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


