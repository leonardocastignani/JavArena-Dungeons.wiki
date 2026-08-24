# ⚙️ Principi SOLID e Design Pattern

Questa pagina descrive come i principi SOLID e i principali Design Pattern vengono applicati nel progetto, con esempi concreti dal codice.

---

## SRP - Single Responsibility Principle

Ogni classe ha una sola ragione per cambiare.

| Classe | Responsabilità unica |
|--------|---------------------|
| `CharacterStats` | Gestire e validare le statistiche numeriche di un'entità |
| `MonsterLoader` | Caricare i template dei mostri da file (solo I/O) |
| `RandomMonsterGenerator` | Decidere quale mostro generare e scalarne le statistiche |
| `DefaultRewardCalculator` | Calcolare XP e gestire il level-up di fine battaglia |
| `TurnResult` | Trasportare il risultato di un'azione (DTO immutabile) |
| `GameConfig` | Centralizzare le costanti di bilanciamento |
| `SceneManager` | Gestire la navigazione tra scene e l'iniezione delle dipendenze |
| `HibernatePlayerRepository` | Persistere/eliminare un `Player` su database, con transazioni JPA |
| `DefeatOutcomeHandler` / `FinalVictoryOutcomeHandler` / `ContinueOutcomeHandler` | Applicare un solo, specifico esito di fine battaglia |

**Refactoring applicato:** nella versione precedente, `MonsterFactory` univa caricamento dei template, scelta casuale e scaling delle statistiche. Dopo la revisione, questi compiti sono stati separati in `MonsterLoader` (I/O) e `RandomMonsterGenerator` (generazione), ciascuno con responsabilità chiara. Allo stesso modo, `BattleEngine` calcolava direttamente XP e level-up: questa responsabilità è stata estratta in `RewardCalculator`/`DefaultRewardCalculator`, riducendo ulteriormente l'ampiezza della classe. Più avanti, `ArenaController.endBattle()` decideva contemporaneamente l'esito della battaglia, l'aggiornamento della persistenza e la transizione di scena in un unico metodo: questa responsabilità è stata estratta nei `BattleOutcomeHandler`, uno per esito.

---

## OCP - Open/Closed Principle

Il progetto è aperto all'estensione e chiuso alla modifica in due aree principali.

### Azioni di combattimento (Strategy Pattern)

Aggiungere una nuova azione (es. magia, difesa, abilità speciale) non richiede modificare né `BattleEngine` né `ArenaController`: basta creare una nuova classe che implementa `CombatAction`.

```java
// Nuova azione senza toccare classi esistenti:
public class MagicAttackAction implements CombatAction {
    @Override
    public TurnResult execute(Combatant attacker, Combatant defender, Random rng) {
        // logica della magia...
    }
}
```

### Generazione dei mostri (Strategy/Factory)

Aggiungere una nuova strategia di generazione (es. boss, difficoltà fissa, nemici di test) non richiede modificare `MonsterLoader` o il codice esistente: basta implementare `MonsterGenerator`.

```java
public class BossMonsterGenerator implements MonsterGenerator {
    @Override
    public Monster generate(int playerLevel) {
        // genera sempre un boss rinforzato
    }
}
```

### Calcolo delle ricompense (Strategy Pattern)

Aggiungere una nuova formula di ricompensa (es. bonus boss, modalità difficile) non richiede modificare `BattleEngine`: basta implementare `RewardCalculator`.

```java
public class BossRewardCalculator implements RewardCalculator {
    @Override
    public String grantRewards(Player player, Monster defeatedMonster) {
        // XP raddoppiato rispetto alla formula standard
    }
}
```

---

## LSP - Liskov Substitution Principle

`Player` e `Monster` implementano entrambi `Combatant`. `BattleEngine` e le `CombatAction` operano esclusivamente sul tipo `Combatant`: possono ricevere indifferentemente un `Player` o un `Monster` e il comportamento atteso (calcolo danni, verifica vita) è corretto in entrambi i casi.

```java
// BattleEngine non sa se sta processando un Player o un Monster:
public TurnResult executeAction(Combatant attacker, Combatant defender, CombatAction action) {
    return action.execute(attacker, defender, this.random);
}
```

---

## ISP - Interface Segregation Principle

Le interfacce sono piccole e specifiche:

- `Combatant` → solo i metodi necessari per partecipare a una battaglia (5 metodi)
- `CombatAction` → solo il metodo `execute` (1 metodo)
- `MonsterGenerator` → solo il metodo `generate` (1 metodo)
- `RewardCalculator` → solo il metodo `grantRewards` (1 metodo)
- `IPlayerRepository` → solo le operazioni CRUD necessarie (4 metodi)
- `InjectableController` → solo il metodo di iniezione del service (1 metodo)

Nessuna classe è costretta a implementare metodi che non usa.

---

## DIP - Dependency Inversion Principle

I moduli ad alto livello dipendono da astrazioni, non da implementazioni concrete.

```
GameService      dipende da → IPlayerRepository     (interfaccia)
BattleEngine     dipende da → CombatAction           (interfaccia)
BattleEngine     dipende da → Combatant              (interfaccia)
BattleEngine     dipende da → RewardCalculator       (interfaccia)
ArenaController  dipende da → MonsterGenerator       (interfaccia)
BattleOutcomeHandler dipende da → BattleOutcomeView  (interfaccia)
```

L'istanza concreta (`HibernatePlayerRepository`, `BasicAttackAction`, `RandomMonsterGenerator`, `DefaultRewardCalculator`) viene creata al livello più alto possibile (`App.java` o `ArenaController`) e iniettata verso il basso.

L'ultima riga merita una nota a parte: i `BattleOutcomeHandler` (package `engine`) devono comunicare un esito alla UI (log, cambio scena), ma non possono dipendere da JavaFX senza violare la separazione tra motore di gioco e presentazione. L'interfaccia `BattleOutcomeView` inverte questa dipendenza: è `ArenaController` (livello UI) a implementarla, mentre gli handler (livello logica) dipendono solo dal contratto astratto.

---

## Design Pattern applicati

### Strategy Pattern

Applicato in tre punti distinti del motore di gioco:

- **Azioni di combattimento** tramite l'interfaccia `CombatAction`. L'`ArenaController` decide quale strategia usare (attacco o cura) e la passa a `BattleEngine.executeAction()`, che la esegue senza conoscerne i dettagli.
- **Calcolo delle ricompense** tramite l'interfaccia `RewardCalculator`, iniettata nel costruttore di `BattleEngine` e invocata da `grantRewards()` senza che il motore conosca la formula effettiva.
- **Esiti di fine battaglia** tramite l'interfaccia `BattleOutcomeHandler` (package `engine.outcome`): sconfitta, vittoria di partita e prosecuzione sono ciascuna una classe dedicata, valutate in ordine da `ArenaController.endBattle()`. Una nuova regola di progressione (es. un evento speciale) si aggiunge scrivendo una nuova classe e registrandola nella lista, senza toccare il controller né le altre strategie. Vedi [Estendibilità](Estendibilita) per un esempio completo.

### Factory / Template Method (generazione mostri)

`MonsterGenerator` è l'interfaccia factory. `RandomMonsterGenerator` è l'implementazione che usa i template caricati da `MonsterLoader` per costruire istanze di `Monster` con statistiche bilanciate.

### Repository Pattern

`IPlayerRepository` definisce il contratto di accesso ai dati. `HibernatePlayerRepository` è l'implementazione su database H2 embedded tramite JPA/Hibernate (la precedente `JsonPlayerRepository`, su file, è stata rimossa nella revisione della persistenza). Il `GameService` usa solo l'interfaccia: il cambio di implementazione non ha richiesto modifiche ad alcun'altra classe, a riprova che l'astrazione era corretta fin dall'inizio.

### View Caching (ottimizzazione UI)

`SceneManager` mantiene una cache delle scene già caricate (`HashMap<String, Parent>`). Al primo accesso il file FXML viene parsato e il nodo radice viene memorizzato. Agli accessi successivi il nodo viene riutilizzato, eliminando overhead di I/O e prevenendo memory leak da caricamenti multipli dello stesso FXML.

### Dependency Injection (ControllerFactory)

Il `SceneManager` inietta `GameService` nei controller tramite `ControllerFactory` di JavaFX e l'interfaccia `InjectableController`. I controller non cercano il service in modo statico: lo ricevono passivamente, rimanendo testabili e disaccoppiati.

### Record (Java 25)

`TurnResult` è un Java `Record`: un tipo di dato immutabile, compatto e semanticamente chiaro per trasportare dati tra i livelli dell'applicazione senza classi boilerplate.