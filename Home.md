# 📖 Wiki di JavArena Dungeons (Progetto Metodologie di Programmazione AA 2025/26)

Benvenuti nella documentazione architetturale di **JavArena Dungeons**. Questa Wiki illustra le scelte progettuali, i pattern utilizzati, le responsabilità delle classi e i meccanismi di estendibilità dell'applicazione, nel pieno rispetto dei principi di Object-Oriented Design e S.O.L.I.D. 

Tutto il codice sorgente è incapsulato nel package `it.unicam.cs.mpgc.rpg125667`.

---

## 🎮 1. Funzionalità Implementate
L'applicativo, nella sua versione di release, offre le seguenti meccaniche:
* **Creazione Eroe:** Inserimento del nome (con input validato per sicurezza) e "roll" procedurale (RNG) per le statistiche iniziali di attacco e difesa.
* **Persistenza e Hub:** Gestione di salvataggi multipli, con la possibilità di esaminare le statistiche degli eroi salvati e riprendere la partita dal menu principale.
* **Combattimento a Turni:** Sistema deterministico basato su RNG per il calcolo di danni, schivate (10% di base) e colpi critici (10%).
* **Progressione (Level-Up):** Sistema di esperienza in cui la vittoria garantisce cure, ripristino oggetti e aumento permanente delle statistiche base.
* **Gestione Oggetti:** Utilizzo tattico di pozioni curative che scalano in percentuale sui punti vita massimi dell'eroe.
* **Permadeath:** Se l'eroe viene sconfitto in battaglia, i suoi dati vengono eliminati permanentemente dal database.

---

## 🏛️ 2. Responsabilità Individuate (Architettura a Livelli)
Per garantire estendibilità e manutenibilità, l'applicazione non è monolitica, ma è strutturata secondo una rigorosa **Layered Architecture** (Architettura a Strati):

1. **Presentation Layer (View & Controller):** Le viste in `JavaFX FXML` e i relativi `Controller`. Hanno l'unica responsabilità di catturare l'input utente e aggiornare i componenti visivi.
2. **Service Layer (`GameService`):** Il "cervello" applicativo. Isola la UI dal database e orchestra la logica di coordinamento.
3. **Domain & Engine Layer (`model` e `engine`):** Le regole fisiche e matematiche del gioco. Completamente isolate e ignare dell'esistenza di JavaFX o di un database JSON.
4. **Persistence Layer (`repository`):** L'accesso ai dati fisici, gestito in modo asincrono.

Questa separazione garantisce il **Single Responsibility Principle (SRP)**: se in futuro si volesse passare da JavaFX a un'interfaccia Web o Mobile, i layer *Domain*, *Engine*, *Service* e *Persistence* rimarrebbero assolutamente intatti.

---

## 🧩 3. Classi, Interfacce e Responsabilità

### Package `model` (Dominio Puro)
* `Combatant` (Interface): Contratto che espone i metodi vitali per la battaglia. Permette il polimorfismo nel motore di scontro (DIP - Dependency Inversion Principle).
* `CharacterStats`: Incapsula la matematica della salute e dei potenziamenti (aumento statistiche e cure).
* `Player` e `Monster`: Le entità fisiche giocabili. L'incapsulamento è garantito forzando l'uso del metodo `takeDamage()`: i setter dei campi critici sono inaccessibili (`PRIVATE`) dall'esterno, proteggendo il modello da mutazioni non consentite.

### Package `engine` (Core Logico)
* `BattleEngine`: L'arbitro del gioco. Calcola l'RNG e decreta l'esito dei turni, ma *non* scala i danni direttamente: passa il danno grezzo al Dominio che applica in autonomia le proprie difese.
* `TurnResult` (Record): DTO (Data Transfer Object) immutabile restituito dall'engine, contenente messaggi testuali e flag (critico, schivata) per permettere alla UI di gestire coerentemente l'azione.
* `MonsterFactory`: Fabbrica procedurale. Implementa il concetto di **Fail-Fast**: legge un file JSON (`monsters.json`) all'avvio e, in caso di file mancante o corrotto, interrompe il boot dell'app impedendo comportamenti anomali o l'istanziazione di nemici buggati.

### Package `service` e `repository` (Orchestrazione e Dati)
* `GameService`: Inoltra le richieste dai Controller UI al livello dati, agendo come scudo per l'infrastruttura di persistenza.
* `IPlayerRepository` (Interface): Contratto standard per le operazioni CRUD.
* `JsonPlayerRepository`: Implementazione concreta della persistenza asincrona (vedi Sezione 4).

### Package `util`
* `SceneManager`: Cuore dell'infrastruttura UI. Implementa una **View Cache** (`Map<String, Parent>`) per evitare il caricamento ridondante dei file FXML ad ogni click, azzerando i memory leak di JavaFX. Gestisce inoltre la **Dependency Injection** iniettando il Service nei controller al momento della loro istanziazione tramite il `ControllerFactory`.
* `InjectableController` (Interface): Contratto per identificare i controller che necessitano del `GameService`.
* `GameConfig`: Classe centralizzata di configurazione che rimuove i "Magic Numbers" dal codice (bilanciamento danni, XP, percentuali RNG).

---

## 💾 4. Organizzazione dei Dati e Persistenza
Il salvataggio dei progressi dell'eroe avviene in locale su file JSON (tramite la libreria **Jackson**). Per prevenire corruzioni e garantire scalabilità, la persistenza è stata ingegnerizzata con tecniche avanzate:

1. **Letture ad alte prestazioni O(1):** I dati in memoria vivono in una `ConcurrentHashMap`, rendendo le letture (ricerca degli eroi salvati) e gli aggiornamenti in RAM praticamente istantanei.
2. **Nessun Blocco della UI (Asincronia):** Le scritture fisiche su disco vengono accodate e inviate a un `ExecutorService` a singolo thread. Il giocatore non subisce mai blocchi di frame-rate durante i salvataggi automatici in combattimento.
3. **Integrità dei Dati (Atomicità):** Il file di salvataggio originale non viene mai sovrascritto direttamente. Il nuovo JSON viene scritto in un file temporaneo (`.tmp`) e solo successivamente sostituito al file originale tramite una mossa atomica di sistema (`StandardCopyOption.ATOMIC_MOVE`).
4. **Graceful Shutdown:** Quando l'app viene chiusa (`App.stop()`), il repository esegue un `awaitTermination`, bloccando l'uscita per alcuni secondi per attendere lo svuotamento sicuro della coda di salvataggio prima di spegnere il processo Java.

---

## 🚀 5. Meccanismi di Estendibilità per Nuove Funzionalità
L'applicativo rispetta a pieno l'**Open/Closed Principle (OCP)**, permettendo modifiche senza toccare la struttura portante:
* **Aggiungere Nuovi Nemici:** Basta aggiungere blocchi al file testuale `monsters.json`. Nessuna classe Java necessita di essere ricompilata.
* **Nuovi Tipi di Combattenti:** Avendo implementato l'interfaccia `Combatant`, il `BattleEngine` può supportare agevolmente nuove implementazioni, come classi `Boss`, `Minion` o `NPC` alleati, senza dover riscrivere le logiche di scontro.
* **Cambio dell'Infrastruttura Database:** Se in futuro si volesse passare da un file JSON locale a un DB remoto (es. PostgreSQL o MongoDB), basterà creare una nuova classe `SqlPlayerRepository implements IPlayerRepository` e sostituirla in fase di boot all'interno di `App.java`. Nessun Service o Controller se ne accorgerà (Dependency Inversion).
* **Bilanciamento Dinamico:** Le meccaniche centrali (Cure percentuali, soglie di Critico, Curve di XP) sono tutte estraibili semplicemente modificando i valori concentrati in `GameConfig`.

---

## 🤖 6. Dichiarazione Dettagliata di Uso di Strumenti di AI
L'Intelligenza Artificiale (Gemini) è stata utilizzata come strumento didattico avanzato (Pair Programming / Mentoring simulato) durante lo sviluppo del progetto, al fine di elevare la qualità architetturale del codice.

Più nello specifico, l'AI è stata impiegata con successo per:

1. **Identificazione e Risoluzione di Vulnerabilità Architetturali:**
   * Sottoponendo all'AI il codice dei miei Controller originali, ho richiesto una "Code Review". L'AI mi ha illustrato l'anti-pattern *Service Locator* e mi ha guidato nella trasformazione dell'architettura verso la **Dependency Injection** (implementata elegantemente in `SceneManager` tramite la direttiva `setControllerFactory` nativa di JavaFX).
2. **Ingegnerizzazione della Persistenza e Concorrenza:**
   * L'AI mi ha aiutato a comprendere i rischi di *Race Condition* sui file I/O se si inviano troppi task contemporanei e i pericoli legati alla chiusura forzata dell'applicazione durante la scrittura.
   * *Risultato Appreso:* Implementazione autonoma del `SingleThreadExecutor` e della complessa semantica di spegnimento sicuro (`awaitTermination`) in `JsonPlayerRepository`.
3. **Refactoring di Dominio e "Clean Code":**
   * Attraverso il dialogo con il modello, ho esplorato il concetto di "Anemic Domain Model". Questo mi ha portato a proteggere attivamente l'incapsulamento del mio Dominio, isolando il calcolo dei danni difensivi in `takeDamage()` del modello ed eliminandolo logicamente dall'Engine, rendendo quest'ultimo un semplice arbitro.
4. **Ottimizzazione Prestazionale:**
   * Ho utilizzato l'AI per comprendere la natura dei *Memory Leak* in interfacce grafiche come JavaFX, ricevendo suggerimenti concettuali su come implementare una `Map<String, Parent>` (View Cache) per bloccare le inutili e costose re-istanze del parsing FXML.
5. **Standardizzazione della Documentazione:**
   * Supporto finale per apprendere la corretta sintassi descrittiva e formale richiesta dallo standard accademico per i commenti JavaDoc.

**Conclusione:** L'Intelligenza Artificiale non è mai stata interrogata con prompt del tipo "Scrivimi il gioco". È stata bensì utilizzata come revisore critico, ponendomi sfide strutturali, evidenziando debolezze nei miei paradigmi Object-Oriented e guidandomi nell'apprendimento delle pratiche necessarie per la scrittura di software solido e mantenibile. Tutto l'apprendimento e il codice suggerito è stato da me rielaborato, adattato alle specifiche della consegna universitaria e integrato organicamente.