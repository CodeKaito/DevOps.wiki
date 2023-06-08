# Git
Git è uno strumento di controllo versione ampiamente utilizzato nel mondo dello sviluppo software e nel contesto di DevOps. Svolge un ruolo fondamentale nella gestione delle modifiche al codice sorgente e nel facilitare il processo di collaborazione tra i membri del team di sviluppo.

Come strumento di controllo versione, Git tiene traccia delle modifiche apportate ai file di un progetto nel tempo. Conserva un registro storico delle revisioni, consentendo agli sviluppatori di accedere, ripristinare e confrontare versioni precedenti del codice. Questa funzionalità è estremamente utile per il debugging, la risoluzione dei conflitti e il recupero da errori.

Nel contesto di una pipeline CI/CD (Continuous Integration/Continuous Deployment), Git gioca un ruolo cruciale. Di solito, il codice sorgente viene archiviato in un repository Git, che funge da punto centrale per la gestione delle modifiche e la collaborazione. Quando vengono effettuate modifiche nel repository Git, come ad esempio l'introduzione di nuove funzionalità o la correzione di bug, la pipeline CI/CD può essere configurata per automatizzare i processi di compilazione, testing, rilascio e deployment dell'applicazione.

Git consente di gestire facilmente le diverse versioni del codice sorgente e offre funzionalità come il branching e il merging, che facilitano lo sviluppo collaborativo. I team di sviluppo possono lavorare su diverse funzionalità o correzioni di bug in branch separati, che possono essere successivamente uniti (merged) nel branch principale. Questo processo agevola il lavoro parallelo e la gestione delle modifiche in modo ordinato.

Inoltre, Git supporta le funzionalità di branching e tagging, che consentono di etichettare specifiche versioni del codice sorgente per rilasci stabili o per scopi di riferimento. Questo semplifica la gestione dei rilasci e la creazione di build stabili per l'ambiente di produzione.

Complessivamente, Git è uno strumento essenziale all'interno di una pipeline CI/CD e nel mondo DevOps perché permette una gestione efficiente e collaborativa del codice sorgente, facilita la tracciabilità delle modifiche e supporta la creazione di build affidabili e rilasci continui dell'applicazione.

# Git Commands
## git config --global user.name "Name Surname" & git config --global user.email "email"
I comandi che hai menzionato sono utilizzati per configurare le informazioni dell'utente in Git. Ecco una spiegazione di ciascun comando:

1. `git config --global user.name "Name Surname"`: Questo comando imposta il nome dell'utente Git a "Din Grogu". L'opzione `--global` indica che questa configurazione verrà applicata a livello globale per tutti i repository Git sul tuo sistema. È importante impostare correttamente il nome dell'utente in modo che le tue commit siano etichettate con il nome corretto quando vengono effettuate.

2. `git config --global user.email email@example.com`: Questo comando imposta l'indirizzo email dell'utente Git a "din.grogu@example.com". L'opzione `--global` indica che questa configurazione verrà applicata a livello globale per tutti i repository Git sul tuo sistema. L'indirizzo email viene utilizzato per identificare l'autore delle commit e può essere visualizzato nel registro delle modifiche (commit log) del repository.

È importante configurare correttamente il nome utente e l'indirizzo email per garantire che le tue commit siano correttamente etichettate e associate all'utente corretto. Queste informazioni saranno visibili a tutti i collaboratori del repository e possono essere utilizzate per riconoscere l'autore delle modifiche.

## git config --global init.defaultBranch "main"
Il comando `git config --global init.defaultBranch "main"` viene utilizzato per configurare il nome del ramo predefinito (default branch) nei nuovi repository Git che vengono creati sul tuo sistema.

Prima del settembre 2020, il nome del ramo predefinito di un repository Git era di solito impostato su "master". Tuttavia, per promuovere un linguaggio più inclusivo e neutro dal punto di vista culturale, molti progetti e servizi Git hanno adottato "main" come il nuovo nome predefinito per il ramo principale (branch principale) dei repository.

Il comando `git config --global init.defaultBranch "main"` imposta il nome del ramo predefinito a "main" in tutti i nuovi repository Git che crei sul tuo sistema. L'opzione `--global` indica che questa configurazione verrà applicata a livello globale per tutti i repository Git.

Questa configurazione non modifica i repository esistenti, ma influisce solo sulla creazione di nuovi repository. L'obiettivo è di adottare una terminologia inclusiva e allinearsi agli standard comuni che promuovono l'uso di "main" come nome predefinito del ramo principale nei repository Git.

## git config -l
Il comando `git config -l` viene utilizzato per visualizzare la lista di tutte le configurazioni Git attualmente impostate nel tuo repository locale.

Quando esegui il comando `git config -l`, Git mostra una lista di configurazioni che possono includere:

- Configurazioni globali: Queste sono le configurazioni che sono state impostate globalmente per il tuo sistema, ad esempio il tuo nome utente e indirizzo email.
- Configurazioni locali: Queste sono le configurazioni specifiche del repository corrente, come il nome del ramo predefinito, i remote repository configurati e altre impostazioni specifiche del repository.

La lista di configurazioni verrà visualizzata nel terminale, con ciascuna riga contenente una chiave e il relativo valore. Ad esempio:

```
user.name=John Doe
user.email=johndoe@example.com
core.repositoryformatversion=0
core.filemode=true
core.bare=false
...
```

Questa visualizzazione ti permette di controllare le configurazioni correnti nel tuo repository Git e verificare le impostazioni come il nome utente, l'email, le impostazioni di core, remote repository e altro ancora.

## git clone <repository_url> <directory>
Il comando "git clone" viene utilizzato per creare una copia locale di un repository Git esistente. La sintassi di base del comando è la seguente:

```
git clone <repository_url> <directory>
```

- `<repository_url>` specifica l'URL del repository Git che si desidera clonare.
- `<directory>` specifica la directory di destinazione in cui si desidera creare la copia del repository.

Quando si esegue il comando "git clone", Git effettua le seguenti operazioni:

1. Recupera l'intera cronologia dei commit del repository remoto specificato.
2. Crea una copia locale di tutti i file del repository remoto, inclusi tutti i rami e i tag.
3. Imposta automaticamente il repository locale come un repository Git completo, consentendo di eseguire operazioni come commit, push e pull.

Dopo aver eseguito con successo il comando "git clone", otterrai una copia completa del repository remoto nella directory specificata. Sarai quindi in grado di lavorare sui file localmente, effettuare modifiche, creare nuovi commit e interagire con il repository remoto tramite operazioni come push e pull.

## git clone https://github.com/CodeKaito/DevOps.git new-directory
Il comando "git clone" viene utilizzato per clonare un repository Git esistente su GitHub o su un altro server Git. 

Nel comando specificato, "https://github.com/CodeKaito/DevOps.git" è l'URL del repository che si desidera clonare. "new-directory" rappresenta la directory di destinazione in cui si desidera creare la copia del repository clonato.

Quando esegui il comando, Git crea una copia completa del repository Git specificato nella directory specificata come "new-directory". Saranno presenti tutti i file, la cronologia dei commit e il ramo predefinito del repository remoto.

In breve, il comando "git clone" è utilizzato per creare una copia locale di un repository Git esistente in modo che tu possa iniziare a lavorare sui file e contribuire al progetto.

## git add <file>
Il comando "git add" viene utilizzato per aggiungere file o modifiche ai file al cosiddetto "staging area" di Git. La sintassi di base del comando è la seguente:

```
git add <file>
```

- `<file>` specifica il percorso o il nome del file che si desidera aggiungere al repository.

Quando si esegue il comando "git add", si indica a Git di includere il file specificato nel prossimo commit. Il file viene quindi aggiunto allo staging area, che funge da area di preparazione per il commit.

Puoi utilizzare diverse opzioni con il comando "git add" per gestire le aggiunte dei file in modo più flessibile:

- `git add .`: Aggiunge tutti i file e le modifiche presenti nella directory corrente e nelle sue sottodirectory allo staging area.
- `git add -A` o `git add --all`: Aggiunge tutti i file, le modifiche e le eliminazioni presenti nella directory corrente e nelle sue sottodirectory allo staging area.
- `git add --patch` o `git add -p`: Consente di selezionare in modo interattivo le modifiche da aggiungere allo staging area, visualizzando le differenze file per file.

Dopo aver eseguito il comando "git add", puoi procedere con il commit utilizzando il comando "git commit" per salvare le modifiche nello storico del repository.

## git commit
Il comando "git commit" viene utilizzato per creare un nuovo commit nel repository Git. Un commit rappresenta una singola unità di modifica nel tempo e contiene le modifiche apportate ai file nello staging area. La sintassi di base del comando è la seguente:

```
git commit -m "messaggio del commit"
```

- `-m "messaggio del commit"` specifica un messaggio descrittivo per il commit. È consigliabile includere un messaggio che spieghi in modo conciso le modifiche apportate nel commit.

Dopo aver eseguito il comando "git commit", Git crea un nuovo commit che include tutte le modifiche presenti nello staging area. Il commit viene quindi registrato nello storico del repository con un identificatore univoco.

Puoi utilizzare alcune opzioni con il comando "git commit" per personalizzare il processo di commit:

- `git commit -a`: Esegue automaticamente l'aggiunta di tutti i file modificati e li committa direttamente senza dover eseguire il comando "git add" separatamente.
- `git commit --amend`: Modifica l'ultimo commit effettuato, consentendo di aggiungere o modificare i file dello staging area senza creare un nuovo commit.
- `git commit --message-file=<file>`: Legge il messaggio del commit da un file di testo specificato.

Dopo aver eseguito il commit, le modifiche vengono salvate nello storico del repository Git e possono essere recuperate o confrontate con versioni precedenti in seguito.

## git push origin main
