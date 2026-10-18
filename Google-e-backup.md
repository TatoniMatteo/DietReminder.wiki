# Google: accesso e backup

Configurazione opzionale per operatori e comportamento per gli utenti.

Senza credenziali Google gli altri accessi restano operativi. I client mostrano
le funzionalità Google solo quando configurate: non esistono account o token di
produzione simulati. Il client ID pubblico viene letto dal backend; client secret
e refresh token non vengono inviati ad Android o al browser.

Configurazione nel tuo progetto Google Cloud:

1. Configura il consenso OAuth e aggiungi gli utenti di prova finché l'app è in test.
2. Abilita **Google Drive API**. Per il backup viene richiesto soltanto lo scope
   `https://www.googleapis.com/auth/drive.appdata`, oltre a identità ed email.
3. Crea un client OAuth **Applicazione web**. Aggiungi l'origine
   `http://localhost:8088` e il redirect esatto
   `http://localhost:8088/api/google/drive/callback`.
4. Crea un client OAuth **Android**, nello stesso progetto, con package
   `it.matato.dietreminder` e SHA-1 del certificato di firma. Per vedere quello
   debug usa `./gradlew :android:signingReport`; configura anche quello release
   prima di distribuire l'APK. Sul Pixel usa un'immagine con Google Play e un
   account Google configurato.
5. Compila `.env`:

```dotenv
GOOGLE_CLIENT_ID=client-web.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=secret-del-client-web
GOOGLE_DRIVE_REDIRECT_URI=http://localhost:8088/api/google/drive/callback
GOOGLE_TOKEN_ENCRYPTION_KEY=chiave-base64-di-32-byte
```

In produzione registra anche l’origine HTTPS del web e il callback HTTPS
`https://tuo-dominio/api/google/drive/callback`, impostando lo stesso valore in
`GOOGLE_DRIVE_REDIRECT_URI`.

Genera la chiave una volta con `openssl rand -base64 32`. Conservala separatamente
dal backup database e riutilizzala ai successivi avvii. Se la perdi, dovrai
ricollegare Google Drive; le copie su Drive restano disponibili dopo una nuova
autorizzazione. Se una chiave è già presente in `.env`, conservala. Client ID e secret devono
provenire dal tuo progetto Google Cloud.

```bash
docker compose up -d --force-recreate backend web
# Per il callback HTTP localhost aperto nel browser dell'emulatore:
adb reverse tcp:8088 tcp:8088
```

Android usa Credential Manager; il web usa Google Identity Services. Il backend
verifica firma, emittente, destinatario, scadenza, email verificata e nonce monouso.
Se esiste già un account con la stessa email, accedi prima con la password e usa
**Collega Google** nelle impostazioni: non vengono collegati account per sola
coincidenza di email.

**Con Google non viene mai richiesto il codice di verifica email di Diet Reminder.**
Il backend accetta soltanto token Google validi con `email_verified=true` e nonce
monouso: firma, destinatario e scadenza continuano a essere verificati.

Un nuovo utente Google passa direttamente a **In attesa di approvazione**; serve
comunque la decisione dell’amministratore e l’assegnazione dei permessi. Il primo
account di una nuova installazione, invece, è già amministratore e accede subito,
con il popup che ne spiega poteri e responsabilità.

Gli account Google che attendevano il codice nel flusso precedente vengono
aggiornati dalla migrazione V6, senza richiedere conferme manuali. I vecchi codici
sono invalidati e viene accodata una notifica del nuovo stato.

Il consenso per Drive è separato dall'accesso. Dalle impostazioni puoi collegarlo,
creare una copia, ripristinarla, eliminarla o scollegare l'account. L'autorizzazione
usa state monouso e PKCE; i refresh token sono cifrati con AES-GCM e vincolati
all'account. Le copie sono nella cartella privata `appDataFolder`, senza accesso
agli altri documenti dell'utente. Ogni copia appartiene a uno specifico account
Diet Reminder e include workspace e profilo; non include sessioni, credenziali,
preferenze grafiche o promemoria locali del dispositivo.

Il ripristino richiede conferma, controlla la revisione e aggiorna workspace e
profilo in una transazione. Android sincronizza prima di creare o ripristinare
una copia e blocca l'operazione in presenza di modifiche in conflitto. Fino a 50
copie sono mostrate per account: elimina le vecchie copie quando non servono.

Riferimenti: [Credential Manager](https://developer.android.com/identity/sign-in/credential-manager-siwg-implementation),
[verifica Google ID token](https://developers.google.com/identity/gsi/web/guides/verify-google-id-token),
[cartella privata Drive](https://developers.google.com/workspace/drive/api/guides/appdata).

---

[Indice della documentazione](https://github.com/TatoniMatteo/DietReminder/wiki/Home)
