Le funzionalità del front-end sono suddivise su un totale di 7 pagine.
Lato server, le pagine sono memorizzate come template (.tpl) e verranno gestire dall'**HttpDispatcher**, attraverso il quale verrà anche eseguito il `bind` dei vari elementi dinamici delle pagine.

Tutte le pagine sono responsive e dotate di grafiche che rispettano le linee guida del material design.

I template realizzati sono:
* **home.tpl** - Home page
* **bestTime.tpl** - Trova orario migliore
* **compChart.tpl** - Visualizza grafico comparativo
* **weekChart.tpl** - Visualizza grafico settimanale
* **joinProject.tpl** - Partecipa al progetto
* **qr.tpl** - Pagina di presentazione dopo scansione QR
* **error.tpl** - Pagina di errore

## home.tpl
E' la pagina principale, quella che si visualizza raggiungendo l'URL di base.
Contiene una visualizzazione grossolana dello stato delle mense al momento dell'apertura della pagina. Mediante l'utilizzo di emoji con un testo abbinato, sarà possibile determinare in maniera immediata quale opzione è la più conveniente.

Mediante quattro `buttons` sarà possibile visualizzare le pagine per trovare l'orario migliore, visualizzare grafici comparativi, settimanali o partecipare al progetto mediante bot telegram.

URL Richiesta: /

Dati inviate tramite GET: nessuno

Dati ottenuti tramite binding:
* `canteenAffStatus_1`: Descrive, con un valore da 0 a 3, lo stato della mensa "Pasto Lesto"
* `canteenAffStatus_2`: Descrive, con un valore da 0 a 3, lo stato della mensa "Povo 0"
* `canteenAffStatus_3`: Descrive, con un valore da 0 a 3, lo stato della mensa "Povo 1"

## bestTime.tpl
E' la pagina principale, quella che si visualizza raggiungendo l'URL di base.
Contiene una visualizzazione grossolana dello stato delle mense al momento dell'apertura della pagina. Mediante l'utilizzo di emoji con un testo abbinato, sarà possibile determinare in maniera immediata quale opzione è la più conveniente.

Mediante quattro `buttons` sarà possibile visualizzare le pagine per trovare l'orario migliore, visualizzare grafici comparativi, settimanali o partecipare al progetto mediante bot telegram.

URL Richiesta: /bestTime