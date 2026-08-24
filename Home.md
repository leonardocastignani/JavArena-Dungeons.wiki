# 📚 Wiki - JavArena Dungeons

Benvenuto nella Wiki del progetto **JavArena Dungeons**, RPG a turni sviluppato in Java 25 + JavaFX 25 come progetto universitario per il corso Metodologie di Programmazione - A.A. 2025/26, Università di Camerino.

Questa Wiki documenta l'architettura, le scelte progettuali, i pattern applicati e l'evoluzione del codice nel corso dello sviluppo.

---

## 📑 Indice delle pagine

| Pagina | Descrizione |
|--------|-------------|
| [Architettura e Design](Architettura-e-Design) | Struttura a package, pattern MVC, livelli applicativi |
| [Classi Principali](Classi-Principali) | Responsabilità e API pubblica delle classi core |
| [Principi SOLID e Design Pattern](SOLID-e-Design-Pattern) | Come vengono rispettati SRP, OCP, DIP; Strategy, Factory |
| [Persistenza e Concorrenza](Persistenza-e-Concorrenza) | Database H2 embedded via JPA/Hibernate, transazioni, permadeath |
| [Estendibilità](Estendibilita) | Come aggiungere azioni, mostri, generatori, esiti di battaglia e persistenza senza modificare classi core |
| [Uso dell'AI](Uso-dell-AI) | Dichiarazione dettagliata dell'uso di Gemini e Claude Code durante lo sviluppo |

---

## 🔍 Panoramica rapida del progetto

**JavArena Dungeons** è un RPG a turni in cui il giocatore:

1. Crea un eroe scegliendo un nome e ottenendo statistiche casuali.
2. Affronta in battaglia mostri generati proceduralmente, scalati sul proprio livello.
3. Sconfigge i nemici per guadagnare XP e salire di livello, potendo affrontare subito la battaglia successiva senza dover salvare e ricaricare.
4. Salva manualmente il progresso dopo ogni vittoria.
5. Può ricaricare un eroe esistente da una lista di salvataggi con dettagli e data.
6. Al raggiungimento del livello massimo con XP piena, ottiene un traguardo di vittoria di partita, restando comunque pienamente giocabile in seguito.
7. Rischia il permadeath: se muore in battaglia, il salvataggio viene eliminato in modo permanente.

### Stack tecnologico

- **Java 25** (LTS) con `Record`, pattern matching (`instanceof`), Sealed classes
- **JavaFX 25** per la GUI (FXML + CSS)
- **Gradle 9.5.1** come build system
- **JPA/Hibernate + H2 embedded** per la persistenza transazionale dei salvataggi
- **Jackson** per la deserializzazione dei template dei mostri (`monsters.json`)
- **Lombok** per la riduzione del boilerplate (getter, costruttori, logger)
- **SLF4J + Logback** per il logging strutturato
- **Guava** come libreria di utilità