# Distribuzione e configurazione

Configurazione dello stack sul server e preparazione del client Android.

`backend/Dockerfile` costruisce il progetto con JDK 21 e produce un'immagine JRE 21
eseguita da un utente senza privilegi. Non include SDK Android, database locali,
chiavi di firma o `.env`. Compose attende PostgreSQL prima di avviare il backend
e controlla che API e database siano pronti.

```bash
docker build -f backend/Dockerfile -t registry.example.com/dietreminder/backend:1.3.0 .
docker push registry.example.com/dietreminder/backend:1.3.0
```

Sul server copia `compose.yaml` e prepara un `.env` dedicato: password database
nuova, `COMPOSE_PROFILES=` per disattivare Mailpit e parametri SMTP reali con
autenticazione e STARTTLS. SMTP è necessario per le nuove registrazioni, la verifica email e le notifiche
di approvazione, oltre al recupero password. Senza un mittente configurato le
nuove registrazioni vengono rifiutate; se SMTP è temporaneamente irraggiungibile,
i messaggi di registrazione restano in coda e vengono ritentati.
Lascia API e PostgreSQL su loopback e pubblica il backend attraverso un reverse
proxy HTTPS; configura l'URL HTTPS dell'app con `-PbackendBaseUrl=https://api.example.com/`.

Costruisci e pubblica anche il web con `docker build -f web/Dockerfile -t registry.example.com/dietreminder/web:1.3.0 .`.
Imposta `BACKEND_IMAGE=registry.example.com/dietreminder/backend:1.3.0` e
`WEB_IMAGE=registry.example.com/dietreminder/web:1.3.0` in `.env`, poi:

```bash
docker compose pull postgres backend web
docker compose up -d --no-build --wait postgres backend web
```

Esegui un backup prima di aggiornare l'immagine o applicare nuove migrazioni.
Per aggiornare la major di PostgreSQL serve una migrazione del volume o un
backup/ripristino: non basta cambiare il tag dell'immagine.

Per sviluppare il backend dall'IDE, avvia soltanto PostgreSQL, esporta `DB_PASSWORD`
e avvia `DietBackendApplication` con JDK 21. L'URL predefinito è
`jdbc:postgresql://localhost:5432/dietreminder`; `DB_URL` e `DB_USERNAME` lo rendono
configurabile. Arresta prima il backend Compose per liberare la porta 8080.

## Parametri operativi

| Variabile                                                       | Uso                                                 |
| --------------------------------------------------------------- | --------------------------------------------------- |
| `DB_URL`, `DB_USERNAME`, `DB_PASSWORD`                          | Connessione PostgreSQL del backend                  |
| `BACKEND_IMAGE`, `WEB_IMAGE`                                    | Immagini da distribuire con Compose                 |
| `BACKEND_BIND_ADDRESS`, `WEB_BIND_ADDRESS`                      | Interfacce esposte; predefinito loopback            |
| `COMPOSE_PROFILES`                                              | `dev` abilita Mailpit; vuoto in produzione          |
| `WEB_SECURE_COOKIES`                                            | `true` per il web pubblicato via HTTPS              |
| `SPRING_MAIL_*`, `SMTP_AUTH`, `SMTP_STARTTLS`, `AUTH_MAIL_FROM` | Verifica email, stato registrazione e recupero                          |
| `AUTH_SESSION_HOURS`                                            | Durata delle sessioni; predefinita 720 ore          |
| `AUTH_ATTEMPT_LIMIT`                                            | Tentativi per finestra di 15 minuti; predefinito 30 |
| `GOOGLE_*`                                                      | Accesso e backup opzionali: vedere la guida Google  |

I valori di esempio sono in `.env.example`; `.env` non va aggiunto al repository.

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
