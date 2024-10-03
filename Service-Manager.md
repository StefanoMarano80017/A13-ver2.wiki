Introduzione a **ServiceManager**
ServiceManager è una componente fondamentale del nostro progetto, progettato per semplificare e ottimizzare la gestione delle chiamate ai servizi REST in un'applicazione Java Spring. Questo strumento permette di aggregare e orchestrare richieste verso vari endpoint, facilitando l'integrazione e la comunicazione tra diversi microservizi.

Caratteristiche Principali
* Gestione Unificata dei Servizi: ServiceManager offre un'interfaccia comune per l'accesso a diversi servizi, riducendo la complessità del codice e migliorando la manutenzione.
Utilizzo di RestTemplate: Sfrutta RestTemplate per eseguire operazioni HTTP, garantendo efficienza e coerenza nelle comunicazioni di rete.
* Supporto per Metodi Generici: Permette la creazione di metodi generici per gestire vari tipi di richieste e risposte, inclusi payload complessi e headers personalizzati.
* Integrazione con Componenti di Pagina: Si integra perfettamente con i componenti dell'interfaccia utente, assicurando che i dati siano gestiti in modo efficace e che l'esperienza dell'utente sia fluida.
Obiettivi

L'obiettivo principale di ServiceManager è migliorare la scalabilità e la flessibilità dell'architettura dell'applicazione, rendendo più facile l'aggiunta e la modifica dei servizi. Con il suo design modulare, gli sviluppatori possono concentrarsi sulla logica di business senza doversi preoccupare delle complessità della gestione delle chiamate ai servizi.

## Class Diagram: Interfaces

![CD_Interface](https://github.com/user-attachments/assets/df0e844e-8126-43b7-91fd-7d012ec61ea5)

1. **BaseService:** è un'implementazione astratta che funge da base per i servizi che comunicano con API REST. Essa fornisce un'infrastruttura comune per le operazioni sui servizi e la gestione delle chiamate HTTP.
Ruolo e Funzionamento: Offre la possibilità di registrare le azioni disponibili per il servizio tramite il metodo _registerAction()_. Per gestire le richieste, implementa il metodo _handleRequest()_, che verifica l'esistenza dell'azione richiesta ed esegue la relativa operazione. Comprende metodi per effettuare chiamate HTTP di tipo GET, POST, PUT e DELETE (chiamate REST), occupandosi sia della costruzione degli URI che dell'elaborazione delle risposte. Inoltre, gestisce le eccezioni che possono sorgere durante le chiamate REST, fornendo messaggi di errore chiari e comprensibili.


2. **ServiceActionDefinition:** rappresenta un'azione che può essere eseguita da un servizio. Essa incapsula una funzione e le specifiche sui parametri da utilizzare. Include una funzione di tipo _Function<Object[], Object>_, che definisce l'azione da eseguire. Implementa un metodo execute() che valida i parametri forniti e li esegue, sollevando eccezioni nel caso in cui i parametri non siano conformi ai tipi attesi.

3. **ServiceInterface:** è un interfaccia che  deve essere implementata da tutti i servizi nel sistema. Essa fornisce un contratto per la gestione delle richieste. Definisce un metodo handleRequest() per gestire le richieste, accettando il nome dell'azione e i parametri necessari.

4. **ServiceManager:** funge da gestore centrale per i servizi, consentendo la registrazione e la gestione delle istanze di servizi che implementano ServiceInterface. Gestisce la registrazione dei servizi tramite il metodo registerService(), che consente di registrare i servizi in modo dinamico. Per la gestione delle richieste, implementa il metodo handleRequest(), il quale verifica l'esistenza del servizio richiesto e instrada la richiesta all'azione appropriata, occupandosi della gestione delle eccezioni e registrando le operazioni tramite un logger.

5. **ServiceManagerLogger** si occupa della registrazione delle attività del ServiceManager, fornendo un sistema di logging per il monitoraggio delle operazioni. Include metodi per loggare la creazione dei servizi, la gestione delle richieste e la registrazione di errori, utilizzando SLF4J per la gestione dei log.

6. **T1Service:** estende BaseService e rappresenta un servizio specifico che interagisce con un API per la gestione di classi di test. Gestisce la registrazione delle azioni, come getClasses e getClassUnderTest, associando ciascuna a una funzione specifica per ottenere, rispettivamente, un elenco di classi e una classe particolare.

7. **T4Service:**  estende BaseService e gestisce interazioni con un'API per la creazione e gestione di giochi e turni. Gestisce la registrazione delle azioni, come getLevels, CreateGame, EndGame, ecc., per la creazione e la gestione di giochi e turni, utilizzando chiamate REST per inviare e ricevere dati.

8. **T7Service:**  estende BaseService e interagisce con un'API per compilare codice e analizzare la copertura del codice. Implementa l'azione CompileCoverage, che invia una richiesta POST al server contenente i dettagli del codice da compilare e analizzare.

9. **T23Service:** estende BaseService e gestisce l'autenticazione degli utenti e l'accesso agli utenti registrati.


