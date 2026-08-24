# 🏗️ Architettura e Design

## Pattern architetturale: MVC

Il progetto adotta il pattern **Model-View-Controller (MVC)** in modo rigoroso, separando le responsabilità in tre livelli distinti e comunicanti solo attraverso interfacce definite.

```
┌─────────────────────────────────────────────────────────┐
│                        VIEW                             │
│         FXML + CSS (arena, main-menu, load-game…)       │
└────────────────────────┬────────────────────────────────┘
                         │ Binding FXML
┌────────────────────────▼────────────────────────────────┐
│                     CONTROLLER                          │
│  ArenaController · CharacterCreationController          │
│  LoadGameController · MainMenuController · GameOver…    │
└────────────────────────┬────────────────────────────────┘
                         │ chiama metodi
┌────────────────────────▼────────────────────────────────┐
│                   SERVICE LAYER                         │
│                    GameService                          │
└────────────────────────┬────────────────────────────────┘
                         │ chiama metodi
┌────────────────────────▼────────────────────────────────┐
│                    REPOSITORY                           │
│    IPlayerRepository ← HibernatePlayerRepository        │
└─────────────────────────────────────────────────────────┘
                         │ JPA/Hibernate (transazione singola)
                         ▼
              JavArenaDungeonsDB.mv.db (H2 embedded)
```

I Controller **non accedono mai direttamente al Repository**: l'unico punto di accesso ai dati è il `GameService`, che garantisce il disaccoppiamento tra UI e persistenza.

---

## Livelli e dipendenze

Le dipendenze tra livelli fluiscono sempre **dall'alto verso il basso**, mai al contrario:

- I **Controller** dipendono dal `GameService` e dal `SceneManager`.
- Il `GameService` dipende dall'interfaccia `IPlayerRepository`, non dall'implementazione concreta.
- `BattleEngine` dipende dalle interfacce `Combatant`, `CombatAction` e `RewardCalculator`.
- Il `MonsterLoader` è separato dal `RandomMonsterGenerator`: carica i dati, ma non decide come usarli.
- `ArenaController` delega la risoluzione dell'esito di fine battaglia a una catena di `BattleOutcomeHandler` (package `engine.outcome`), verso cui espone se stesso solo tramite l'interfaccia `BattleOutcomeView`.

Questo garantisce che ogni livello possa essere sostituito o testato indipendentemente.

---

## Navigazione tra scene: SceneManager

`SceneManager` è il componente responsabile della navigazione. Implementa due ottimizzazioni:

**1. View Caching:** il file FXML viene parsato una sola volta e il nodo radice (`Parent`) viene conservato in una `HashMap`. I cambi di scena successivi riutilizzano il nodo già in memoria, eliminando il costo di I/O e parsing.

**2. Dependency Injection tramite ControllerFactory:** al momento del caricamento, JavaFX invoca una factory personalizzata che, se il controller implementa `InjectableController`, vi inietta automaticamente l'istanza di `GameService`.

```java
loader.setControllerFactory(param -> {
    Object c = param.getDeclaredConstructor().newInstance();
    if (c instanceof InjectableController injectable)
        injectable.setGameService(service);
    return c;
});
```

Questo approccio evita che i controller debbano ottenere il service in modo statico o tramite singleton, mantenendo la testabilità.

---

## Gestione del ciclo di vita (App.java)

`App` estende `javafx.application.Application` e gestisce tre fasi:

- **`init()`** - avvia in modo asincrono (`CompletableFuture.runAsync`) il precaricamento di `monsters.json` per evitare blocchi durante la visualizzazione della prima schermata. Inizializza `GameService`.
- **`start()`** - configura il titolo dello Stage e carica la scena del menu principale.
- **`stop()`** - invoca `gameService.shutdown()` per garantire il completamento dei salvataggi in coda prima della chiusura del processo (graceful shutdown).