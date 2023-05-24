## What is Docker ?

Docker è una piattaforma di containerizzazione che consente di creare, distribuire e gestire applicazioni in modo rapido e affidabile.

Funziona raggruppando il codice e le dipendenze in un'entità autonoma chiamata "contenitore" che può essere eseguita su qualsiasi sistema supportato. 
I contenitori Docker sono simili ai container di spedizione fisici, che consentono di trasportare oggetti di diverse dimensioni in modo coerente. 

In ambito di sviluppo software, i container Docker aiutano a gestire la distribuzione del codice, le dipendenze e i rollback, garantendo che l'applicazione funzioni correttamente su diverse infrastrutture. I contenitori Docker sono come un'eseguibile che contiene tutto il codice e le dipendenze necessarie, indipendentemente dal linguaggio di programmazione o dal sistema operativo. 

Inoltre, i contenitori Docker offrono isolamento dagli altri processi e contenitori, consentendo un'allocazione delle risorse indipendente. A differenza delle macchine virtuali, Docker condivide il kernel del sistema operativo host, riducendo il consumo di risorse e consentendo un'avvio rapido dei contenitori. Docker permette di raggruppare le librerie di sistema e il codice dell'applicazione in un'unica unità che può essere eseguita tramite il motore Docker. Inoltre, Docker sfrutta il concetto che in Linux "tutto è un file", consentendo di creare contenitori basati su diverse distribuzioni. Utilizzando i contenitori Docker per le applicazioni, è possibile standardizzare il processo di distribuzione.

## The Docker Architecture

### Docker Daemon

Il Daemon Docker ( dockerd ) ascolta le richieste dell'API Docker e gestisce oggetti come immagini, container, reti e volumi. Un daemon può anche comunicare con altri daemons per gestire i servizi Docker.

### Docker Images

Un'immagine Docker è un file utilizzato per eseguire codice in un contenitore Docker. Le immagini Docker agiscono come un insieme di istruzioni per costruire un contenitore Docker, come un modello. Le immagini Docker fungono anche da punto di partenza per l'utilizzo di Docker. Un'immagine è paragonabile a un'istantanea in ambienti di macchine virtuali (VM).

### Docker Containers

L'immagine di un container Docker è un pacchetto di software leggero, autonomo ed eseguibile che include tutto ciò che serve per eseguire un'applicazione: codice, runtime, strumenti di sistema, librerie di sistema e impostazioni.

### Docker Registries

Un registro Docker è un sistema di archiviazione e distribuzione di immagini Docker denominate. La stessa immagine può avere più versioni diverse, identificate dai loro tag. Un registro Docker è organizzato in repository Docker, dove un repository contiene tutte le versioni di una specifica immagine.

### Docker Networking

Un registro Docker è un sistema di archiviazione e distribuzione di immagini Docker denominate. La stessa immagine può avere più versioni diverse, identificate dai loro tag. Un registro Docker è organizzato in repository Docker, dove un repository contiene tutte le versioni di una specifica immagine.

### Docker Volumes

Un volume Docker è un file system indipendente gestito interamente da Docker ed esiste come un normale file o directory sull'host, dove i dati vengono conservati.

## Installing Docker

## Creating and Executing Your First Container Using Docker

## Image vs Containers
## Images From The Dockerfile
## Images From Containers
## Port Mapping
## Networking
## Introduction to Persistent Storage Options in Docker
## Tagging