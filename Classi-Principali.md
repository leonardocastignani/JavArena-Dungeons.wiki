# 🔍 Classi Principali

Questa pagina descrive le responsabilità e l'API pubblica delle classi più importanti del progetto.

---

## `Combatant` (interfaccia)

**Package:** `model`

Definisce il contratto per qualsiasi entità che partecipa a una battaglia. Entrambe le classi `Player` e `Monster` la implementano, permettendo a `BattleEngine` e alle `CombatAction` di operare su un tipo astratto senza conoscere i dettagli concreti.

```java
public interface Combatant {
    String getName();
    int getCurrentHealth();
    boolean isAlive();
    int takeDamage(int rawDamage); // applica difesa e aggiorna HP
    CharacterStats getStats();
}
```

Grazie a questa interfaccia, aggiungere un nuovo tipo di combattente (es. un alleato NPC) non richiede modifiche al motore di combattimento.

---

## `CharacterStats`

**Package:** `model`

Encapsula le statistiche numeriche di un'entità (HP massimi, HP correnti, Attacco, Difesa) e ne centralizza la logica di modifica sicura. I valori sono garantiti coerenti:

- `reduceHealth(amount)` → non scende mai sotto 0
- `heal(amount)` → non supera mai `maxHealth`
- `fullHeal()` → ripristino completo
- `upgradeStats(hpBonus, atkBonus, defBonus)` → usato al level-up; invoca `fullHeal()` automaticamente

---

## `Player`

**Package:** `model`

Rappresenta l'eroe del giocatore. Implementa `Combatant` con logica di ricezione danni che sottrae la propria difesa al danno grezzo (`Math.max(MIN_DAMAGE, rawDamage - defense)`).

Gestisce:
- **Inventario:** pozioni (default 3, ripristinate al level-up)
- **Progressione:** `gainXp(amount)` accumula XP e chiama `levelUp()` in un ciclo `while` per supportare salti multipli di livello, fermandosi a `GameConfig.VICTORY_LEVEL` e limitando l'XP oltre quella soglia
- **Condizione di vittoria:** `hasWonGame()` verifica che il livello e l'XP abbiano raggiunto `GameConfig.VICTORY_LEVEL` a barra piena; `shouldShowVictoryScreen()` restituisce true solo la prima volta (finché `markVictorySeen()` non viene invocato), per mostrare la schermata celebrativa una tantum senza impedire di continuare a giocare con lo stesso eroe
- **Data di salvataggio:** `updateSaveDate()` aggiorna il campo `lastSaveDate` con data e ora formattata
- **Identificazione:** ogni `Player` ha un UUID generato alla creazione per gestire salvataggi multipli

Dalla migrazione a JPA/Hibernate (vedi [Persistenza e Concorrenza](Persistenza-e-Concorrenza)), la classe è annotata `@Entity` con `@Id` sul campo `id` e `@Embedded` sul campo `stats`; le annotazioni Jackson (`@JsonIgnore`) usate nella versione JSON sono state rimosse, perché `Player` non viene più serializzato direttamente.

---

## `Monster`

**Package:** `model`

Entità nemica generata proceduralmente. Immutabile nella struttura (nome e stats passati al costruttore), senza logica di IA: il comportamento di attacco viene deciso dall'`ArenaController` che applica sempre una `BasicAttackAction`.

---

## `BattleEngine`

**Package:** `engine`

Motore arbitrale della battaglia. Nella versione attuale è volutamente snello: non contiene più la logica di danno, critico o schivata (estratta nelle `CombatAction`), né la logica di calcolo ricompense (estratta in `RewardCalculator`). Le sue responsabilità sono:

- Mantenere i riferimenti al `Player` e al `Monster` correnti
- Esporre `executeAction(attacker, defender, action)` che delega completamente all'azione
- Valutare la fine della battaglia (`isBattleOver()`)
- Delegare il calcolo delle ricompense (`grantRewards()`) alla strategia `RewardCalculator` iniettata via costruttore

Il costruttore accetta un `Random` e un `RewardCalculator` iniettabili, il che rende `BattleEngine` testabile in modo deterministico (mocking) e permette di sostituire la formula di ricompensa senza modificarne il codice.

---

## `TurnResult` (record)

**Package:** `engine`

DTO immutabile che rappresenta l'esito di un singolo turno. Usando un `Record` di Java 25, la classe è automaticamente `final`, con costruttore canonico, getter e `toString`.

```java
public record TurnResult(
    String logMessage,
    int damageDealt,
    boolean isCritical,
    boolean isDodge
) {}
```

Il campo `logMessage` contiene il testo già formattato da mostrare nella UI. I flag `isCritical` e `isDodge` sono disponibili per future animazioni o effetti visivi senza modificare l'interfaccia.

---

## `CombatAction` (interfaccia) + implementazioni

**Package:** `engine.action`

Interfaccia del Strategy Pattern per le azioni di combattimento:

```java
public interface CombatAction {
    TurnResult execute(Combatant attacker, Combatant defender, Random rng);
}
```

**`BasicAttackAction`:** calcola la probabilità di schivata (roll ≤ 10) e di critico (roll > 90) usando il `Random` iniettato dall'engine. Il danno grezzo è l'attacco del mittente, ridotto dalla difesa del bersaglio via `takeDamage()`.

**`HealAction`:** usa il pattern matching di Java 25 (`instanceof Player player`) per distinguere il tipo di attacker e invocare `player.usePotion()`. Se non applicabile restituisce un messaggio informativo.

---

## `RewardCalculator` (interfaccia) + `DefaultRewardCalculator`

**Package:** `engine`

Interfaccia del Strategy Pattern per il calcolo delle ricompense di fine battaglia, simmetrica a `CombatAction`:

```java
public interface RewardCalculator {
    String grantRewards(Player player, Monster defeatedMonster);
}
```

**`DefaultRewardCalculator`:** calcola l'XP come `GameConfig.BASE_XP_REWARD` più metà degli HP massimi del mostro sconfitto, invoca `player.gainXp(xpReward)` e produce un log testuale che include l'eventuale level up. È l'implementazione iniettata di default nel costruttore semplice di `BattleEngine`.

Grazie a questa astrazione, formule di ricompensa alternative (es. bonus per i boss, modalità difficile) possono essere aggiunte senza modificare `BattleEngine`.

---

## `MonsterLoader` e `RandomMonsterGenerator`

**Package:** `engine` e `engine.generator`

La generazione dei nemici è separata in due responsabilità distinte:

**`MonsterLoader`** - responsabile esclusivamente dell'I/O: legge `monsters.json` dal classpath tramite Jackson e mantiene in memoria la lista di `MonsterTemplate` come collezione immutabile (`Collections.unmodifiableList`).

**`RandomMonsterGenerator`** - implementa `MonsterGenerator` e contiene la logica di selezione e scaling. Usa la Stream API per filtrare i template compatibili col livello del giocatore, ordinarli per livello minimo decrescente e limitarsi ai 3 più appropriati (sliding window), da cui sceglie casualmente. Le statistiche vengono scalate con un moltiplicatore lineare basato sul livello.

---

## `GameService`

**Package:** `service`

Service Layer leggero che fa da unico punto di accesso per i controller. Non contiene logica di business propria: orchestra chiamate al repository e ne gestisce il ciclo di vita.

```java
public GameService(IPlayerRepository repository)  // DI via costruttore
public List<Player> getAllSavedPlayers()
public void saveProgress(Player player)
public void deleteProgress(Player player)
public void shutdown()                            // chiude il repository in modo sicuro
```

---

## `HibernatePlayerRepository`

**Package:** `repository`

Implementazione di `IPlayerRepository` su database H2 embedded, tramite JPA/Hibernate. A differenza della precedente `JsonPlayerRepository` (rimossa), non mantiene alcuna cache applicativa né delega le scritture a un thread separato: ogni operazione (`findAll`, `save`, `delete`) apre un `EntityManager` di breve durata ed esegue un'unica transazione. Dettagli nella pagina [Persistenza e Concorrenza](Persistenza-e-Concorrenza).

---

## `BattleOutcomeHandler` (interfaccia) + implementazioni

**Package:** `engine.outcome`

Strategy Pattern che risolve l'esito di fine battaglia, estratto da `ArenaController.endBattle()`:

```java
public interface BattleOutcomeHandler {
    boolean appliesTo(BattleEngine engine);
    void handle(BattleOutcomeContext context);
}
```

`ArenaController` mantiene una lista ordinata di handler e applica il primo che risponde `true` ad `appliesTo(...)`:

- **`DefeatOutcomeHandler`** - il giocatore è morto: elimina il salvataggio (permadeath) e naviga verso Game Over.
- **`FinalVictoryOutcomeHandler`** - il giocatore ha appena raggiunto per la prima volta la vittoria di partita: marca il traguardo come visto, salva automaticamente e naviga verso la schermata di vittoria.
- **`ContinueOutcomeHandler`** - caso di default: il giocatore ha vinto ma non in modo definitivo; abilita "Prossima Battaglia" e "Salva Partita".

La comunicazione verso la UI passa dall'interfaccia `BattleOutcomeView` (implementata da `ArenaController`), non dal controller concreto: il package `engine` resta così privo di dipendenze da JavaFX, esattamente come già accade per `MonsterGenerator` e `RewardCalculator`. Le dipendenze necessarie a un handler (motore di battaglia, servizio, view) sono raggruppate nel record `BattleOutcomeContext`.

---

## `SceneManager`

**Package:** `util`

Gestore centralizzato per la navigazione tra scene. Implementa View Caching e Dependency Injection automatica. Dettagli nella pagina [Architettura e Design](Architettura-e-Design).

---

## `GameConfig`

**Package:** `util`

Classe `final` con costruttore privato che centralizza tutte le costanti di bilanciamento del gioco come campi `public static final`. Elimina i "Magic Numbers" dalla logica e permette di modificare il bilanciamento in un solo posto.

```java
public static final int DODGE_THRESHOLD = 10;       // 10% schivata
public static final int CRIT_THRESHOLD = 90;        // 10% critico
public static final int CRIT_MULTIPLIER = 2;
public static final double POTION_HEAL_PERCENTAGE = 0.30;
public static final int LEVEL_UP_XP_MULTIPLIER = 50;
// ... ecc.
```