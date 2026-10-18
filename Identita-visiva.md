# Identità visiva e asset

Fonti degli asset e comandi di rigenerazione.

`branding/logo.svg` è il logo originale. Web e Android usano la stessa identità:
superfici neutre, accenti verdi e schede arrotondate, con modalità chiara/scura e
spaziatura compatta. Su Android i colori dinamici e il colore personalizzato
restano selezionabili nelle impostazioni; il tema predefinito usa i colori del marchio.
Per rigenerare gli asset dal logo, installa `rsvg-convert` e ImageMagick e lancia
`python3 scripts/generate-brand-assets.py` dalla radice.

Il modello condiviso è `WorkspaceSnapshot` in `common`: **piano → pasto → portata
→ ingrediente**. L'editor web mantiene ID, ordine, appartenenza degli ingredienti e
promemoria del pasto; le portate possono essere rinominate, riordinate e rimosse.
Le liste della spesa possono essere associate a un piano. Per i prodotti freschi,
quantità e stato di acquisto appartengono ai singoli giorni: la selezione completa
aggiorna anche lo stato dell'ingrediente. Il formato cloud resta compatibile con
Android e i salvataggi controllano la revisione per evitare sovrascritture tra dispositivi.

## Asset e strumenti

| Asset                         | Fonte / comando                                                       |
| ----------------------------- | --------------------------------------------------------------------- |
| Logo originale                | `branding/logo.svg`                                                   |
| Icone app, favicon e logo web | `python3 scripts/generate-brand-assets.py`                            |
| Icone Lucide Android          | `node scripts/generate-android-icons.mjs`, dopo `npm --prefix web ci` |
| Anteprime widget              | `python3 scripts/generate-widget-previews.py`                         |

Per gli script Python degli asset servono `rsvg-convert` e ImageMagick; verificare
anche i prerequisiti riportati negli script. Conservare la licenza Lucide nelle
risorse Android quando si rigenerano le icone.

---

[Indice della documentazione](https://github.com/TatoniMatteo/DietReminder/wiki/Home)
