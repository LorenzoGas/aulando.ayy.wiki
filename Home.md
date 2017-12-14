# Aulando.ayy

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

### Content first demo
Documentazione: https://aulando-ayy.herokuapp.com/ (openapi: 3.0.0)

Interfaccia che permetta di chattare con il bot. (https://lorenzogas.github.io/aulando.ayy/)

Saranno sviluppate le seguenti funzioni di base (V1):
* Quali aule sono libere al momento o in un determinato intervallo orario
* Qual’é l’orario per una determinata aula 
* Telegram Bot (@aulandoayy_bot)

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
Il sistema verrà usato dagli studenti, dai docenti e dai frequentatori dell’università in cerca di un’aula in cui andare. I dipartimenti supportati sono, attualmente:
* Povo
* Lettere e filosofia
* Economia
* Ingegneria civile, ambientale, meccanica
* Psicologia e scienze cognitive
* Sociologia e ricerca sociale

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
* database mysql (hostato su raspberry pi)
* node.js con diversi moduli (body-parser,express,mysql,js2xmlparser,path,jest)
* jQuery
* Bootstrap
* Python con diversi moduli (JSON,requests,pymysql,datetime)
* Heroku
* Swagger, openapi 3.0

### Server logic
Il tutto sarà costituito da due server e due client (bot di telegram e bot sul web), i quali  hanno il compito di dialogare con l'utente interfacciandosi al primo server di DialogFlow; questo interpreterà le richieste verbali e le interpreterà opportunatamente creando a sua volta delle richieste da inviare al secondo server, pubblico e ben documentato, rappresentante le API vere e proprie, ovvero un insieme di servizi accessibili a chiunque che fornisce informazioni sugli orari e sulle aule. Entrambi i server saranno hostati su heroku. Il client web è invece hostato su Github Pages.
## Organization
### Branching strategy agreed
Git flow

![](http://www.joaobrito.pt/wp-content/uploads/2016/02/git-workflow.png)

### Stories defined and mapped to 2 releases
Usando waffle organizziamo le nostre releases https://waffle.io/LorenzoGas/aulando.ayy
### Who is doing what
* **Sembenico Alvise**: interfaccia grafica
* **Grisafi Michele**: aulando.ayy API per il recupero di dati dal database + Documentazione api
* **Nardin Filippo**: server dialogoflow per interfacciarsi con le API
* **Martinelli Riccardo**: programmazione dialog flow e bot telegram
* **Gasperotti Lorenzo**: recupero dati, creazione database

### Agreed means of communication inside the team (eg, google group)
Gruppo Telegram

