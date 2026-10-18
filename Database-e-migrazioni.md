# Database e migrazioni

Persistenza server, evoluzione dello schema e copie di sicurezza.

PostgreSQL è l'unico database del server; Room resta la persistenza locale Android.
Transazioni, chiavi esterne e vincoli di unicità proteggono account e richieste
idempotenti. I dati Compose risiedono nel volume `dietreminder_postgres_data`.

Flyway applica all'avvio gli script in
`backend/src/main/resources/db/migration/`; Hibernate verifica lo schema senza
modificarlo. Aggiungi le evoluzioni con il prossimo numero libero (attualmente `V7__descrizione.sql`): non modificare una migrazione già applicata. Verifica le modifiche con
`:backend:integrationTest` prima di distribuirle.

Gli eventuali vecchi file H2 in `backend/data/` sono conservati e ignorati da Git
e Docker. Non vengono letti o convertiti automaticamente: il primo PostgreSQL è
vuoto. Per recuperare dati da H2 occorre un'importazione esplicita; conserva i
file originali finché non l'hai verificata.

Backup e ripristino, con servizi avviati e ripristino verso un database vuoto:

```bash
docker compose exec -T postgres sh -c 'pg_dump -U "$POSTGRES_USER" -d "$POSTGRES_DB" --no-owner --no-acl' > backup.sql
# Il file contiene dati personali: conservalo fuori dal repository.
docker compose exec -T postgres sh -c 'psql -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d "$POSTGRES_DB"' < backup.sql
```

## Verifica e approvazione degli account

La migrazione V5 aggiunge stato, verifica email, permessi, revisione e conferma del
benvenuto amministratore agli account. `enrollment_events` conserva la cronologia;
`account_mail_outbox` conserva i messaggi da inviare. I codici sono casuali e salvati
come hash in `account_tokens`, con scadenza e scopo `VERIFY_EMAIL`.

Decisioni e notifiche in uscita vengono salvate nella stessa transazione. Il
worker SMTP ritenta gli errori con attesa crescente fino a un’ora tra i tentativi;
le righe inviate vengono eliminate dopo 30 giorni. I messaggi di verifica scaduti
o invalidati sono eliminati dalla coda. La consegna può essere ripetuta se il
server si arresta dopo l’invio e prima della conferma nel database.

Il corpo dei messaggi di verifica contiene il codice necessario alla consegna:
proteggi accesso e backup del database. I codici usati e i relativi messaggi vengono
rimossi alla verifica. Non modificare manualmente stati o contatori per aggirare
la valutazione amministrativa.

La migrazione V6 aggiorna soltanto gli account già collegati a Google che erano
in `PENDING_EMAIL`: email verificata, stato `PENDING_APPROVAL` per gli utenti o
`APPROVED` per gli amministratori, revisione incrementata, evento e notifica
accodati. Rimuove i codici e le email di verifica di questi account. Le registrazioni
email/password conservano il requisito del codice.

## Database Android

Room è alla versione 10. `MIGRATION_9_10` aggiunge promemoria alle liste, categorie
e giorno d’acquisto agli alimenti e alle loro porzioni giornaliere. La migrazione
è incrementale; non è configurato un ripristino distruttivo automatico.
I database cloud sono separati per account e server. Conservare i dati locali non
equivale ad averli caricati nell’account: verificare lo stato di sincronizzazione.

## Verifica di un ripristino server

1. Conserva dump, versione dell’immagine e chiave di cifratura Google separatamente.
2. Prepara un PostgreSQL vuoto e isolato, senza sovrascrivere quello in uso.
3. Importa il dump con `ON_ERROR_STOP=1`.
4. Avvia la stessa versione del backend e controlla readiness, accesso e workspace.
5. Solo dopo la verifica pianifica il ripristino dell’ambiente di destinazione.

---

[Indice della documentazione](https://github.com/TatoniMatteo/DietReminder/wiki/Home)
