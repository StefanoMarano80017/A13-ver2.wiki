**PageBuilder** è uno strumento innovativo progettato per semplificare la creazione e la gestione delle pagine web in un'applicazione Java Spring. Questa componente funge da ponte tra i vari componenti dell'interfaccia utente e i servizi backend, permettendo una costruzione dinamica e modulare delle pagine. Grazie alla sua architettura flessibile, PageBuilder consente agli sviluppatori di progettare esperienze utente interattive e reattive in modo efficiente.

## Caratteristiche Principali
* Struttura Dinamica delle Pagine: PageBuilder consente di assemblare pagine web in modo dinamico, permettendo l'aggiunta e la rimozione di componenti in base alle necessità dell'applicazione.
* Integrazione con Componenti: Supporta l'integrazione di diversi componenti, sia per la visualizzazione dei dati che per la logica di business, facilitando l'organizzazione del codice.
* Utilizzo di Thymeleaf: Sfrutta il motore di template Thymeleaf per generare HTML in modo efficiente, garantendo che le pagine siano ottimizzate per l'interazione con i dati provenienti dai servizi.
* Gestione dei Prerequisiti: Permette di definire prerequisiti per le pagine, assicurando che tutte le condizioni necessarie siano soddisfatte prima di caricare il contenuto, migliorando così l'esperienza dell'utente.
Obiettivi

L'obiettivo principale di PageBuilder è fornire un framework robusto e scalabile per la costruzione di pagine web, riducendo il tempo di sviluppo e aumentando la riutilizzabilità dei componenti. Con la sua capacità di gestire dinamicamente contenuti e servizi, PageBuilder si propone di migliorare l'efficienza e la qualità delle applicazioni web.


## Class Diagram:Components

![cd_comp](https://github.com/user-attachments/assets/3d281d10-040e-41a8-89bb-35c7221f2ffb)

1.    **PageBuilder** è il fulcro del sistema di costruzione dinamica delle pagine .È stato progettato per combinare logic componets e object 
       componets,consentendo un'elevata flessibilità e modularità.E'responsabile della gestione e del rendering delle pagine,
       orchestrando l'esecuzione di vari componenti e gestendo eventuali errori che possono sorgere durante il processo.

2.   **GenericObjectComponent** funge da classe base per la gestione degli oggetti destinati al modello della pagina.
       Inserimento dati nel modello ,sfruttando una mappa chiamata Model per contenere oggetti associati a chiavi 
       specifiche. Questi oggetti possono poi essere passati al template per il rendering della pagina Consente l'estensione da parte di 
       componenti oggettuali specifici, come il ServiceObjectComponent, per implementare logiche più complesse.

3.    **ServiceObjectComponent** estende il GenericObjectComponent ed è specializzato nel recupero di dati da servizi esterni.Il recupero 
        dinamico dei dati avviene tramite il ServiceManager, che effettua richieste verso servizi esterni per ottenere le informazioni necessarie 
        al modello.Questi dati vengono poi inseriti nel modello utilizzando una chiave specifica, permettendo una corretta visualizzazione delle 
        informazioni nella pagina

4.   **GenericLogicComponent**  è una classe astratta che stabilisce la struttura per i componenti logici nel sistema.
        Pertanto,presenta: 
          * executeLogic(): Esegue la logica del componente. Restituisce true se l'esecuzione è andata a buon fine, altrimenti restituisce false.
          * getErrorCode(): Restituisce un codice di errore in caso di problemi nella logica, come l'autenticazione fallita o dati mancanti.

5.   **AuthComponent** è un'estensione di ServiceLogicComponent e si occupa della logica di autenticazione degli utenti.
      Per verificare l'autenticazione, utilizza il ServiceManager inviando una richiesta al servizio per controllare se l'utente dispone delle 
      autorizzazioni necessarie. In caso di autenticazione fallita, il componente restituisce un codice di errore specifico (come Auth_error), 
      che può essere utilizzato per reindirizzare l'utente a una pagina di login.

# Caso di Studio: Gestione degli errori page component logic
Per la gestione degli errori, è implementato un sistema centralizzato basato su una mappa che collega i codici di errore a pagine di destinazione specifiche. Questo permette una gestione unificata degli errori, come quelli relativi all'autenticazione o alla mancanza di dati.
La gestione degli errori nel sistema è implementata attraverso la funzione setStandardErrorPage(), la quale stabilisce il comportamento predefinito in caso di errori.

**// Qui setto il comportamento standard agli errori**  
```
private void setStandardErrorPage() {
    errorPageMap.put("Auth_error", "redirect:/login");
    errorPageMap.put("default", "redirect:/error");
}
```
