# Guida utente

Dal piano settimanale alla spesa, su Android e sul web.

## Primo avvio Android: scegli il server

La prima schermata è **Configura il server**. Inserisci l’indirizzo HTTPS fornito
dal gestore, per esempio `https://dietreminder.matato.it.eu.org/`, senza `/api/`,
e premi **Salva e continua**. Dopo scegli accesso o registrazione. Puoi anche
scegliere **Continua in locale** senza server e senza account.

L’indirizzo rimane salvato sul dispositivo. Per cambiarlo apri **Impostazioni →
Account → Configura il server**; serve un nuovo accesso quando cambi server.
Le cache dei diversi server/account restano separate. Sincronizza eventuali
modifiche in sospeso prima del cambio. Nel browser basta aprire il sito: web e
API usano automaticamente lo stesso indirizzo.

## Inizia da un piano

1. Apri **I miei piani** e crea un piano con un nome riconoscibile.
2. Attivalo e apri **La settimana**.
3. Scegli un giorno e aggiungi un pasto con tipo, orario ed eventuali note.
4. Organizza il pasto in portate e aggiungi ingredienti, quantità e unità.
5. Salva e consulta la settimana; Android offre anche il riepilogo degli ingredienti.

Android permette inoltre di importare ed esportare i piani nel formato JSON `.dr`.

## Scegli dove conservare i dati

| Modalità | Disponibilità | Comportamento                                             |
| -------- | ------------- | --------------------------------------------------------- |
| Locale   | Android       | Usa il dispositivo senza account e senza sincronizzazione |
| Account  | Android e web | Condivide piani e spesa tramite il backend configurato    |

L’accesso può avvenire con email/password oppure con Google, se configurato dal
gestore. I dati locali e quelli dei diversi account sono separati. Nel passaggio
al cloud non dare per scontata un’importazione automatica dei dati locali.

In modalità cloud Android conserva una cache consultabile. Le modifiche richiedono
una sessione valida e i controlli di disponibilità della rete. Se due dispositivi
salvano dalla stessa revisione, il server segnala un conflitto. Su Android puoi
scegliere la copia server o mantenere quella locale dalla gestione del conflitto;
sul web ricarica i dati prima di riprovare. La scelta può sostituire una delle copie:
controlla le modifiche prima di confermare.

## Attiva un nuovo account

Dopo la configurazione del server, se l’installazione non contiene account, la schermata di accesso mostra soltanto
la creazione con **Sei il primo a registrarti!** e spiega che il primo account
sarà amministratore. Non propone accesso o recupero password. Google resta
utilizzabile per creare il primo account, se configurato. Dalla prima registrazione
salvata torna la normale schermata di accesso, anche se la verifica email è ancora
in attesa. La modalità locale Android resta disponibile.

La modalità locale Android resta utilizzabile senza registrazione. Per un nuovo
account cloud con email/password, il percorso è:

| Stato | Cosa fare |
| --- | --- |
| Verifica email | Leggi il messaggio e inserisci nell’app il codice ricevuto |
| In attesa di approvazione | Attendi la valutazione dell’amministratore |
| Approvato | Accedi alle funzioni consentite dai permessi assegnati |
| Rifiutato | Leggi la motivazione e contatta il gestore per chiarimenti |

**Con Google il primo passaggio è già completato dal provider:** non devi
inserire codici email di Diet Reminder. Attendi soltanto l’approvazione
dell’amministratore; se sei il primo amministratore accedi direttamente.

Il codice per la registrazione email/password vale 24 ore. **Invia un nuovo codice** invalida quello precedente;
attendi almeno un minuto tra due invii. Il codice è associato al tuo account:
accedi allo stesso account per inserirlo. Non è un codice per cambiare password.

Prima dell’approvazione, web e Android mostrano lo stato della richiesta e la
cronologia, senza consentire l’accesso ai dati cloud. **Controlla stato** aggiorna
la schermata; vengono eseguiti anche controlli periodici. Le transizioni dopo la
verifica e la decisione amministrativa sono notificate via email.

Il primo account di una nuova installazione è amministratore: con email/password deve verificare
l’email e poi viene attivato automaticamente; con Google accede direttamente. Al primo ingresso un popup ne spiega
poteri e responsabilità. Vedi [Amministrazione e aggiornamenti](https://github.com/TatoniMatteo/DietReminder/wiki/Amministrazione-e-aggiornamenti).

Se una sezione è in sola lettura o un’operazione è indisponibile, chiedi al gestore
se i permessi assegnati la consentono.

## Organizza la spesa

Crea una lista e importa gli ingredienti dal piano, oppure aggiungili manualmente.
Segna gli acquisti mentre fai la spesa. Per gli alimenti freschi le quantità e lo
stato possono essere distinti per giorno. Giorno di acquisto e giorno di utilizzo
sono informazioni diverse.

La guida [Spesa e promemoria](https://github.com/TatoniMatteo/DietReminder/wiki/Spesa-e-promemoria) descrive categorie,
filtri e notifiche; la guida [Widget Android](https://github.com/TatoniMatteo/DietReminder/wiki/Widget-Android) spiega
come consultare pasti e spesa senza aprire l’app.

## Personalizza e proteggi il tuo spazio

Nelle impostazioni scegli lingua, tema e densità. Su Android puoi impostare i
promemoria dei pasti; quelli della spesa sono configurabili anche dal web ma
vengono recapitati da Android. Le preferenze grafiche restano sul dispositivo.

Per recuperare la password usa il codice ricevuto via email. Per cambiarla da
autenticato servono password attuale, nuova password e conferma; l’operazione
revoca le sessioni. I backup Google Drive sono opzionali e richiedono un consenso
separato dall’accesso Google. Consulta [Google e backup](https://github.com/TatoniMatteo/DietReminder/wiki/Google-e-backup).

---

[Indice della documentazione](https://github.com/TatoniMatteo/DietReminder/wiki/Home)
