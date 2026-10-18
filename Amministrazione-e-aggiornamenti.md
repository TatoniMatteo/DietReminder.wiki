# Amministrazione e aggiornamenti Android

Gestione utenti, privilegi e pubblicazione della policy di compatibilità.

## Primo amministratore

Su una nuova installazione, **il primo account creato diventa automaticamente
amministratore**, sia registrandosi con email/password sia accedendo con Google.
Il ruolo `ADMIN` è già presente nella prima sessione: sul web compare subito
**Amministrazione**. Gli account successivi nascono con ruolo `USER`.

La decisione è serializzata da PostgreSQL: se arrivano più registrazioni insieme,
una sola riceve il ruolo iniziale. Una registrazione annullata non consuma questa
assegnazione; il primo account effettivamente salvato diventa amministratore.

## Almeno un amministratore attivo

Dopo la prima registrazione deve rimanere **almeno un account `ADMIN` abilitato**.
Il database rifiuta eliminazione, sospensione o retrocessione dell’ultimo
amministratore attivo, anche se due operazioni avvengono contemporaneamente.
Protegge anche dallo svuotamento della tabella account tramite `TRUNCATE`.
Prima di togliere il ruolo a un amministratore occorre averne un altro attivo.

L’interfaccia attuale continua a impedire la sospensione di sé stessi e degli altri
amministratori; non offre ancora la gestione dei ruoli. Se servono ulteriori
amministratori, un operatore PostgreSQL può promuovere un account già identificato:

```sql
UPDATE accounts SET role = 'ADMIN' WHERE id = 'ID-DELL-ACCOUNT-VERIFICATO';
```

## Aggiornamento di installazioni esistenti

La migrazione `V4__bootstrap_and_preserve_administrator.sql` conserva gli
amministratori attivi già presenti. Se non ce ne sono e sono già stati creati
account, assegna il ruolo al più vecchio per `created_at` (a parità di data usa
l’ID) e lo abilita. Un database vuoto attende invece la prima registrazione.
Non vengono creati account o password predefiniti.

La regola è gestita dai trigger della tabella `accounts` e dalla riga interna di
`account_administration_guard`. Quest’ultima conserva lo stato di inizializzazione
e il conteggio degli amministratori attivi; non va modificata per aggirare il
vincolo. La migrazione viene applicata all’avvio del nuovo backend.

## Area amministrativa

L’area amministratore compare sul web solo agli account con ruolo `ADMIN`.
Il backend verifica il ruolo a ogni richiesta: il controllo non dipende dalla
visibilità del menu. Sono disponibili panoramica, ricerca utenti con paginazione,
sospensione/riattivazione, revoca delle sessioni, registro delle azioni e
pubblicazione delle informazioni sugli aggiornamenti Android. I dati personali
dei workspace non sono esposti alla dashboard.

**Il server ora distribuisce la policy aggiornamenti tramite
`GET /api/app/version-policy`, pubblico anche prima del login.** La policy è
persistita in PostgreSQL, non viene più letta da un file su GitHub. Android la
consulta all'avvio e ai controlli manuali; se il server non è raggiungibile usa
la cache valida per 24 ore, poi la copia di sicurezza inclusa nell'APK. Una risposta
invalida non sovrascrive la cache valida.

In **Amministrazione → Aggiornamenti** imposti ultima versione, codice versione,
limiti di deprecazione/supporto e URL HTTPS di download. La pubblicazione controlla
che nessun altro amministratore abbia modificato la stessa revisione. Il link può
continuare a puntare agli APK nelle GitHub Releases: GitHub ospita il download,
mentre la decisione su aggiornamenti e compatibilità appartiene al server.

Dopo una release Android rendi prima disponibile l'APK, poi aggiorna la policy
nella dashboard. La pipeline non pubblica automaticamente la policy con credenziali
amministrative. `version-policy.json` alla radice resta temporaneamente come ponte per gli APK
pubblicati prima di questa modifica, che contengono ancora il vecchio URL: una
nuova versione del server non può cambiare il codice già installato sui telefoni.
Dopo aver pubblicato il primo APK che usa il server, aggiorna quel file una volta
con il link alla nuova release per accompagnare i vecchi utenti all'aggiornamento.
I nuovi APK non leggono questo ponte; la copia nell'asset resta un fallback offline.

## Rilascio Android

Il workflow `.github/workflows/release.yml` accetta tag `vX.Y.Z`, verifica la
corrispondenza con `versionName` nel catalogo Gradle e richiede questi GitHub Secrets:

| Secret            | Contenuto                              |
| ----------------- | -------------------------------------- |
| `KEYSTORE_BASE64` | Keystore di firma codificato in Base64 |
| `STORE_PASSWORD`  | Password del keystore                  |
| `KEY_ALIAS`       | Alias del certificato                  |
| `KEY_PASSWORD`    | Password della chiave                  |

Produce APK, AAB e `SHA256SUMS.txt` nella GitHub Release. Il catalogo del branch
contiene ancora `1.3.0-SNAPSHOT`: prima del tag scegliere la versione definitiva e
incrementare `versionCode` rispetto agli APK già distribuiti. La versione 2.0.0
indicata nella issue #15 va riconciliata con questa scelta.

Sequenza operativa: verifiche della PR → URL HTTPS e firma → versione/tag → APK
raggiungibile → policy server → eventuale ponte per gli APK precedenti.

---

[Indice della documentazione](https://github.com/TatoniMatteo/DietReminder/wiki/Home)
