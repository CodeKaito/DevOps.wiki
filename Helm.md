# Cos'è Helm?
Helm è uno strumento open-source utilizzato per semplificare la gestione delle applicazioni Kubernetes. Kubernetes è un sistema di orchestrazione dei contenitori ampiamente utilizzato per gestire e scalare applicazioni containerizzate. Helm fornisce un meccanismo per la distribuzione, la configurazione e la gestione delle applicazioni Kubernetes utilizzando pacchetti chiamati "charts".

Un chart Helm è un pacchetto che contiene tutti i file necessari per descrivere e configurare un'applicazione Kubernetes. Questi file includono i manifesti Kubernetes, che definiscono le risorse necessarie per l'applicazione, ad esempio pod, servizi, ingress, segreti, configurazioni e così via. Inoltre, i chart Helm possono includere anche script di installazione, configurazioni predefinite, dipendenze e valori personalizzabili.

Helm consente agli sviluppatori e agli operatori di creare facilmente pacchetti delle proprie applicazioni, rendendole più portabili e riproducibili. Gli utenti possono quindi installare questi pacchetti nei propri cluster Kubernetes utilizzando comandi Helm, semplificando il processo di distribuzione delle applicazioni. Inoltre, Helm offre funzionalità per l'aggiornamento, il rollback e la gestione delle versioni delle applicazioni.

Helm è uno strumento che semplifica la gestione delle applicazioni Kubernetes fornendo un framework per la creazione, la distribuzione e la gestione dei pacchetti di applicazioni Kubernetes chiamati charts.

### Esempio pratico dell'utilizzo di Helm
Immaginiamo di avere un'applicazione web composta da un'applicazione frontend scritta in Node.js e un database backend basato su MongoDB. Utilizzeremo Helm per gestire la distribuzione di entrambe le componenti dell'applicazione.

1. Installazione di Helm: Prima di tutto, dovrai installare Helm nel tuo ambiente locale o nel cluster Kubernetes. Una volta installato, puoi iniziare a utilizzarlo.

2. Creazione di un chart: Utilizzando il comando `helm create`, puoi creare un nuovo chart che rappresenti l'applicazione frontend o il backend MongoDB. Questo genererà una struttura di directory con i file di configurazione di base per il chart.

3. Configurazione del chart: All'interno della directory del chart, troverai un file chiamato `values.yaml`. Questo file contiene i valori di configurazione predefiniti per il chart. Puoi modificarli in base alle tue esigenze. Ad esempio, puoi specificare la porta su cui il frontend deve essere esposto o le credenziali per l'accesso al database MongoDB.

4. Creazione dei manifesti Kubernetes: All'interno della directory del chart, troverai anche una directory chiamata `templates`. Questa directory contiene i file di manifesto Kubernetes (ad esempio, `deployment.yaml`, `service.yaml`, ecc.) che definiscono le risorse da creare nel cluster. Puoi personalizzare questi file in base alle esigenze dell'applicazione. Ad esempio, puoi definire il numero di repliche per il pod frontend o le risorse di calcolo richieste.

5. Pacchetto e distribuzione del chart: Utilizzando il comando `helm package`, puoi creare un pacchetto del chart, che sarà un file `.tgz`. Successivamente, utilizzando il comando `helm install`, puoi distribuire il chart nel tuo cluster Kubernetes. Helm si occuperà di creare le risorse definite nel manifesto Kubernetes e renderle operative.

6. Aggiornamento del chart: Se è necessario apportare modifiche all'applicazione o alla configurazione, puoi effettuare le modifiche nel chart e quindi utilizzare il comando `helm upgrade` per aggiornare il rilascio nel cluster Kubernetes. Helm si occuperà di applicare le modifiche in modo sicuro e coerente.

7. Rollback del chart: Se si verifica un problema dopo un aggiornamento, Helm consente di eseguire il rollback alle versioni precedenti del chart utilizzando il comando `helm rollback`.

Helm offre molte altre funzionalità, come la gestione delle dipendenze tra i chart, la creazione di valori personalizzati per l'installazione e molte altre opzioni di configurazione.

## Caratteristiche di Helm
Helm trasforma i manifest in template:
Helm assomiglia a un package manager perché condivide alcune delle sue funzionalità e concetti chiave. Ecco alcuni motivi per cui Helm può essere assimilato a un package manager:

1. Pacchetti: Helm utilizza i "charts" come pacchetti per rappresentare e distribuire applicazioni Kubernetes. Un chart è un pacchetto che contiene tutti i file necessari per descrivere e configurare un'applicazione Kubernetes, compresi i manifesti, gli script di installazione e altre risorse.

2. Repository: Helm ha un sistema di repository, simile a quello dei package manager tradizionali, in cui i chart possono essere pubblicati e condivisi. Gli sviluppatori possono caricare i loro chart in repository Helm pubblici o privati, facilitando la distribuzione e la condivisione delle applicazioni Kubernetes.

3. Installazione e gestione delle dipendenze: Helm permette di installare pacchetti (chart) e risolvere automaticamente le loro dipendenze. Ciò significa che se un'applicazione dipende da altre risorse, Helm gestirà la loro installazione in modo da rendere il processo semplice e riproducibile.

4. Versioning: Helm gestisce la versioning dei chart, consentendo di installare, aggiornare o eseguire il rollback a versioni specifiche delle applicazioni Kubernetes. Questo offre un controllo granulare sulle versioni delle applicazioni e facilita la gestione delle modifiche e degli aggiornamenti.

5. Configurazione personalizzata: Helm permette di personalizzare la configurazione delle applicazioni durante l'installazione utilizzando valori personalizzati. Questi valori possono essere specificati durante l'installazione o nel file di configurazione `values.yaml` del chart. Questo permette di adattare l'applicazione alle esigenze specifiche dell'ambiente di deployment.

6. Aggiornamenti e rollback: Helm offre un meccanismo per eseguire aggiornamenti delle applicazioni Kubernetes in modo controllato. È possibile aggiornare le risorse, come il numero di repliche dei pod o le configurazioni, e Helm si occupa di applicare le modifiche in modo coerente. In caso di problemi, è possibile eseguire facilmente il rollback a una versione precedente del chart.

Anche se Helm è specificamente progettato per la gestione delle applicazioni Kubernetes, la sua somiglianza con i package manager tradizionali rende più familiare l'utilizzo di Helm per gli sviluppatori che hanno esperienza con i package manager.

## Le versioni di Helm
Helm utilizza una convenzione di numerazione delle versioni per tenere traccia delle diverse versioni dei chart e del software Helm stesso. Ecco una spiegazione delle versioni di Helm:

1. Versioni di Helm:
   - Helm 2: È la versione precedente di Helm, comunemente nota come Helm Classic. In Helm 2, i rilasci (deployments) sono gestiti utilizzando un sistema di gestione dei rilasci basato su un cluster di Tiller, il componente del server di Helm. Tiller si occupa dell'installazione dei chart nel cluster Kubernetes.
   
   - Helm 3: È la versione attuale e raccomandata di Helm. In Helm 3, Tiller è stato rimosso, rendendo l'architettura di Helm più sicura e semplificata. I rilasci Helm vengono gestiti direttamente dal client Helm e le risorse Kubernetes vengono create e gestite utilizzando i manifesti direttamente nel cluster.

2. Versioni dei chart:
   - Le versioni dei chart seguono una convenzione di numerazione X.Y.Z, dove X, Y e Z sono numeri interi non negativi.
   
   - X rappresenta il numero di versione principale del chart e viene incrementato quando vengono apportate modifiche significative o incompatibili che richiedono modifiche nell'utilizzo del chart o nelle dipendenze.
   
   - Y rappresenta il numero di versione minore e viene incrementato per le modifiche che aggiungono funzionalità o apportano miglioramenti al chart senza rompere la compatibilità con le versioni precedenti.
   
   - Z rappresenta il numero di patch e viene incrementato per le correzioni di bug o modifiche minori che non influiscono sulla compatibilità o sulle funzionalità principali del chart.

Ad esempio, un chart potrebbe avere una versione 1.2.3, dove 1 è il numero di versione principale, 2 è il numero di versione minore e 3 è il numero di patch.

Le versioni dei chart consentono di gestire in modo coerente le modifiche, gli aggiornamenti e i rollback delle applicazioni Kubernetes distribuite utilizzando Helm. Gli sviluppatori possono specificare una versione specifica del chart durante l'installazione o l'aggiornamento, consentendo un controllo preciso sulle versioni delle applicazioni all'interno del cluster Kubernetes.

# L'architettura di Helm
L'architettura di Helm si basa su un modello client-server ed è composta da diversi componenti che lavorano insieme per la gestione dei pacchetti e delle distribuzioni Kubernetes. Ecco una spiegazione dell'architettura di Helm:

1. Client Helm: Il client Helm è un'interfaccia da linea di comando (CLI) utilizzata dagli sviluppatori e dagli operatori per interagire con il sistema Helm. Il client Helm consente di creare, installare, aggiornare, eliminare e gestire i pacchetti (charts) e le distribuzioni (rilasci) nel cluster Kubernetes.

2. Server Tiller (disponibile solo in Helm 2): In Helm 2, Tiller è un componente del server che gestisce le operazioni lato server per Helm. Tiller si connette al cluster Kubernetes e si occupa dell'installazione e della gestione dei pacchetti e delle distribuzioni. Tiller mantiene lo stato dei rilasci e gestisce la sicurezza e le autorizzazioni per le operazioni di Helm.

(È importante notare che in Helm 3, Tiller è stato rimosso dall'architettura, rendendo Helm più sicuro e semplificato. I rilasci sono gestiti direttamente dal client Helm senza la necessità di un componente del server separato.)

3. Chart Repository: Un repository di Helm è un archivio di pacchetti (charts) Helm che possono essere condivisi e distribuiti. Un repository può essere pubblico o privato e consente agli sviluppatori di caricare, cercare e scaricare i pacchetti Helm. I repository possono essere configurati localmente o essere ospitati su servizi come GitHub o Artifactory.

4. Chart: Un chart in Helm è un pacchetto che contiene tutti i file necessari per descrivere e configurare un'applicazione Kubernetes. Un chart può includere i manifesti Kubernetes, gli script di installazione, le configurazioni predefinite, le dipendenze e altri file di supporto. I chart sono la base per la distribuzione e la gestione delle applicazioni Kubernetes utilizzando Helm.

5. Kubernetes Cluster: Helm si basa su un cluster Kubernetes come ambiente di esecuzione. I manifesti Kubernetes definiti nei chart vengono utilizzati per creare e gestire le risorse Kubernetes all'interno del cluster, ad esempio pod, servizi, ingress, segreti e così via.

L'architettura di Helm si concentra sulla semplificazione della gestione delle applicazioni Kubernetes utilizzando pacchetti preconfigurati chiamati chart. Helm offre un'interfaccia intuitiva per installare, aggiornare e gestire le applicazioni, offrendo una maggiore portabilità, riproducibilità e automazione per i carichi di lavoro Kubernetes.

### Helm Harbor
Harbor è un registro di container che può essere utilizzato come repository per immagini di container. Tuttavia, poiché i chart Helm sono pacchetti composti da file e non immagini di container, Harbor non è stato progettato specificamente per gestire i chart Helm.

Detto ciò, è possibile archiviare i pacchetti chart Helm all'interno di Harbor come artefatti generici. Puoi caricare i file dei chart (ad esempio, file `.tgz`) all'interno di un progetto o un repository all'interno di Harbor. Questo ti consentirà di archiviare e distribuire i chart tramite Harbor, utilizzando le funzionalità di controllo degli accessi e di distribuzione offerte dal registro.

Per caricare i chart Helm in Harbor, dovresti seguire i passaggi generali per il caricamento di file artefatti in Harbor. Tuttavia, è importante notare che Harbor non fornirà funzionalità specifiche per la gestione dei chart Helm, come la risoluzione delle dipendenze o le operazioni di gestione dei rilasci. Sarà comunque necessario utilizzare il client Helm per l'installazione, l'aggiornamento e la gestione dei chart Helm all'interno del tuo cluster Kubernetes.

In breve, mentre Harbor può essere utilizzato come un'opzione per archiviare i file dei chart Helm, non esiste un'interfaccia specifica chiamata "Helm Harbor" che offra funzionalità integrate per la gestione dei chart Helm.

## Helm charts
Helm Charts sono pacchetti che contengono tutti i file e le informazioni necessarie per distribuire e gestire applicazioni Kubernetes. Sono la forma principale di distribuzione delle applicazioni tramite Helm, uno strumento di gestione delle applicazioni Kubernetes.

Ecco una spiegazione dei componenti chiave di un Helm Chart:

1. Struttura del Chart: Un chart Helm è organizzato in una specifica struttura di directory che include diversi file e cartelle. Alcune delle directory principali sono:

   - `charts`: Questa cartella contiene i chart dipendenti, se il chart corrente ha delle dipendenze esterne.
   - `templates`: Questa cartella contiene i file di manifesto Kubernetes, scritti in YAML, che definiscono le risorse da creare nel cluster Kubernetes (ad esempio, pod, servizi, segreti, ingress e così via).
   - `values.yaml`: Questo file definisce i valori di configurazione predefiniti per il chart. I valori possono essere sovrascritti durante l'installazione del chart tramite valori personalizzati.
   - `Chart.yaml`: Questo file contiene le informazioni di base sul chart, come il nome, la versione, la descrizione e altre metadati.

2. Manifesti Kubernetes: All'interno della cartella `templates`, vengono definiti i manifesti Kubernetes che descrivono le risorse da creare nel cluster. I manifesti possono essere file YAML che includono definizioni di oggetti Kubernetes come deployment, service, configmap, ingress e così via. Puoi personalizzare questi manifesti per adattarli alle specifiche esigenze dell'applicazione.

3. Valori personalizzati: I chart Helm consentono di utilizzare valori personalizzati per configurare le risorse del chart durante l'installazione. Questi valori possono essere definiti nel file `values.yaml` o forniti durante l'installazione tramite flag o file di valori personalizzati. L'utilizzo di valori personalizzati permette di adattare l'applicazione alle specifiche esigenze dell'ambiente di deployment.

4. Gestione delle dipendenze: I chart Helm supportano la gestione delle dipendenze, il che significa che un chart può dipendere da altri chart. È possibile definire le dipendenze all'interno del file `Chart.yaml` e Helm si occuperà di gestire l'installazione delle dipendenze durante l'installazione del chart principale.

5. Versioning: I chart Helm seguono una convenzione di numerazione delle versioni X.Y.Z, dove X è la versione principale, Y è la versione minore e Z è la versione di patch. Le versioni dei chart consentono di gestire in modo coerente le modifiche, gli aggiornamenti e i rollback delle applicazioni distribuite utilizzando Helm.

I chart Helm semplificano la distribuzione delle applicazioni Kubernetes, consentendo di definire, configurare e distribuire facilmente le risorse all'interno di un cluster. Sono progettati per promuovere la riproducibilità, la portabilità e l'automazione delle applicazioni Kubernetes.

### Il file value.yaml
Il file `values.yaml` in Helm è utilizzato per definire i valori di configurazione predefiniti per un chart. È possibile creare un file `values.yaml` personalizzato per sovrascrivere o estendere i valori di configurazione predefiniti del chart durante l'installazione. Ecco come puoi creare un file `values.yaml` di Helm:

1. Posizionamento del file: Assicurati di essere nella directory del chart a cui desideri applicare i valori personalizzati. Di solito, il file `values.yaml` viene posizionato nella radice del chart o in una sottodirectory chiamata `templates`.

2. Sintassi YAML: Il file `values.yaml` è scritto utilizzando la sintassi YAML (YAML Ain't Markup Language). Puoi utilizzare qualsiasi editor di testo o strumento di modifica YAML per creare e modificare il file. Assicurati di rispettare l'indentazione corretta e la struttura del file YAML.

3. Sovrascrittura dei valori: Nel file `values.yaml`, puoi sovrascrivere i valori di configurazione predefiniti del chart fornendo nuovi valori. Ad esempio, se il chart ha un valore predefinito chiamato `replicaCount` impostato su `2`, puoi sovrascriverlo nel file `values.yaml` con un valore diverso, come `replicaCount: 3`.

4. Struttura dei valori: I valori nel file `values.yaml` devono seguire la struttura del chart. Puoi consultare la documentazione del chart specifico per conoscere i valori disponibili e la loro struttura. Di solito, il file `values.yaml` avrà una struttura ad albero che corrisponde alle sezioni e ai valori del chart.

5. Commenti: Puoi aggiungere commenti nel file `values.yaml` utilizzando il carattere `#`. I commenti vengono ignorati da Helm e possono essere utilizzati per fornire spiegazioni o annotazioni sulle personalizzazioni effettuate.

6. Esempio:

   Di seguito è riportato un esempio semplificato di un file `values.yaml` per un'immaginaria applicazione web:

   ```yaml
   replicaCount: 3
   image:
     repository: myapp/web
     tag: 1.0.0
   service:
     port: 8080
   ```

   In questo esempio, vengono sovrascritti i valori predefiniti del chart per `replicaCount`, `image.repository`, `image.tag` e `service.port`.

Una volta creato il file `values.yaml`, puoi utilizzarlo durante l'installazione o l'aggiornamento del chart utilizzando il comando `helm install` o `helm upgrade` e specificando il percorso del file con l'opzione `--values` o `-f`. Ad esempio:

```
helm install nome-release nome-chart --values values.yaml
```

I valori definiti nel file `values.yaml` verranno utilizzati per sovrascrivere i valori predefiniti del chart durante l'installazione o l'aggiornamento.

### Utilizzo di Helm
Per utilizzare Helm con Kubernetes, segui questi passaggi generali:

1. Installa Helm: Inizia installando Helm nel tuo ambiente di sviluppo. Puoi seguire la documentazione ufficiale di Helm per ottenere le istruzioni di installazione specifiche per il tuo sistema operativo.

2. Inizializza Helm: Dopo l'installazione di Helm, esegui il comando `helm init` per inizializzare Helm nel tuo cluster Kubernetes. Questo comando installa il componente chiamato Tiller, che agisce come server Helm all'interno del cluster.

   ```bash
   helm init
   ```

3. Crea un Chart: Un Chart Helm è un pacchetto che contiene i file e le informazioni necessarie per distribuire e gestire le applicazioni Kubernetes. Puoi creare un nuovo Chart utilizzando il comando `helm create`, specificando il nome del tuo Chart.

   ```bash
   helm create nome-chart
   ```

4. Personalizza il Chart: Una volta creato il Chart, puoi personalizzare i file di configurazione all'interno della cartella del Chart in base alle tue esigenze. Ad esempio, puoi modificare i file `values.yaml`, `templates/deployment.yaml`, `templates/service.yaml` e così via per adattarli alle tue risorse Kubernetes.

5. Esegui l'installazione: Quando sei pronto per distribuire il tuo Chart, puoi utilizzare il comando `helm install`, specificando il nome del Chart e opzioni aggiuntive come valori personalizzati o nome del rilascio.

   ```bash
   helm install nome-release nome-chart
   ```

   Helm installerà il Chart nel tuo cluster Kubernetes e restituirà il nome del rilascio creato.

6. Gestisci i rilasci: Puoi utilizzare il comando `helm ls` per visualizzare l'elenco dei rilasci installati nel tuo cluster Kubernetes.

   ```bash
   helm ls
   ```

7. Esegui l'aggiornamento e il rollback: Per aggiornare un rilascio esistente, utilizza il comando `helm upgrade`. Puoi anche eseguire il rollback a una versione precedente del rilascio utilizzando il comando `helm rollback`.

   ```bash
   helm upgrade nome-release nome-chart
   helm rollback nome-release numero-versione
   ```

### Pipeline di esempio
Committo il codice -> Continuous Integration -> Pusho su Github -> Buildo l'immagine -> Mi creo il runner github/gitlab (action di Github/Gitlab) -> 