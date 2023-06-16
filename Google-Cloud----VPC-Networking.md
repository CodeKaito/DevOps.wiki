# Cos'è una VPC

# VPC Default Automode e custom-mode

###

Le subnet sono sempre sopra tutte le zone e comprono tutte le zone.

###

l'indirizzo 255 e 0,1,2 non si possono usare

###

### Overlap
Il concetto di "overlap" (sovrapposizione) si riferisce alla situazione in cui due o più reti IP hanno degli indirizzi IP che si sovrappongono tra di loro. In altre parole, c'è una collisione di indirizzi IP tra due o più subnet o reti.

L'overlap può verificarsi in diversi contesti, inclusi:

1. Sovrapposizione di subnet: Si verifica quando le sottoreti all'interno di una stessa rete o di reti diverse hanno intervalli di indirizzi IP che si sovrappongono. Ad esempio, se una rete ha una sottorete con l'intervallo 192.168.0.0/24 e un'altra sottorete con l'intervallo 192.168.0.0/25, si verifica una sovrapposizione poiché alcuni indirizzi IP sono comuni a entrambe le sottoreti.

2. Sovrapposizione di reti: Si verifica quando due o più reti IP separate hanno degli indirizzi IP che si sovrappongono. Ad esempio, se due organizzazioni utilizzano lo stesso intervallo di indirizzi IP privati all'interno delle proprie reti (ad esempio, entrambe utilizzano l'intervallo 10.0.0.0/24), si verifica una sovrapposizione di reti.

La sovrapposizione di indirizzi IP può causare problemi nella comunicazione tra i dispositivi e nella gestione della rete. Può portare a conflitti di indirizzi IP, problemi di routing e malfunzionamenti della rete. Pertanto, è fondamentale evitare o risolvere gli overlap di indirizzi IP mediante una corretta pianificazione e configurazione delle subnet e delle reti.

Per prevenire la sovrapposizione degli indirizzi IP, è consigliabile pianificare attentamente l'assegnazione degli intervalli di indirizzi IP per le subnet e le reti, assicurandosi che siano unici e non si sovrappongano tra di loro. Inoltre, è importante mantenere un adeguato registro e documentazione degli indirizzi IP assegnati per evitare conflitti futuri.

## IP address
Le macchine virtuali non conoscono i loro indirizzi ip esterni, google effettua il mapping in modo automatico.

## Map routing

