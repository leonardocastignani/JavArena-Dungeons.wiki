# 💾 Persistenza e Concorrenza

## Architettura del layer di persistenza

Il sistema di salvataggio è basato su un database **H2 embedded** (`app/data/saves/JavArenaDungeonsDB.mv.db`), gestito tramite **JPA/Hibernate** e implementato in `HibernatePlayerRepository`, che implementa l'interfaccia `IPlayerRepository`.

Questa è la seconda versione del layer di persistenza: la prima (documentata storicamente più sotto in questa pagina fino alla revisione) si basava su un file JSON con cache `ConcurrentHashMap` e scrittura asincrona. La revisione, richiesta dal Prof. Rossi, sostituisce quell'approccio con un database relazionale gestito da un ORM, per ottenere una garanzia strutturale - non solo convenzionale - di coerenza tra il dato persistito e l'oggetto `Player` in memoria.

L'architettura attuale è progettata attorno a un solo obiettivo prioritario:

1. **Coerenza transazionale** tra oggetto Java e riga sul database, garantita direttamente da JPA/Hibernate, senza alcuno stato duplicato (cache applicativa) da tenere sincronizzato manualmente.

---

## Perché nessuna cache applicativa e nessun I/O asincrono

A differenza della versione precedente (`JsonPlayerRepository`), `HibernatePlayerRepository` **non mantiene alcuna cache in memoria** e **non delega le scritture a un thread pool**. Ogni operazione apre un `EntityManager` di breve durata, esegue un'unica transazione e la chiude:

```java
@Override
public void save(Player player) {
    EntityManager em = this.emf.createEntityManager();
    try {
        em.getTransaction().begin();
        em.merge(player);
        em.getTransaction().commit();
    } catch (RuntimeException e) {
        if (em.getTransaction().isActive()) em.getTransaction().rollback();
        throw e;
    } finally {
        em.close();
    }
}
```

Questa scelta è deliberata, non un'omissione:

- Su un database embedded locale, il costo di una singola transazione (upsert/delete di una riga) è dell'ordine dei millisecondi: l'overhead di un `ExecutorService` dedicato non sarebbe giustificato.
- La garanzia di coerenza che il Prof. Rossi chiedeva nasce proprio dall'eliminare lo stato duplicato: nella versione JSON, cache e file su disco potevano - in teoria - divergere se un thread leggeva la cache prima che il flush asincrono fosse completato. Con JPA/Hibernate come unica fonte di verità, quella categoria di bug non può più presentarsi.

---

## Mapping dell'entità `Player`

`Player` è annotata `@Entity`, con `@Id` sul campo `id` (UUID assegnato nel costruttore, senza `@GeneratedValue`) e `@Embedded` sul campo `stats` (`CharacterStats`, a sua volta annotata `@Embeddable`):

```java
@Entity
public class Player implements Combatant {

    @Id
    private final String id;

    @Embedded
    private CharacterStats stats;

    private int level;
    private int xp;
    private int potions;
    private boolean victorySeen;
    private String lastSaveDate;
    // ...
}
```

Hibernate, con `hibernate.hbm2ddl.auto=update`, crea automaticamente la tabella `Player` (con le colonne di `CharacterStats` "appiattite" nella stessa tabella, grazie a `@Embedded`) al primo avvio, e la aggiorna se lo schema cambia tra una versione e l'altra - senza bisogno di script di migrazione manuali per un progetto di queste dimensioni.

---

## `persistence.xml`

La persistence-unit `RpgPU` è configurata in `META-INF/persistence.xml`:

```xml
<persistence-unit name="RpgPU" transaction-type="RESOURCE_LOCAL">
    <provider>org.hibernate.jpa.HibernatePersistenceProvider</provider>
    <class>it.unicam.cs.mpgc.rpg125667.model.Player</class>
    <properties>
        <property name="jakarta.persistence.jdbc.driver" value="org.h2.Driver"/>
        <property name="jakarta.persistence.jdbc.url" value="jdbc:h2:./data/saves/JavArenaDungeonsDB;AUTO_SERVER=TRUE"/>
        <property name="jakarta.persistence.jdbc.user" value="sa"/>
        <property name="jakarta.persistence.jdbc.password" value="sa"/>
        <property name="hibernate.hbm2ddl.auto" value="update"/>
        <property name="hibernate.show_sql" value="false"/>
    </properties>
</persistence-unit>
```

`AUTO_SERVER=TRUE` abilita una modalità server interna di H2 che permette a un secondo processo (es. la H2 Console per ispezionare il database, o DBeaver con un driver aggiornato) di collegarsi allo stesso file mentre l'applicazione è in esecuzione, senza conflitti di lock.

Il `hibernate.dialect` non viene specificato esplicitamente: Hibernate 6 lo rileva automaticamente dal driver JDBC (`H2Dialect`), evitando un warning di deprecazione (`HHH90000025`) generato dalle versioni precedenti di questa configurazione.

---

## Graceful Shutdown

Quando l'applicazione viene chiusa, `App.stop()` chiama `gameService.shutdown()`, che propaga la chiamata fino al repository:

```java
@Override
public void close() {
    log.info("Avvio spegnimento del layer di persistenza...");
    this.emf.close();
    log.info("Connessione al database chiusa correttamente.");
}
```

Chiudere la `EntityManagerFactory` rilascia in modo pulito il connection pool e il file del database, senza bisogno di gestire timeout su un executor come nella versione precedente.

---

## Salvataggio manuale e scelta dell'utente

Il salvataggio resta **esplicitamente manuale**, una scelta di design mantenuta dalla revisione precedente e non toccata da questa migrazione:

- Il pulsante "Salva Partita" è visibile nell'arena solo dopo la vittoria di una battaglia; il giocatore decide se e quando salvare.
- Il campo `lastSaveDate` registra data e ora nel formato `dd/MM/yyyy HH:mm`, mostrato nella lista dei salvataggi per distinguere eroi omonimi o lo stesso eroe in momenti diversi.
- Ogni `Player` ha un `id` UUID assegnato alla creazione, usato come chiave primaria: gli aggiornamenti passano per `em.merge(player)` (semantica di upsert corretta perché l'id è già assegnato), non per un confronto sul nome.

---

## Permadeath: cancellazione reale dal database

Alla morte del giocatore, `DefeatOutcomeHandler` invoca `service.deleteProgress(player)`, che delega a:

```java
@Override
public void delete(Player player) {
    EntityManager em = this.emf.createEntityManager();
    try {
        em.getTransaction().begin();
        Player managed = em.find(Player.class, player.getId());
        if (managed != null) em.remove(managed);
        em.getTransaction().commit();
    } catch (RuntimeException e) {
        if (em.getTransaction().isActive()) em.getTransaction().rollback();
        throw e;
    } finally {
        em.close();
    }
}
```

La riga viene eliminata dal database in un'unica transazione: non esiste alcuna finestra in cui il salvataggio esiste ancora in cache ma non più su disco (o viceversa), a differenza del modello JSON dove cache e file potevano restare temporaneamente disallineati durante il flush asincrono.

---

## Flusso completo di un salvataggio

```
Utente clicca "Salva Partita"
         │
         ▼
ArenaController.onManualSaveClick()
         │  chiama
         ▼
player.updateSaveDate()        → aggiorna lastSaveDate
         │
         ▼
gameService.saveProgress(player)
         │  delega a
         ▼
HibernatePlayerRepository.save(player)
         │
         ▼
EntityManager: begin() → em.merge(player) → commit() → close()
         │
         ▼
Riga Player aggiornata (UPDATE) o creata (INSERT) nel file .mv.db ✓
```

Non esistono più due fasi separate (cache sincrona + flush asincrono): l'intera operazione è una singola transazione JPA, atomica per costruzione.