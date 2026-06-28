# 🤖 Uso dell'AI

Questa pagina contiene una dichiarazione dettagliata e trasparente di come gli strumenti di Intelligenza Artificiale sono stati utilizzati durante lo sviluppo di **JavArena Dungeons**.

---

## Strumento utilizzato

**Gemini** (Google), usato con il ruolo simulato di *"Senior Developer / Code Reviewer"*.

L'AI non è stata usata per generare il progetto da zero. È stata usata come strumento di apprendimento e revisione, sempre con comprensione attiva da parte del developer prima di integrare qualsiasi suggerimento.

---

## Attività in cui l'AI ha supportato lo sviluppo

### 1. Comprensione dell'architettura MVC e del Service Layer

**Problema:** nella prima versione del progetto, i Controller JavaFX accedevano direttamente al Repository, creando un accoppiamento forte tra UI e persistenza.

**Intervento AI:** spiegazione della differenza tra Controller che conosce il Repository (accoppiamento) e Controller che conosce solo un Service (disaccoppiamento). Illustrazione del ruolo del Service Layer come "orchestratore" tra UI e persistenza.

**Risultato personale:** introdotto `GameService` come unico punto di accesso ai dati per i controller. Compreso e applicato autonomamente il pattern in tutti e cinque i controller.

---

### 2. Dependency Injection nei Controller JavaFX

**Problema:** come passare `GameService` ai Controller senza usare un Singleton o variabili statiche.

**Intervento AI:** suggerimento di usare la `ControllerFactory` di `FXMLLoader` per iniettare dipendenze nei controller al momento del caricamento della scena.

**Risultato personale:** implementato `InjectableController` come interfaccia marker e `SceneManager` con la ControllerFactory personalizzata. Il meccanismo è stato studiato, adattato al contesto del progetto (con cache delle scene) e testato manualmente su tutti i controller.

---

### 3. Problemi di concorrenza e thread-safety

**Problema:** la scrittura su file JSON poteva causare Race Condition se il thread UI e il thread di salvataggio accedevano contemporaneamente ai dati.

**Intervento AI:** spiegazione delle problematiche di concorrenza in JavaFX (Application Thread vs background thread). Suggerimento di usare `ConcurrentHashMap` per la cache e un `ExecutorService` per serializzare le scritture su disco. Indicazione del pattern di scrittura atomica con file `.tmp` e `ATOMIC_MOVE`.

**Risultato personale:** implementato l'intero layer di `JsonPlayerRepository` con la struttura suggerita. Compreso il funzionamento di `ConcurrentHashMap` (partizionamento interno, operazioni atomiche), `Executors.newSingleThreadExecutor()` (serializzazione dei task), `awaitTermination` (graceful shutdown), e `StandardCopyOption.ATOMIC_MOVE` (integrità del file).

---

### 4. Strategy Pattern per le azioni di combattimento

**Problema:** nella versione precedente, `BattleEngine` conteneva direttamente la logica di attacco, critico, schivata e cura. Aggiungere nuove azioni richiedeva modificare la classe.

**Intervento AI:** illustrazione del Strategy Pattern applicato al combattimento: un'interfaccia `CombatAction` con metodo `execute`, implementata da `BasicAttackAction` e `HealAction`. Il motore delegherebbe l'esecuzione all'azione senza conoscerne i dettagli.

**Risultato personale:** progettato e implementato il pattern seguendo la struttura suggerita. Aggiunti i parametri `Random rng` nell'interfaccia per mantenere la testabilità deterministica. Rimosso dalla vecchia `BattleEngine` il codice di attacco e cura, trasformandola in un arbitro neutrale.

---

### 5. Separazione `MonsterLoader` / `MonsterGenerator`

**Problema:** la vecchia `MonsterFactory` mescolava caricamento dei dati, selezione casuale e scaling delle statistiche (violazione SRP).

**Intervento AI:** suggerimento di separare le responsabilità: una classe dedicata al solo caricamento I/O (`MonsterLoader`) e un'interfaccia per la generazione (`MonsterGenerator`) con implementazioni diverse.

**Risultato personale:** creata la struttura `engine/generator/` con `MonsterGenerator` (interfaccia), `RandomMonsterGenerator` (implementazione) e `MonsterTemplate` (DTO). Aggiunto l'uso di Stream API (`filter`, `sorted`, `limit`) per la logica di selezione a "sliding window" per livello, che rappresenta anche l'utilizzo significativo richiesto delle Stream API.

---

### 6. View Caching in SceneManager

**Problema:** ogni cambio di scena ricaricava il file FXML dal disco, causando overhead e potenziali memory leak.

**Intervento AI:** spiegazione del concetto di View Cache: mantenere i nodi radice già parsati in una `Map` e riutilizzarli. Illustrazione del lifecycle di JavaFX Scene/Stage.

**Risultato personale:** implementato `SceneManager` con doppia cache (radice + controller) e logica di creazione condizionale della `Scene` (`stage.getScene() == null`). Aggiunta la chiamata a `refreshData()` per i controller che necessitano di aggiornamento dati alla rivisitazione (come `LoadGameController`).

---

### 7. Supporto alla documentazione JavaDoc

**Problema:** incertezza sul livello di dettaglio e sulla sintassi corretta dei commenti JavaDoc in contesto accademico.

**Intervento AI:** esempi di commenti JavaDoc ben strutturati per costruttori, metodi con parametri, metodi che restituiscono valori, interfacce.

**Risultato personale:** scritti autonomamente tutti i commenti JavaDoc per ogni classe e metodo pubblico del progetto, usando gli esempi come riferimento stilistico ma adattando il contenuto al contesto specifico di ogni classe.

---

## Codice direttamente scritto senza supporto AI

- Tutta la struttura del dominio (`model/`): `Combatant`, `CharacterStats`, `Player`, `Monster`
- La logica di progressione del giocatore (`gainXp`, `levelUp`, `usePotion`)
- Tutto il layer FXML e CSS (viste e stile)
- La logica di validazione del nome eroe in `CharacterCreationController`
- Il meccanismo di rolling dei dadi per le statistiche iniziali
- Il bilanciamento del gioco (`GameConfig`, `monsters.json`)
- Il sistema di salvataggio manuale con data e pulsante dedicato

---

## Dichiarazione di integrità

Tutto il codice prodotto a seguito dei suggerimenti AI è stato:
1. **Letto e compreso** prima dell'integrazione
2. **Adattato** alle specifiche del progetto (nomi, package, logica)
3. **Testato manualmente** per verificarne il corretto funzionamento
4. **Modificato** dove necessario (es. aggiunta di `Random rng` nell'interfaccia `CombatAction` per supportare il testing deterministico, non suggerita dall'AI)

L'AI ha funzionato come un libro di testo interattivo, non come un generatore di codice.