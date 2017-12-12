# Telegram - Bot

* Accedendo all'app "Telegram", cercando "unEATn" e aprendo il bot mi aspetto di visualizzare una descrizione dello stesso.

* Risultato: il bot risponde come atteso con una descrizione generale dell'applicativo.

![unEATn bot description](https://github.com/LucaZanella/SE2/blob/master/uneatn_bot_description.jpg)

***
* Scrivo al bot "Quanta coda c'è a Povo 0?" e mi aspetto "Al momento ci sono X minuti di coda a Povo 0" come risposta.

* Risultato: il bot risponde con "Dovrai aspettare in coda circa 15 minuti". Il risultato atteso e quello effettivamente riscontrato hanno lo stesso significato.

![unEATn bot test1](https://github.com/LucaZanella/SE2/blob/master/uneatn_bot_test1.png)

***
* Scrivo al bot "Quanto bisogna attendere al Pasto Lesto alle ore 13:00?" e mi aspetto "Al Pasto Lesto ci saranno X minuti di coda alle ore 13:00" come risposta.

* Risultato: il bot risponde con "Dovrai aspettare in coda circa 14 minuti." Il risultato atteso e quello effettivamente riscontrato hanno lo stesso significato.

![unEATn bot test2](https://github.com/LucaZanella/SE2/blob/master/uneatn_bot_test2.png)

***
* Scrivo al bot "Come la coda a Povo 1 venerdì alle ore 12:00?" e mi aspetto "Venerdì alle ore 12:00 a Povo 1 ci saranno X minuti di coda"

* Risultato: il bot risponde con "Dovrai aspettare in coda circa 12 minuti.". Il risultato atteso e quello effettivamente riscontrato hanno lo stesso significato.

![unEATn bot test3](https://github.com/LucaZanella/SE2/blob/master/uneatn_bot_test3.png)

***
* Invio al bot il seguente comando "/wait povo0" e mi aspetto "Al momento ci sono X minuti di coda a Povo 0" come risposta.

* Risultato: il bot risponde "Tempo di attesa: 16 min". Il risultato atteso e quello effettivamente riscontrato hanno lo stesso significato.

![unEATn bot test4](https://github.com/LucaZanella/SE2/blob/master/uneatn_bot_test4.png)

***
* Invio al bot il seguente comando "/wait lesto 12:30 lun" e mi aspetto "Tempo di attesa: X min" come risposta.

* Risultato: il bot risponde "Tempo di attesa: 5 min" come atteso.

![unEATn bot test5](https://github.com/LucaZanella/SE2/blob/master/uneatn_bot_test5.png)

***
* Invio al bot il seguente comando "/bestTime 11:45 14:00" e mi aspetto 

"lesto -- Miglior orario: 11:45 Tempo di attesa: X 

povo0 -- Miglior orario: 11:45 Tempo di attesa: X
 
povo1 -- Miglior orario: 11:45 Tempo di attesa: X" come risposta.

* Risultato: il bot risponde:

"lesto -- Miglior orario: 11:45 Tempo di attesa: 0

povo0 -- Miglior orario: 11:45 Tempo di attesa: 0

povo1 -- Miglior orario: 11:45 Tempo di attesa: 0" come atteso

![unEATn bot test6](https://github.com/LucaZanella/SE2/blob/master/uneatn_bot_test6.png)

***
* Invio al bot il seguente comando "/submit povo1 30" e mi aspetto "Grazie per il tuo contributo!" come risposta.

* Risultato: il bot risponde "Grazie per il tuo contributo!" come atteso.

***
* Invio al bot il seguente comando "/help" e mi aspetto come risposta un messaggio di aiuto contenente un'indicazione di come utilizzarlo e i relativi comandi.

* Risultato: il bot risponde con un messaggio di aiuto che mi dice come utilizzarlo e quali sono i vari comandi.

![unEATn bot test7](https://github.com/LucaZanella/SE2/blob/master/uneatn_bot_test7.png)


# Sito Web

* Accedo alla pagina http://uneatn.herokuapp.com/qr a cui punta il qr code e mi aspetto che si apra una pagina web contenente una breve descrizione del progetto, un pulsante per consultare i dati e un altro per contribuire.

* Risultato: la pagina web http://uneatn.herokuapp.com/qr è presente e fornisce indicazioni sul progetto, sono inoltre presenti i pulsanti "Consulta dati mense" e "Partecipa al progetto" come atteso.

***
* Accedo alla pagina http://uneatn.herokuapp.com/qr, premo "Consulta dati mense" e mi aspetto che si apra la home page del sito contenente la situazione attuale delle varie mense, un pulsante per vedere il grafico comparativo per un dato giorno per tutte le mense, un pulsante per vedere i grafici per ciascun giorno di apertura di una data mensa, un pulsante per ottenere il migliore orario in cui andare a mangiare per ciascuna mensa in un dato intervallo.

* Risultato: la pagina web http://uneatn.herokuapp.com/ è presente e fornisce lo stato di attesa delle mense, contiene il pulsante "Grafico comparativo" che mi permette di vedere l'attesa per ciascuna mensa in un dato giorno (http://uneatn.herokuapp.com/compChart), contiene il pulsante "Grafico settimanale" che mi permette di vedere l'attesa per una data mensa per ciascun giorno di apertura della stessa (http://uneatn.herokuapp.com/weekChart) e contiene il pulsante "Trova orario migliore" che mi permette di ricercare il migliore orario in cui andare a mangiare entro un certo intervallo (http://uneatn.herokuapp.com/bestTime), come atteso.

***
* Accedo alla pagina http://uneatn.herokuapp.com/qr, premo "Partecipa al progetto" e mi aspetto che venga visualizzata una pagina web contenente informazioni dettagliate riguardo al contributo che si può dare e un pulsante che permette di collegarsi dal browser al bot Telegram.

* Risultato: la pagina web http://uneatn.herokuapp.com/joinProject è presente e fornisce informazioni dettagliate su come collaborare al progetto. Inoltre contiene il pulsante "Scarica telegram" che permette di scaricare l'applicazione stessa e un pulsante "Bot @uneatn_bot" che apre il bot in telegram.