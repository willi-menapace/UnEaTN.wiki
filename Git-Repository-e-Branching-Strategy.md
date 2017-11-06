# Repository e struttura
Il repository Git e' accessibile tramite il seguente url `https://github.com/XNightHawk/SE2.git`

Cartelle top level:
* **docs** contiene documentazione relativa al progetto
* **queue_prediction** codice per la generazione di previsioni
* Aggiungere in base alle esigenze

# Branching strategy
La strategia di branching adottata per il repository e' basata su Gitflow. Una descrizione dettagliata della strategia con branches principali, naming conventions ed esempi per le operazioni piu' comuni che usaremo all'interno del repository e' disponibile a `http://nvie.com/posts/a-successful-git-branching-model/`.

![Branching model](http://nvie.com/img/git-model@2x.png)

Come variazione in caso di bug presenti sul branch development ma non presenti su master, cioe' bug di una versione di sviluppo non ancora rilasciata verra' aperto un ramo bugfix partendo da development e gestiti in maniera analoga ai feature branches.
I bugfix branches aperti hanno nome bugfix-[issueid] dove issueid corrisponde all'id associato alla issue in fase di fix presente nell'issue tracker.

# Pull requests

I feature branches prima di essere mergeati sul branch development dovrebbero essere sottoposti a pull request secondo quanto descritto in `https://www.atlassian.com/git/tutorials/making-a-pull-request#how-it-works` sotto "Feature Branch Workflow With Pull Requests". In caso di problemi di implementazione le pull request possono essere usate per ottenere supporto dal resto del team.

# Commenti commits

I commenti descrittivi dei commit devono essere scritti con tempo verbale presente e descrivere le modifiche effettuate rispetto al commit precedente. Es "Add feature X to database module".