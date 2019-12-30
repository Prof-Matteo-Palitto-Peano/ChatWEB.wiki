Descrizione delle tecnologie e il loro utilizzo per realizzare la WEB CHAT

## Modello Client Server
Client richiede connessione al server che e' in ascolto

## Protocollo HTTP
Viene utilizzato il protocollo HTTP per la connessione Client<-->Server

Questo permette di utlizzare le tecnologie di formattazione avanzate che il Web Browser ci fornisce e quindi in modo relativamente semplice realizzare una sofisticata interfaccia utente.

## WebSocket
Il protocollo HTTP non permette al server di aggiornare lo stato del client in modo non sollecitato, che nel caso della CHAT e tutti quei servizi che devono aggiornare il contenuto della pagina visualizzata da Web Browser richiedono.

Per superare questa limitazione e' stato introdotto il **WebSocket** che non e' altro che un socket di tipo TCP avviato tramite il protocollo HTTP.

In questo modo il client riceve i messaggi da altri utenti tramite il WebSocket e quindi aggiorna la finestra CHAT man mano che i messaggi arrivano.

Essendo il WebSocket una connessione bidirezionale, viene usata anche per l'invio del nuovo messaggio da parte dell'utente al server.

## Servlet e WebSocket
Il servlet e' usato per generare una pagina HTML dinamica, cioe' viene generata la pagina CHAT a seconda dell'utente che si collego (Maschio o Femmina).

Una volta che la pagina CHAT viene inviata dal server e quindi ricevuta dal client, viene eseguito il codice Javascript nella pagina che richiede la connessione con il server mediante un WebSocket.

N.B. in questa implementazione, non si e' usato un servlet nel senso stretto... ma di una pagina JSP che poi viene tradotta in un  servlet.
## Web Server e WebSocket
Quando il Web Server riceve la richiesta da parte del Client di connessione mediante WebSocket, il Web Server avvia un nuovo Thread in cui viene eseguito la logica di gestione del WebSocket (ChatWorker).

Il ChatWorker si occupa di gestire le varie fasi di vita del WebSocket: @onOpen, @onMessage, @onClose

Questa architettura implica che per ogni utente che si connette alla CHAT ROOM, viene generato un nuovo Thread con il relativo ChatWorker.

## ChatWorker e il Gestore di Messaggi
Ogni ChatWorker deve poter inviare il messaggio ricevuto dal proprio client a tutti gli altri clients tramite ognuno il proprio ChatWorker.

In altre parole i vari ChatWorker devono poter comunicare tra loro.

Questo avviene tramite il **Gestore di Messaggi** che si occupa di mantenere una lista dei vari ChatWorkers connessi e di richiedere l'invio di un messaggio a tutti quando un ChatWorker riceve il messaggio dal proprio utente.