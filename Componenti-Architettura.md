# Componenti

Gli utenti della nostra applicazione potranno interfacciarsi ad essa attraverso due mezzi:
- una pagina web
- un bot Telegram

Per poter realizzare dei prototipi per le nostre interfacce utilizzeremo invisionAPP.

Lato front-end utilizzeremo HTML5 e CSS per rispettivamente strutturare il contenuto e modificare lo stile della nostra pagina web. Il bot telegram verrà realizzato per mezzo di ... Per poter creare delle conversazioni tra utente e bot utilizzeremo le api API.AI.

Lato back-end ciò che utilizzeremo per poter eseguire il codice JavaScript sul server sarà il framework Node.js che ci consentirà di ricevere le richieste provenienti dal front-end e di gestirle. Per poter far interfacciare il bot telegram con Node.js utilizzeremo ...

Il database verrà realizzato attraverso MongoDB. 

Per la parte di machine learning che ci consentirà, sulla base dei dati forniti dagli utenti, di generare grafici relativi all'attesa in mensa utilizzeremo Python3.

# Architettura

Per realizzare la nostra applicazione vogliamo rendere le cose il più modulare possibile. All'interno di Node avremo un'unica classe la quale si occuperà di effettuare il dispatch di ciascuna singola richiesta individuando una classe handler che dovrà occuparsi di soddisfarla. Successivamente questa richiesta verrà elaborata da parte di una sorta di filtro che si occuperà di verificare la correttezza delle stessa. Nel caso in cui la richiesta non sia corretta allora all'utente verrà riportato un messaggio di errore. Nel caso invece in cui la richiesta sia corretta allora la corrispondente classe handler potrà essere eseguita. L'handler andrà dunque ad interfacciarsi al database per mezzo di una classe che incapsula i principali metodi getter/setter, elaborare una risposta e fornirla all'interfaccia da cui proviene la richiesta. 



