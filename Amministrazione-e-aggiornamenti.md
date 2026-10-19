# Amministrazione e aggiornamenti Android

Gestione utenti, privilegi e pubblicazione della policy di compatibilità.

## Primo amministratore

Quando non esistono account, web e Android propongono la creazione del primo
profilo con il messaggio **Sei il primo a registrarti!**, senza le alternative di
login o recupero password. La presenza di un account sospeso o in attesa di verifica
è sufficiente per mantenere il normale accesso: non avvia una nuova configurazione.

Su una nuova installazione, **il primo account creato diventa automaticamente
amministratore**, sia registrandosi con email/password sia accedendo con Google.
Il ruolo `ADMIN` è riservato nella prima sessione. Con email/password **anche il
primo amministratore deve confermare l’email** prima di accedere ai dati o alla
dashboard. Con Google la verifica del provider è sufficiente: non viene mai
richiesto un codice email di Diet Reminder. Dopo la verifica, del codice o del
provider secondo il metodo scelto, il primo amministratore è attivato automaticamente:
non serve l’approvazione di un amministratore ancora inesistente. Gli account
successivi nascono con ruolo `USER` e richiedono l’approvazione.

La decisione è serializzata da PostgreSQL: se arrivano più registrazioni insieme,
una sola riceve il ruolo iniziale. Una registrazione annullata non consuma questa
assegnazione; il primo account effettivamente salvato diventa amministratore.

## Benvenuto dell’amministratore

Al primo accesso con account attivo, web e Android mostrano un popup che spiega:

- **Poteri:** approvare/rifiutare richieste, assegnare permessi, gestire utenti e
  sessioni, pubblicare la policy degli aggiornamenti Android.
- **Doveri:** verificare le richieste, concedere solo i permessi necessari,
  proteggere le credenziali e la riservatezza, controllare il registro delle azioni
  e mantenere almeno un amministratore attivo.

La conferma **Ho capito, continua** viene salvata sul server per account: dopo il
salvataggio il popup non ricompare su altri dispositivi. Se il salvataggio fallisce,
resta aperto con la possibilità di riprovare. Su Android la gestione amministrativa
rimanda al pannello web.

## Valutazione delle richieste

1. L’utente registra l’account: con email/password conferma il codice ricevuto;
   con Google l’email è già verificata dal provider.
2. Apri **Amministrazione → Utenti** e filtra **In attesa di approvazione**.
3. Seleziona **Valuta richiesta**, controlla l’identità e scegli i permessi.
4. Approva, oppure rifiuta indicando una motivazione (massimo 1.000 caratteri).
5. La decisione viene registrata nell’audit e notificata all’utente via email.

La richiesta non può essere approvata prima della verifica dell’email. Due
valutazioni concorrenti sulla stessa revisione producono un conflitto: ricarica
prima di decidere. Le richieste rifiutate rimangono consultabili e non possono
accedere all’app; l’interfaccia attuale non prevede la loro riapertura.

| Permesso | Accesso consentito |
| --- | --- |
| `WORKSPACE_READ` | Consultare piani e spesa; obbligatorio per approvare |
| `DIETS_WRITE` | Creare e modificare piani, pasti e ingredienti |
| `SHOPPING_WRITE` | Creare e modificare liste e acquisti |
| `PROFILE_WRITE` | Modificare il proprio profilo |
| `BACKUP_MANAGE` | Collegare e gestire i backup Google Drive |

Per il ripristino di un backup servono anche i permessi di modifica di piani,
spesa e profilo. I permessi sono verificati dal backend, incluse le API di
sincronizzazione precedenti; nascondere un pulsante non costituisce il controllo
di autorizzazione. Il ruolo `ADMIN` dispone di tutti i permessi dopo l’attivazione
e non è assegnabile mediante la valutazione di una richiesta.

Gli utenti già approvati possono ricevere permessi aggiornati dallo stesso
pannello. Le modifiche sono operative sul server dalle richieste successive;
i client aggiornano periodicamente lo stato dell’account.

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
UPDATE accounts SET role = 'ADMIN'
WHERE id = 'ID-DELL-ACCOUNT-VERIFICATO'
  AND enabled AND email_verified AND enrollment_status = 'APPROVED';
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

La successiva `V5__account_verification_and_approval.sql` mantiene gli account
preesistenti verificati e approvati, con i permessi completi, per preservarne
l’accesso. L’obbligo di verifica e valutazione riguarda le nuove registrazioni.
Anche gli amministratori preesistenti ricevono il popup alla prima apertura con
il nuovo client; la conferma viene poi conservata nell’account.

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

Produce APK, AAB, Compose di produzione, esempio ambiente e `SHA256SUMS.txt`
nella GitHub Release, quindi pubblica le immagini backend/web su GHCR. La release
2.0.1 ha `versionCode=6`; per i rilasci successivi incrementa il codice e mantieni
allineati catalogo Gradle, versione web e policy condivisa. Prima di pubblicare
vengono verificati anche il web e lo stack di produzione con Nginx.

Android non incorpora più l’URL del server: dalla versione 2.0.1 l’utente lo
configura nella prima schermata. Non passare `-PbackendBaseUrl` alla compilazione.
La configurazione OAuth resta sul server, con client Android registrati per le
firme abilitate: [Google e backup](Google-e-backup).

Sequenza operativa: verifiche → versione e policy condivisa → tag → APK firmato e
immagini GHCR disponibili → aggiornamento del server con Compose di produzione.

---

[Indice della documentazione](https://github.com/TatoniMatteo/DietReminder/wiki/Home)
