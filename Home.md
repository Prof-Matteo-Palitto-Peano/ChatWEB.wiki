# Schema di funzinamento
![image](https://user-images.githubusercontent.com/56297329/71602129-01c41c00-2b57-11ea-9dc4-e82ee189dab9.png)

1. Client si collega a server usando `<indirizzo IP>:8080/ChatWeb`

2. Server risponde inviando la WELCOME PAGE sotto forma di file `index.html`

3. Client riceve `index.html` e lo visualizza (**Login Page**)

4. Utente inserisce Nome e clicca sulla figura (**LUI o LEI**) che lo ridirige alla pagina `ChatClient.jsp`

5. Client richiede al server l'invio (GET) della pagina `ChatClient.jsp` inviando come paramatri della richiesta il NOME e il SESSO dell'utente

6. Il server riceve la richiesta per la nuova pagina insieme ai parametri, esegue il codice JSP e restituisce al client la pagina HTML risultante.

7. Il Client riceve la nuova pagina (La pagina di Chat) e la visualizza all'utente

8. Il codice **Javascript** all'interno della pagina viene eseguito dal client che richiede la connessione al **WebSocket** al server tramite la richiesta `ws://<indirizzo IP>/WebChat/WebSocket`

9. Il server avvia il **gestoreMessaggi** 

10. Il server riceve la richiesta di una connessione al **WebSocket** e di conseguenza avvia un THREAD che esegue il codice `ChatWorker.java` che si registra con il **gestoreMessaggi** e accetta la connessione con il client

11. Il **gestoreMessaggi** aggiunge il **ChatWorker** insieme ai dati utente nella lista degli utenti connessi e invia la lista degli utenti aggiornata a tutti i client connessi

12. Il **client** una volta connesso il **WebSocket** al server invia un messaggio per indicare a tutti gli altri utenti (anche se in questo caso non ci sono altri utenti essendo il primo) che un nuovo utente si e' connesso inviando i suoi dati

13. il corrispondente **ChatWorker** nel server riceve il messaggio e lo inoltra al **gestoreMessaggi**

14. Il **gestoreMessaggi** richiede ad ogni **ChatWorker** di inviare il messaggio ricevuto

15. ogni **client** connesso riceve la lista aggiornata degli utenti connessi e il messaggio che un nuovo utente (e i suoi dati) si e' connesso e lo mostra nella finestra della Chat.

Questo processo si ripete per la connessione di ogni altro client che si connette al server tranne che il punto 9. visto che il gestoreMessaggi essendo un ogetto STATIC viene condiviso tra tutti i ChatWorker del server.

N.B. Ogni **client** che si connette causa il server di generare un nuovo THREAD con l'avvia del condice nella classe **ChatWorker**