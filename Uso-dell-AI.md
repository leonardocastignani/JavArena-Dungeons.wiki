# 🤖 Uso dell'AI

Questa pagina contiene una dichiarazione dettagliata e trasparente di come gli strumenti di Intelligenza Artificiale sono stati utilizzati durante lo sviluppo di **JavArena Dungeons**.

---

## Strumenti utilizzati

**Gemini** (Google), usato con il ruolo simulato di *"Senior Developer / Code Reviewer"* durante la fase di refactoring principale del progetto.

**Claude Code** (Anthropic), usato in una fase successiva di consolidamento pre-riconsegna, per un ulteriore refactoring mirato (`RewardCalculator`), la revisione sistematica dei JavaDoc su tutte le classi, la correzione di un piccolo bug residuo e - dopo aver ricevuto via email dai Professori Fornari e Rossi la revisione sulla versione precedente del progetto - per l'intera correzione delle criticità emerse: continuità di partita, condizione di vittoria, migrazione della persistenza a H2/JPA-Hibernate ed estendibilità delle regole di fine battaglia.

In entrambi i casi l'AI non è stata usata per generare il progetto da zero. È stata usata come strumento di apprendimento, revisione e refactoring assistito, sempre con comprensione attiva da parte del developer prima di integrare qualsiasi suggerimento o modifica.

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

### 8. Estrazione di `RewardCalculator` e consolidamento pre-riconsegna (Claude Code)

**Problema:** dopo la seconda consegna, `BattleEngine` continuava a contenere direttamente la logica di calcolo delle ricompense di fine battaglia (XP e messaggistica di level-up) all'interno del metodo `grantRewards()`, una rigidità residua rispetto alla piena aderenza a SRP/OCP.

**Intervento AI:** analisi del codice esistente e proposta di estrarre questa responsabilità in una nuova interfaccia `RewardCalculator`, simmetrica a `MonsterGenerator` già presente nel progetto, con un'implementazione di default (`DefaultRewardCalculator`) iniettata nel costruttore di `BattleEngine`. Suggerimento di rivedere sistematicamente tutti i JavaDoc del progetto per verificarne accuratezza e completezza rispetto allo stato attuale del codice, e di correggere un piccolo bug individuato in `App.main()` (gli argomenti da riga di comando non venivano inoltrati al runtime JavaFX tramite `launch(args)`).

**Risultato personale:** valutata e approvata la proposta di design (scegliendo esplicitamente la versione con interfaccia invece di una classe concreta, per coerenza con lo Strategy Pattern già adottato altrove nel progetto). Rivisti i JavaDoc aggiornati su ogni classe prima di integrarli, verificata la compilazione del progetto dopo ogni modifica, e gestita autonomamente l'intera integrazione tramite feature branch, pull request e merge su GitHub, secondo lo stesso workflow già in uso nel resto dello sviluppo.

---

### 9. Continuità di partita dopo una vittoria

**Problema:** dopo aver vinto uno scontro, l'unico modo per continuare a giocare era tornare al menu, salvare e ricaricare l'eroe da `LoadGameController`. Il Prof. Fornari ha segnalato che questo suggeriva un errore di responsabilità: la gestione dello stato di avanzamento non doveva dipendere dal meccanismo di persistenza.

**Intervento AI:** analisi di `ArenaController` e identificazione del punto preciso: il `Player` aggiornato esisteva già in memoria (`engine.getPlayer()`), ma non veniva mai riutilizzato direttamente per iniziare una nuova battaglia. Proposta di un pulsante "Prossima Battaglia" che richiama `initData()` passando l'istanza di `Player` già in memoria, lasciando il salvataggio come azione indipendente e facoltativa. Individuato e corretto in questo contesto anche un bug cosmetico latente: lo stile "vittoria" applicato ai label non veniva mai rimosso, invisibile finché si tornava sempre al menu (e quindi la scena veniva ricreata), ma evidente una volta introdotta la scena cache-friendly di `SceneManager`.

**Risultato personale:** approvato il design dopo pianificazione dettagliata (modalità Plan). Deciso autonomamente, dopo un primo test, di nascondere "Salva Partita"/"Prossima Battaglia" durante il combattimento attivo per limiti di spazio nella finestra, lasciando invece sempre visibile "Torna alla Home".

---

### 10. Condizione di vittoria di partita

**Problema:** `GameConfig.VICTORY_LEVEL` era definita ma non controllata da nessuna parte: non esisteva una vera condizione di fine gioco, altro punto segnalato da Fornari come regola di progressione non esplicitata.

**Intervento AI:** proposta di un metodo dedicato `Player.hasWonGame()` che incapsula la regola, e di una schermata di vittoria (`GameWonController`/`game-won.fxml`) analoga a `GameOverController`, raggiunta da `ArenaController` quando la condizione si verifica per la prima volta.

**Risultato personale:** discussa e affinata la regola in tre iterazioni successive: soglia di livello (5, poi 10, poi di nuovo 5, dopo aver verificato empiricamente la difficoltà di progressione), comportamento (da "fine partita" a "traguardo una tantum, eroe riutilizzabile"), e condizione esatta di attivazione (raggiungimento del livello massimo con barra XP piena, non il semplice ingresso nel livello). Verificato l'intero flusso in gioco fino al trigger reale.

---

### 11. Migrazione della persistenza a H2/JPA-Hibernate

**Problema:** la critica di valutazione più pesante, del Prof. Rossi: la persistenza su JSON con cache `ConcurrentHashMap` funzionava correttamente ma non offriva una garanzia strutturale di coerenza tra dato persistito e oggetto in memoria - solo una disciplina applicativa.

**Intervento AI:** pianificazione dettagliata (modalità Plan) della migrazione a un database H2 embedded gestito da JPA/Hibernate, con implementazione di `HibernatePlayerRepository` priva di cache manuale e di executor asincrono (scelta motivata: la garanzia di coerenza nasce proprio dall'eliminare lo stato duplicato), annotazione dell'entità `Player`/`CharacterStats` (`@Entity`, `@Id`, `@Embedded`), rimozione di `JsonPlayerRepository` e del relativo file di salvataggio. Diagnosticati e risolti anche una serie di problemi emersi durante il testing manuale: un mismatch di versione H2 nel log dovuto a un file creato da una versione precedente della dipendenza (risolto rigenerando il database), l'impossibilità di ispezionare il database con DBeaver per un driver H2 obsoleto nel client (chiarito come problema del tool esterno, non del progetto, con soluzione alternativa via H2 Console), e un `logback.xml` collocato per errore in un percorso del classpath da cui Logback non lo carica mai - causa reale della verbosità eccessiva dei log, non il livello configurato (che era già corretto).

**Risultato personale:** verificato end-to-end il comportamento transazionale (INSERT/UPDATE/DELETE) su più sessioni di gioco reali, incrociando i log con i calcoli attesi di XP/livello. Deciso di includere nel repository un database H2 già pre-popolato con due eroi di esempio (uno a metà progressione, uno che ha già raggiunto la vittoria), per rendere il progetto immediatamente esplorabile in sede d'esame.

---

### 12. Estrazione di `BattleOutcomeHandler` per l'estendibilità delle regole di fine battaglia

**Problema:** ultima criticità di Fornari rimasta aperta dopo le correzioni precedenti: l'estendibilità del progetto, in particolare l'osservazione che nuove fasi/regole di gioco dovrebbero richiedere solo nuove classi, non la modifica di classi centrali. Nel codice, `ArenaController.endBattle()` decideva contemporaneamente, in un unico metodo, sconfitta, vittoria di partita e prosecuzione.

**Intervento AI:** analisi del metodo e proposta di uno Strategy Pattern (`BattleOutcomeHandler`, package `engine.outcome`) con una catena di implementazioni valutate in ordine, disaccoppiata dalla UI tramite l'interfaccia `BattleOutcomeView` (implementata da `ArenaController`), per mantenere il package `engine` privo di dipendenze da JavaFX - coerentemente con `MonsterGenerator` e `RewardCalculator` già presenti.

**Risultato personale:** approvato il design e testato in gioco su più esiti (vittoria normale con level-up, salvataggio manuale, vittoria di partita). Durante il test è emerso un bug indipendente e preesistente: la schermata di creazione personaggio, cachata da `SceneManager`, manteneva nome e statistiche dell'eroe creato in precedenza al rientro sulla stessa schermata. Diagnosticato come mancanza dello stesso pattern di reset già usato per `LoadGameController.refreshData()`, e corretto allo stesso modo (`CharacterCreationController.resetForm()`, richiamato da `MainMenuController`).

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

Tutto il codice prodotto a seguito dei suggerimenti AI (sia di Gemini che di Claude Code) è stato:
1. **Letto e compreso** prima dell'integrazione
2. **Adattato** alle specifiche del progetto (nomi, package, logica)
3. **Testato/verificato** (compilazione e funzionamento manuale) prima del commit
4. **Modificato** dove necessario (es. aggiunta di `Random rng` nell'interfaccia `CombatAction` per supportare il testing deterministico, non suggerita dall'AI)

In entrambi i casi l'AI ha funzionato come un libro di testo interattivo e come supporto al refactoring, non come un generatore di codice autonomo: ogni decisione di design (quali astrazioni introdurre, quali file toccare, quando fare commit/merge) è rimasta del developer.