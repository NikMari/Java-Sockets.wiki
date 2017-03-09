COMPITO
Il programma ha la funzione di creare una connessione tra un server e un client 
attraverso l'uso del Socket e di aprire una GroupChat tra diversi utenti connessi,
gestendone l'invito, la creazione della GroupChat e l'uscita.

DESCRIZIONE
Il linguaggio di programmazione utilizzato è Java attraverso l'uso del programma
NetBeans. Il lavoro ha avuto inizio con la creazione dei progetti "Java-Socket-Client"
e "Java-Socket-Server" con le rispettive classi:
- "ClientTesto.java" è la classe che serve per connettersi ad un Server usando i Socket
ed inviare il testo ricevuto dalla linea di comando. Utilizza una "thread" per l'ascolto
dei messaggi provenienti dal Server. 
- "listener.java" è una classe "runnable" che serve ad agire quando il Client riceve testo
dal Server e lo scrive sul terminale. Nel caso in cui riceva "Bye" chiude il socket e termina
il Client.
-"ServerTestoMultiThreaded.java" gestisce il Server che attende richieste di connessioni da 
Client  li gestisce in modo contemporaneo generando un socket "worker" per ogni connessione. 
Sono situati gli Array delle GroupChat create e degli utenti (worker) connessi. 
-"SocketWorker.java" ha il compito di gestire la connessione al socket da parte di un Client e 
le GroupChat attraverso l'uso di comandi impostati nel codice.

Per avviare Client e Server bisogna aprire due o più finestre cmd e scrivere i sguenti comandi:
-SERVER
  *cd Document\NetBeansProjects\Java-Sockets-Server\src
  *java ServerTestoMultiThreaded 1234
-CLIENT
  *cd Documents\NetBeansProjects\Java-Socket-Client\src
  *java ClientTesto localhost 1234

Nel Client vi sarà richiesto l'inserimento nel nickname e in seguito compariranno i comandi che si
possono usare per gestire una GroupChat (\listautenti, \listagroupchat, \creagroupchat, \invitautente,
\escigroupchat).