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
