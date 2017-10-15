# Componenti

Gli utenti della nostra applicazione potranno interfacciarsi ad essa attraverso due mezzi:
- una pagina web
- un bot Telegram

Per poter realizzare dei prototipi per le nostre interfacce abbiamo utilizzato photoshop.

Lato front-end utilizzeremo HTML5 e CSS per rispettivamente strutturare il contenuto e modificare lo stile della nostra pagina web. Per poter invece dare dinamicità alla pagina web utilizzeremo JavaScript. Per quanto riguarda il bot Telegram utilizzeremo le api di Telegram stesso per poterlo configurare, mentre per poter gestire le conversazioni tra utenti e applicazione utilizzeremo Dialogflow.

Lato back-end ciò che utilizzeremo per poter eseguire il codice JavaScript sul server sarà il framework Node.js. In particolare utilizzeremo il framework Express per il routing delle richieste provenienti dal front end. All'interno di Node.js andremo anche a generare il codice per far interfacciare la pagina web e il bot telegram con l'applicazione.

Il database verrà realizzato attraverso MySQL. 

Per la parte di machine learning che ci consentirà, sulla base dei dati forniti dagli utenti, di costruire grafici relativi all'attesa in mensa utilizzeremo Python3. In particolare come librerie esterne utilizzeremo sklearn e la libreria per la base di dati.

# Architettura

Per realizzare la nostra applicazione vogliamo rendere le cose il più modulare possibile. 

Quando un utente vorrà ottenere dei dati relativi all'attesa in mensa potrà inviare una richiesta per mezzo della pagina web o del bot Telegram. 

All'interno di Node avremo una classe la quale si occuperà di effettuare il dispatch di ciascuna singola richiesta individuando una classe handler che dovrà occuparsi di soddisfarla. Successivamente questa richiesta verrà elaborata da parte di una sorta di filtro che si occuperà di verificare la correttezza della stessa. Nel caso in cui la richiesta non sia corretta allora all'utente verrà riportato un messaggio di errore. Nel caso invece in cui la richiesta sia corretta, la corrispondente classe handler potrà essere eseguita. L'handler andrà dunque ad interfacciarsi al database per mezzo di una classe che incapsula i principali metodi getter/setter, elaborerà una risposta e la fornirà all'interfaccia da cui proviene la richiesta. 

Il database da cui l'handler otterrà di volta in volta i dati, verrà aggiornato mediante un algoritmo di machine learning che si occupa di realizzare i grafici di attesa sulla base dei dati inseriti periodicamente da parte degli utenti.

![FlowOfRequesteAndResponse](https://github.com/LucaZanella/SE2/blob/master/reqresflow.png)



