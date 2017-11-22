# Introduzione

Il tool di generazione previsioni e' uno script python che fornisce funzionalita' di generazione previsioni e popolazione database.

Puo' essere richiamado con il comando
`python3 queue_prediction/main.py`

# Parametri

Lo script puo' essere richiamato in 3 modalita' ognuna delle quali puo' essere configurata attraverso i relativi parametri di configurazione

## Previsione

Genera previsioni per tutte le mense per una certa giornata
Attivata tramite il parametro --predict

Accetta i seguenti parametri:
* --prevision_day
* --measures_age_limit
* --prevision_interval
* --show_plots
* --dburl
* --dbname
* --dbuser
* --dbpwd

## Popolazione database

Popola il database con dati relativi a misurazioni e predizioni simulando l'uso del sistema in un certo periodo
Attivata tramite il parametro --generate

Accetta i seguenti parametri:
* --begin_day
* --prevision_begin_day
* --end_day
* --daily_measures
* --variance
* --measures_age_limit
* --prevision_interval
* --user_base
* --show_plots
* --dburl
* --dbname
* --dbuser
* --dbpwd

## Help

Visualizza un messaggio di aiuto.
Viene richiamata tramite il parametro --help

## Descrizione parametri

* **--generate** attiva la modalita' di popolazione database
* **--begin_day** giorno da cui simulare l'utilizzo del sistema in modalita' popolazione database
* **--prevision_begin_day** giorno da cui iniziare a generare previsioni in modalita' popolazione database
* **--end_day**	giorno in cui terminare la simulazione di utilizzo del sistema in modalita' popolazione database
* **--daily_measures**	numero di misurazioni da simulare per ciascun giorno e ciascuna mensa in modalita' popolazione database
* **--variance** varianza per le misurazioni generate in modalita' popolazione database
* **--user_base** numero di utenti da simulare in modalita' popolazione database
* **--predict**	attiva la modalita' di generazione previsioni
* **--prevision_day** giorno per cui generare la previsione di ciascuna mensa in modalita' previsione

* **--help** visualizza un messaggio di aiuto

* **--measures_age_limit** massimo numero di giorni di eta' per le misurazioni da utilizzare durante la generazione di previsioni
* **--prevision_interval** intervallo in secondi tra due punti temporali generati durante una previsione
* **--show_plots** visualizza grafici di debug bloccanti ad ogni previsione generata
* **--dburl** url da utilizzare per la connessione al database
* **--dbname** nome database
* **--dbuser** username dell'utente del database da usare
* **--dbpwd** password per il database

# Dipendenze

Le dipendenze python della libreria sono indicate in `queue_prediction/requirements.txt`. A seconda del sistema puo' essere necessario installare i pacchetti `python-tk`, `python3-tk` o corrispondenti.

# Testing

I test sullo script possono essere eseguiti tramite il comando

`./run_tests.sh`

Il database utilizzato per il testing e' specificato internamente allo script e deve avere le tabelle `canteens` e `opening_hours` popolate mentre le altre devono essere vuote.
