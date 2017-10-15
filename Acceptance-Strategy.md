L'utente finale utilizzerà l'applicativo per conoscere, data una fascia oraria, quando e in quale mensa potrà mangiare ottimizzando i tempi di coda. <br>
L'utente potrà usufruire dei servizi forniti dal software tramite due interfacce:

## Telegram
L'utente aprirà l'app di messaggistica "Telegram", cercherà il bot "unEATn" e una volta trovato, dopo aver inviato il comando "/start" inizierà a porre delle domande in linguaggio natura riguardo la coda in mensa al bot, il quale risponderà con i relativi dati. <br>
L'utilizzatore, essendo ora di pranzare vuole sapere quanto dovrà attendere in una determinata mensa prima di poter mangiare dunque formulerà al bot la seguente domanda:
<p>"Quanta coda c'è alla mensa di Povo 0?
<p>Gli viene quindi fornita l'attesa attuale per quella mensa:
<p> "Al momento ci sono 15 minuti di coda a Povo 0."
<p> Un altro utente invece, avendo a disposizione soltanto un'ora di pausa pranzo vuole sapere l'ora precisa e in quale mensa è più conveniente pranzare, dunque invece di formulare la domanda in linguaggio normale, invia il seguente comando predefinito al bot:
<p> "/bestTime 12:00 - 1:00"
<p> Il bot quindi soddisferà la richiesta mostrando dove e quando l'attesa per mangiare è minima:
<p> "Al pasto lesto, alle 12:34 potrai pranzare dopo 7 minuti di coda"
<p> recandosi quindi in quella mensa in quel determinato orario, l'utente si accorge che il dato fornito dall'applicazione non era del tutto corretto, ha dovuto infatti attendere 15 minuti! Decide quindi di segnalare l'effettiva attesa al bot, tuttavia non conosce il comando che gli permette di contribuire all'aggionamento dei dati, chiede quindi la lista di tutti i comandi al bot digitando:
<p> /help
<p> cercherà tra la lista il comando interessato che sarà:
<p> "/submit <nome_mensa> <attesa>
<p> Ora quindi può procedere fornendo il nuovo dato:
<p> "/submit pasto lesto 10 mim"

