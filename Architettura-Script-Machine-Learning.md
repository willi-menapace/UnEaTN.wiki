Gli script di machine learning hanno il compito di elaborare nuove previsioni sulle code nelle mense a intervalli regolari. Gli script sono stati suddivisi in diversi moduli ognuno dei quali assolve una funzione specifica e fornisce astrazioni usate dagli altri moduli per svolgere piu' agevolmente il proprio compito.

* **data_generator** fornisce funzionalita' di generazione casuale di misurazioni per effettuare la popolazione iniziale del database

* **db** fornisce astrazioni che permettono l'accesso ai dati in maniera indipendente dalla rappresentazione sottostante

* **plotting** fornisce funzionalita' di visualizzazione grafica dei dati in modo da facilitare procedure di benchmarking e debugging

* **queue_predictor** effettua la generazione di previsioni delle code future partendo dalle misurazioni fornite

* **utils** fornisce funzioni di utilita' per il parsing della linea di comando e la gestione di date e orari

* **test** raccoglie casi di test automatizzati per i diversi moduli dell'applicazione

Il file `main.py` infine permette di lanciare l'applicazione e configurarla attraverso i parametri specificati nell'[apposita sezione della wiki](https://github.com/XNightHawk/SE2/wiki/Tool-generazione-previsioni).

Il file `run_tests.sh` effettua il lancio della suite di tests automatizzati.