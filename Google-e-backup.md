# Google: configurare webapp, Android e backup Drive

Questa guida configura **lo stesso server** per accesso Google dal browser e da
Android. Gli utenti non devono creare credenziali: il gestore configura Google
Cloud e `.env`; Android legge il client ID pubblico dal server scelto nella prima
schermata. Client secret e chiave di cifratura restano sul backend.

Gli esempi usano il dominio di produzione:

```text
URL web e server Android: https://dietreminder.matato.it.eu.org/
Origine JavaScript:      https://dietreminder.matato.it.eu.org
Callback Drive:          https://dietreminder.matato.it.eu.org/api/google/drive/callback
```

Cloudflare gestisce HTTPS pubblico; il servizio `nginx` nel Compose riceve HTTP
e inoltra web e API sulla rete Docker. Le origini e i callback Google restano
**HTTPS sul dominio Cloudflare**. Non registrare su Google l’indirizzo HTTP di
Nginx, le porte interne Docker o `http://backend:8080`. Vedi [Distribuzione](Distribuzione).

## 1. Progetto e consenso Google

Apri [Google Cloud Console](https://console.cloud.google.com/) e usa **un unico
progetto** per tutti i client OAuth di questa installazione.

In **Google Auth Platform** configura il nome dell’app, email di assistenza,
audience e contatti. Aggiungi homepage e privacy policy reali e verifica i domini
richiesti dalla console. Per account personali usa l’audience esterna; se lasci
l’app in Testing aggiungi esplicitamente gli account Google degli utenti di prova.
Per renderla disponibile agli utenti finali completa la pubblicazione e le eventuali
verifiche richieste da Google. [Requisiti OAuth di produzione](https://developers.google.com/identity/protocols/oauth2/production-readiness/policy-compliance).

Abilita **Google Drive API** in **API e servizi → Libreria** se vuoi i backup.
Negli ambiti del consenso configura `openid`, email/profilo e
`https://www.googleapis.com/auth/drive.appdata`. Quest’ultimo permette di gestire
solo i dati privati dell’app; non serve il permesso di accesso completo a Drive.
[Ambiti ufficiali Drive](https://developers.google.com/workspace/drive/api/guides/api-specific-auth).

## 2. Client OAuth Applicazione web

In **Google Auth Platform → Client** crea un client di tipo **Applicazione web**,
per esempio “Memo Pasti server”. Nelle interfacce meno recenti la creazione è in
**API e servizi → Credenziali → Crea credenziali → ID client OAuth**.

| Campo | Valore per questa installazione |
| --- | --- |
| Origini JavaScript autorizzate | `https://dietreminder.matato.it.eu.org` |
| URI di reindirizzamento autorizzati | `https://dietreminder.matato.it.eu.org/api/google/drive/callback` |

L’origine contiene schema e host, senza percorsi. Il callback deve coincidere
esattamente con `GOOGLE_DRIVE_REDIRECT_URI`, compresi schema, host, porta e percorso.
Il callback è usato per autorizzare i backup Drive dal browser di entrambi i client;
l’accesso web usa Google Identity Services. [Configurazione ufficiale web](https://developers.google.com/identity/gsi/web/guides/get-google-api-clientid).

Conserva **client ID web** e **client secret web**: sono i valori da inserire nel
server. Non usare come `GOOGLE_CLIENT_ID` l’ID del client Android.

Per sviluppo locale aggiungi anche le origini effettivamente usate,
`http://localhost:8088` ed eventualmente `http://localhost:5173`, e il callback
`http://localhost:8088/api/google/drive/callback`. Usa un ambiente locale separato
dalla produzione.

## 3. Client OAuth Android e certificato dell’APK

Nello **stesso progetto Google Cloud**, crea un client OAuth di tipo **Android**:

| Campo | Valore |
| --- | --- |
| Nome | Memo Pasti Android release |
| Nome pacchetto | `it.matato.dietreminder` |
| SHA-1 | Impronta del certificato che firma l’APK installato |

Per l’APK scaricato dalla release GitHub usa il certificato di **quell’APK**, non
il certificato debug del tuo computer. Per l’[APK ufficiale 2.0.1](https://github.com/TatoniMatteo/DietReminder/releases/download/v2.0.1/DietReminder-v2.0.1.apk),
la firma e i checksum sono stati verificati e lo **SHA-1 del certificato** è:

```text
27:81:B6:0B:DB:39:CB:EB:A8:E4:76:FD:6C:DA:72:96:16:16:C0:AB
```

Puoi copiarlo nel client OAuth Android per questa release. Per APK firmati da te
o distribuiti con una firma diversa, estrai invece l’impronta del loro certificato. Con Android SDK Build Tools e `apksigner`
disponibile nel PATH:

```bash
apksigner verify --print-certs DietReminder-v2.0.1.apk
```

Copia il valore della riga **Signer #1 certificate SHA-1 digest**. Non è l’hash
SHA-256 del file pubblicato in `SHA256SUMS.txt`: quello verifica il download.
Per compilazioni locali puoi usare:

```bash
./gradlew :android:signingReport
```

Se vuoi provare anche l’APK debug, crea **un altro client Android** con lo stesso
package e lo SHA-1 debug. Se distribuisci tramite Google Play App Signing, registra
anche lo SHA-1 del certificato di firma dell’app indicato da Play Console, distinto
quando applicabile dalla chiave di upload. Una nuova firma richiede una nuova
registrazione OAuth per quella coppia package/certificato.

Android usa Credential Manager e richiede il **client ID web come server client ID**;
il client Android autorizza la coppia package/certificato. L’app lo fa già leggendo
`/api/auth/providers`: non occorrono ID incorporati nell’APK, file
`google-services.json` o un progetto Firebase per questo flusso.
[Implementazione ufficiale Credential Manager](https://developer.android.com/identity/sign-in/credential-manager-siwg-implementation).

## 4. Variabili sul server

Nel `.env` di produzione imposta:

```dotenv
GOOGLE_CLIENT_ID=ID_DEL_CLIENT_WEB.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=SEGRETO_DEL_CLIENT_WEB
GOOGLE_DRIVE_REDIRECT_URI=https://dietreminder.matato.it.eu.org/api/google/drive/callback
GOOGLE_TOKEN_ENCRYPTION_KEY=CHIAVE_BASE64_DI_32_BYTE
WEB_SECURE_COOKIES=true
```

Genera la chiave **una volta sola**, se non esiste già:

```bash
openssl rand -base64 32
```

La chiave cifra i refresh token Drive nel database. Conservala insieme alle
informazioni necessarie al ripristino, separatamente dal dump; mantienila negli
aggiornamenti. Se viene persa o sostituita occorre ricollegare Drive. Non inserire
client secret o chiave nelle impostazioni Android o nei sorgenti web.

Il solo accesso Google richiede `GOOGLE_CLIENT_ID`; per i backup devono essere
presenti anche client secret, callback e chiave di cifratura, oltre alla Drive API
abilitata e al consenso appropriato.

Applica la configurazione senza compilare nuove immagini:

```bash
docker compose up -d --no-build --force-recreate --wait backend web &&
curl --fail https://dietreminder.matato.it.eu.org/api/auth/providers
```

Con accesso e backup configurati la risposta include:

```json
{
  "clientId": "ID_DEL_CLIENT_WEB.apps.googleusercontent.com",
  "signInEnabled": true,
  "driveEnabled": true,
  "firstRegistrationRequired": true
}
```

`firstRegistrationRequired` diventa `false` quando esiste almeno un account.
I flag indicano che i parametri necessari sono presenti: completa anche le prove
reali di accesso e backup per verificare credenziali, certificato e consenso.

## 5. Prova della webapp

1. Apri `https://dietreminder.matato.it.eu.org/` e verifica che non ci siano errori HTTPS.
2. Seleziona **Continua con Google** e usa un account ammesso dal consenso OAuth.
3. Se un account email/password esiste già con la stessa email, accedi con la
   password e scegli **Collega Google** nelle impostazioni. Il server non collega
   automaticamente due account soltanto perché hanno la stessa email.
4. Un nuovo utente Google ha già l’email verificata: non riceve un codice Diet
   Reminder, ma attende l’approvazione dell’amministratore. Su database vuoto il
   primo account diventa amministratore.

## 6. Prova dell’app Android

1. Installa l’APK **2.0.1 o successivo** dalla release GitHub.
2. Nella prima schermata **Configura il server** inserisci
   `https://dietreminder.matato.it.eu.org/` e premi **Salva e continua**.
3. Seleziona **Continua con Google** e scegli un account sul dispositivo.
4. Accedi con lo stesso account usato nel web: deve apparire lo stesso piano/spesa,
   nel rispetto dei permessi assegnati.

Servono Google Play Services e un account Google sul dispositivo. Per un emulatore
usa un’immagine Google Play. Dalle impostazioni account puoi cambiare server;
l’app richiede un nuovo accesso e non invia il token del server precedente a quello
nuovo. Il nuovo server deve avere a sua volta il progetto OAuth configurato per
il certificato di questo APK.

## 7. Backup Drive: consenso separato

Dopo l’accesso apri le impostazioni backup e scegli **Collega Google Drive**.
Android apre il browser e il backend gestisce il callback HTTPS, come per il web:
non serve un redirect con schema Android personalizzato. Dopo il messaggio di
completamento torna all’app e aggiorna lo stato del collegamento.

Prova creazione, elenco e ripristino di una copia, preferibilmente con un account
di prova. Il ripristino sostituisce i dati cloud dopo conferma e controllo della
revisione; Android sincronizza prima e blocca l’azione in presenza di conflitti.

Le copie sono nella cartella privata `appDataFolder`, invisibile nella normale
lista documenti Drive. Contengono workspace e profilo, non sessioni, credenziali,
preferenze grafiche o promemoria locali. Ogni copia è associata al proprio account
Diet Reminder. [Dati privati dell’app su Drive](https://developers.google.com/workspace/drive/api/guides/appdata).

In Testing per un’app esterna i refresh token possono scadere dopo sette giorni
quando sono richiesti ambiti oltre alla sola identità, come Drive: per un uso
continuativo completa la pubblicazione OAuth. [Scadenza dei refresh token](https://developers.google.com/identity/protocols/oauth2#expiration).

## Risoluzione problemi

| Sintomo | Controllo |
| --- | --- |
| Pulsante Google assente | URL server Android corretto; `/api/auth/providers` raggiungibile; `GOOGLE_CLIENT_ID` presente; backend ricreato |
| Web funziona, Android fallisce | Client Android nello stesso progetto del client web; package esatto; SHA-1 dell’APK realmente installato; Play Services/account disponibili |
| `origin_mismatch` | Origine JavaScript del sito esatta, comprese schema e porta; usa il client web |
| `redirect_uri_mismatch` | Callback registrato identico a `GOOGLE_DRIVE_REDIRECT_URI`; percorso `/api/google/drive/callback` inoltrato a Nginx |
| Google rifiuta l’utente | Audience, utenti di prova e stato di pubblicazione OAuth |
| Accesso riuscito, dati bloccati | Stato di approvazione e permessi dell’account Diet Reminder |
| `GOOGLE_LINK_REQUIRED` | Accedi prima con password e collega Google dalle impostazioni |
| Accesso funziona, Drive no | Drive API, client secret, ambito `drive.appdata`, callback, chiave AES e consenso separato |
| Drive si scollega dopo pochi giorni | Stato Testing e scadenza refresh token; controlla anche eventuale revoca del consenso |
| Popup web bloccato | Consenti popup; preserva gli header CSP e COOP forniti da Nginx |

Il backend verifica firma, emittente, destinatario, scadenza, email verificata e
nonce monouso dei token. L’autorizzazione Drive usa state monouso e PKCE; i refresh
token vengono cifrati con AES-GCM. Nessuna credenziale Google è simulata se il
servizio non è configurato.

---

[Indice della documentazione](Home) · [Distribuzione](Distribuzione)
