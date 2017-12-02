# Architettura Bot Telegram
Il bot telegram è diviso in componenti modulari che interagiscono tra loro al fine di implementare le funzionalità.
Le componenti sono:
* index.js
* command-parser.js
* utilities.js
* uneatn-api.js
* dialogflow-interaction.js

## index.js
Questo modulo è il punto di ingresso per l'esecuzione del programma, viene avviato mediante il comando `node index.js`, si occupa di configurare il bot di telegram a seconda dell'ambiente all'interno del quale viene eseguito.
Se viene eseguito in locale allora il programma viene avviato in modalità `development` e il bot è configurato in `polling` ovvero richiede periodicamente, al server di telegram, se sono arrivati nuovi messaggi. Se invece viene caricato su heroku allora si avvia in modalità `production` e il bot viene configurato come `webhook` ovvero chiede al server di telegram di inviare tutti i nuovi messaggi al proprio indirizzo.
Dopo l'avvio richiedere al backend informazioni sulla lista delle mense.

## command-parser.js
Modulo che si occupa di eseguire il parsing dei messaggi in arrivo per verificare se essi sono comandi o del testo in linguaggio naturale, in base a ciò richiama il metodo per processare il messaggio in maniera corretta (es. nel caso di messaggi in linguaggio naturale, viene richiamato il modulo per l'interazione con dialogflow).

## utilities.js
Modulo di utilità che raccoglie alcune funzionalità utili a fare il parsing di determinate stringhe (orari, date o altro).

## uneatn-api.js
Libreria node che astrae l'accesso alle API RESTful messe a disposizione dal backend in modo che le richieste HTTP avvengano in maniera trasparente allo sviluppatore, tutti i metodi lavorano con il meccanismo delle promises.

## dialogflow-interaction.js
Modulo che gestisce l'interazione con dialogflow (es. APIAI) che si occupa dell'elaborazione dei messaggi in linguaggio naturale.