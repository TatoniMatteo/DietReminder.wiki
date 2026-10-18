# Amministrazione e aggiornamenti Android

Gestione utenti, privilegi e pubblicazione della policy di compatibilità.

L'area amministratore compare sul web solo agli account con ruolo `ADMIN`.
Il backend verifica il ruolo a ogni richiesta: nascondere il menu non costituisce
il controllo di sicurezza. Tutti i nuovi account, anche Google, hanno ruolo `USER`.

Il primo amministratore deve essere assegnato esplicitamente a un account già
creato e verificato dall'operatore. Nessuna email inserita nel modulo di
registrazione conferisce automaticamente privilegi. Dopo aver scelto e verificato
l'account, un operatore con accesso PostgreSQL può eseguire:

```sql
UPDATE accounts SET role = 'ADMIN' WHERE id = 'ID-DELL-ACCOUNT-VERIFICATO';
```

Nessun amministratore è preconfigurato nello stack locale. Dopo l'assegnazione,
ricarica la pagina e apri **Amministrazione**. La prima versione
comprende panoramica, ricerca utenti con paginazione, sospensione/riattivazione,
revoca delle sessioni, registro delle azioni e pubblicazione delle informazioni
sugli aggiornamenti Android. I dati personali dei workspace non sono esposti alla
dashboard. Gli amministratori non possono sospendere sé stessi o altri admin.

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
