# The Pipeline CONCEPT
PLAN -> CODE -> BUILD -> TEST -> RELEASE -> DEPLOY -> OPERATE -> MONITOR

## PLAN
Viene richiesto prodotto o una miglioria del server, vengono incluse tutti i dettagli del software development cycle come il design, il development, il testing, il deployment e il maintenance.
Il plan di solito viene creato all'inizio del progetto, deve essere flessibile abbastanza da ospitare i cambiamenti del processo della pipeline.

## CODE
Quando uno sviluppatore effettua una commit del codice, la pipeline inizia a partire.

## BUILD
Una pipeline di compilazione è l'entità attraverso la quale definisci la tua pipeline di compilazione automatizzata. Nella pipeline di compilazione, componi una serie di attività, ognuna delle quali esegue un passaggio nella tua compilazione. Il catalogo delle attività fornisce un ricco set di attività per iniziare. Puoi anche aggiungere PowerShell o script di shell alla tua pipeline di compilazione.

## TEST
Il codice di test è automatizzato e run come parte di build, ci sono dei requirements che devono rispondere alla tua serie di test. (TDD)
Nel test, lo sviluppatore fornisce data di input e verifica che gli output matchano i risultati sperati.

## RELEASE
La parte di Release si riferisce allo stage dove il software è completato, testato e disponibile all'uso.
In questa fase l'applicativo è considerato stabile e pronto al production.

## DEPLOY
La parte di Deploy si riferisce al processo di rilascio in configurazioni diverse, in maniera che si deploi in database diversi per effettuare ulteriori test.

## OPERATE

## MONITORING
E' fondamentale capire se tutto ciò che si ha rilasciato, come si comporta usando metriche, tracing log, ecc..
L'obiettivo del monitoraggio è l'identificazione di problemi ed errori nel software, il prima possibile.
E' importante il monitoraggio di modo che si hanno i dati su cui basarsi per effettuare analisi di metrica.

### METRICHE
1. Lead time per le modifiche
2. Tasso di errore delle modifiche
3. Frequenza di distribuzione
4. Tempo medio di ripristino

### TRACES


### LOG
I log sono lo storico degli eventi, oppure da debug.


## Continuous Integration
Nella parte fra la Release -> Deploy -> Operate, il sistema da Automatica diventa Manuale

![image](https://github.com/CodeKaito/DevOps/assets/57111980/5991c5a0-ceb1-4f79-91b9-163415565126)

## Continuous Delivery or Deployment
Ogni processo è automatizzato.

## Security Overview
"The only system which is truly secure is one which is switched off and unplugged locked in a titanium lined safe, buried in a concrete bunker, and is surrounded by nerve gas and very highòy paid armed guarrds. Even then, I wouldn't stake my life on it."

La sicurezza è prioritaria come il risk management.
La figura del DevSecOps.

