Il principale obiettivo di **GameController** è quello di gestire il ciclo di vita di una partita in modo fluido e coerente, garantendo un'esperienza di gioco bilanciata e coinvolgente per gli utenti. Il design modulare e integrabile del controller permette di estendere facilmente la logica a nuovi giochi, migliorando la flessibilità dell'architettura di gioco.






## Class Diagram:Game

![Game](https://github.com/user-attachments/assets/71176e5c-bbfc-4202-8f17-0a49f2252693)

1.  **GameController** è un controller REST che gestisce tutte le interazioni legate alla logica di gioco e all'editor. Essa espone vari endpoint 
    per gestire le partite attive e le relative operazioni.Mantiene una mappa dei giochi attivi, identificati dall'ID del giocatore. Utilizza 
    un'istanza di ServiceManager per effettuare chiamate ai servizi e ottenere i dati necessari per la logica di gioco. 
    Tra le varie API disponibili:

     •  _StartGame_: Avvia una nuova partita se non ne esiste già una.

     •  _GetGame_  : Restituisce i giochi attivi.

     •  _Runner_   : Gestisce l'esecuzione di un turno, raccoglie i punteggi dell'utente e del robot, calcola la copertura del codice e aggiorna 
                     lo stato della partita.

2.  **GameLogic** è una classe astratta che definisce la struttura per la logica del gioco. Essa gestisce gli aspetti comuni delle varie logiche 
    di gioco, come la creazione e la terminazione di giochi, round e turni. Include informazioni sul giocatore, sulla classe da testare 
    (ClasseUT), sul tipo di robot e sulla difficoltà. Definisce metodi che devono essere implementati nelle classi derivate, come _playTurn()_, 
    _isGameEnd()_ e _GetScore()_. Inoltre, offre implementazioni comuni per la creazione di giochi, turni e round, utilizzando ServiceManager per 
    interagire con i servizi.


3. **TurnBasedGameLogic** estende GameLogic e implementa la logica di gioco specifica per i giochi basati su turni. Essa gestisce l'esecuzione 
   dei turni e la transizione tra gli stati del gioco.Conserva lo stato attuale del gioco e il numero di turni giocati. 
   Implementa i seguenti metodi:

   •  _playTurn()_ : Gestisce l'azione di un turno, creando un nuovo turno, aggiornando i punteggi e verificando se il gioco è terminato.
   
   • _isGameEnd()_: Controlla se il gioco è finito esaminando lo stato corrente.

   • _GetScore(coverege)_ : Calcola il punteggio in base alla copertura del codice e al numero di turni giocati, applicando una penalità per 
     ogni turno aggiuntivo.

## Caso d'Uso: Creazione di una Nuova Modalità di Gioco

Il sistema utilizza una classe astratta, GameLogic, come base per la gestione della logica di gioco. Per creare una nuova modalità di gioco, è necessario derivare una nuova classe da GameLogic e implementare i tre metodi astratti: playTurn(), isGameEnd(), e GetScore() e il metodo CreateGame().

1. **Creare una Nuova Classe che Estende GameLogic**
Il primo passo è creare una nuova classe che estenda GameLogic. Questa classe rappresenterà la nuova modalità di gioco

2. **Implementare il Metodo playTurn()**
Il metodo playTurn() è responsabile della logica che si verifica ogni volta che viene giocato un turno. Può includere la creazione di nuovi turni, la raccolta di punteggi, e la transizione tra gli stati del gioco.

3. **Implementare il Metodo isGameEnd()**
Il metodo isGameEnd() deve restituire un valore booleano che indica se il gioco è terminato. Questo viene determinato in base alla logica della modalità di gioco.

4. **Implementare il Metodo GetScore()**
Il metodo GetScore() calcola il punteggio dell'utente in base a una metrica specifica (es. copertura del codice, prestazioni del robot, ecc.). Questo punteggio è spesso influenzato dal numero di round giocati o dalla performance nel turno.

5. **Integrare la Nuova Modalità nel Sistema**
Dopo aver creato la nuova modalità di gioco, è necessario integrarla nel sistema. Puoi farlo registrando la nuova modalità all'interno di GameController o altre parti del sistema che gestiscono i tipi di gioco.

## Sequence Diagram:CreateGame
Questo diagramma descrive il processo attraverso cui un utente autenticato avvia una nuova partita. Dopo aver selezionato i parametri di gioco (classe e robot), il sistema invia le informazioni al backend, che crea la partita e ne memorizza i dettagli. Successivamente, viene restituito all'utente l'ID della partita appena creata.

![sd_createGame](https://github.com/user-attachments/assets/2e2faabf-043f-4f16-815d-172a5015d723)

