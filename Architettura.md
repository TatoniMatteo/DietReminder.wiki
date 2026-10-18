# Architettura e modello dei dati

Mappa dei moduli e responsabilità del sistema.

| Percorso             | Responsabilità                                                                      |
| -------------------- | ----------------------------------------------------------------------------------- |
| `android/`           | App Jetpack Compose: UI, ViewModel, Room, notifiche e widget                        |
| `web/`               | App React e TypeScript, impostazioni e dashboard amministratore                     |
| `backend/`           | API Spring Boot, autenticazione e persistenza PostgreSQL                            |
| `common/`            | Contratti API serializzabili e modelli condivisi, senza dipendenze Android o Spring |
| `client/`            | Client HTTP Retrofit condiviso dall'app e dai test API                              |
| `gradle/`            | Wrapper e catalogo centralizzato delle dipendenze                                   |
| `.github/workflows/` | Verifiche automatiche e rilascio Android                                            |

Il backend è organizzato per funzionalità: `auth`, `profile`, `sync`, `workspace`, `google`, `backup`, `admin`, `releases`.
Ogni funzionalità contiene controller, servizi, entità e repository pertinenti.
Configurazione, errori e validazione sono in `config`, `error`, `validation`.
Le dipendenze procedono da Android a `client` e `common`, e dal backend a `common`;
il backend non dipende dall'app o dal client HTTP.

## Dati condivisi e dati del dispositivo

| Dato                                                  | Persistenza e ambito                                     |
| ----------------------------------------------------- | -------------------------------------------------------- |
| Piani, pasti, portate, ingredienti e liste            | Workspace PostgreSQL dell’account; cache Room su Android |
| Profilo                                               | PostgreSQL, separato dal workspace                       |
| Dati Android in modalità locale                       | Database Room `diet.db`, senza account                   |
| Cache cloud Android                                   | Database distinto per URL backend e ID account           |
| Tema, densità e preferenze del browser                | Dispositivo/browser, non sincronizzati nel workspace     |
| Registri di consegna notifiche e selezioni dei widget | Dispositivo Android                                      |

`WorkspaceSnapshot` in `common` descrive il grafo piano → pasto → portata → ingrediente,
oltre a liste della spesa, alimenti e porzioni giornaliere. La versione attuale del
contratto è 2; la lettura accetta anche la versione 1. Il server valida riferimenti,
ID, limiti e compatibilità prima di salvare.

L’idratazione non fa più parte delle funzionalità del branch: Android elimina le
vecchie chiavi di configurazione all’apertura del database, senza ricreare le tabelle.

---

[Indice della documentazione](https://github.com/TatoniMatteo/DietReminder/wiki/Home)
