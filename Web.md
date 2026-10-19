# Applicazione web

Interfaccia browser, sessioni e sviluppo del frontend.

Il modulo `web/` usa React, TypeScript e Vite. È separato dai moduli JVM: si
costruisce con npm e viene distribuito in un container Nginx senza privilegi.
Con `docker compose up -d --build --wait` parte insieme al backend:

**http://localhost:8088**

Comprende settimana, creazione/modifica di piani e pasti con ingredienti, liste
della spesa, profilo, tema chiaro/scuro, densità compatta e backup Google Drive.
Android e web usano le stesse API e lo stesso workspace. Le scritture verificano
la revisione del workspace: se un altro dispositivo modifica i dati, il server
rifiuta il salvataggio obsoleto e chiede di ricaricare.

Le sessioni web sono cookie HttpOnly con protezione CSRF; i token non vengono
salvati in localStorage. Le sole preferenze grafiche restano nel browser.
Nginx inoltra `/api/` al backend, quindi non serve abilitare CORS. In produzione
la configurazione della wiki aggiunge un servizio `nginx` HTTP dedicato nel
Compose: web, API e `/healthz` usano il suo ingresso unico. Cloudflare gestisce
HTTPS pubblico; web, backend e PostgreSQL restano sulla rete Docker interna.
Vedi [Distribuzione](Distribuzione) per immagini GHCR, HTTPS e aggiornamenti, e
[Google e backup](Google-e-backup) per OAuth web e Android.

Per sviluppare con aggiornamento immediato, avvia il backend Docker e poi:

```bash
npm --prefix web ci
npm --prefix web run dev
```

Apri http://localhost:5173. Servono Node.js 22.12+ o 24 e npm. Vite inoltra le
richieste API a `localhost:8080`. Con OAuth configura anche l'origine e il
redirect di sviluppo in Google Cloud. In produzione usa HTTPS e imposta
`WEB_SECURE_COOKIES=true`; il valore `false` in `.env.example` serve per HTTP locale.

```bash
npm --prefix web run format:check
npm --prefix web test
npm --prefix web run build
# Stack Docker già avviato; crea un account utente di test nel database locale.
npx --prefix web playwright install chromium
npm --prefix web run test:e2e
```

I test browser verificano il flusso utente sul backend reale. La verifica grafica
dell'amministrazione usa risposte simulate e non assegna ruoli nel database locale;
i permessi e le azioni amministrative sono testati sul PostgreSQL temporaneo dei
test di integrazione. La CI esegue entrambe le verifiche.

---

[Indice della documentazione](https://github.com/TatoniMatteo/DietReminder/wiki/Home)
