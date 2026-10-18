# Aspetto e impostazioni

Preferenze dell’interfaccia, lingue e gestione della password.

Le impostazioni Android sono divise in pagine: aspetto, account e sicurezza,
pianificazione, notifiche, backup e informazioni. Web usa una colonna con un
sommario laterale; il pulsante **Impostazioni** è nella navigazione principale.
Il footer web rimane sul fondo dello schermo anche durante lo scorrimento.

Sul web puoi scegliere italiano o inglese, tema di sistema/chiaro/scuro,
spaziatura compatta, riduzione delle animazioni e colore personalizzato.
I colori dinamici del sistema sono disponibili se il browser espone un accento;
altrimenti puoi usare la palette del marchio o scegliere un colore. Queste
preferenze sono locali al browser. L’obiettivo calorico non è un’impostazione
visibile; gli eventuali valori storici restano conservati nei dati.

Da autenticato, **Cambia password** apre una sezione espandibile e richiede la
password attuale, quella nuova e la conferma. Una guida mostra in verde i criteri
rispettati: 12–128 caratteri, almeno una maiuscola, una minuscola e un carattere
speciale (gli spazi non valgono come caratteri speciali). I numeri sono facoltativi.
Le stesse regole valgono per registrazione e recupero su entrambe le app e sul
server. Le password esistenti continuano a consentire l’accesso. Un cambio riuscito
revoca tutte le sessioni e richiede un nuovo accesso; il recupero via email resta
nella schermata di login.

I flussi importanti usano pagine o sezioni espandibili: l’editor dei pasti web ha
una vista dedicata, l’organizzazione degli alimenti si apre in una vista stabile
su entrambe le app e il cambio password resta nella pagina delle impostazioni.
Le conferme brevi possono ancora usare finestre di dialogo.
Le icone Android usano la stessa geometria Lucide del web; dopo `npm ci` in `web/`,
puoi rigenerarle con `node scripts/generate-android-icons.mjs`. La licenza è
conservata nelle risorse Android.

---

[Indice della documentazione](https://github.com/TatoniMatteo/DietReminder/wiki/Home)
