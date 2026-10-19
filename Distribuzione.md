# Distribuzione e configurazione

La distribuzione usa le immagini già pubblicate nel **GitHub Container Registry
(GHCR)** del repository: sul server servono Docker Engine e Docker Compose v2,
senza JDK, Node.js, Android SDK o compilazione dei sorgenti.

## Immagini e versioni

| Servizio | Immagine |
| --- | --- |
| Backend | `ghcr.io/tatonimatteo/dietreminder-backend` |
| Web | `ghcr.io/tatonimatteo/dietreminder-web` |

Le immagini sono associate ai [package del repository](https://github.com/TatoniMatteo/DietReminder/packages)
e vengono pubblicate dal workflow `Release` dopo la creazione della release
Android, sui tag Git `v*`. Per una release stabile sono disponibili i tag
`vX.Y.Z`, `X.Y.Z`, `latest` e `sha-<commit completo>`.
Attendi il completamento di entrambi i job di pubblicazione prima di distribuire.

I tag `2.0.0`, `v2.0.0` e `latest` di entrambi i package sono stati verificati su
GHCR. Per una distribuzione riproducibile usa la stessa versione esplicita per
backend e web; `latest` segue la release stabile più recente e può cambiare.
Le immagini attuali supportano **Linux amd64**; non è pubblicata una variante ARM64.
I package sono scaricabili pubblicamente, senza login.

## Preparazione del server

Crea una directory dedicata e salva il seguente file come `compose.yaml`.
Questo Compose usa soltanto immagini pubblicate, conserva PostgreSQL in un volume
persistente e non espone il database sull’host. Non contiene servizi di sviluppo.
Backend e web restano accessibili sull’host tramite loopback per il reverse proxy.

```yaml
name: dietreminder

services:
  postgres:
    image: postgres:17-bookworm
    environment:
      POSTGRES_DB: ${DB_NAME:-dietreminder}
      POSTGRES_USER: ${DB_USERNAME:-dietreminder}
      POSTGRES_PASSWORD: ${DB_PASSWORD:?Set DB_PASSWORD in .env}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U \"$$POSTGRES_USER\" -d \"$$POSTGRES_DB\""]
      interval: 5s
      timeout: 3s
      retries: 15
      start_period: 10s
    restart: unless-stopped

  backend:
    image: ghcr.io/tatonimatteo/dietreminder-backend:${RELEASE_TAG:-2.0.0}
    environment:
      DB_URL: jdbc:postgresql://postgres:5432/${DB_NAME:-dietreminder}
      DB_USERNAME: ${DB_USERNAME:-dietreminder}
      DB_PASSWORD: ${DB_PASSWORD:?Set DB_PASSWORD in .env}
      GOOGLE_CLIENT_ID: ${GOOGLE_CLIENT_ID:-}
      GOOGLE_CLIENT_SECRET: ${GOOGLE_CLIENT_SECRET:-}
      GOOGLE_DRIVE_REDIRECT_URI: ${GOOGLE_DRIVE_REDIRECT_URI:-http://localhost:8088/api/google/drive/callback}
      GOOGLE_TOKEN_ENCRYPTION_KEY: ${GOOGLE_TOKEN_ENCRYPTION_KEY:-}
      WEB_SECURE_COOKIES: ${WEB_SECURE_COOKIES:-true}
      AUTH_SESSION_HOURS: ${AUTH_SESSION_HOURS:-720}
      AUTH_ATTEMPT_LIMIT: ${AUTH_ATTEMPT_LIMIT:-30}
      AUTH_MAIL_FROM: ${AUTH_MAIL_FROM:-no-reply@dietreminder.local}
      SPRING_MAIL_HOST: ${SPRING_MAIL_HOST:-}
      SPRING_MAIL_PORT: ${SPRING_MAIL_PORT:-587}
      SPRING_MAIL_USERNAME: ${SPRING_MAIL_USERNAME:-}
      SPRING_MAIL_PASSWORD: ${SPRING_MAIL_PASSWORD:-}
      SPRING_MAIL_PROPERTIES_MAIL_SMTP_AUTH: ${SMTP_AUTH:-true}
      SPRING_MAIL_PROPERTIES_MAIL_SMTP_STARTTLS_ENABLE: ${SMTP_STARTTLS:-true}
    ports:
      - "${BACKEND_BIND_ADDRESS:-127.0.0.1}:${BACKEND_PORT:-8080}:8080"
    depends_on:
      postgres:
        condition: service_healthy
    healthcheck:
      test: ["CMD-SHELL", "wget -q -O - http://127.0.0.1:8080/actuator/health/readiness | grep -q '\"status\":\"UP\"'"]
      interval: 10s
      timeout: 5s
      retries: 12
      start_period: 60s
    stop_grace_period: 30s
    restart: unless-stopped

  web:
    image: ghcr.io/tatonimatteo/dietreminder-web:${RELEASE_TAG:-2.0.0}
    ports:
      - "${WEB_BIND_ADDRESS:-127.0.0.1}:${WEB_PORT:-8088}:8080"
    depends_on:
      backend:
        condition: service_healthy
    healthcheck:
      test: ["CMD-SHELL", "wget -q -O /dev/null http://127.0.0.1:8080/"]
      interval: 10s
      timeout: 3s
      retries: 10
      start_period: 10s
    restart: unless-stopped

volumes:
  postgres_data:
```

Nella stessa directory prepara un `.env` dedicato; sostituisci password, dominio e
parametri SMTP con quelli del tuo servizio:

```dotenv
RELEASE_TAG=2.0.0
DB_NAME=dietreminder
DB_USERNAME=dietreminder
DB_PASSWORD=SOSTITUISCI_CON_PASSWORD_CASUALE
COMPOSE_PROFILES=
WEB_SECURE_COOKIES=true
BACKEND_BIND_ADDRESS=127.0.0.1
BACKEND_PORT=8080
WEB_BIND_ADDRESS=127.0.0.1
WEB_PORT=8088
AUTH_MAIL_FROM=Memo Pasti <no-reply@example.com>
SPRING_MAIL_HOST=smtp.example.com
SPRING_MAIL_PORT=587
SPRING_MAIL_USERNAME=no-reply@example.com
SPRING_MAIL_PASSWORD=SOSTITUISCI_CON_PASSWORD_SMTP
SMTP_AUTH=true
SMTP_STARTTLS=true
GOOGLE_DRIVE_REDIRECT_URI=https://app.example.com/api/google/drive/callback
```

Proteggi `.env` con `chmod 600 .env` e non aggiungerlo al repository. Non usare
le credenziali di sviluppo di `.env.example`. I parametri `GOOGLE_*` sono opzionali:
per accesso Google e backup consulta [Google e backup](Google-e-backup).

Configura HTTPS sul reverse proxy: inoltra il traffico web alla porta locale
8088 e, per il client Android, pubblica le API dalla porta locale 8080.
`WEB_SECURE_COOKIES=true` richiede HTTPS nel browser.

SMTP è necessario per le nuove registrazioni, la verifica email, le notifiche
di approvazione e il recupero password. Senza un mittente configurato le nuove
registrazioni vengono rifiutate; se SMTP è temporaneamente irraggiungibile,
i messaggi di registrazione restano in coda e vengono ritentati.

## Avvio e verifica

Dalla directory che contiene `compose.yaml` e `.env`:

```bash
docker compose config --quiet
docker compose pull postgres backend web
docker compose up -d --no-build --wait postgres backend web
docker compose ps
curl --fail http://127.0.0.1:8080/actuator/health/readiness
curl --fail --output /dev/null http://127.0.0.1:8088/
```

Compose attende PostgreSQL prima di avviare il backend e la readiness delle API
prima di avviare il web. Flyway applica automaticamente le migrazioni al database.
Per diagnosticare un avvio fallito usa `docker compose logs --tail=100 backend web postgres`.

## Aggiornamenti e ripristino

Prima di aggiornare conserva un dump del database, la versione delle immagini e,
se usi Drive, la chiave `GOOGLE_TOKEN_ENCRYPTION_KEY`:

```bash
docker compose exec -T postgres sh -c 'pg_dump -U "$POSTGRES_USER" -d "$POSTGRES_DB" --no-owner --no-acl' > backup-prima-aggiornamento.sql
```

Imposta `RELEASE_TAG` in `.env` sulla nuova versione pubblicata per entrambi i
componenti, poi esegui nuovamente:

```bash
docker compose pull postgres backend web
docker compose up -d --no-build --wait postgres backend web
docker compose ps
```

Con `RELEASE_TAG=latest` gli stessi comandi scaricano l’ultima release stabile.
Per tornare a una versione precedente selezionane il tag e ripeti i comandi,
ma verifica prima la compatibilità dello schema: le migrazioni Flyway non vengono
annullate cambiando immagine. Se necessario ripristina anche il dump in un database
vuoto, come descritto in [Database e migrazioni](Database-e-migrazioni).

Il volume `dietreminder_postgres_data` sopravvive a `docker compose down`.
**Non usare `down --volumes` se vuoi conservare i dati.** Il nome del progetto
`dietreminder` deve restare invariato per riutilizzare lo stesso volume. Se parti
da un’installazione esistente, verifica dove sono conservati i dati e fai un dump
prima di passare a questo Compose: montare un nuovo volume non trasferisce i dati
precedenti. Una nuova major PostgreSQL richiede una migrazione o backup/ripristino;
non basta cambiare il tag dell’immagine. Cambiare `DB_PASSWORD` in `.env` non cambia
la password di un ruolo già presente nel database.

## Sviluppo locale

Per compilare i sorgenti e usare Mailpit segui [Avvio locale](Avvio-locale).
Il Compose del repository mantiene le sezioni `build` per lo sviluppo; per la
distribuzione usa il file sopra e `--no-build`.

Per sviluppare il backend dall’IDE, avvia soltanto PostgreSQL, esporta `DB_PASSWORD`
e avvia `DietBackendApplication` con JDK 21. L’URL predefinito è
`jdbc:postgresql://localhost:5432/dietreminder`; `DB_URL` e `DB_USERNAME` lo rendono
configurabile. L’avvio dall’IDE richiede che PostgreSQL sia esposto su loopback,
come nel Compose di sviluppo. Arresta prima il backend Compose per liberare la porta 8080.

## Parametri operativi

| Variabile                                                       | Uso                                                 |
| --------------------------------------------------------------- | --------------------------------------------------- |
| `DB_URL`, `DB_USERNAME`, `DB_PASSWORD`                          | Connessione PostgreSQL del backend                  |
| `RELEASE_TAG`                                                   | Tag GHCR comune a backend e web nel Compose di questa guida |
| `BACKEND_BIND_ADDRESS`, `WEB_BIND_ADDRESS`                      | Interfacce esposte; predefinito loopback            |
| `COMPOSE_PROFILES`                                              | `dev` abilita Mailpit; vuoto in produzione          |
| `WEB_SECURE_COOKIES`                                            | `true` per il web pubblicato via HTTPS              |
| `SPRING_MAIL_*`, `SMTP_AUTH`, `SMTP_STARTTLS`, `AUTH_MAIL_FROM` | Verifica email, stato registrazione e recupero                          |
| `AUTH_SESSION_HOURS`                                            | Durata delle sessioni; predefinita 720 ore          |
| `AUTH_ATTEMPT_LIMIT`                                            | Tentativi per finestra di 15 minuti; predefinito 30 |
| `GOOGLE_*`                                                      | Accesso e backup opzionali: vedere la guida Google  |

Il Compose di questa guida usa `RELEASE_TAG`; non legge `BACKEND_IMAGE` o `WEB_IMAGE`.
`DB_URL` viene costruito dal Compose usando `DB_NAME`; per un database esterno
modifica anche la configurazione del servizio. `.env.example` nel repository
contiene valori per lo sviluppo; `.env` non va aggiunto al repository.

## URL dell’APK

Il valore predefinito di `backendBaseUrl` è l’indirizzo HTTP dell’emulatore, anche
per la build release. Una build destinata agli utenti deve ricevere esplicitamente
l’URL HTTPS del servizio, con slash finale:

```bash
./gradlew :android:assembleRelease -PbackendBaseUrl=https://api.example.com/
```

Il workflow release attuale non passa ancora questo parametro: configurarlo e
validarlo prima di pubblicare un APK cloud. La release locale usa la firma debug
se non trova il keystore; il workflow GitHub verifica invece la presenza dei segreti.

## Limite attuale dietro proxy

Il rate limiter usa `remoteAddr`. Nello stack web Nginx inoltra le richieste ma il
backend non configura ancora una catena di proxy fidati: più utenti web possono
quindi condividere la stessa quota. Prima di un utilizzo pubblico occorre definire
e verificare questa configurazione; alzare la quota non risolve l’identificazione.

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
