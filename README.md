# Task4MeDOT

**Task4MeDOT** è una Progressive Web App (PWA) statica per gestire liste di attività, progettata per funzionare senza account e senza server applicativo.

- **Autore originale:** [DariodotSID](https://github.com/dariodotsid)
- **Repository ufficiale:** https://github.com/dariodotsid/Task4MeDOT
- **Versione corrente:** **1.10**
- **Licenza del progetto dalla versione 1.0:** [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)

## Funzionalità

### Liste
- Lista iniziale **Personal**.
- Apertura di una lista cliccando direttamente sul nome.
- Pulsante **+** per creare una lista tramite popup.
- Pulsante **✎** per rinominare e **−** per eliminare, con conferma.

### Attività
- Pulsante **+** per aggiungere attività tramite popup.
- Pulsante **✎** per modificarle e **−** per eliminarle, con conferma.
- Casella di spunta per segnare le attività completate.
- Filtri **Tutte / Da fare / Completate** e barra di avanzamento.

### Impostazioni
- **Quattro temi:** chiaro, scuro, pastello, vivido.
- **Tre profili CSS:** schermi grandi, normali e piccoli.
- **Sette lingue:** inglese (predefinita), italiano, francese, spagnolo, tedesco, cinese semplificato e giapponese.
- Importazione di dizionari di traduzione TXT posizionali.
- Esportazione/importazione dei dati in JSON e ripristino dei dati iniziali.
- Visualizzazione della versione, attribuzione a **DariodotSID** e pulsante **Visualizza licenza**.

Al **primo avvio** si apre la pagina Impostazioni; dai successivi avvii si accede alla selezione delle liste.

## Installazione

1. Scaricare la release ed estrarre lo ZIP.
2. Pubblicare **tutti** i file della cartella `Task4MeDOT` su un hosting HTTPS, per esempio GitHub Pages.
3. Aprire l'indirizzo HTTPS dal browser.
4. Quando supportato, scegliere **Installa app** o **Aggiungi alla schermata Home**.

Per una prova locale, dalla cartella dell'app eseguire `python -m http.server 8000` e aprire `http://localhost:8000`. Non aprire `index.html` tramite `file://`: i dizionari sono caricati via `fetch` e il service worker richiede HTTPS o localhost.

## Dati e offline

Le liste e le attività sono salvate nel **localStorage del browser**. Non esiste sincronizzazione cloud. È consigliato esportare periodicamente un backup JSON, perché cancellare i dati del sito può eliminare le attività.

Il service worker memorizza i file dell'app, compresi i dizionari e la licenza, per l'utilizzo offline dopo il primo caricamento completato online.

## Dizionari di traduzione

- `lang/en.txt` è il riferimento posizionale inglese.
- `lang/KEYS.txt` elenca gli identificatori con numero di riga.
- Gli altri file `lang/*.txt` devono mantenere lo stesso ordine.
- Per aggiungere una lingua da Impostazioni, preparare un TXT UTF-8 con **80 righe non vuote**, una per voce, nell'ordine di `en.txt`.
- Le lingue importate sono salvate nel browser e incluse nei backup JSON.

## Logo PWA

La release **1.10** include il logo Task4MeDOT nei file:
- `icons/icon.svg`
- `icons/icon-192.png`
- `icons/icon-512.png`

Le icone sono collegate al manifest e incluse nella cache offline.

## Licenza e attribuzione

**Task4MeDOT adotta dalla versione 1.0 e per tutte le successive release pubblicate con questo avviso la licenza Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)**, nei termini riportati nel file [`LICENSE`](LICENSE). Il documento [`LICENSE.md`](LICENSE.md) è una copia leggibile su GitHub dell'avviso di licenza; il testo legale ufficiale è disponibile su [Creative Commons](https://creativecommons.org/licenses/by-nc/4.0/legalcode).

Le versioni derivate devono attribuire il progetto originale a **DariodotSID**, collegare il repository originale e indicare le modifiche apportate. L'uso commerciale non è autorizzato da CC BY-NC 4.0.

> **Nota:** Creative Commons sconsiglia l'impiego delle proprie licenze per il codice software. CC BY-NC 4.0 non è una licenza open source riconosciuta OSI. La **v1.10 è la prima release pubblica prevista**: le versioni precedenti citate nel changelog sono tappe di sviluppo non pubblicate. Se copie fossero state effettivamente distribuite con un’altra licenza, le autorizzazioni già concesse non potrebbero essere revocate retroattivamente.

**Stato di pubblicazione:** la v1.10 è la prima versione destinata alla pubblicazione su GitHub. Le v1.0.0, v1.1.0, v1.2.0 e v1.3.0 sono milestone interne di sviluppo.

## Cronologia delle versioni

Vedere [`CHANGELOG.md`](CHANGELOG.md) per tutte le release e le modifiche introdotte.

### Regole di manutenzione

- **`LICENSE` e `LICENSE.md`:** testo della licenza congelato per le prossime release. Non modificarli automaticamente; eventuali cambi di licenza richiedono una decisione esplicita dell'autore.
- **`README.md`:** aggiornare versione corrente, funzionalità, installazione e documentazione quando cambiano.
- **`CHANGELOG.md`:** aggiungere una sezione per ogni nuova release e registrare tutte le modifiche, senza cancellare lo storico.
- **Pacchetto ZIP:** includere sempre `LICENSE`, `LICENSE.md`, `README.md`, `CHANGELOG.md`, `ATTRIBUTION.md` e tutti i file necessari alla PWA.
