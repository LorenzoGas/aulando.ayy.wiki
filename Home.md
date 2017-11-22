# Aulando.ayy

## Mockup
https://goo.gl/PsvUTb

## Vision
### Purpose and main features
L’idea per questa applicazione è quella di dare supporto agli studenti in cerca di orari per lezioni, docenti e un’aula libera. Gli studenti potranno scrivere un messaggio al bot chiedendo:
* Quali aule sono libere al momento dalle alle
* In che orario un’aula è occupata
* Quando e dove un docente fa ricevimento
* Orario di una segreteria per un polo
* Orario per uno specifico corso di studi per il resto della giornata
* In quale aula un certa materia si terrà

L’app si presenterà come un’applicazione di messaggistica in cui l’utente potrà ‘chattare’ con il bot.

### Interviste
Abbiamo esposto la nostra idea ad altri studenti e amici di diversi poli trovando riscontro positivo nella stra grande maggioranza dei casi

### Content for first demo
Interfaccia che permetta di chattare con il bot. 
Saranno sviluppate le seguenti funzioni di base (V1):
* Quali aule sono libere al momento dalle alle
* Qual’é l’orario per una determinata aula 

### Content for second demo
Saranno sviluppate le seguenti funzioni aggiuntive (V2):
* Login Utente  
* Quando e dove un docente fa ricevimento
* Orario di una segreteria per un polo
* Orario per uno specifico corso di studi per il resto della giornata
* In quale aula si terrà un certa materia
* Segnalazione problemi per una specifica aula

Sará sviluppata una libreria che integra questi servizi in modo da renderli fruibili a sviluppatori terzi

### Why the system will be built. What problem it will solve or what opportunity is it meant to exploit?
L’applicazione sfrutterà una mancanza nel sistema di gestione delle aule. Esso infatti, non permette di sapere (con facilità e velocità) in quale aula è possibile andare.

### Who is going to use the system?
Il sistema verrà usato dagli studenti, dai docenti e dai frequentatori dell’università in cerca di un’aula in cui andare.

### Acceptance strategy
Intervistare studenti chidendo la loro opinione ed eventuali miglioramenti

## Components/Architecture
### Members
* Filippo Nardin 178919
* Lorenzo Gasperotti 180564
* Michele Grisafi 180157
* Riccardo Martinelli 180538
* Alvise Sembenico 178017
### How to build it, using which components / APIs
Le componenti che andremo ad utilizzare sono:
* dialogflow.ai
* database mysql
* node.js con diversi moduli(body-parser,express,mysql,...)
* jQuery
* Bootstrap

### Server logic
Il tutto sarà costituito da due server ed un client, il quale si interfaccia con il primo server di dialogflow il cui compito è dialogare con l'utente ed inoltrare le richieste, adeguatamente formattate, al secondo server. Quest'ultimo, pubblico e ben documentato, rappresenta le API vere e proprie, ovvero un insieme di servizi accessibili a chiunque che forniscono informazioni sugli orari e sulle aule. Entrambi i server saranno hostati su heroku
## Organization
### Branching strategy agreed
Git flow

![](http://www.joaobrito.pt/wp-content/uploads/2016/02/git-workflow.png)

### Stories defined and mapped to 2 releases
Usando waffle organizziamo le nostre releases https://waffle.io/LorenzoGas/aulando.ayy
### Who is doing what
* **Sembenico Alvise**: graphic interface
* **Grisafi Michele**: aulando.ayy API for the retrieval of data from the database
* **Nardin Filippo**: dialogflow server for the communication with the aulando.ayy API
* **Martinelli Riccardo**: dialogflow coding
* **Gasperotti Lorenzo**: data retrieval

### Agreed means of communication inside the team (eg, google group)
Gruppo Telegram


## Delivery
All this information must be accessible from a web page (you can use a github wiki or whatever you like)
Link to this web page is inserted into the form we ask you to fill
Contribution of each team member stated