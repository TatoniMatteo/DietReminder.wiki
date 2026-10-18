# Test, copertura e CI

Comandi riproducibili, prerequisiti e interpretazione dei report.

```bash
# Test unitari veloci del backend, senza Docker
./gradlew -PbackendOnly :backend:test

# Test HTTP, concorrenza, isolamento account e migrazioni su PostgreSQL reale
./gradlew -PbackendOnly :backend:integrationTest

# Tutte le verifiche backend e JAR distribuibile
./gradlew -PbackendOnly :common:check :client:check :backend:check :backend:bootJar

# Test unitari Android e APK debug
./gradlew :android:testDebugUnitTest :android:localCoverageReport :android:assembleDebug

# Test funzionali sul Pixel 7a già avviato
./gradlew :android:connectedDebugAndroidTest :android:createDebugAndroidTestCoverageReport
```

I test di integrazione risiedono in `backend/src/integrationTest`, avviano un
PostgreSQL 17 isolato con Testcontainers, applicano le stesse migrazioni usate dal
backend distribuito e rimuovono il container alla fine. Richiedono Docker attivo;
non richiedono Compose, `.env`, database preesistenti o porte fisse. Non modificano
i dati dell'ambiente locale. I test unitari sono in `backend/src/test`.

I report HTML sono in `backend/build/reports/tests/` e
`android/build/reports/tests/`. La CI verifica Android, backend su PostgreSQL e
avvio della distribuzione Docker con health check e OpenAPI raggiungibili.

## Suite completa e report

Con lo stack Compose e il Pixel avviati:

```bash
scripts/test-all.sh --device
python3 scripts/coverage-summary.py
```

Senza `--device` si eseguono test JVM, unitari/componenti web, build e test browser.
Il recupero password browser verifica anche la consegna su Mailpit locale, l’uso
singolo del codice e l’accesso con la nuova password. Gli account temporanei sono
registrati in `web/test-results/`; `scripts/cleanup-test-accounts.py` elimina solo
le coppie ID/email di test esatte, sul Compose locale. Eseguilo prima di una nuova
suite manuale Playwright, che sostituisce la cartella dei risultati. Gli account
amministratori sono conservati dalla pulizia. Il setup browser, su un’installazione vuota e isolata, crea un amministratore
presente nei risultati di test, ne verifica l’email leggendo Mailpit e usa quel
profilo per approvare i candidati temporanei. Su un’installazione già inizializzata
servono `E2E_ADMIN_EMAIL` e `E2E_ADMIN_PASSWORD` di un amministratore già verificato
e approvato. Non usare credenziali di produzione. La CI usa uno stack temporaneo.

Per usare porte separate imposta `WEB_TEST_URL` e `MAILPIT_TEST_URL`; la casella
Mailpit deve essere locale. Usa `--output=/tmp/percorso-univoco` per conservare
separatamente i risultati di più esecuzioni. La suite verifica anche email
obbligatoria, popup amministratore persistente, approvazione con permessi limitati
e rifiuto con motivazione. I test backend coprono scadenza e invalidazione dei
codici, concorrenza, autorizzazioni e ritentativi SMTP.

`gradle.properties` mantiene installati gli APK dopo i test con
`android.injected.androidTest.leaveApksInstalledAfterRun=true`: non rimuovere
questa opzione quando usi un emulatore con dati da conservare.

Report HTML: `android/build/reports/coverage/local/`,
`android/build/reports/coverage/androidTest/debug/connected/`,
`{backend,common,client}/build/reports/jacoco/test/html/`, `web/coverage/`.
La CI esegue anche i test sul dispositivo e conserva i report come artefatti.

Le soglie attuali bloccano regressioni sotto l’85% di righe backend, il 90% del
client HTTP e il 100% delle righe delle regole condivise su password, categorie e
promemoria. Web richiede il 100% delle righe della policy password e della logica
spesa. I report completi includono anche i file ancora scoperti: questi limiti
**non significano copertura totale del progetto**. I risultati dei test browser
sono separati dalla percentuale dei test unitari/componenti web; unitari e test
Android sul dispositivo hanno report distinti e le loro percentuali non si sommano.

## Matrice delle verifiche

| Verifica                            | Prerequisiti                      | Effetto sui dati                              |
| ----------------------------------- | --------------------------------- | --------------------------------------------- |
| Unitari `common`, `client`, backend | JDK 21                            | Nessun accesso ai dati Compose                |
| Integrazione backend                | JDK 21 e Docker                   | PostgreSQL Testcontainers temporaneo          |
| Unitari Android e lint              | JDK 21, SDK 37                    | Nessun emulatore necessario                   |
| Funzionali Android                  | Emulatore/dispositivo collegato   | APK installati e dati di test sul dispositivo |
| Unitari/componenti web              | Node.js 22.12+ e npm              | Ambiente di test del frontend                 |
| Playwright                          | Chromium, stack Compose e Mailpit | Account temporanei nel database locale        |

I test backend di Drive usano un gateway simulato e una chiave di firma di test:
verificano autorizzazioni, formato e atomicità, ma non sono un collaudo end-to-end
dei servizi Google reali. Il collaudo OAuth reale richiede un progetto Google Cloud.

Prima della suite installa le dipendenze web con `npm --prefix web ci`.
I report generati (`coverage`, `test-results`, `build`) non appartengono ai sorgenti
e sono esclusi dai controlli di formattazione o da Git secondo il loro ambito.

---

[Indice della documentazione](https://github.com/TatoniMatteo/DietReminder/wiki/Home)
