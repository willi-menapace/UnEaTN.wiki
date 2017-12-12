Come previsto dalla metodologia scrum lo sviluppo viene organizzato secondo sprint.

# Sprint 1 (5 Novembre - 19 Novembre)

Primo sprint il cui obiettivo e' lo sviluppo di tutti i macro blocchi necessari al funzionamento dell'applicazione.

* **Machine learning** realizzazione di tutti gli script principali per la generazione di previsioni, il plotting dei risultati, l'interfacciamento con il database e la generazione dei dati iniziali da inserire nel database.
* **Back-end** realizzazione di tutte le classi necessarie per la gestione delle richieste principali provenienti dall'interfaccia Web, dal bot telegram e dalle API. 
* **Front-end** sviluppo dell'interfaccia di base, delle principali funzionalità e pagine.
* **Database** realizzazione del database necessario per la raccolta dei dati e per il calcolo delle previsioni.
* **Bot Telegram** realizzazione di tutte le componenti principali per il funzionamento del bot: configurazione del bot, parser dei comandi, libreria di interazione node con le API, modulo interazione Dialogflow.

## Risultati
* **Machine learning** Sono stati realizzati gli script previsti a inizio sprint. Sono state realizzate delle routine di test per le varie componenti. Nonostante cio' sono stati evidenziati dei bugs nella libreria dagli altri team.
* **Back-end** Sono state realizzate le classi per effettuare il routing delle richieste provenienti dall'interfaccia web, dal bot telegram e dalle api e sono state realizzate le classi per poter processare le principali richieste. 
* **Front-end** Sono state realizzate tutte le pagine e tutte le funzionalità previste. Sono stati realizzati inoltre dei casi di test emulando un backend fittizio.
* **Database** Il database previsto è stato realizzato, inoltre sono state implementate tutte le funzionalità che ne permettono l'accesso.
* **Bot Telegram** Sono state realizzate le componenti principali per il funzionamento del bot, i file di configurazione, parser dei comandi, libreria di interazione node con le API, manca ancora l'integrazione con il modulo di dialogflow.

# Sprint 2 (20 Novembre - 4 Dicembre)

Secondo sprint il cui obiettivo è completare le funzionalità sviluppate nel primo sprint, testarle e correggere i bug riscontrati.

* **Machine learning** Testing del codice, correzione bugs, miglioramento modello machine learning.
* **Back-end** Aggiunta della feature per trovare l'orario migliore, aggiunta di classi API necessarie per il Bot Telegram, testing accurato delle features realizzate e conseguente correzione dei bug riscontrati.
* **Front-end** Aggiunta della pagina per trovare l'orario migliore fornito un intervallo temporale, aggiunta la pagina di errore, perfezionamento grafico, test multiplo e correzione bugs.
* **Database** Creazione casi di test
* **Bot Telegram** Test delle funzionalità implementate tramite jest, debugging e reworking del codice, completamento dei metodi per effettuare l'accesso alle API RESTful, integrazione del modulo di interazione con DialogFlow.