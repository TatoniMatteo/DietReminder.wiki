# Distribuzione: web e API su un unico indirizzo

Dalla versione **2.0.1** lo stack di produzione usa le immagini GHCR del repository
e pubblica una sola porta: **Nginx nel container web** serve il frontend e inoltra
`/api/` al backend sulla rete Docker. Backend e PostgreSQL non pubblicano porte
sull’host. Android e browser usano lo stesso URL pubblico.

```text
https://dietreminder.matato.it.eu.org/
  /             → Nginx → webapp
  /api/...      → Nginx → backend:8080 → PostgreSQL
  /healthz      → Nginx → readiness backend/database
```

## Prima installazione

Servono Docker Engine e Docker Compose v2 su Linux amd64. Non occorrono JDK,
Node.js, Android SDK o compilazione dei sorgenti. Le immagini pubbliche sono:

| Componente | Immagine |
| --- | --- |
| Backend | `ghcr.io/tatonimatteo/dietreminder-backend:2.0.1` |
| Web/Nginx | `ghcr.io/tatonimatteo/dietreminder-web:2.0.1` |

In una nuova directory scarica i file allegati alla release:

```bash
curl --fail --location --output compose.yaml https://github.com/TatoniMatteo/DietReminder/releases/download/v2.0.1/compose.yaml
curl --fail --location --output production.env.example https://github.com/TatoniMatteo/DietReminder/releases/download/v2.0.1/production.env.example
cp production.env.example .env
chmod 600 .env
```

Il file corrisponde a [`compose.production.yaml`](https://github.com/TatoniMatteo/DietReminder/blob/master/compose.production.yaml)
nel repository. L’esempio ambiente è [`.env.production.example`](https://github.com/TatoniMatteo/DietReminder/blob/master/.env.production.example).
`compose.yaml` nel repository principale serve invece allo sviluppo dai sorgenti.

Modifica `.env` prima dell’avvio:

```dotenv
RELEASE_TAG=2.0.1
DB_NAME=dietreminder
DB_USERNAME=dietreminder
DB_PASSWORD=SOSTITUISCI_CON_PASSWORD_CASUALE
WEB_BIND_ADDRESS=127.0.0.1
WEB_PORT=8088
WEB_SECURE_COOKIES=true
AUTH_MAIL_FROM=Memo Pasti <no-reply@dietreminder.it>
SPRING_MAIL_HOST=INSERISCI_IL_SERVER_SMTP_REALE
SPRING_MAIL_PORT=587
SPRING_MAIL_USERNAME=INSERISCI_UTENTE_SMTP
SPRING_MAIL_PASSWORD=INSERISCI_PASSWORD_SMTP
SMTP_AUTH=true
SMTP_STARTTLS=true
GOOGLE_DRIVE_REDIRECT_URI=https://dietreminder.matato.it.eu.org/api/google/drive/callback
```

Per accesso Google e backup aggiungi i valori descritti in [Google e backup](Google-e-backup).
SMTP serve per registrazione email/password, verifica, approvazione e recupero:
`smtp.example.com` è un segnaposto, non un servizio funzionante.

## HTTPS e unica porta pubblica

Configura il tuo reverse proxy HTTPS verso **`http://127.0.0.1:8088` per tutto il sito**,
compresi `/api/` e `/healthz`. Non creare un inoltro separato alla porta del backend.
Il proxy deve preservare `Host` e impostare `X-Forwarded-Proto` sul protocollo pubblico.
Con Nginx già installato sull’host, il blocco HTTPS del dominio può includere:

```nginx
location / {
    proxy_pass http://127.0.0.1:8088;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-For $remote_addr;
    client_max_body_size 10m;
}
```

Certificato e blocco `listen 443 ssl` restano quelli del tuo gestore HTTPS.
Se il reverse proxy gira in un altro container o su un’altra macchina, configura
l’interfaccia/rete raggiungibile da quel proxy; `127.0.0.1` è riferito all’host Docker.

Nginx risolve nuovamente il nome `backend` tramite DNS Docker, quindi continua a
inoltrare le API dopo la ricreazione del container backend. Il backend di produzione
interpreta gli header inoltrati soltanto nella configurazione con API interne.
Nginx sostituisce gli header di identità del client ricevuti da Internet; dietro
un ulteriore proxy HTTPS il rate limiter vede l’indirizzo di quel proxy. Per quote
per singolo utente/IP dietro ulteriori proxy, configura una catena fidata con i
soli indirizzi dei tuoi proxy, prima di abilitare l’interpretazione di IP esterni.

## Avvio e verifica

```bash
docker compose config --quiet &&
docker compose pull postgres backend web &&
docker compose up -d --no-build --wait postgres backend web &&
docker compose ps &&
curl --fail http://127.0.0.1:8088/healthz &&
curl --fail http://127.0.0.1:8088/api/auth/providers &&
curl --fail --output /dev/null http://127.0.0.1:8088/
```

La readiness restituisce `{"status":"UP"}`. Dall’esterno verifica anche
`https://dietreminder.matato.it.eu.org/healthz`. Per i log:

```bash
docker compose logs --tail=100 backend web postgres
```

In Android 2.0.1 la **prima schermata è Configura il server**. Inserisci
`https://dietreminder.matato.it.eu.org/`, salva e accedi. L’indirizzo non deve
contenere `/api/`, porte interne Docker o `localhost`. È salvato sul dispositivo;
lo puoi cambiare dalle impostazioni account. Il cambio server richiede un nuovo
accesso e conserva cache separate per server/account. È disponibile anche la
modalità locale senza server. Non occorre ricompilare l’APK per cambiare dominio.

## Aggiornare un’installazione esistente

1. Esegui il backup **con il Compose precedente ancora in uso**:

   ```bash
   docker compose exec -T postgres sh -c 'pg_dump -U "$POSTGRES_USER" -d "$POSTGRES_DB" --no-owner --no-acl' > backup-prima-aggiornamento.sql
   ```

2. Conserva `.env`, dump e `GOOGLE_TOKEN_ENCRYPTION_KEY`. Non copiare l’esempio sopra
   un `.env` già configurato: mantieni la password PostgreSQL effettiva.
3. Sostituisci il Compose con quello di produzione della release e imposta
   `RELEASE_TAG=2.0.1` nel tuo `.env`. Aggiorna il reverse proxy affinché tutto passi
   dalla porta web. `BACKEND_PORT` e `BACKEND_BIND_ADDRESS` non vengono più usati.
4. Esegui i comandi di avvio sopra. Flyway applica le migrazioni all’avvio.

Il progetto continua a chiamarsi `dietreminder` e il volume PostgreSQL resta
`dietreminder_postgres_data`, montato in `/var/lib/postgresql/data`. Verifica la
provenienza dei dati prima di passare da un Compose senza volume persistente:
montare un volume nuovo non trasferisce i dati precedenti. `down` conserva il
volume; **`down --volumes` lo elimina**. Cambiare `DB_PASSWORD` in `.env` non cambia
la password di un ruolo già inizializzato.

Per gli aggiornamenti successivi seleziona lo stesso tag di versione per entrambi
i componenti con `RELEASE_TAG`, poi esegui `pull` e `up --no-build --wait`.
`latest` segue la release stabile più recente; un tag esplicito consente di scegliere
quando aggiornare. Sono pubblicati anche `vX.Y.Z` e `sha-<commit completo>`.
Attendi entrambi i job GHCR del workflow `Release` prima di aggiornare.

Per tornare a una versione precedente verifica prima la compatibilità dello
schema: le migrazioni non si annullano cambiando immagine. Se necessario ripristina
il dump in un database vuoto: [Database e migrazioni](Database-e-migrazioni).
Per una nuova major PostgreSQL serve una migrazione o backup/ripristino.

## Parametri principali

| Variabile | Uso |
| --- | --- |
| `RELEASE_TAG` | Stesso tag GHCR per backend e web |
| `DB_NAME`, `DB_USERNAME`, `DB_PASSWORD` | Database persistente; `DB_URL` è composto internamente |
| `WEB_BIND_ADDRESS`, `WEB_PORT` | Unica porta pubblicata da Docker |
| `WEB_SECURE_COOKIES` | `true` per il sito HTTPS |
| `SPRING_MAIL_*`, `SMTP_AUTH`, `SMTP_STARTTLS`, `AUTH_MAIL_FROM` | SMTP reale |
| `GOOGLE_*` | Accesso e backup, configurati solo sul backend |
| `AUTH_SESSION_HOURS`, `AUTH_ATTEMPT_LIMIT` | Durata sessioni e quota autenticazione |

Il Compose di produzione non usa `BACKEND_IMAGE`, `WEB_IMAGE` o il profilo Mailpit.
Per sviluppare usa [Avvio locale](Avvio-locale); HTTP locale è ammesso soltanto
nell’APK debug per `localhost`, `127.0.0.1` e l’host emulatore `10.0.2.2`.

## Aspetto delle notifiche email

Verifica email, attesa approvazione, approvazione, rifiuto, benvenuto amministratore
e recupero password condividono un template HTML con logo incorporato, palette
verde, card leggibile su mobile e istruzioni sul passo successivo. Le email con
codice ne evidenziano valore e scadenza; quelle di rifiuto includono la motivazione.

Ogni messaggio include una versione testuale alternativa. Il logo è un allegato
inline CID, senza download di immagini esterne, font remoti o script. I contenuti
dinamici sono codificati per evitare l’inserimento di HTML dalle motivazioni.
Il mittente resta configurabile con `AUTH_MAIL_FROM`.

Il template è in `NotificationTemplates.kt`; il logo PNG in
`backend/src/main/resources/mail/logo.png` deriva da `branding/logo.svg`.
L’aspetto può variare tra client email: layout a tabelle e stili inline riducono
le differenze. Il collaudo locale con Mailpit verifica HTML, testo e immagine.

---

[Indice della documentazione](https://github.com/TatoniMatteo/DietReminder/wiki/Home)
