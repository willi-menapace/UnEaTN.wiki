# Architettura Heroku

L'idea iniziale era quella di avere una singola applicazione heroku che eseguisse 3 processi:
* Script per la generazione delle previsioni
* Backend dell'applicazione
* Bot Telegram

Visto che sia il backend che il bot telegram devono essere in grado di comunicare attraverso HTTP vanno dichiarati come processi "web" all'interno del Procfile, purtroppo però heroku impone di avere al massimo un solo processo di tipo "web", per questo siamo stati costretti a dividere il codice in due applicazioni heroku.

Questo fattore ha complicato notevolmente il modo in cui viene caricata l'applicazione su heroku visto che è possibile effettuare il push di branch della repository git.
Per non dovere quindi dividere il codice in due repository git e avere quindi duplicazione di documentazione e possibili inconsistenze è stato creato un script bash che permetta di effettuare il push su heroku in maniera semplice e trasparente agli sviluppatori.

## Script heroku_setup.sh
Lo script heroku_setup.sh si occupa creare le due applicazioni heroku che eseguiranno il codice.
L'architettura deei processi delle applicazioni è la seguente:
* Applicazione 1
  * Script per la generazione delle previsioni
  * Backend dell'applicazione
* Applicazione 2
  * Bot Telegram

Lo script si occupa di impostare tutte le variabili di ambiente che sono necessarie per il corretto funzionamento delle applicazioni (ad esempio passa alla seconda applicazione l'URL della prima per poter fare le richieste attraverso le API), inoltre modifica il Procfile (in relazione alla app su cui sta facendo il push) in modo che ogni applicazione esegua i processi corretti.