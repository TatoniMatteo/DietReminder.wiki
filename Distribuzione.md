# Distribuzione: Cloudflare HTTPS e Nginx HTTP nel Compose

**Cloudflare gestisce HTTPS. Nginx fa parte del Compose e gestisce soltanto HTTP.**
Lo stack contiene quattro servizi: `nginx`, `web`, `backend` e `postgres`.
Soltanto `nginx` pubblica una porta sull’host; gli altri servizi comunicano sulla
rete interna Docker. Android e browser usano lo stesso URL pubblico HTTPS.

```text
Browser / Android
       │ HTTPS: https://dietreminder.matato.it.eu.org/
       ▼
   Cloudflare
       │ HTTP verso l’origine
       ▼
 nginx:80 (servizio del Compose)
       ├── /              → web:8080
       ├── /api/...       → backend:8080 → postgres:5432
       └── /healthz       → readiness backend/database
```

Non occorre installare Nginx sull’host. Nel container `nginx` non ci sono
`listen 443`, certificati, chiavi TLS o redirect verso HTTPS.

## File da preparare sul server

Servono Docker Engine e Docker Compose v2 su Linux amd64. Crea una directory con:

```text
compose.yaml
.env
nginx/
  default.conf
```

Le immagini applicative vengono scaricate da GHCR, senza compilazioni sul server.
La release 2.0.1 contiene anche un Compose con tre servizi e ingresso dal container
web; **per avere il servizio `nginx` esplicito usa il Compose completo riportato
qui sotto al posto di quell’allegato**. Le immagini applicative restano le stesse;
non occorre una nuova versione dell’APK.

### compose.yaml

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
    image: ghcr.io/tatonimatteo/dietreminder-backend:${RELEASE_TAG:-2.0.1}
    environment:
      DB_URL: jdbc:postgresql://postgres:5432/${DB_NAME:-dietreminder}
      DB_USERNAME: ${DB_USERNAME:-dietreminder}
      DB_PASSWORD: ${DB_PASSWORD:?Set DB_PASSWORD in .env}
      GOOGLE_CLIENT_ID: ${GOOGLE_CLIENT_ID:-}
      GOOGLE_CLIENT_SECRET: ${GOOGLE_CLIENT_SECRET:-}
      GOOGLE_DRIVE_REDIRECT_URI: ${GOOGLE_DRIVE_REDIRECT_URI:-http://localhost:8088/api/google/drive/callback}
      GOOGLE_TOKEN_ENCRYPTION_KEY: ${GOOGLE_TOKEN_ENCRYPTION_KEY:-}
      SERVER_FORWARD_HEADERS_STRATEGY: framework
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
    image: ghcr.io/tatonimatteo/dietreminder-web:${RELEASE_TAG:-2.0.1}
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

  nginx:
    image: nginx:stable-alpine
    ports:
      - "${HTTP_BIND_ADDRESS:-0.0.0.0}:${HTTP_PORT:-80}:80"
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      backend:
        condition: service_healthy
      web:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "nginx", "-t"]
      interval: 10s
      timeout: 3s
      retries: 5
    restart: unless-stopped

volumes:
  postgres_data:
```

Il container `web` include il server statico dell’immagine GHCR, ma resta interno.
Il servizio `nginx` è l’unico ingresso dello stack e inoltra direttamente le API
al backend. I nomi degli upstream vengono risolti nuovamente tramite DNS Docker
anche dopo la ricreazione dei container.

### nginx/default.conf

Crea la directory con `mkdir -p nginx` e salva il seguente file:

```nginx
map $http_x_forwarded_proto $public_scheme {
    default $scheme;
    http http;
    https https;
}

server {
    listen 80;
    server_name _;
    client_max_body_size 10m;

    resolver 127.0.0.11 valid=10s ipv6=off;
    set $web_upstream web:8080;
    set $backend_upstream backend:8080;

    proxy_http_version 1.1;
    proxy_set_header Host $http_host;
    proxy_set_header Forwarded "";
    proxy_set_header X-Forwarded-Host $http_host;
    proxy_set_header X-Forwarded-Port "";
    proxy_set_header X-Forwarded-Proto $public_scheme;
    proxy_set_header X-Forwarded-For $remote_addr;
    proxy_set_header X-Forwarded-Prefix "";
    proxy_read_timeout 60s;

    location /api/ {
        proxy_pass http://$backend_upstream;
    }
    location = /healthz {
        proxy_pass http://$backend_upstream/actuator/health/readiness;
    }
    location / {
        proxy_pass http://$web_upstream;
    }
}
```

`X-Forwarded-Proto` conserva il protocollo pubblico comunicato da Cloudflare,
anche se la connessione verso Nginx è HTTP. Nginx passa al backend gli header di
host e protocollo e sostituisce quelli di inoltro del client. [Header Cloudflare](https://developers.cloudflare.com/fundamentals/reference/http-headers/).

### .env

Per una nuova installazione prepara:

```dotenv
RELEASE_TAG=2.0.1
DB_NAME=dietreminder
DB_USERNAME=dietreminder
DB_PASSWORD=SOSTITUISCI_CON_PASSWORD_CASUALE
HTTP_BIND_ADDRESS=0.0.0.0
HTTP_PORT=80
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

Proteggi il file con `chmod 600 .env`. In un’installazione esistente conserva le
credenziali PostgreSQL effettive e la chiave `GOOGLE_TOKEN_ENCRYPTION_KEY`.
Per Google aggiungi i valori della guida [Google e backup](Google-e-backup).
SMTP deve essere reale: `smtp.example.com` è un segnaposto.

**`WEB_SECURE_COOKIES=true` resta corretto:** il browser usa HTTPS su Cloudflare,
anche se Nginx riceve HTTP. Android e Google OAuth devono usare il dominio pubblico
HTTPS, senza porte interne Docker o percorsi `/api/` nell’indirizzo del server.

## Collegamento Cloudflare → Nginx

La configurazione dipende dal collegamento già usato con Cloudflare:

- **Cloudflare Tunnel:** imposta come servizio di origine `http://nginx:80` se
  `cloudflared` condivide la rete Docker di questo stack. Se il connettore gira
  sull’host, puoi usare `http://127.0.0.1:8088` con `HTTP_BIND_ADDRESS=127.0.0.1`
  e `HTTP_PORT=8088`. Il tunnel termina davanti a Nginx, che rimane HTTP.
  [Servizi HTTP con Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/routing-to-tunnel/protocols/).
- **DNS con proxy Cloudflare verso un’origine HTTP:** il record deve essere
  proxied e puntare al server; la modalità SSL/TLS **Flexible** collega Cloudflare
  all’origine tramite HTTP. Il Compose espone di default la porta 80. Questo
  collegamento Cloudflare-origine è HTTP non cifrato; il browser rimane in HTTPS.
  [Modalità Flexible](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/flexible/).

Se vuoi reindirizzare gli accessi pubblici da HTTP a HTTPS, abilita **Always Use
HTTPS in Cloudflare**. Nginx rimane configurato per HTTP e non esegue redirect TLS.
[Always Use HTTPS](https://developers.cloudflare.com/ssl/edge-certificates/additional-options/always-use-https/).

Non impostare Full/Full (strict) su una connessione diretta a questo Nginx HTTP:
quelle modalità richiedono HTTPS all’origine. [Modalità Full](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/full/). Se usi già un Tunnel, mantieni la
configurazione del tunnel e punta il servizio di origine a Nginx in HTTP.

## Avvio e verifica

Dalla directory con `compose.yaml`, `.env` e `nginx/default.conf`:

```bash
docker compose config --quiet &&
docker compose pull postgres backend web nginx &&
docker compose up -d --no-build --wait postgres backend web nginx &&
docker compose ps
```

Con `HTTP_PORT=80`, verifica prima lo stack dall’host:

```bash
curl --fail http://127.0.0.1/healthz &&
curl --fail http://127.0.0.1/api/auth/providers &&
curl --fail --output /dev/null http://127.0.0.1/
```

Con `HTTP_PORT=8088`, usa `http://127.0.0.1:8088` negli stessi comandi.
Poi verifica il percorso pubblico attraverso Cloudflare:

```bash
curl --fail https://dietreminder.matato.it.eu.org/healthz &&
curl --fail https://dietreminder.matato.it.eu.org/api/auth/providers
```

La readiness deve restituire `{"status":"UP"}`. Per controllare la configurazione
e i log del servizio Nginx:

```bash
docker compose exec nginx nginx -t
docker compose logs --tail=100 nginx backend web postgres
```

Nell’app Android la prima schermata è **Configura il server**: inserisci
`https://dietreminder.matato.it.eu.org/`. Il telefono raggiunge Cloudflare, non
l’indirizzo HTTP interno di Nginx. Il cambio server richiede un nuovo accesso e
mantiene separate le cache per server/account.

## Aggiornare l’installazione esistente

Prima di sostituire il Compose, esegui il backup con lo stack attuale:

```bash
docker compose exec -T postgres sh -c 'pg_dump -U "$POSTGRES_USER" -d "$POSTGRES_DB" --no-owner --no-acl' > backup-prima-aggiornamento.sql
```

Conserva `.env`, dump e chiave Google. Sostituisci il Compose con quello di questa
pagina, aggiungi `nginx/default.conf` e imposta `HTTP_PORT` sulla porta raggiunta
da Cloudflare. Se quella porta è occupata, identifica il servizio che la usa
prima di avviare Nginx; non avviare anche un secondo Nginx sull’host sulla stessa porta.

`BACKEND_PORT`, `BACKEND_BIND_ADDRESS`, `WEB_PORT` e `WEB_BIND_ADDRESS` non vengono
più usati da questo Compose. Dopo l’avvio, `docker compose ps` deve mostrare una
sola porta pubblicata, appartenente al servizio `nginx`.

Il progetto resta `dietreminder` e il volume resta `dietreminder_postgres_data`,
montato in `/var/lib/postgresql/data`. Verifica dove si trovano i dati se lo stack
precedente non usava quel volume: montarne uno nuovo non trasferisce i dati.
`down` conserva il volume; **`down --volumes` lo elimina**. Cambiare la password
nel `.env` non cambia automaticamente quella del ruolo PostgreSQL già inizializzato.

Per aggiornamenti successivi modifica `RELEASE_TAG` per entrambi i componenti e
ripeti `pull` e `up --no-build --wait`. Puoi usare `latest`, ma un tag esplicito
consente di scegliere quando aggiornare. Attendi entrambi i job GHCR della release.
Le migrazioni Flyway vengono applicate all’avvio e non vengono annullate cambiando
immagine: per tornare indietro verifica lo schema e, se necessario, ripristina il
backup in un database vuoto. Vedi [Database e migrazioni](Database-e-migrazioni).

## Parametri principali

| Variabile | Uso |
| --- | --- |
| `RELEASE_TAG` | Tag GHCR comune a backend e web |
| `HTTP_BIND_ADDRESS`, `HTTP_PORT` | Unica porta HTTP pubblicata dal servizio `nginx` |
| `WEB_SECURE_COOKIES` | `true` con URL pubblico HTTPS Cloudflare |
| `DB_NAME`, `DB_USERNAME`, `DB_PASSWORD` | PostgreSQL interno e persistente |
| `SPRING_MAIL_*`, `SMTP_AUTH`, `SMTP_STARTTLS`, `AUTH_MAIL_FROM` | SMTP reale |
| `GOOGLE_*` | Credenziali server e callback pubblico HTTPS |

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
