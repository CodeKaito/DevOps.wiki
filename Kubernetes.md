# Kubernetes
Il container è un processo che condivide risorse con l'host.

### Pod
Un pod in Kubernetes è la più piccola unità di base che può essere creata e gestita nell'orchestrazione dei container. Un pod rappresenta un'istanza eseguibile di una o più applicazioni containerizzate, insieme alle risorse di supporto necessarie come le reti e lo storage.

All'interno di un pod, i container condividono lo stesso ambiente di rete, il namespace del sistema operativo e possono comunicare tra loro tramite il loopback di rete. I container all'interno di un pod possono anche condividere volumi, consentendo loro di accedere e scrivere dati sullo stesso filesystem condiviso.

I pod fungono da unità atomica di distribuzione e scalabilità in Kubernetes. Possono essere avviati, fermati, schedulati e scalati in modo coerente come una singola entità. Kubernetes è responsabile della gestione dei pod, assicurandosi che siano sempre in uno stato desiderato e ridistribuendo i pod in caso di errori o richieste di scalabilità.

È importante notare che i pod in Kubernetes sono spesso progettati per essere effimeri e sostituibili. Questo significa che i pod possono essere creati e distrutti liberamente senza causare impatti significativi sulle applicazioni, poiché Kubernetes può gestire la distribuzione e la scalabilità in modo trasparente.

### Kubernetes Infrastructure
L'infrastruttura di Kubernetes è l'insieme di componenti hardware e software necessari per eseguire un cluster Kubernetes. Fornisce le risorse e l'ambiente necessari per ospitare e gestire le applicazioni containerizzate in modo affidabile e scalabile.

L'infrastruttura di Kubernetes è composta da diversi elementi chiave:

1. Master Node: Il master node è il nodo principale del cluster Kubernetes. Gestisce il controllo e la gestione del cluster, coordinando tutte le attività tra i nodi worker. Il master node è composto da vari componenti, tra cui l'API server, il controller manager, l'etcd (un datastore distribuito), e il scheduler.

2. Worker Nodes: I worker nodes, o nodi lavoratori, sono i nodi in cui vengono eseguiti i container e le applicazioni. Ogni worker node ospita uno o più pod, che rappresentano le unità di lavoro atomiche di Kubernetes. I worker nodes sono gestiti dal master node e comunicano con esso tramite l'API server.

3. Container Runtime: Il container runtime è il software responsabile dell'esecuzione dei container. Kubernetes supporta diversi container runtime, tra cui Docker, containerd e CRI-O. Il container runtime si occupa della creazione, dell'avvio, della gestione e dell'isolamento dei container.

4. Networking: Kubernetes richiede una rete ben configurata per consentire la comunicazione tra i pod all'interno del cluster e con il mondo esterno. Ci sono diverse soluzioni di networking disponibili per Kubernetes, come Flannel, Calico e Weave, che consentono di creare una rete virtuale e di gestire le regole di comunicazione tra i nodi e i pod.

5. Storage: Kubernetes offre una varietà di opzioni di storage per le applicazioni containerizzate. Ci sono volumi persistenti che consentono la persistenza dei dati tra gli avvii dei pod, e ci sono anche opzioni di storage dinamico che consentono la creazione di volumi su richiesta in base alle esigenze delle applicazioni.

L'infrastruttura di Kubernetes fornisce un ambiente scalabile, resiliente e gestito per eseguire applicazioni containerizzate. Grazie alla sua architettura modulare e alla sua flessibilità, Kubernetes può essere implementato su diverse piattaforme di infrastruttura, come cloud pubblici, data center privati e ambienti ibridi.

### Kube-proxy
Il kube-proxy è un componente essenziale di Kubernetes che fornisce servizi di rete all'interno di un cluster. Il suo scopo principale è di gestire le connessioni di rete tra i pod e gli altri componenti del cluster.

Il kube-proxy agisce come un proxy di rete e inoltra il traffico di rete tra i pod e i servizi Kubernetes. Svolge diverse funzioni chiave:

1. Service Discovery: Il kube-proxy monitora lo stato dei servizi Kubernetes all'interno del cluster e tiene traccia delle modifiche, come la creazione o l'eliminazione di servizi. Utilizzando il meccanismo di Service Discovery di Kubernetes, il kube-proxy è in grado di instradare il traffico verso i pod corretti associati a un determinato servizio.

2. Load Balancing: Quando più pod forniscono lo stesso servizio, il kube-proxy implementa il bilanciamento del carico per distribuire equamente il traffico tra di essi. Questo assicura che la richiesta di un servizio venga indirizzata a uno dei pod disponibili in modo bilanciato, migliorando le prestazioni e garantendo l'affidabilità del servizio.

3. IP Virtual Virtual Address (VIP): Il kube-proxy utilizza un indirizzo IP virtuale (VIP) per rappresentare un servizio all'interno del cluster. I client esterni possono connettersi al VIP e il kube-proxy si occupa di instradare il traffico verso i pod corrispondenti. Ciò consente di rendere i servizi accessibili in modo uniforme e affidabile all'interno del cluster.

4. IP Tables e IPVS: Il kube-proxy utilizza IP Tables o IPVS (IP Virtual Server) come meccanismo per l'instradamento del traffico di rete. IP Tables è il meccanismo predefinito utilizzato dal kube-proxy, mentre IPVS è una opzione avanzata che offre prestazioni migliori e più funzionalità di bilanciamento del carico.

Il kube-proxy è eseguito su ogni nodo del cluster Kubernetes ed è responsabile della gestione dei servizi di rete all'interno del cluster. Attraverso il suo ruolo di bilanciatore del carico e instradatore del traffico, il kube-proxy contribuisce a garantire la connettività affidabile e scalabile delle applicazioni all'interno di un ambiente Kubernetes.

- Pod Master: Il Pod Master è un componente critico del cluster Kubernetes ed è responsabile della gestione e del coordinamento di tutti gli altri componenti del cluster. Include il Kube-ApiServer, ETCD, Kube-controller-manager e Kube-scheduler, che lavorano insieme per fornire funzionalità di orchestrare le applicazioni all'interno del cluster.

- Pod Worker: Il Pod Worker è un nodo all'interno del cluster Kubernetes che esegue i carichi di lavoro effettivi. Ogni Pod Worker ospita uno o più pod, che rappresentano le istanze delle applicazioni in esecuzione. Il Pod Worker esegue il Kubelet, che è responsabile della gestione dei pod sul nodo e dell'interazione con il Pod Master per ottenere le istruzioni e i nuovi pod da eseguire.

- Kube-ApiServer: Il Kube-ApiServer è il componente che espone l'API di Kubernetes e gestisce tutte le richieste degli utenti, degli sviluppatori e degli strumenti esterni. Funge da gateway per tutte le operazioni di amministrazione e gestione del cluster, consentendo agli utenti di interagire con il cluster tramite comandi API.

- ETCD: ETCD è un database distribuito altamente affidabile utilizzato da Kubernetes per archiviare lo stato del cluster, come le configurazioni dei servizi, i metadati dei pod, i dati di configurazione e altro ancora. ETCD garantisce la coerenza e la persistenza dei dati del cluster e fornisce un meccanismo di ripristino in caso di errori.

- Kube-controller-manager: Il Kube-controller-manager è un componente del Pod Master responsabile della gestione dei controller all'interno del cluster. I controller monitorano lo stato del cluster e prendono azioni appropriate per garantire che il cluster rimanga nello stato desiderato. Ciò include la gestione dei pod, la gestione dei servizi, la gestione delle repliche e altre funzionalità di gestione.

- Kubelet: Il Kubelet è un componente eseguito su ogni nodo del cluster Kubernetes ed è responsabile della gestione dei pod sul nodo. Il Kubelet riceve le istruzioni dal Pod Master e si assicura che i pod siano in esecuzione correttamente, avviando nuovi pod, monitorando lo stato dei pod e comunicando con il Pod Master per segnalare le informazioni di stato.

- Kube-scheduler: Il Kube-scheduler è un componente del Pod Master responsabile della pianificazione dei pod sulle risorse disponibili dei nodi all'interno del cluster. Il Kube-scheduler prende in considerazione diversi fattori, come la capacità dei nodi, le richieste delle risorse dei pod, le politiche di pianificazione e altre considerazioni per assegnare i pod ai nodi appropriati in modo efficiente.

### Kubernetes World
- Namespace: Un Namespace in Kubernetes è un meccanismo per creare un ambito isolato all'interno di un cluster. Consente di organizzare e separare le risorse del cluster in gruppi logici. I Namespace possono essere utilizzati per separare le applicazioni, gli ambienti (come sviluppo, test, produzione) o i team all'interno del cluster, fornendo un'unità di isolamento e gestione delle risorse.

- ResourceQuota: Un ResourceQuota in Kubernetes è un oggetto che definisce limiti e quote sulle risorse che possono essere utilizzate all'interno di un Namespace. Consente di controllare e limitare l'uso delle risorse, come CPU, memoria, storage, numero di oggetti e altro ancora, da parte dei pod, dei servizi e di altre risorse all'interno del Namespace. Un ResourceQuota aiuta a prevenire l'utilizzo eccessivo delle risorse da parte delle applicazioni e a garantire una corretta allocazione delle risorse all'interno del cluster.

- Limit: In Kubernetes, un Limit è un attributo specificato per un pod o un contenitore all'interno di un pod, che definisce i limiti massimi delle risorse che il pod o il contenitore può utilizzare. Questi limiti possono includere la quantità massima di CPU, memoria, storage e altre risorse che possono essere allocate per un pod. I Limit consentono di impostare politiche di limitazione delle risorse per garantire una distribuzione equa delle risorse all'interno del cluster e prevenire l'utilizzo eccessivo delle risorse da parte delle applicazioni.

- Deployment: Un Deployment in Kubernetes è un oggetto che definisce lo stato desiderato per le istanze di un'applicazione all'interno del cluster. Un Deployment gestisce la creazione, l'aggiornamento e la scalabilità dei pod che costituiscono l'applicazione. Consente di dichiarare il numero desiderato di repliche del pod e definire le politiche di rollout per gli aggiornamenti dell'applicazione. Il Deployment si assicura che il numero specificato di repliche del pod sia sempre in esecuzione e gestisce il processo di rollout per garantire una transizione senza problemi durante gli aggiornamenti.

- Pod: In Kubernetes, un Pod è l'unità di base per l'esecuzione delle applicazioni. Un Pod rappresenta un singolo esemplare di un processo in esecuzione all'interno del cluster. Può contenere uno o più contenitori che condividono risorse come la rete e lo spazio di archiviazione. I Pod vengono utilizzati per eseguire e scalare le applicazioni all'interno del cluster, e ogni Pod ha un indirizzo IP unico all'interno del cluster.

- ConfigMap: Un ConfigMap in Kubernetes è un oggetto che contiene dati di configurazione utilizzati dalle applicazioni all'interno dei pod. Consente di separare i dati di configurazione dalle immagini dell'applicazione e di rendere la configurazione flessibile e gestibile in modo indipendente dall'applicazione stessa. Un ConfigMap può contenere coppie chiave-valore o file di configurazione e può essere montato come un volume all'interno dei pod per fornire i dati di configurazione all'applicazione.

- Secret: Un Secret in Kubernetes è un oggetto che viene utilizzato per gestire e memorizzare dati sensibili, come password, token di accesso, certificati e altre informazioni riservate. I Secret vengono utilizzati per proteggere e fornire in modo sicuro le informazioni sensibili alle applicazioni all'interno dei pod. I dati all'interno di un Secret vengono memorizzati in modo criptato e possono essere montati come volumi o utilizzati come variabili di ambiente all'interno dei pod.

- Service: Un Service in Kubernetes è un oggetto che definisce una risorsa di rete persistente per esporre e rendere disponibili le applicazioni eseguite all'interno dei pod. Un Service definisce un nome e un indirizzo IP stabile per un set di pod e fornisce un bilanciamento del carico tra le repliche del pod. I Service possono essere utilizzati per esporre le applicazioni all'interno del cluster o per consentire l'accesso esterno alle applicazioni tramite il routing del traffico di rete.

- Ingress: L'Ingress in Kubernetes è un oggetto che gestisce l'accesso esterno alle applicazioni all'interno del cluster. Funge da ingress point per il traffico di rete e definisce le regole di routing per indirizzare il traffico verso i servizi all'interno del cluster. L'Ingress consente di configurare regole di routing basate su URL, host, path e altre proprietà per indirizzare il traffico verso i servizi appropriati. È spesso utilizzato per l'esposizione delle applicazioni Web all'esterno del cluster e per la gestione del traffico HTTP/HTTPS.

### Deploying application in Kubernetes
Kubernetes permette di distribuire le applicazioni all'interno di un cluster. Utilizzando oggetti come Deployment, StatefulSet o DaemonSet, è possibile definire lo stato desiderato dell'applicazione e Kubernetes si occuperà di creare e gestire i pod necessari per soddisfare quel requisito. L'utilizzo di Kubernetes per il deployment delle applicazioni offre scalabilità, tolleranza ai guasti e gestione semplificata delle risorse.

- Resource Isolation: Kubernetes offre un'efficace isolamento delle risorse tra le applicazioni. Utilizzando i Namespace, è possibile separare e isolare le risorse di diversi ambienti o applicazioni all'interno di un cluster. Ciò significa che le risorse di una determinata applicazione o team non interferiranno con le risorse di altre applicazioni o team. Questo permette di gestire e monitorare le risorse in modo più efficiente e di prevenire eventuali problemi di interferenza tra le applicazioni.

- Logical grouping: Kubernetes permette di raggruppare logicamente le risorse attraverso concetti come i Namespace e le etichette (labels). I Namespace consentono di creare ambiti isolati all'interno di un cluster, mentre le etichette consentono di assegnare metadati alle risorse e di organizzarle in gruppi logici. Questo facilita l'organizzazione, la gestione e la navigazione delle risorse all'interno del cluster.

- Access control and resource quotas: Kubernetes offre un sistema di controllo degli accessi e quote delle risorse per gestire l'accesso e l'uso delle risorse nel cluster. È possibile definire regole di accesso basate sui ruoli e assegnarle ai diversi utenti o gruppi. Inoltre, i ResourceQuota consentono di definire limiti sulle risorse utilizzate all'interno di un Namespace, garantendo un utilizzo equo delle risorse e prevenendo l'utilizzo eccessivo.

- Networking: Kubernetes fornisce un sistema di networking flessibile per consentire la comunicazione tra i pod e le applicazioni all'interno del cluster. Ogni pod ha il suo indirizzo IP unico e può comunicare con altri pod all'interno dello stesso cluster. Kubernetes gestisce il routing del traffico di rete tra i pod e i servizi, consentendo la comunicazione tra le diverse parti dell'applicazione. Inoltre, Kubernetes supporta la configurazione di reti virtuali, l'uso di LoadBalancer e altri meccanismi di networking avanzati.

- Visibility and monitoring: Kubernetes offre strumenti e integrazioni per monitorare e visualizzare lo stato delle applicazioni e delle risorse all'interno del cluster. È possibile utilizzare strumenti come Kubernetes Dashboard, Prometheus, Grafana e molti altri per monitorare le metriche delle risorse, le prestazioni delle applicazioni e raccogliere informazioni dettagliate sullo stato del cluster. Questo permette di ottenere una visione completa e dettagliata delle applicazioni in esecuzione e delle risorse utilizzate nel cluster.

## Kubernetes Service
Il ClusterIP Service è uno dei tipi di servizio disponibili in Kubernetes per esporre un'applicazione all'interno di un cluster.
il servizio ClusterIP di Kubernetes fornisce un'interfaccia stabile e interna per accedere ai pod all'interno di un cluster, consentendo la comunicazione tra le diverse parti dell'applicazione all'interno del cluster stesso.

Quando si crea un servizio di tipo ClusterIP, Kubernetes assegna un indirizzo IP virtuale (detto ClusterIP) al servizio. Questo indirizzo IP è interno al cluster e viene utilizzato per consentire la comunicazione tra i pod all'interno del cluster e il servizio stesso. Il servizio ClusterIP è accessibile solo all'interno del cluster e non è raggiungibile dall'esterno.

Il ClusterIP Service consente di raggruppare i pod dietro al servizio e assegnare loro un nome di servizio. I client all'interno del cluster possono quindi accedere al servizio utilizzando il nome di servizio, invece di dover conoscere gli indirizzi IP specifici dei pod. Kubernetes si occupa automaticamente di instradare le richieste dei client verso i pod corrispondenti dietro al servizio.

Il ClusterIP Service offre una forma di bilanciamento del carico di base, distribuendo le richieste tra i pod in base all'algoritmo di bilanciamento del carico predefinito. Inoltre, il servizio ClusterIP può essere utilizzato come destinazione per altri servizi o ingressi, consentendo di esporre le applicazioni attraverso un servizio più stabile e affidabile.

### ClusterIP, LoadBalancer, NodePort e Ingress in Kubernetes:

1. ClusterIP: Il servizio ClusterIP fornisce una modalità di accesso interno ai pod all'interno del cluster. Esso assegna un indirizzo IP virtuale (ClusterIP) al servizio, che può essere utilizzato per comunicare con i pod all'interno del cluster. Il servizio ClusterIP non è accessibile dall'esterno del cluster.

2. LoadBalancer: Il servizio LoadBalancer è un'estensione del servizio ClusterIP e viene utilizzato per esporre un'applicazione su un bilanciatore di carico esterno. Quando si crea un servizio LoadBalancer, Kubernetes si integra con il bilanciatore di carico del cloud provider (ad esempio AWS ELB, GCP LoadBalancer) per assegnare un indirizzo IP esterno al servizio. In questo modo, il servizio è accessibile dall'esterno del cluster e il traffico viene bilanciato tra i pod dietro il servizio.

3. NodePort: Il servizio NodePort espone il servizio su un numero di porta statico su ciascun nodo del cluster. Kubernetes assegna un porto casuale nell'intervallo di 30000-32767 a ciascun nodo, e tutti i nodi reindirizzano il traffico al servizio. Quindi, il servizio è accessibile dall'esterno del cluster utilizzando l'indirizzo IP di uno qualsiasi dei nodi del cluster e la porta assegnata.
Permette di arrivare dentro kubernetes, dall'esterno, va dalla porta 30000.

4. Ingress: L'Ingress è un oggetto Kubernetes che consente di esporre i servizi HTTP e HTTPS su un nome di dominio specifico. L'Ingress funziona come un livello di ingresso al cluster e può gestire il routing del traffico HTTP/HTTPS verso i servizi corrispondenti all'interno del cluster, basandosi su regole di routing definite. Per utilizzare l'Ingress, è necessario un controller Ingress che implementi l'Ingress Controller nel cluster (ad esempio Nginx Ingress Controller). L'Ingress è spesso utilizzato per abilitare funzionalità avanzate come il routing basato su URL, l'autenticazione, l'equilibrio del carico, etc.

In sintesi, il ClusterIP è un servizio interno all'interno del cluster, il LoadBalancer espone il servizio su un bilanciatore di carico esterno, il NodePort espone il servizio su una porta su ogni nodo del cluster, mentre l'Ingress gestisce il routing del traffico HTTP/HTTPS su nomi di dominio specifici all'interno del cluster.

## Managing Storage in Kubernetes
In Kubernetes, lo storage si riferisce alla gestione persistente dei dati all'interno dei cluster. Kubernetes offre diverse opzioni per la memorizzazione dei dati, consentendo alle applicazioni di archiviare e recuperare informazioni in modo affidabile.

1. Persistent Volumes (PV): I Persistent Volumes sono risorse di storage astratte che possono essere utilizzate dai pod. Rappresentano uno storage persistente indipendente dal ciclo di vita dei pod. I PV possono essere pre-provisionati dal cluster o dinamicamente richiesti dai pod.

2. Persistent Volume Claims (PVC): I Persistent Volume Claims sono richieste di storage fatte dai pod. I PVC vengono utilizzati per richiedere una certa quantità di storage con determinate caratteristiche, come ad esempio il tipo di storage o la dimensione. I PVC vengono associati ai PV corrispondenti per fornire lo storage richiesto ai pod.

3. Storage Classes: Le Storage Classes sono un meccanismo per definire le proprietà e le caratteristiche dei PV dinamici. Una Storage Class definisce il tipo di storage, ad esempio se è basato su disco o su cloud, le politiche di provisioning, le performance, la ridondanza, ecc. Le Storage Classes consentono la creazione automatica di PV dinamici in base alle richieste dei PVC.

4. StatefulSets: I StatefulSets sono una risorsa in Kubernetes che consente di gestire l'esecuzione di applicazioni stateful, come ad esempio i database. I StatefulSets forniscono un'identità stabile per ogni pod, consentendo di avere uno storage persistente associato a ciascun pod in modo coerente.

5. Volumes: Kubernetes offre diversi tipi di volumi, come emptyDir, hostPath, ConfigMap, Secret, NFS, etc., che possono essere montati all'interno dei pod per consentire la memorizzazione dei dati. Ogni tipo di volume ha le proprie caratteristiche e modalità di utilizzo.






### Kubernetes commands
Commands
The following commands are used in the Introduction to Kubernetes course, organized by lesson.

Note: Please refer to the Introduction to Kubernetes course regarding errors as some are expected and are shown within the lessons. 

Pods
kubectl get pods
cd src
kubectl create -f 1.1-basic_pod.yaml
kubectl get pods
kubectl describe pod mypod | more
kubectl delete pod mypod
kubectl create -f 1.2-port_pod.yaml
kubectl describe pod mypod | more
curl 192.168.###.###:80 (Replace ###.### with the IP address octets from the describe output)
# This command will time out (see the next lesson to understand why)
kubectl describe pod mypod | more
kubectl delete pod mypod
kubectl create -f 1.4-resources_pod.yaml
kubectl describe pod mypod | more
Note: kubectl will accept the singular or plural form of resource kinds. For example kubectl get pods and kubectl get pod are equivalent.

 

Services
kubectl create -f 2.1-web_service.yaml
kubectl get services
kubectl describe service webserver
kubectl describe nodes | grep -i addresses -A 1
curl 10.0.0.100:3#### (replace #### with the actual port digits)
 

Multi-Container Pods
kubectl create -f 3.1-namespace.yaml
kubectl create -f 3.2-multi_container.yaml -n microservice
kubectl get -n microservice pod app
kubectl describe -n microservice pod app
kubectl logs -n microservice app counter --tail 10
kubectl logs -n microservice app poller -f
 

Service Discovery
kubectl create -f 4.1-namespace.yaml
kubectl create -f 4.2-data_tier.yaml -n service-discovery
kubectl get pod -n service-discovery
kubectl describe service -n service-discovery data-tier
kubectl create -f 4.3-app_tier.yaml -n service-discovery
kubectl create -f 4.4-support_tier.yaml -n service-discovery
kubectl get pods -n service-discovery
kubectl logs -n service-discovery support-tier poller -f
 

Deployments
kubectl create -f 5.1-namespace.yaml
kubectl create -n deployments -f 5.2-data_tier.yaml -f 5.3-app_tier.yaml -f 5.4-support_tier.yaml
kubectl get -n deployments deployments
kubectl -n deployments get pods
kubectl scale -n deployments deployment support-tier --replicas=5
kubectl -n deployments get pods
kubectl delete -n deployments pods support-tier-... support-tier-... --wait=false (You can use tab completion to display the possible values to replace ... with)
watch -n 1 kubectl -n deployments get pods
kubectl scale -n deployments deployment app-tier --replicas=5
kubectl -n deployments get pods
kubectl describe -n deployments service app-tier
 

Autoscaling
kubectl apply -f metrics-server/ # apply recent version of metrics server
watch kubectl top pods -n deployments
kubectl create -f 6.1-app_tier_cpu_request.yaml -n deployments
kubectl apply -f 6.1-app_tier_cpu_request.yaml -n deployments
kubectl get -n deployments deployments app-tier
kubectl create -f 6.2-autoscale.yaml -n deployments
watch -n 1 kubectl get -n deployments deployments app-tier # This can take up to 10 minutes to fully take effect mainly due to the autoscaler's 5 minute default initialization period. You may want to skip waiting. The image below shows the output of kubectl describe -n deployments hpa after waiting long enough
alt
kubectl api-resources
kubectl describe -n deployments hpa
kubectl get -n deployments hpa
kubectl edit -n deployments hpa
watch -n 1 kubectl get -n deployments deployments app-tier
 

Rolling Updates and Rollbacks
kubectl delete -n deployments hpa app-tier
kubectl edit -n deployments deployment app-tier
watch -n 1 kubectl get -n deployments deployments app-tier 
kubectl edit -n deployments deployment app-tier
kubectl rollout -n deployments status deployment app-tier
tmux
kubectl edit -n deployments deployments app-tier (left terminal)
kubectl rollout -n deployments status deployment app-tier (right terminal)
kubectl rollout -n deployments pause deployment app-tier (left terminal)
kubectl get deployments -n deployments app-tier (left terminal)
kubectl rollout -n deployments resume deployment app-tier (left terminal)
kubectl rollout -n deployments undo deployment app-tier
kubectl scale -n deployments deployment app-tier --replicas=1
 

Probes
kubectl create -f 7.1-namespace.yaml
kubectl create -f 7.2-data_tier.yaml -n probes
kubectl get deployments -n probes -w
kubectl create -f 7.3-app_tier.yaml -n probes
kubectl get -n probes deployments app-tier -w
kubectl get -n probes pods
kubectl logs -n probes app-tier-... | cut -d' ' -f5,8-11 (You can use tab completion to display the possible values to replace ... with)
 

Init Containers
kubectl apply -f 8.1-app_tier.yaml -n probes
kubectl describe pod -n probes app-tier... (You can use tab completion to display the possible values to replace ... with)
kubectl logs -n probes app-tier-... await-redis (You can use tab completion to display the possible values to replace ... with)
 

Volumes
kubectl -n deployments logs support-tier-... poller --tail 1 (You can use tab completion to display the possible values to replace ... with)
kubectl exec -n deployments data-tier-... -it -- /bin/bash (You can use tab completion to display the possible values to replace ... with)
kill 1
kubectl -n deployments get pods
kubectl -n deployments logs support-tier-... poller --tail 1 (You can use tab completion to display the possible values to replace ... with)
Note: It takes around a couple of minutes for the effects of the restart to settle. The poller will stop updating and report the last value before restarting until it can reach the new data tier value. Try again after a minute if you don't see a relatively small value)
kubectl create -f 9.1-namespace.yaml
aws ec2 describe-volumes --region=us-west-2 --filters="Name=tag:Type,Values=PV" --query="Volumes[0].VolumeId" --output=text
vol_id=$(aws ec2 describe-volumes --region=us-west-2 --filters="Name=tag:Type,Values=PV" --query="Volumes[0].VolumeId" --output=text)
sed -i "s/INSERT_VOLUME_ID/$vol_id/" 9.2-pv_data_tier.yaml
kubectl create -n volumes -f 9.2-pv_data_tier.yaml -f 9.3-app_tier.yaml -f 9.4-support_tier.yaml
kubectl describe -n volumes pvc
kubectl describe -n volumes pod data-tier-... (You can use tab completion to display the possible values to replace ... with)
kubectl logs -n volumes support-tier-... poller --tail 1 (You can use tab completion to display the possible values to replace ... with)
Note: It takes a few minutes for all of the readiness checks to pass and for the counter to start incrementing. If you don't see a counter value output then try again after a minute or two.
kubectl delete -n volumes deployments data-tier
kubectl get -n volumes pods
kubectl create -n volumes -f 9.2-pv_data_tier.yaml
kubectl logs -n volumes support-tier-... poller --tail 1 (You can use tab completion to display the possible values to replace ... with)
 

ConfigMaps and Secrets
kubectl create -f 10.1-namespace.yaml
kubectl create -n config -f 10.2-data_tier_config.yaml -f 10.3-data_tier.yaml
kubectl exec -n config data-tier-... -it -- /bin/bash (You can use tab completion to display the possible values to replace ... with)
cat /etc/redis/redis.conf
redis-cli CONFIG GET tcp-keepalive
exit
kubectl edit -n config configmaps redis-config
kubectl exec -n config data-tier-... -- redis-cli CONFIG GET tcp-keepalive (You can use tab completion to display the possible values to replace ... with)
kubectl rollout -n config restart deployment data-tier
kubectl exec -n config data-tier-... -- redis-cli CONFIG GET tcp-keepalive (You can use tab completion to display the possible values to replace ... with)
kubectl create -f 10.4-app_tier_secret.yaml -n config
kubectl describe -n config secret app-tier-secret
kubectl edit -n config secrets app-tier-secret
kubectl create -f 10.5-app_tier.yaml -n config
kubectl exec -n config app-tier-... -- env (You can use tab completion to display the possible values to replace ... with)

