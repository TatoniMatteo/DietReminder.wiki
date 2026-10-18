# Widget Android

Widget pasti e spesa sulla schermata Home.

Nel selettore widget della Home cerca **Memo Pasti** (il nome italiano dell’app):
**Pasti** mantiene il widget già installato, mentre **Lista della spesa** è un widget
separato. Entrambi hanno anteprime XML per Android 12+ e immagini di fallback.
Le immagini si rigenerano con `python3 scripts/generate-widget-previews.py`.

Il widget pasti usa tema e colori dell’app. Mostra inizialmente il prossimo pasto,
compreso quello di domani quando la giornata è conclusa. Le frecce permettono di
sfogliare tutti i pasti di oggi; **Prossimo** ripristina la selezione automatica.
La selezione manuale è separata per ogni widget e scade dopo 15 minuti: al
successivo aggiornamento torna automatica. Torna automatica anche al cambio
giorno, account o alla rimozione del pasto. Nella dimensione grande puoi
scorrere portate e ingredienti; toccando il contenuto si apre il pasto nell’app.

Il widget spesa permette di scorrere gli alimenti e cambiare lista con le frecce.
Ogni istanza conserva la propria lista. I freschi mantengono quantità, giorno e
stato della singola porzione giornaliera: il checkbox aggiorna gli stessi dati
usati dall’app e dalla sincronizzazione. **Apri lista** porta direttamente alla
lista selezionata. Le scritture rispettano i blocchi dell’app e un’azione ricevuta
dopo il cambio account non può modificare la nuova sessione.

I widget si aggiornano quando cambiano pasti, spesa, account o aspetto; un worker
periodico ogni 15 minuti aggiorna anche il prossimo pasto. Android può ritardare
l’esecuzione in background per risparmiare energia.

---

[Indice della documentazione](https://github.com/TatoniMatteo/DietReminder/wiki/Home)
