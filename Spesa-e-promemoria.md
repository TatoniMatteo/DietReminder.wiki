# Spesa, giorni e promemoria

Organizzazione degli acquisti e avvisi Android.

Apri una lista e scegli **Tutti**, un giorno della settimana o **Senza giorno**.
Gli acquisti sono raggruppati prima per giorno e poi per categoria/reparto.
Le categorie vengono suggerite dal nome dell’alimento usando lo stesso catalogo
su Android e web; puoi selezionarne una diversa oppure scriverne una personalizzata.
Lascia la categoria vuota per tornare al riconoscimento automatico.

Nel menu dell’alimento, **Giorno e categoria** su Android, oppure con la matita
sul web, puoi cambiare il giorno d’acquisto, la categoria e la quantità. Per i freschi
le modifiche riguardano la singola quantità giornaliera. Il **giorno di utilizzo**
indica quando serve l’alimento: anticipare al sabato l’acquisto di ciò che serve
lunedì non modifica il pasto del lunedì. Il calendario segue i giorni settimanali
dei piani alimentari; gli alimenti senza giorno restano nella sezione dispensa.

Attiva **Ricordami la spesa** nella lista Android, oppure il pulsante campanella
sul web, e scegli l’orario indicativo (inizialmente 18:00). Le impostazioni sono
sincronizzate; gli avvisi vengono recapitati sull’app Android con le notifiche
consentite, anche se l’app è chiusa. Il controllo in background usa WorkManager
ogni 15 minuti: l’orario è indicativo e dipende dalle restrizioni energetiche del
telefono. Non viene richiesto il permesso per sveglie esatte.

Il promemoria riguarda solo gli alimenti ancora mancanti per il giorno dopo,
una volta al giorno per lista. Per gli alimenti senza giorno esplicito si consultano
i pasti del piano associato. Le liste cloud vengono prima sincronizzate: in assenza
di rete o in presenza di un conflitto, il controllo viene rimandato. Account diversi
non condividono promemoria. Gli avvisi non più necessari vengono rimossi al controllo
successivo; le notifiche sono disattivate inizialmente.

Room passa dalla versione 9 alla 10 tramite una migrazione che aggiunge colonne,
senza ricreare le tabelle. Il contratto workspace passa alla versione 2 e legge
ancora i dati di versione 1; i vecchi client non possono sovrascrivere un workspace
aggiornato e perdere categorie o giorni d’acquisto. Aggiorna insieme backend,
web e APK. I backup precedenti restano ripristinabili.

---

[Indice della documentazione](https://github.com/TatoniMatteo/DietReminder/wiki/Home)
