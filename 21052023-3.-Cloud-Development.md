La trasformazione digitale è uno dei modi in cui le organizzazioni possono rendersi più competitive. DevOps e il cloud computing possono aiutarle a raggiungere questo obiettivo, per cui è importante capire la relazione tra i due.

DevOps riguarda i processi IT e il loro miglioramento, mentre il cloud computing riguarda la fornitura di tecnologia e servizi.

# Agile, DevOps and the Cloud - Che cos'è DevOps?
DevOps riguarda lo sviluppo agile del software, che prevede metodologie di sviluppo iterative e incrementali come Scrum, Kanban, Lean Development e Extreme Programming (XP).

## Obiettivo di DevOps
L'obiettivo principale del DevOps è il perfezionanamento della fornitura software con le seguenti caratteristiche:
comunicazione, la collaborazione, l'integrazione e l'automazione tra gli sviluppatori di software e le operazioni IT.

### DevOps e il cloud
I servizi cloud integrano i processi DevOps, collaborando per aiutare le organizzazioni a fornire i loro servizi IT e a raggiungere i loro obiettivi di trasformazione IT.

Le organizzazioni spesso utilizzano il cloud computing per rendere gli sviluppatori più produttivi ed efficienti. Utilizzando strumenti e servizi cloud per automatizzare il processo di creazione, gestione, distribuzione e monitoraggio delle applicazioni, i team di servizio accelerano il processo di sviluppo e riducono la frequenza e l'impatto degli errori umani.

DevOps significa che gli sviluppatori e le operazioni lavorano insieme, utilizzando il cloud come un unico linguaggio comune. 
Il cloud computing è essenziale per un approccio DevOps, in quanto consente la trasformazione dell'IT e, grazie a strumenti avanzati e all'automazione, aiuta le organizzazioni a semplificare i loro approcci e a incorporare i processi DevOps per realizzare la trasformazione aziendale.

### Trasformazione IT
Una trasformazione IT di successo è supportata dalla combinazione di DevOps e della tecnologia cloud in diversi modi: 
> Contribuiscono a portare più velocemente i prodotti sul mercato grazie a un accesso più rapido agli ambienti di sviluppo e alla semplificazione dei processi di sviluppo; 
> Una migliore automazione dei sistemi riduce la complessità e facilita la manutenzione del sistema; 
> Aumento della sicurezza grazie a processi automatizzati e ripetibili che eliminano gli errori e sviluppano controlli di sicurezza fin dall'inizio; 
> Le operazioni basate sul cloud riducono i tempi di inattività, grazie allo sviluppo di applicazioni cloud stateless che aumentano la disponibilità, migliorando così l'affidabilità aziendale e la soddisfazione dei clienti. 
> Scalabilità, che consente alle organizzazioni di aumentare la capacità automaticamente, o con un semplice clic, in risposta alle variazioni della domanda.

# Application Mindset and Practices
Il cloud è una risorsa software a tutti gli effetti, pertanto se si dovesse verificare un guasto nel cloud, possiamo solamente far ripartire lo script che lo faceva funzionare, anzicchè mettere tutto l'apparato fuori servizio.

### Pianificare i guasti
Pianificare i guasti significa evitare i singoli punti di guasto e averne almeno due di ogni tipo.
E' necessario implementare la suddivisione del server di modo che il carico venga gestito da più server.

### Il bilanciatore di carico
Qui entra in gioco il ruolo del bilanciatore di carico che reindirizzerà il traffico su più nodi del server, in modo che un server non sia più sovraccarico dell'altro.

### Aggiornamenti di versione 
I fornitori di servizi cloud di solito offrono solo le versioni più aggiornate di software e sistemi operativi. Sembra un'ottima idea, ma le organizzazioni spesso si affidano a versioni precedenti e il passaggio da un motore di database molto vecchio a uno più aggiornato potrebbe richiedere un po' di lavoro.

# Cloud Fundamentals and Cloud Computing
Il cloud computing è un pool remoto e virtuale di risorse condivise su richiesta che possono essere rapidamente distribuite su scala.

## La virtualizzazione
La virtualizzazione viene utilizzata da molto tempo nei data center on-premises e senza la virtualizzazione il Cloud computing non sarebbe possibile e consente di creare più macchine virtuali, o VM, che vengono eseguite su un singolo server. 
Ciascuna di queste macchine virtuali ha un proprio sistema operativo e una serie di applicazioni. 
Le macchine virtuali possono essere eseguite tutte contemporaneamente, in modo completamente indipendente, senza essere a conoscenza dell'esistenza reciproca.

## L'hypervisor
L'hypervisor è un software utilizzato per creare l'ambiente virtualizzato. Si colloca tra l'hardware fisico e le macchine virtuali e crea un pool condiviso di risorse hardware virtuali a cui ciascuna di esse può accedere. Qualsiasi richiesta da parte di una macchina virtuale all'hardware passa attraverso l'hypervisor, assicurando così che le risorse hardware siano condivise in modo appropriato secondo le necessità.

### Vantaggi della virtualizzazione
1. **Condividere facilmente le risorse.** La virtualizzazione rende molto più facile per molte persone diverse condividere lo stesso hardware. È possibile avere qualcuno che esegue Windows e qualcun altro che esegue Linux, entrambi allo stesso tempo e sullo stesso numero di computer. 

2. **Meno sprechi.** La maggior parte dei computer non funziona costantemente al 100%. In questo momento, il vostro computer sta probabilmente utilizzando solo una piccola parte della CPU e della memoria per riprodurre questo video. 
La virtualizzazione consente di accedere a risorse precedentemente inutilizzate. E quindi riduce il numero totale di computer necessari. 

3. **Riduzione dei costi operativi.** Con la virtualizzazione, ci sono meno computer inattivi. E meno hardware significa meno spazio, meno energia e meno raffreddamento. 

4. **Più rispettoso dell'ambiente.** Meno hardware da produrre e meno energia consumata significano che la virtualizzazione contribuisce anche a promuovere l'informatica verde.

## Storage resources
Le risorse di storage consentono di salvare e recuperare i dati non strutturati. Qualsiasi risorsa che consenta di archiviare nel Cloud elementi come immagini o video è classificata come risorsa di archiviazione. In un data center tradizionale, si dispone di DAS, o storage direttamente collegato, che comprende unità a stato solido e disco rigido. Potreste anche disporre di elementi come NAS o SAN, network attached storage o storage area network.

## Database resources
Le risorse di database consentono di memorizzare insiemi strutturati di dati da utilizzare nelle applicazioni. L'equivalente nel data center tradizionale comprende database come SQL Server, Oracle o MySQL. E le risorse di rete, che consentono di controllare il modo in cui tutte le altre risorse comunicano tra loro. In un data center tradizionale, queste risorse includono router, switch, firewall e bilanciatori di carico.

# Cloud Types
## Public cloud
Un cloud pubblico è un insieme di servizi virtuali on-demand offerti al pubblico. Il fornitore affitta essenzialmente l'uso del suo hardware a molti clienti diversi.

## Private cloud
Un cloud privato è simile a un cloud pubblico, ma la differenza principale è che le risorse non sono condivise con il pubblico in generale. In genere, un'azienda crea il proprio cloud privato e condivide le risorse tra i vari reparti. Tutto è ospitato, gestito e di proprietà dell'azienda. Ciò consente un controllo diretto sulle risorse. Le aziende che desiderano mantenere un controllo più stretto sulla sicurezza possono adottare questa architettura.

## Hybrid cloud
Un cloud ibrido è letteralmente la combinazione di cloud pubblico e privato. In altre parole, avrai alcune risorse dedicate in un cloud privato per carichi di lavoro prevedibili, ma quando esaurirai tutte le risorse disponibili, potrai sempre richiederne di più da un cloud pubblico. 

In pratica, il modello ibrido tende a risentire degli svantaggi di entrambe le soluzioni. E per questo motivo, i cloud ibridi sono in genere configurazioni a breve termine. Spesso rappresentano uno stato di transizione per le imprese. Di solito è più un modo per colmare la transizione da on-premise a un modello di cloud pubblico.

# Cloud Concepts
Caratteristiche del cloud computing:

## Risorse su richiesta
Ciò significa essenzialmente che quando si desidera eseguire il provisioning di una risorsa all'interno del cloud, è quasi immediatamente disponibile. Li assegni quando e dove ne hai bisogno. Non è più necessario attendere che l'hardware venga ordinato, installato, cablato e configurato prima di poterlo utilizzare. Spesso è semplice come compilare un modulo e fare clic su Invia.

## A consumo
Con molti servizi cloud, paghi solo per quello che usi. Cosa voglio dire con questo? Bene, se hai un server in esecuzione solo per due ore e poi lo spegni, pagherai solo due ore di risorse di calcolo. È proprio come la tua bolletta elettrica a casa e come paghi solo per l'elettricità che usi.

## Scalabilità e agilità
Il cloud computing ti offre la possibilità di scalare rapidamente le risorse del tuo ambiente, sia verso l'alto che verso il basso, dentro e fuori. Dipende dai requisiti e dalle richieste della tua applicazione e dei tuoi servizi. Quando si esegue il ridimensionamento, si alterano la potenza e le prestazioni di una particolare istanza. Forse ne stai usando uno con maggiore CPU o potenza di memoria. Quando esegui il ridimensionamento in entrata e in uscita, stai semplicemente aggiungendo o rimuovendo istanze alla tua flotta di risorse di elaborazione. Questo ti offre la massima flessibilità per stare al passo con le mutevoli esigenze del mercato. E ti libera per provare cose nuove e sperimentare con costi iniziali molto più bassi.

## Economia di scala
I fornitori di cloud pubblico possono acquistare hardware a un prezzo molto più basso grazie ai prezzi all'ingrosso. Inoltre, è semplicemente più economico creare ed eseguire grandi data center nel cloud pubblico piuttosto che avere ogni azienda con il proprio on-premise. Tu, come utente finale, puoi beneficiare di questi costi delle risorse eccezionalmente bassi rispetto all'hosting tradizionale.

## Altamente disponibile
In base alla progettazione, molti dei servizi principali nel cloud pubblico vengono replicati in diverse zone geografiche e regioni. Ciò significa che un'interruzione in un'area non deve comportare tempi di inattività. Quando una zona si interrompe, di solito puoi passare senza problemi a un'altra. In questo modo, puoi garantire la durabilità dei tuoi dati e la disponibilità dei tuoi servizi.

## Flessibilità ed elasticità
Il cloud computing offre un'enorme flessibilità ed elasticità al tuo approccio progettuale. Puoi scegliere di avere tutte le risorse di cui hai bisogno. Decidi tu quanto e per quanto tempo lo vuoi e in quale scala. Hai il pieno controllo e puoi apportare modifiche abbastanza significative senza preoccuparti degli sprechi.

## Infrastruttura condivisa
Come discusso in precedenza, più istanze in esecuzione sullo stesso hardware riducono significativamente la quantità di hardware fisico richiesto. Questo a sua volta riduce la quantità di alimentazione, raffreddamento e spazio richiesto. Tutto ciò si traduce in costi più bassi per te, il cliente.

## Sicurezza
Ora, questo è uno degli argomenti più discussi all'interno del cloud computing e molte aziende hanno ancora dubbi. Tuttavia, i principali fornitori di cloud pubblico sono considerati più sicuri del proprio data center. I principali fornitori operano con uno standard di sicurezza eccezionalmente elevato. Gestiscono la sicurezza del cloud proteggendo i data center. E sta a te garantire la sicurezza nel cloud sfruttando correttamente gli strumenti, i servizi e le applicazioni disponibili. Se copi le tue informazioni private su un sito Web accessibile pubblicamente, è colpa tua.

# Cloud Service Models
Infrastruttura as a Service, Platform as a Service e Software as a Service

Le offerte SaaS richiedono poca o nessuna configurazione, ma di solito offrono la minima quantità di personalizzazione. 
Platform as a service offre un maggiore livello di controllo, ma richiede più configurazione. In sostanza, hai accesso a un determinato ambiente e puoi creare o eseguire ciò che desideri su di esso. L'architettura sottostante, il sistema operativo hardware e forse anche cose come le librerie, sono tutte gestite dal fornitore del cloud. Fondamentalmente questo offre agli sviluppatori una piattaforma semplice su cui distribuire ed eseguire il codice. Possono concentrarsi sulla scrittura del software e non devono perdere molto tempo a mantenere, aggiornare e applicare patch ai server.

Il più alto livello di personalizzazione offerto è sull'infrastruttura come servizio. Ora questi servizi ti danno la possibilità di progettare il tuo data center virtuale. Puoi iniziare configurando una rete virtuale con router, firewall e intervalli di indirizzi IP privati. Quindi puoi configurare diverse istanze di macchine virtuali. Scegli il sistema operativo nelle librerie, installa tutte le applicazioni. Sembra molto più vicino al tuo data center locale tradizionale. Ora, questo servizio offre il massimo livello di personalizzazione e controllo, tuttavia, l'hardware sottostante è ancora gestito dal fornitore. Quindi non avrai il controllo completo e ci saranno dei limiti su ciò che puoi e non puoi cambiare.