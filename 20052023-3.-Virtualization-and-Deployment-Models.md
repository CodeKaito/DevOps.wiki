# What is a virtual machine?
La virtualizzazione è il processo di utilizzo di un software speciale su una macchina fisica - l'host - per creare macchine virtuali. Questo software speciale è chiamato hypervisor e una macchina virtuale è chiamata "guest". La virtualizzazione moderna tende a essere basata sull'hardware piuttosto che sul software, il che significa che possiamo utilizzare le risorse dell'host in modo più efficiente. 

Una macchina virtuale è in realtà solo un file sul disco rigido e per gli utenti appare e agisce in modo non diverso da un computer fisico. Può essere configurata per utilizzare qualsiasi sistema operativo e qualsiasi quantità di risorse, come la capacità della CPU e lo spazio di archiviazione, del suo host. L'unico limite al numero di macchine virtuali che possono essere create ed eseguite è la CPU, la RAM e le altre risorse dell'host. Soprattutto la RAM è quasi sempre il principale fattore limitante.

### Come funziona la virtualizzazione?
La virtualizzazione elimina il costo associato all'energia e risorse per far funzionare il server, consentendo ai fornitori di cloud di virtualizzare, o consolidare, i server fisici in un numero inferiore di server più potenti ed efficienti dal punto di vista energetico. Una macchina virtuale può quindi eseguire sistemi operativi e applicazioni separati, tutti installati su un unico server fisico. Più macchine virtuali possono essere eseguite contemporaneamente e condividere le risorse hardware sottostanti, in modo da utilizzarle in modo molto più efficiente. 

### Vantaggi della virtualizzazione 
La virtualizzazione costituisce la base per i servizi cloud perché consente ai provider di ottimizzare le risorse, permettendo di applicare prezzi di utilità e servizi on-demand.  

### Efficienza dei costi 
La virtualizzazione offre evidenti vantaggi in termini di costi, tra cui la riduzione delle spese di capitale: è necessario meno hardware perché più macchine virtuali possono essere eseguite su un singolo host. Inoltre, i costi operativi sono più bassi perché il data center richiede meno spazio, energia e raffreddamento. 

### Isolamento dalle minacce 
L'isolamento di ogni sistema guest in un ambiente virtuale significa che un problema a una macchina guest non si ripercuote sulle altre e che è improbabile che un attacco alla sicurezza di un guest si ripercuota su una macchina host.  

### Backup e ripristino del sistema 
Le macchine virtuali sono semplici programmi, quindi possono essere facilmente copiate e ripristinate. Le "istantanee" consentono di creare più copie identiche di una macchina virtuale, in modo che, se succede qualcosa al sistema, la copia possa essere ripristinata allo stato originale. 

L'ottimizzazione delle risorse attraverso la virtualizzazione significa che i fornitori di cloud possono offrire un ambiente efficiente e sicuro, e le organizzazioni degli utenti dovrebbero aspettarsi di condividere questi vantaggi attraverso un servizio flessibile ed economico.

# Cloud Deployment
Esistono quattro principali modelli di distribuzione del cloud che le organizzazioni possono utilizzare: cloud pubblico, cloud privato, community cloud e cloud ibrido.

### Cloud pubblico
I cloud pubblici sono disponibili per chiunque. I fornitori di cloud offrono un'infrastruttura condivisa che comprende risorse di storage, database e rete, e di solito servizi di piattaforma e software. Gli utenti e le organizzazioni possono accedere ai servizi del cloud pubblico da qualsiasi luogo, purché dispongano di una connessione a Internet.

L'infrastruttura dei server è di proprietà del fornitore di servizi che li gestisce e amministra, quindi le organizzazioni non devono acquistare o mantenere il proprio hardware. I servizi sono generalmente forniti con prezzi di utilità, il che significa che le organizzazioni pagano solo per ciò che utilizzano e possono essere aumentati o ridotti per soddisfare la domanda.

Pro:
> Accessibilità globale: Poiché la maggior parte dei cloud pubblici sono basati su Internet, è possibile accedere ai dati da qualsiasi parte del mondo.

> Scalabilità: I cloud pubblici hanno la capacità di adattarsi ai cambiamenti nella dimensione e nella quantità dei dati archiviati. Nel caso in cui le esigenze dell'utente cambino, è possibile ingrandire o ridurre il servizio a seconda delle necessità.

> Riduzione dei costi: I cloud pubblici offrono servizi a basso costo grazie alla loro scalabilità e alla condivisione delle risorse.

> Aggiornamenti automatici: Gli aggiornamenti del software necessari per mantenere i dati sicuri e privati sono regolarmente eseguiti in modo automatico dal provider del cloud pubblico.

Contro:
> Sicurezza: I dati memorizzati su un cloud pubblico rimangono a rischio di attacchi informatici che potrebbero compromettere i dati e le informazioni sensibili dell'utente.

> Controllo limitato: Con i cloud pubblici, l'utente non ha il pieno controllo sulla sicurezza, sulla privacy e sulla gestione dei dati. L'azienda che offre il servizio è responsabile per la gestione dei dati dell'utente.

> Dipendenza dalla connessione Internet: Il funzionamento di un cloud pubblico dipende dalla connessione internet dell'utente. In caso di problemi di connessione, l'utente non può accedere ai suoi dati.

> Servizi limitati: I cloud pubblici spesso offrono solo una gamma limitata di servizi rispetto a quelli offerti da un cloud privato.

### Cloud privato
Un cloud privato è identico al cloud pubblico nel design. La differenza principale è che l'infrastruttura del cloud privato viene fornita per l'uso esclusivo da parte di una singola organizzazione con più utenti, ad esempio diverse unità aziendali. Può essere di proprietà, gestita e operata dall'organizzazione stessa, da un fornitore di servizi terzo o da una combinazione di entrambi. Può anche esistere all'interno o all'esterno della sede dell'organizzazione.

Pro:
> Maggior controllo sull'architettura tecnologica e sulla sicurezza dei dati.

> Flessibilità e personalizzazione del cloud in base alle esigenze specifiche dell'organizzazione.

> Capacità di scegliere le specifiche impostazioni di sicurezza.

> Maggiori possibilità di integrazione con le soluzioni IT esistenti.

> Capacità di gestire e analizzare i dati aziendali in modo più efficace.

Contro:
> Costi elevati per la creazione e la gestione di un cloud privato.

> Richiede competenze tecnologiche specializzate per la gestione e l'ottimizzazione.

> Maggiore responsabilità per la sicurezza e la disponibilità dei dati, con la necessità di continuo monitoraggio e manutenzione.

> Scalabilità limitata, con la necessità di investire ulteriormente in hardware e infrastruttura per aumentare le capacità del cloud.

> Potenziale impatto negativo sulla flessibilità e l'agilità aziendale.

### Community cloud
Un modello di community cloud è simile a un cloud privato: l'unica differenza è l'insieme degli utenti. In un cloud privato solo un'azienda mette a disposizione l'infrastruttura, mentre in un community cloud diverse organizzazioni con interessi simili condividono l'infrastruttura e le relative risorse.

Pro:
> Riduzione dei costi: I cloud comunitari permettono di condividere gli stessi servizi e risorse hardware, riducendo così i costi di infrastruttura.

> Affidabilità: Condividere la responsabilità su un'infrastructure cloud con altri membri della comunità garantisce una maggiore stabilità del servizio e l'eliminazione del rischio di perdita di dati.

> Scalabilità: Le infrastrutture cloud comuni sono progettate per gestire un grande volume di dati e risorse, quindi gli utenti possono scalare rapidamente le loro applicazioni in base alle loro esigenze.

> Accesso globale ai dati: Uno dei principali vantaggi dei cloud comunitari è la possibilità di accedere a dati globali condivisi e collaborare con persone in tutto il mondo.

Contro:

> Sicurezza: La condivisione delle risorse del cloud rende il sistema più vulnerabile ai possibili attacchi informatici. È importante garantire la sicurezza delle informazioni e la riservatezza dei dati.

> Dipendenza da servizi di terze parti: In un ambiente cloud comunitario, l'utente è costretto a dipendere dall'affidabilità, dagli standard di sicurezza e dai livelli di supporto di una terza parte.

> Controllo sull'infrastruttura cloud: Essendo l'infrastruttura gestita da un'intera comunità di utenti, l'utente potrebbe non avere un controllo completo sull'architettura del sistema.

> Prestazioni: L'utilizzo di un'infrastruttura cloud comune, potrebbero comportare delle difficoltà nella gestione delle prestazioni che rappresenta un punto critico per i carichi di lavoro di lavoro ad alte prestazioni.


### Cloud ibrido
Un cloud ibrido fa uso di due o più infrastrutture cloud distinte - private, pubbliche o comunitarie. Ad esempio, un'organizzazione può bilanciare la propria infrastruttura IT collocando le risorse mission-critical su un cloud privato sicuro e distribuendo le risorse meno sensibili su un cloud pubblico. Un cloud ibrido può essere utilizzato anche per il traffico stagionale o per il disaster recovery.

Pro:
> Agilità: la possibilità di espandere / ridurre le risorse cloud a seconda delle esigenze del business

> Sicurezza: le soluzioni ibride offrono una maggiore sicurezza dei dati rispetto a quelle completamente locali e completamente cloud

> Controllo: le soluzioni ibride offrono un maggiore controllo sulle risorse IT rispetto alle soluzioni completamente cloud

> Costo-efficienza: le soluzioni ibride offrono ai team IT la capacità di bilanciare il costo e la prestazione della gestione delle risorse, in modo da ridurre i costi e migliorare l'efficienza

Contro:

> Complessità: la natura ibrida delle soluzioni rende il deployment, la configurazione, la manutenzione e la gestione più complessi rispetto alle soluzioni locali o completamente cloud

> Integrazione: la gestione delle soluzioni ibride richiede un'elevata integrazione tra le risorse on-premises e quelle cloud

> Rischio di sicurezza: una strategia ibrida può portare a rischi di sicurezza aggiuntivi, poiché le soluzioni cloud sono meno controllate rispetto alle soluzioni locali

> Maggiori costi: lo sviluppo e la manutenzione di una soluzione ibrida richiedono maggiori risorse rispetto alle soluzioni completamente locali o completamente cloud.