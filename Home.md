# Diet Reminder · Documentazione

Diet Reminder (**Memo Pasti** nell’interfaccia italiana Android) permette di organizzare
piani alimentari settimanali, pasti e spesa, con promemoria e widget Android e
un’interfaccia web collegata allo stesso account.

> La versione del catalogo Gradle è `2.0.1`, disponibile anche come release GitHub.
> Per installare il servizio usa le immagini GHCR del repository seguendo
> [Distribuzione](Distribuzione). Le versioni successive possono differire dalle
> istruzioni di queste pagine: scegli sempre un tag esplicito per il server.

## Per usare l’app

- [Guida utente](https://github.com/TatoniMatteo/DietReminder/wiki/Guida-utente) — Piani, account, modalità locale e sincronizzazione.
- [Spesa e promemoria](https://github.com/TatoniMatteo/DietReminder/wiki/Spesa-e-promemoria) — Giorni, categorie, freschi e notifiche.
- [Widget Android](https://github.com/TatoniMatteo/DietReminder/wiki/Widget-Android) — Pasti e liste sulla Home.
- [Aspetto e impostazioni](https://github.com/TatoniMatteo/DietReminder/wiki/Aspetto-e-impostazioni) — Lingue, tema, densità e password.

## Per sviluppare e gestire il servizio

| Guida                                                                                                                | Contenuto                                   |
| -------------------------------------------------------------------------------------------------------------------- | ------------------------------------------- |
| [Avvio locale](https://github.com/TatoniMatteo/DietReminder/wiki/Avvio-locale)                                       | Docker, web, Android e risoluzione problemi |
| [Architettura](https://github.com/TatoniMatteo/DietReminder/wiki/Architettura)                                       | Moduli, responsabilità e dati               |
| [Applicazione web](https://github.com/TatoniMatteo/DietReminder/wiki/Web)                                            | Frontend e sessioni browser                 |
| [Database e migrazioni](https://github.com/TatoniMatteo/DietReminder/wiki/Database-e-migrazioni)                     | PostgreSQL, Room e ripristino               |
| [Google e backup](https://github.com/TatoniMatteo/DietReminder/wiki/Google-e-backup)                                 | OAuth, Drive e chiavi                       |
| [Distribuzione](https://github.com/TatoniMatteo/DietReminder/wiki/Distribuzione)                                     | Immagini GHCR, server, aggiornamenti e URL Android |
| [Amministrazione e aggiornamenti](https://github.com/TatoniMatteo/DietReminder/wiki/Amministrazione-e-aggiornamenti) | Ruoli, utenti, release e compatibilità      |
| [Test e CI](https://github.com/TatoniMatteo/DietReminder/wiki/Test-e-CI)                                             | Suite, report e soglie                      |
| [Identità visiva](https://github.com/TatoniMatteo/DietReminder/wiki/Identita-visiva)                                 | Logo, icone e anteprime                     |

## Percorsi consigliati

- **Primo avvio:** Avvio locale → Guida utente.
- **Contributi:** Architettura → Test e CI → guida della funzionalità interessata.
- **Server pubblico:** Distribuzione → Database e migrazioni → Google e backup → Amministrazione e aggiornamenti.

La sincronizzazione condivide i dati dell’account; il backup ne conserva una copia
ripristinabile. Preferenze grafiche e registri delle notifiche rimangono locali.

## Stato dello sviluppo

Il [rapporto di revisione prima della PR](https://github.com/TatoniMatteo/DietReminder/wiki/Revisione-pre-PR)
conserva le issue e le verifiche della preparazione della versione 2.0.0, come
rapporto storico. Per il comportamento attuale e la release 2.0.1 consulta
[Distribuzione](Distribuzione) e [Google e backup](Google-e-backup).

La documentazione si mantiene direttamente in questa wiki, con storico nel suo
[repository Git](https://github.com/TatoniMatteo/DietReminder.wiki.git).

[Repository](https://github.com/TatoniMatteo/DietReminder) · [Release Android](https://github.com/TatoniMatteo/DietReminder/releases) · [Segnalazioni](https://github.com/TatoniMatteo/DietReminder/issues)
