Le funzionalità del front-end sono suddivise su un totale di 7 pagine.
Lato server, le pagine sono memorizzate come template (.tpl) e verranno gestire dall'**HttpDispatcher**, attraverso il quale verrà anche eseguito il `bind` dei vari elementi dinamici delle pagine. Per ovviare il problema di passaggio di array, mal documentato da [BindJS](https://github.com/xavi-/bind-js), vengono passati dei JSON via testuale, che in seguito vengono interpretati via JavaScript. Per fornire dati al back end vengono realizzate richieste di tipo GET.

Script e fogli di stile realizzati da terzi su CDN:
* Le emoji sono fornite da [EmojiOne](https://www.emojione.com/)
* L'interfaccia responsive è stata realizzata con l'ausilio di [Bootstrap](https://getbootstrap.com/)
* I simboli grafici sono ottenuti da [Zavoloklom Material Design Iconic Font](http://zavoloklom.github.io/material-design-iconic-font/icons.html)
* I grafici sono stati realizzati con script [Anychart](http://anychart.com/)
* Eventuali animazioni, sono state possibili grazie al CSS fornito da [Daneden Animate.css](https://github.com/daneden/animate.css)
* Per un utilizzo più snello di JavaScript è stato utilizzato [jQuery](https://jquery.com/)

Tutte le pagine sono [responsive](https://v4-alpha.getbootstrap.com/layout/grid/) per agevolarne l'utilizzo su tutti i devices. Inoltre tutti gli elementi grafici, fatta eccezione per il logo, rispettano le linee guida del [material design](https://material.io/).

Template realizzati:
* **home.tpl** - Home page
* **bestTime.tpl** - Trova orario migliore
* **compChart.tpl** - Visualizza grafico comparativo
* **weekChart.tpl** - Visualizza grafico settimanale
* **joinProject.tpl** - Partecipa al progetto
* **qr.tpl** - Pagina di presentazione dopo scansione QR
* **error.tpl** - Pagina di errore

Elementi statici realizzati:
* **styles.css** - Foglio di stile principale

## home.tpl
E' la pagina principale, quella che si visualizza raggiungendo l'URL di base.
Contiene una visualizzazione grossolana dello stato delle mense al momento dell'apertura della pagina. Mediante l'utilizzo di emoji con un testo abbinato, sarà possibile determinare in maniera immediata quale opzione è la più conveniente.

Mediante quattro `buttons` sarà possibile visualizzare le pagine per trovare l'orario migliore, visualizzare grafici comparativi, settimanali o partecipare al progetto mediante bot telegram.

URL Richiesta: /

## bestTime.tpl
Questa pagina è raggiungibile premendo il `button` "Trova orario migliore" ed è possibile, fornendo un intervallo orario e selezionando un giorno della settimana, visualizzare in quale momento e in quale mensa conviene andare in base al tempo di attesa necessario.

URL Richiesta: /bestTime

## compChart.tpl
Questa pagina è raggiungibile premendo il `button` "Grafico comparativo" ed è possibile, selezionando un giorno specifico della settimana, visualizzare un grafico comparativo di tipo Stacked Area rappresentante l'affluenza delle tre mense nella giornata selezionata. Il grafico è un elemento attivo della pagina e potrà essere letto passandovi sopra con il cursore o cliccandovi in un determinato punto.

URL Richiesta: /compChart

## weekChart.tpl
Questa pagina è raggiungibile premendo il `button` "Grafico settimanale" ed è possibile, selezionando una mensa specifica, visualizzare un grafico comparativo di tipo Area per ogni giorno di apertura della mensa, rappresentante l'affluenza lungo l'intero orario di apertura. Il grafico è un elemento attivo della pagina e potrà essere letto passandovi sopra con il cursore o cliccandovi in un determinato punto.

URL Richiesta: /weekChart

## joinProject.tpl
Al fine di migliorare le previsioni, sarà necessario che un numero sempre maggiore di utenti partecipi alla raccolta di dati, pertanto è stata realizzata una pagina ad-hoc che presenterà brevemente l'idea e renderà possibile il download di Telegram e il collegamento al nostro bot.
In fondo alla pagina verranno mostrati due `buttons`:
* **Scarica Telegram**: permetterà il reindirizzamento dinamico al proprio store o al sito per il download
* **Bot @uneatn**: link diretto al bot Telegram di unEATn

URL Richiesta: /joinProject

## qr.tpl
Per pubblicizzare il progetto, verranno diffuse delle locandine dotate di codice QR, che linkeranno direttamente a questa pagina, la quale conterrà un testo di presentazione del progetto e la possibilità di accedere ai dati o contribuirvi.

URL Richiesta: /qr

## error.tpl
Qualora si verificassero errori di qualsiasi genere lato server, il server potrà in qualsiasi momento indirizzare l'utente su questa pagina di errore dinamica, che segnalerà all'utente la causa dell'errore.

URL Richiesta: /error

## styles.css
Per la formattazione dei vari templates e dei loro elementi, è stato realizzato un foglio di stile comune.