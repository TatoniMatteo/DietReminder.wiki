# Revisione prima della PR

> **Rapporto storico del 18 ottobre 2026.** Alcuni punti sono stati superati dai
> rilasci successivi. Dalla 2.0.1 il server Android si configura nella prima
> schermata e la produzione usa Nginx come ingresso unico. Consulta
> [Distribuzione](Distribuzione) e [Google e backup](Google-e-backup) per la
> configurazione attuale.

Data: 18 ottobre 2026. Confronto: working tree `ISSUE-15` rispetto a `master`
(commit di partenza `a3fea2a`). La revisione considera anche i file non tracciati;
il solo diff dei file già presenti in Git comprende 456 file. Le osservazioni
seguenti derivano dalla lettura dei sorgenti e dalle verifiche indicate sotto.

La PR può essere aperta come **draft** per rendere il lavoro revisionabile.
Prima di distribuire il servizio pubblico o pubblicare un APK cloud vanno risolti
R1 e R2. Per il merge rimangono da verificare la CI sul contenuto effettivamente
committato e i test Android su dispositivo.

## Issue che tracciano il lavoro sviluppato

Le issue nuove documentano il lavoro nella working tree, senza dichiararlo già
integrato o rilasciato. Restano aperte in attesa della PR.

| Issue                                                         | Ambito                                          |
| ------------------------------------------------------------- | ----------------------------------------------- |
| [#15](https://github.com/TatoniMatteo/DietReminder/issues/15) | Già aperta: backend Spring Boot e distribuzione |
| [#10](https://github.com/TatoniMatteo/DietReminder/issues/10) | Già aperta: promemoria per la spesa             |
| [#16](https://github.com/TatoniMatteo/DietReminder/issues/16) | Applicazione web                                |
| [#17](https://github.com/TatoniMatteo/DietReminder/issues/17) | Account e sicurezza delle password              |
| [#18](https://github.com/TatoniMatteo/DietReminder/issues/18) | Sincronizzazione e conflitti                    |
| [#19](https://github.com/TatoniMatteo/DietReminder/issues/19) | Google e backup Drive                           |
| [#20](https://github.com/TatoniMatteo/DietReminder/issues/20) | Amministrazione e policy aggiornamenti          |
| [#21](https://github.com/TatoniMatteo/DietReminder/issues/21) | Spesa per giorni e categorie                    |
| [#22](https://github.com/TatoniMatteo/DietReminder/issues/22) | Widget Android                                  |
| [#23](https://github.com/TatoniMatteo/DietReminder/issues/23) | Aspetto, impostazioni e rimozione idratazione   |
| [#24](https://github.com/TatoniMatteo/DietReminder/issues/24) | Test, copertura e CI                            |
| [#25](https://github.com/TatoniMatteo/DietReminder/issues/25) | README e wiki                                   |

Le issue #1, #3 e #4 sono già chiuse: le nuove issue descrivono le estensioni,
senza riaprire la gestione ingredienti/spesa o gli aggiornamenti originali.

## Nuove issue suggerite

Queste cinque proposte **non sono state aperte**: sono il risultato della revisione,
separate dalle issue richieste per tracciare il lavoro già sviluppato.

### R1 · Alta · Rendere obbligatori URL HTTPS e firma nelle build Android di rilascio

**Evidenza.** `android/build.gradle.kts:20` imposta `http://10.0.2.2:8080/` in
`defaultConfig`, quindi anche per release. `.github/workflows/release.yml:147`
costruisce APK/AAB senza `-PbackendBaseUrl`. La configurazione di firma in
`android/build.gradle.kts:37` ripiega inoltre sulla firma debug quando manca il
keystore; la CI intercetta i segreti mancanti, ma una release costruita localmente
può usare questa scorciatoia.

**Conseguenza.** Il workflow attuale può pubblicare un APK che indirizza le API cloud
all’emulatore. Fuori dall’emulatore l’account, i backup e la policy server non sono
raggiungibili con quell’indirizzo. Una build locale può anche avere una firma
incompatibile con quella già distribuita.

**Criteri di accettazione proposti:**

- URL release esplicito tramite configurazione GitHub, validato come HTTPS, con host e slash finale.
- Fallback emulatore limitato alle build debug; errore di build release per URL mancante/non valido.
- Errore di firma release per keystore mancante, senza fallback debug.
- Verifica dell’URL incorporato nell’artefatto e del certificato prima della pubblicazione.

### R2 · Alta · Rendere il rate limiting corretto dietro Nginx e proxy fidati

**Evidenza.** `WebAuthController.kt:32` e gli altri endpoint account passano
`http.remoteAddr` ad `AuthRateLimiter`. Il limite predefinito è 30 richieste ogni
15 minuti, conteggiando anche accessi riusciti. `web/nginx.conf:23` inoltra
`X-Forwarded-For`, mentre `application.properties` non configura l’interpretazione
dei forwarded header o una catena di proxy fidati.

**Conseguenza attesa dalla configurazione.** Dietro il Nginx dello stack, più utenti
web condividono l’indirizzo del proxy e quindi la stessa quota. Il problema è
individuato staticamente; non è stato eseguito un test di carico contro il servizio
locale per esaurirne la quota. In più istanze backend, la mappa in memoria non è
condivisa e si azzera al riavvio.

**Criteri di accettazione proposti:**

- Definire un solo punto responsabile dell’identificazione del client e i proxy fidati.
- Impedire che header inviati direttamente dal client permettano di aggirare il limite.
- Separare i limiti pertinenti per IP/account/operazione e documentare il comportamento multiistanza.
- Test attraverso il proxy con due identità/IP indipendenti e tentativi con header contraffatti.

### R3 · Media · Ridurre e governare la cronologia dei workspace

**Evidenza.** Ogni `WorkspaceService.put` salva lo snapshot intero sia nel workspace
corrente sia in `WorkspaceCommitEntity.payload` (`WorkspaceService.kt:42–43`).
La verifica di replay usa hash, request ID e revisione, senza leggere il payload
storico. Non sono presenti un limite o una pulizia della cronologia dei commit.
Anche il flusso `sync_records` mantiene uno storico incrementale separato.

**Conseguenza.** Il database cresce con il numero dei salvataggi moltiplicato per
la dimensione totale del workspace, anche per modifiche piccole come una spunta
sulla spesa. Uno snapshot da 1 MiB salvato 100 volte aggiunge circa 100 MiB di
payload storici prima degli overhead PostgreSQL.

**Criteri di accettazione proposti:**

- Rimuovere il payload storico se non serve, con nuova migrazione Flyway.
- Definire conservazione e pulizia di commit e record legacy, distinguendole dall’audit amministrativo.
- Preservare replay e rilevamento request ID riutilizzati; documentare eventuali finestre di validità.
- Verificare retry dopo perdita della risposta e dopo avanzamento della revisione da un altro dispositivo.

### R4 · Media · Testare concorrenza e recupero errori dello stato web

**Evidenza.** La suite Vitest passa, ma la copertura globale delle righe è **15,56%**;
`WorkspaceContext.tsx` e gran parte delle pagine non sono coperte dai test unitari.
Le soglie in `web/vitest.config.ts` riguardano password e logica della spesa.
I quattro test Playwright verificano flussi completi e non misurano la coverage
Vitest. `WorkspaceContext.save` genera un nuovo request ID a ogni tentativo.

**Rischio da verificare.** Refresh periodico mentre un editor dedicato conserva una
bozza, doppio salvataggio, risposta persa dopo commit server e cambio sessione sono
casi che meritano test mirati prima di estendere la logica. La coverage bassa non
dimostra da sola un difetto funzionale.

**Criteri di accettazione proposti:**

- Test del provider con risposte differite e revisioni concorrenti.
- Test di bozza aperta mentre cambia il workspace remoto e di errore 409 senza perdita della bozza.
- Definire il recupero dalla risposta persa dopo un PUT riuscito, usando lo stesso request ID quando opportuno.
- Verificare sessione scaduta, richieste completate dopo unmount e mancato doppio invio.
- Aggiungere soglie sui moduli di stato dopo aver coperto questi comportamenti.

### R5 · Media · Versionare gli schemi Room e collaudare l’aggiornamento da un database rilasciato

**Evidenza.** `AppDatabase.kt:38` usa `exportSchema = false`. Esiste già un test
utile, `ShoppingRepositoryTest.schemaNineMigratesWithoutDroppingExistingShoppingData`,
che ricostruisce le tre tabelle spesa nella forma precedente e imposta la versione 9. Non parte però da uno schema esportato o da un database prodotto dall’APK
rilasciato; i test strumentali di creazione usano un database nuovo.

**Miglioramento.** Rendere verificabile la compatibilità con lo schema realmente
installato, mantenendo l’attuale test rapido Robolectric.

**Criteri di accettazione proposti:**

- Esportare e versionare gli schemi Room; recuperare lo schema 9 dalla versione rilasciata.
- Test strumentale della migrazione 9→10 con validazione completa dello schema.
- Conservare piani, pasti, relazioni, liste e porzioni fresche; verificare default e chiavi esterne.
- Verificare anche un database di cache account e la rimozione mirata delle chiavi idratazione.

## Verifiche eseguite

| Verifica                                                                      | Esito                                                                         |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `:common:check :client:check :backend:check`                                  | Passata, incluse soglie di copertura; inizialmente task aggiornati            |
| Test `common`, `client`, backend unitari/integrazione con `--rerun-tasks`     | Rieseguiti: 4 + 6 + 42 test, nessun errore; PostgreSQL Testcontainers isolato |
| `:android:testDebugUnitTest :android:localCoverageReport`                     | Passata: 132 test JVM, nessun errore                                          |
| `:android:assembleDebug :android:assembleDebugAndroidTest :android:lintDebug` | Passata; task di build/lint già aggiornati                                    |
| `npm --prefix web run format:check`                                           | Passata dopo esclusione `coverage` da Prettier                                |
| `npm --prefix web run test:coverage`                                          | 25 test passati in 7 file; soglie soddisfatte                                 |
| `npm --prefix web run build`                                                  | TypeScript e bundle produzione passati                                        |
| `npm --prefix web run test:e2e`                                               | 4 test passati sul Compose locale già avviato; account temporanei rimossi     |
| Test Android su dispositivo                                                   | Non rieseguiti: nessun dispositivo/emulatore collegato                        |
| OAuth e Drive reali                                                           | Non collaudati; backend verificato tramite gateway e firme di test            |

I test browser usano le immagini Compose già presenti, senza ricostruzione in
questa sessione. La corrispondenza delle immagini con la working tree deve essere
confermata dalla CI, che esegue la build dello stack.

Report di copertura disponibili: backend 87,2% righe, client 93,1%, common 34,5%,
Android JVM 28,1%, web unitari/componenti 15,56%. Il report Android dispositivo
preesistente non è un risultato fresco di questa revisione e non viene sommato
alla copertura JVM.

## Modifiche effettuate nella revisione

- README riscritto come presentazione dell’app, con disponibilità per piattaforma e distinzione rispetto alle release precedenti.
- Documentazione ripartita in 13 guide della wiki, Home, sidebar e footer. Le pagine sono mantenute nel repository Git della wiki, senza duplicazione nel repository dell’app.
- Correzione del controllo Prettier: i report `web/coverage/` generati facevano fallire una seconda esecuzione locale.
- Dieci issue di tracciamento aperte; le cinque proposte sopra restano da valutare.

## Preparazione del contenuto della PR

La working tree presenta molte voci `AM`, `MM` e file non tracciati: l’indice
contiene versioni precedenti di diversi file. Prima del commit occorre allineare
deliberatamente l’indice al contenuto finale e rivedere `git diff --cached`.
La successiva riorganizzazione documentale elimina `docs/` e ne registra le rimozioni
nell’indice; non vengono creati commit nel repository dell’app.

La issue #15 indica la versione 2.0.0, mentre il catalogo usa 1.3.0-SNAPSHOT:
concordare la versione finale prima del tag. Valutare la separazione in commit
revisionabili per backend/contratti, client e sync, web, Android/UI, test e documentazione.
La pubblicazione della wiki è autonoma dalla PR: Home segnala esplicitamente che
le guide descrivono il branch ancora in preparazione.

## Manutenzione della documentazione

La cartella `docs/` del repository dell’app è stata rimossa su richiesta del
manutentore. Guide e rapporto di revisione sono conservati esclusivamente nella
wiki, il cui repository Git mantiene lo storico delle modifiche:

```bash
git clone git@github.com:TatoniMatteo/DietReminder.wiki.git
```

I risultati dei test riportati sopra restano quelli della revisione del 18 ottobre
2026; questo aggiornamento documentale non implica una nuova esecuzione delle suite.
