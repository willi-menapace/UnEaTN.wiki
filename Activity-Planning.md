# Attività
In base al numero degli sviluppatori del team suddividiamo il progetto in diverse macroattività assegnando ad esse un peso che si riferisce alla quantità di lavoro da svolgere, ovviamente se un'attività richiede più tempo le assegneremo più sviluppatori. I componenti del team che fanno parte di diverse attività comunque interagiscono tra loro tramite una project management application (clicca [qui](https://waffle.io/XNightHawk/SE2) per la Board View di Waffle)

Activity planning:

1. Bot                (2)
2. Front End          (1)
3. Machine Learning   (1)
4. Database           (1)
5. Framework Node     (2)

## 1. Bot 
### Lorenzo Chini (Booker1996), Daniele Giuliani (daniele122008)
L'attività prevede sia la configurazione del Bot che la gestione delle relative richieste tramite server node (Daniele Giuliani). Il Bot dovrà anche essere in grado di interagire in linguaggio naturale attraverso Dialgflow  (ex "API.AI") (Lorenzo Chini).
Si dovrà fare in modo che l'accesso da parte dell'utente finale ai dati e alle funzionalità dell'applicativo sia più intuitivo possibile.

***

## 2. Front End 
### Daniele Giuliani (daniele122008), Simone Lorengo (simonelorengo)
Chi dovrà svolgere questa parte dovrà preoccuparsi dell'implementazione dell'interfaccia web e delle sue interazioni con node. L'interfaccia web verrà utilizzata principalmente tramite smartphone, è quindi fondamentale creare un design responsive. <br>
Il sito permetterà all'utente di visualizzare le previsioni della coda in un determinato range di tempo (ad esempio tramite dei grafici che mostrano la previsione della coda in funzione del tempo) proponendo quindi il momento più conveniente per andare a mangiare.

***

## 3. Machine Learning 
### Willi Menapace (XNightHawk)
Prevede lo sviluppo di algoritmi di machine learning eseguendo quindi il training dei dati raccolti per riuscire a generare delle previsioni sulla base di essi. Chi si occupa di questa parte dovrà inoltre interagire attivamente con il database poichè conterrà sia il dataset per il training dei dati, sia l'output delle predizioni effettuate dagli algoritmi. I vari algoritmi di machine learning verranno implementati in python, si dovrà quindi riuscire ad interfacciare i risultati generati dagli algoritmi al server Node che si occuperà della gestione di essi

***

## 4. Database 
### Lorenzo Pilati (ST4CK-LP)
Il ruolo consiste sia nella progettazione e creazione di una base di dati che nell'interazione con essa. Chi si occupa di questa attività dovrà quindi occuparsi del relativo popolamento con i dati forniti dall'utente. 
Si dovrà inoltre creare un'interfaccia che agevola l'interazione al database, implementando quindi una sorta di layer node.
***


## 5. Framework Node 
### Luca Zanella (LucaZanella),  Giuliano Turri (giulitu95)
Chi si occupa di questa parte dovrà preoccuparsi della parte back-end dell'applicazione che verrà programmata utilizzando la piattaforma node.js. Si dovrà creare quindi la struttura base del server e implementare le funzionalità a supporto del resto del software.
