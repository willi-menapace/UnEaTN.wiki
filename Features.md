# Descrizione
Lo scopo dell'applicazione e' quello di permettere agli studenti di passare meno tempo in coda alle mense universitarie. Le code hanno infatti una veloce variabilita' nell'arco della giornata e i periodi di maggiore affollamento cambiano di giorno in giorno e di semestre in semestre. Allo stato attuale per cui risulta difficile agli studenti organizzare al meglio la pausa pranzo tanto che anche studenti frequentanti da piu' anni l'universita' talvolta scelgono un orario sbagliato per recarsi in mensa. La presenza di webcam nelle mense aiuta poco perche' permettono di vedere solo la situazione attuale e i tempi di attesa in coda possono passare da 10 minuti a 40 nell'arco di un quarto d'ora.

Per risolvere il problema si intende fornire previsioni sui tempi di attesa nelle mense e bar universitari in funzione dell'orario e del giorno di arrivo in modo da permettere agli studenti di organizzare in maniera piu' efficace la pausa pranzo e di ridurre i tempi medi di attesa.
L'applicazione permette di consultare grafici settimanali dei tempi di attesa previsti sia attraverso un'interfaccia web sia attraverso l'interazione in linguaggio naturale con un Bot Telegram.
I dati necessari per il funzionamento dell'applicazione vengono raccolti direttamente dagli utenti tramite crowdsourcing incentivato da ricompense come buoni per il bar universitario oppure dalle webcam presenti nelle mense attraverso servizi di face recognition.

# Features dettagliate
Un elenco dettagliato delle features dell'applicazione sotto forma di user stories puo' essere consultato nella sezione issues del progetto GitHub. Si riportano qui per convenienza le features principali.

## Previsioni code
* Previsione attesa corrente nelle varie mense
* Grafici settimanali delle code previste in una data mensa
* Grafici comparativi delle code nelle varie mense per un certo giorno
* Web application per visualizzazione previsioni
* REST API per ottenimento previsioni
* Bot Telegram per ottenimento previsioni con query sia in linguaggio naturale che tramite comandi

## Caricamento dati tramite crowdsourcing
* Caricamento dati tramite Bot Telegram
* Rewards per caricamenti utenti

## Ottenimento dati automatico
* Interfacciamento webcam mense per ottenimento dati sulla coda senza necessita' di crowdsourcing