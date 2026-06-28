# 💾 Persistenza e Concorrenza

## Architettura del layer di persistenza

Il sistema di salvataggio è basato su un singolo file JSON (`data/saves/savegame.json`) e implementato in `JsonPlayerRepository`, che implementa l'interfaccia `IPlayerRepository`.

L'architettura è progettata attorno a tre obiettivi:
1. **Velocità di accesso in lettura** (tramite cache in memoria)
2. **Thread-safety** (tramite strutture dati concorrenti)
3. **Integrità del file** (tramite scrittura atomica)

---

## Cache in memoria con `ConcurrentHashMap`

All'avvio, `JsonPlayerRepository` legge il file JSON e popola una `ConcurrentHashMap<String, Player>` dove la chiave è l'UUID univoco del giocatore:

```java
private final Map<String, Player> cachedPlayers = new ConcurrentHashMap<>();
```

Tutte le operazioni di lettura (`findAll()`) e scrittura (`save()`, `delete()`) aggiornano prima la cache e poi pianificano la persistenza su disco in modo asincrono.

`ConcurrentHashMap` è stato scelto perché:
- Garantisce operazioni atomiche (`put`, `remove`) senza blocchi espliciti
- Permette letture concorrenti senza lock (partizionamento interno)
- Previene **Race Condition** in caso di accessi multipli da thread diversi

---

## I/O asincrono con `ExecutorService`

La scrittura su disco avviene su un thread separato, mantenendo fluida la UI:

```java
private final ExecutorService ioExecutor = Executors.newSingleThreadExecutor();
```

Ogni volta che un dato cambia, viene inviato un task alla coda dell'executor:

```java
private void flushAsync(List<Player> snapshot) {
    ioExecutor.submit(() -> {
        // scrittura atomica su disco
    });
}
```

Usando un `SingleThreadExecutor`, i task di scrittura vengono serializzati automaticamente: non si verificano scritture concorrenti sullo stesso file.

---

## Scrittura atomica (prevenzione corruzione file)

La scrittura del file avviene in due fasi per prevenire file corrotti in caso di crash o interruzione:

```java
File tempFile = new File(saveFile.getAbsolutePath() + ".tmp");
mapper.writerWithDefaultPrettyPrinter().writeValue(tempFile, snapshot);
Files.move(tempFile.toPath(), saveFile.toPath(),
    StandardCopyOption.REPLACE_EXISTING,
    StandardCopyOption.ATOMIC_MOVE);
```

1. Il JSON viene scritto su un file temporaneo (`savegame.json.tmp`)
2. Solo se la scrittura è andata a buon fine, il file temporaneo **sostituisce atomicamente** quello definitivo

In questo modo, il file `savegame.json` non viene mai lasciato in uno stato parzialmente scritto.

---

## Graceful Shutdown

Quando l'applicazione viene chiusa, `App.stop()` chiama `gameService.shutdown()`, che propaga la chiamata fino al repository:

```java
@Override
public void close() {
    ioExecutor.shutdown();
    if (!ioExecutor.awaitTermination(5, TimeUnit.SECONDS)) {
        ioExecutor.shutdownNow(); // forza se supera 5s
    }
}
```

Questo garantisce che eventuali salvataggi in coda vengano completati prima che il processo Java termini, evitando la perdita di dati.

---

## Formato JSON del salvataggio

Il file `savegame.json` contiene un array di oggetti `Player` serializzati da Jackson. Ogni oggetto include tutte le statistiche, il livello, l'XP, le pozioni e la data dell'ultimo salvataggio.

```json
[
  {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "name": "Arthas",
    "stats": {
      "maxHealth": 140,
      "currentHealth": 82,
      "baseAttack": 18,
      "baseDefense": 5
    },
    "potions": 2,
    "level": 3,
    "xp": 45,
    "lastSaveDate": "28/06/2026 16:45"
  }
]
```

---

## Salvataggio manuale e scelta dell'utente

Nella versione iniziale il salvataggio era automatico, rendendo impossibile distinguere partite con lo stesso nome e non lasciando controllo all'utente. Dopo la revisione del Prof. Rossi sono state introdotte queste modifiche:

- **Salvataggio esplicitamente manuale:** il pulsante "Salva Partita" è visibile nell'arena ma abilitato solo dopo la vittoria. Il giocatore decide se e quando salvare.
- **Campo `lastSaveDate`:** ogni salvataggio registra data e ora nel formato `dd/MM/yyyy HH:mm`, mostrata nella lista dei salvataggi per distinguere eroi omonimi o lo stesso eroe in momenti diversi.
- **Identificazione tramite UUID:** ogni `Player` ha un campo `id` UUID assegnato alla creazione che persiste nel JSON; questo permette aggiornamenti (`put`) e cancellazioni (`remove`) per ID invece che per nome, rendendo il sistema robusto anche a nomi identici.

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
JsonPlayerRepository.save(player)
         │
         ├─ cachedPlayers.put(id, player)   ← aggiornamento cache sincrono (O(1))
         │
         └─ flushAsync(snapshot)            ← invio task asincrono all'ioExecutor
                   │
                   ▼ (su thread separato)
              Scrivi su .tmp → ATOMIC_MOVE → savegame.json ✓
```