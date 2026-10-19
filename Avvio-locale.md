# Avvio locale

Percorso consigliato per avviare web, API e Android dai sorgenti sul proprio computer.
Per installare le immagini già pubblicate su GitHub senza compilare, segui
[Distribuzione](Distribuzione).

Prerequisiti: Docker Engine con Docker Compose v2 o successivo; Android Studio
con SDK 37 ed emulatore Pixel 7a; JDK 21 per eseguire Gradle fuori da Docker.
La build del solo backend in Docker non richiede Java o Android SDK sul PC.

Dalla directory del progetto:

```bash
cp .env.example .env
# Modifica DB_PASSWORD in .env; non sovrascrivere un .env già configurato.
docker compose up -d --build --wait
```

Il primo avvio scarica le immagini e le dipendenze Gradle. I servizi sono:

| Servizio                           | Indirizzo locale                                |
| ---------------------------------- | ----------------------------------------------- |
| Web                                | http://localhost:8088                           |
| API                                | http://localhost:8080                           |
| Swagger UI                         | http://localhost:8080/swagger-ui/index.html     |
| OpenAPI JSON                       | http://localhost:8080/v3/api-docs               |
| Stato API e connessione database   | http://localhost:8080/actuator/health/readiness |
| PostgreSQL                         | `localhost:5432`, credenziali in `.env`         |
| Mailpit, casella email di sviluppo | http://localhost:8025                           |

Mailpit parte con il profilo `dev` già impostato in `.env.example`: raccoglie le
email di verifica, stato della registrazione e recupero password, senza inviarle a
indirizzi reali. Non serve un account email per lo sviluppo locale.

Al primo avvio Android apri **Configura il server** e, con APK debug ed emulatore,
inserisci `http://10.0.2.2:8088/`: web e API passano da Nginx sulla stessa porta.
Puoi anche scegliere la modalità locale senza configurare un server.

Apri il progetto in Android Studio, seleziona il modulo `android`, avvia il Pixel
7a da Device Manager ed esegui l'app. Registra un account nella schermata di login. Su un database vuoto il primo
account diventa amministratore: leggi il codice su Mailpit e conferma l’email
prima di accedere. Apparirà il popup con poteri e responsabilità. Gli account
successivi verificano l’email e attendono poi l’approvazione nel pannello web
**Amministrazione → Utenti**.
Per l’emulatore Android `10.0.2.2` indica il PC host. L’APK non incorpora un URL
predefinito: l’indirizzo è scelto dall’utente e salvato sul dispositivo.
Lo stile compatto si sceglie nelle impostazioni dell'app.

In alternativa, con emulatore già avviato e SDK configurato:

```bash
./gradlew :android:installDebug
adb shell am start -n it.matato.dietreminder/.MainActivity
```

Per un dispositivo fisico collegato via USB:

```bash
adb reverse tcp:8088 tcp:8088
./gradlew :android:installDebug
# In Configura il server inserisci http://127.0.0.1:8088/
```

Per log, arresto e successivi avvii:

```bash
docker compose logs -f backend
docker compose down
docker compose up -d --wait
```

`down` conserva il volume PostgreSQL. **Non aggiungere `--volumes` se vuoi
conservare i dati.** Cambiare DB_PASSWORD in `.env` non cambia la password di un
ruolo già creato in un volume esistente: aggiorna anche il ruolo PostgreSQL.

## Solo sviluppo web

Per sviluppare con aggiornamento immediato, avvia il backend Docker e poi:

```bash
npm --prefix web ci
npm --prefix web run dev
```

Apri http://localhost:5173. Servono Node.js 22.12+ o 24 e npm. Vite inoltra le
richieste API a `localhost:8080`. Con OAuth configura anche l'origine e il
redirect di sviluppo in Google Cloud. In produzione usa HTTPS e imposta
`WEB_SECURE_COOKIES=true`; il valore `false` in `.env.example` serve per HTTP locale.

## Problemi frequenti

| Sintomo                                          | Controllo                                                                  |
| ------------------------------------------------ | -------------------------------------------------------------------------- |
| Compose segnala `DB_PASSWORD` mancante           | Crea `.env` da `.env.example` e imposta la password                        |
| Android non raggiunge il server                  | Emulatore: `10.0.2.2`; telefono USB: `adb reverse` e URL `127.0.0.1`       |
| Cookie web non mantenuto in HTTP locale          | `WEB_SECURE_COOKIES=false`; in HTTPS di produzione usa `true`              |
| Recupero password senza email                    | Profilo `dev`, servizio `mail` attivo, casella Mailpit sulla porta 8025    |
| Accesso PostgreSQL fallisce dopo cambio password | La variabile non aggiorna le credenziali del volume esistente              |
| OAuth non compare                                | Verifica credenziali Google e ricrea backend/web; consulta la guida Google |

---

[Indice della documentazione](https://github.com/TatoniMatteo/DietReminder/wiki/Home)
