# 🔧 Estendibilità

Questa pagina mostra concretamente come il progetto può essere esteso senza modificare le classi esistenti, sfruttando le interfacce e i pattern architetturali già presenti.

---

## Aggiungere una nuova azione di combattimento

Grazie al Strategy Pattern su `CombatAction`, qualsiasi nuova azione richiede solo la creazione di una nuova classe. Non è necessario toccare `BattleEngine`.

**Esempio: Attacco Magico**

```java
public class MagicAttackAction implements CombatAction {

    private static final int MAGIC_DAMAGE_BASE = 15;

    @Override
    public TurnResult execute(Combatant attacker, Combatant defender, Random rng) {
        // La magia ignora la difesa fisica
        int damage = MAGIC_DAMAGE_BASE + rng.nextInt(10);
        // Usiamo direttamente reduceHealth per bypassare takeDamage (che applica armatura)
        defender.getStats().reduceHealth(damage);
        String log = attacker.getName() + " lancia un incantesimo e infligge " + damage + " danni magici!";
        return new TurnResult(log, damage, false, false);
    }
}
```

Per renderla disponibile in UI basterebbe aggiungere un pulsante FXML in `arena.fxml` e un handler nell'`ArenaController`:

```java
@FXML
protected void onMagicAttackClick() {
    TurnResult result = engine.executeAction(engine.getPlayer(), engine.getMonster(),
                                             new MagicAttackAction());
    logMessage(">> " + result.logMessage());
    // ...
}
```

---

## Aggiungere una nuova strategia di generazione mostri

Implementare `MonsterGenerator` per creare un generatore di boss:

```java
public class BossMonsterGenerator implements MonsterGenerator {

    private final List<MonsterTemplate> templates;

    public BossMonsterGenerator(List<MonsterTemplate> templates) {
        this.templates = templates;
    }

    @Override
    public Monster generate(int playerLevel) {
        // Prende il template col minLevel più alto e moltiplica le statistiche per 3
        MonsterTemplate bossTemplate = templates.stream()
            .max(Comparator.comparingInt(MonsterTemplate::getMinLevel))
            .orElseThrow();
        CharacterStats stats = new CharacterStats(
            bossTemplate.getMaxHp() * 3,
            bossTemplate.getMaxHp() * 3,
            bossTemplate.getMaxAtk() * 2,
            bossTemplate.getMaxDef() * 2
        );
        return new Monster("BOSS: " + bossTemplate.getName(), stats);
    }
}
```

In `ArenaController` basterebbe sostituire:
```java
MonsterGenerator generator = new BossMonsterGenerator(MonsterLoader.getTemplates());
```

---

## Aggiungere una nuova strategia di calcolo ricompense

Implementare `RewardCalculator` per creare formule di ricompensa alternative, senza modificare `BattleEngine`.

**Esempio: ricompensa raddoppiata per i boss**

```java
public class BossRewardCalculator implements RewardCalculator {

    private final RewardCalculator delegate = new DefaultRewardCalculator();

    @Override
    public String grantRewards(Player player, Monster defeatedMonster) {
        // Applica la formula standard, poi raddoppia l'XP già assegnato
        String baseLog = delegate.grantRewards(player, defeatedMonster);
        player.gainXp(GameConfig.BASE_XP_REWARD); // bonus aggiuntivo
        return baseLog + "\nBonus Boss: ricompensa raddoppiata!";
    }
}
```

In `ArenaController` (o dove viene istanziato `BattleEngine`) basterebbe passare la nuova strategia al costruttore completo:
```java
BattleEngine engine = new BattleEngine(player, monster, new Random(), new BossRewardCalculator());
```

Il resto del motore di combattimento non richiederebbe alcuna modifica.

---

## Aggiungere nuovi tipi di mostri

Il database dei nemici è esternalizzato in `monsters.json` nel classpath. Per aggiungere un nuovo mostro non serve modificare alcun codice Java: è sufficiente aggiungere un oggetto al file JSON.

```json
{
  "name": "Lich Re",
  "minLevel": 12,
  "minHp": 250, "maxHp": 350,
  "minAtk": 50, "maxAtk": 70,
  "minDef": 20, "maxDef": 30
}
```

Al prossimo avvio, `MonsterLoader` caricherà automaticamente il nuovo template e `RandomMonsterGenerator` lo includerà nel pool di selezione per il livello appropriato.

---

## Aggiungere un nuovo tipo di persistenza

L'interfaccia `IPlayerRepository` permette di sostituire completamente il layer di persistenza. Ad esempio, per usare un database SQLite:

```java
public class SqlitePlayerRepository implements IPlayerRepository {

    @Override
    public List<Player> findAll() {
        // query SQL
    }

    @Override
    public void save(Player player) {
        // INSERT OR REPLACE
    }

    @Override
    public void delete(Player player) {
        // DELETE WHERE id = ?
    }

    @Override
    public void close() {
        // chiudi connessione
    }
}
```

In `App.java` basterebbe cambiare:
```java
this.gameService = new GameService(new SqlitePlayerRepository());
```

Il resto dell'applicazione non richiederebbe modifiche.

---

## Aggiungere un nuovo tipo di combattente

Per aggiungere un alleato NPC che combatte insieme al giocatore, basta creare una classe che implementa `Combatant`. Il `BattleEngine` può già elaborare qualsiasi `Combatant` senza modifiche, perché opera esclusivamente sull'interfaccia:

```java
public class AllyNPC implements Combatant {
    // implementa getName(), getCurrentHealth(), isAlive(), takeDamage(), getStats()
}
```

---

## Riepilogo dei punti di estensione

| Cosa aggiungere | Interfaccia da implementare | Classi da modificare |
|-----------------|-----------------------------|---------------------|
| Nuova azione (magia, difesa...) | `CombatAction` | Solo `ArenaController` (nuovo bottone + handler) |
| Nuova strategia di generazione | `MonsterGenerator` | Solo `ArenaController` (quale generatore usare) |
| Nuova strategia di ricompensa | `RewardCalculator` | Solo dove viene creato `BattleEngine` (iniezione nel costruttore) |
| Nuovo tipo di mostro | *(solo JSON)* | Nessuna |
| Nuovo tipo di persistenza | `IPlayerRepository` | Solo `App.java` (iniezione) |
| Nuovo tipo di combattente | `Combatant` | Nessuna (BattleEngine già la supporta) |