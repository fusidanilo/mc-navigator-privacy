# MC Navigator — Privacy Policy

_Last updated: 24 December 2026_

🇮🇹 [Versione italiana più sotto](#informativa-sulla-privacy)

MC Navigator is a Chrome extension that helps users of Salesforce Marketing Cloud Engagement explore the metadata of their business unit (Data Extensions, automations, queries, scripts, journeys, file imports) and its data lineage.

## What data the extension handles

- **Marketing Cloud metadata**: names, keys and folders of Data Extensions, automations, queries, scripts, journeys, triggered sends, imports and file activities; SQL and script code; Content Builder emails, content blocks and CloudPages with their HTML / AMPscript code (images and documents are not stored); SMS (MobileConnect) and push (MobilePush) messages with their name, title and text, sending code and keyword, custom keys, app name and status; Data Extension fields.
- **Data Extension records**: only when the user asks for them. The record viewer reads the rows of one Data Extension from Marketing Cloud and shows them without storing them. The SQL editor stores in the browser the user's worksheets and, for each worksheet, the history of the last 15 runs with their results (up to 5,000 rows per run), so that a result can be opened again; the runs are deleted after 30 days, and they are kept where web pages cannot read them; the user can delete a run or a worksheet's history at any time. When the user starts a data download, the extension reads the rows of the chosen Data Extensions (one folder or the whole business unit) and writes them to CSV files in a folder the user chooses, or to .zip files saved by the browser, together with a summary file; it keeps no copy of those rows in its storage. These records may contain personal data of the user's contacts (for example e-mail addresses): the extension handles them only on behalf of the user and never sends them outside the user's browser and Marketing Cloud account.
- **Connection settings**: no credentials are entered or stored: the extension uses the Marketing Cloud session already open in the user's browser.
- **Change log**: for each business unit, the changes the index refreshes find in the metadata above (for example the previous and the new text of a query), kept in the browser for 90 days and deleted together with the local index.
- **Preferences**: interface language, last selected tab and connection, editor options, the choice about the usage statistics and, when they are on, their random identifier.

## Where the data goes

- All the data above is stored **only in the user's browser** (`chrome.storage.local`, IndexedDB and `localStorage`).
- Marketing Cloud data is exchanged **only with the user's own Salesforce Marketing Cloud instance** (`*.exacttarget.com` and `*.marketingcloudapps.com`), using GET requests (among them the search of Data Extensions by name, which sends the text the user typed in the search box or the name of a table in a query that the local index does not have, also from the search palette inside Marketing Cloud, and the read, by its ID, of a Data Extension open in Marketing Cloud that the index does not have). Only if the user turns on editing in Settings, the extension also sends to the user's Marketing Cloud instance the text of a query, script or Content Builder asset the user saves, the Data Extension rows the user edits, adds, imports or deletes, and the queries the user runs from the SQL editor.
- There is **no MC Navigator server**, and the extension contains no advertising. No Marketing Cloud data is sent to the developer or to third parties. The only data sent to a third party are the anonymous usage statistics (Google Analytics, a service of Google): a random identifier, the extension version, the language, when the extension is opened and which of its lists was opened; as with any web request, Google's servers also receive the IP address. They never include names, code, rows, Business Unit identifiers or any other Marketing Cloud data. **After version 1.33.0 the extension asks first and sends nothing until the user agrees**; up to version 1.33.0 the statistics are on by default. The choice can be changed at any time in Settings (Preferences), and turning the statistics off deletes the identifier. (Separately, the Chrome Web Store page of the extension has its own aggregate statistics.)
- Without that option the extension changes nothing in Marketing Cloud. With it, it changes only the queries, scripts and Content Builder assets the user edits and saves explicitly, and the Data Extension rows the user edits, adds, imports from a CSV file or marks for deletion in the record viewer, after a summary of the changes. To run a query from the SQL editor it creates a temporary query and Data Extension and deletes them right after; "Save to DE" creates the Data Extension and, if the user asks for it, the Query Activity; "Clone" creates a copy of an automation and of its activities. Apart from the rows the user deletes, it never deletes anything it did not create. CSV files are read in the browser and their rows are sent only to the user's Marketing Cloud account.
- Excel exports and Data Extension data downloads are generated locally and saved only on the user's computer.

## Data retention and deletion

Data remains in the browser until the user deletes it. The saved results of the SQL editor are deleted after 30 days. From Settings the user can clear the local index, or forget an account or remove a connection together with its indexes, SQL worksheets and saved results. Uninstalling the extension deletes all of its data. The files the user exported or downloaded are not part of that data: the extension does not delete them, and looking after them is up to the user.

## Security

The extension stores no credentials: it works with the Marketing Cloud session already open in the browser. (Versions before 1.15 could also keep the Client ID and Client Secret of an Installed Package, unencrypted: the extension now deletes them from the browser when it is updated. Whoever used such a connection should renew that Client Secret in Marketing Cloud.)

## Changes and contact

Changes to this policy will be published on this page. For questions write to: **fusi.danilo@gmail.com**.

MC Navigator is an independent tool and is not affiliated with, endorsed or sponsored by Salesforce, Inc. Salesforce and Marketing Cloud are trademarks of Salesforce, Inc.

---

# Informativa sulla privacy

_Ultimo aggiornamento: 24 dicembre 2026_

MC Navigator è un'estensione di Chrome che aiuta chi usa Salesforce Marketing Cloud Engagement a esplorare i metadati della propria business unit (Data Extension, automation, query, script, journey, file import) e la lineage dei dati.

## Quali dati tratta l'estensione

- **Metadati di Marketing Cloud**: nomi, key e cartelle di Data Extension, automation, query, script, journey, triggered send, import e attività sui file; codice SQL e degli script; email, content block e CloudPages di Content Builder con il loro codice HTML / AMPscript (immagini e documenti non vengono salvati); messaggi SMS (MobileConnect) e push (MobilePush) con nome, titolo e testo, codice di invio e keyword, chiavi personalizzate, nome dell'app e stato; campi delle Data Extension.
- **Record delle Data Extension**: solo quando l'utente li richiede. Il record viewer legge da Marketing Cloud le righe di una Data Extension e le mostra senza salvarle. L'editor SQL salva nel browser i fogli dell'utente e, per ogni foglio, la cronologia delle ultime 15 esecuzioni con i risultati (fino a 5.000 righe per esecuzione), per poter riaprire un risultato; le esecuzioni vengono eliminate dopo 30 giorni e sono conservate dove le pagine web non possono leggerle; l'utente può eliminare un'esecuzione o la cronologia di un foglio in qualsiasi momento. Quando l'utente avvia uno scarico dei dati, l'estensione legge le righe delle Data Extension scelte (una cartella o l'intera business unit) e le scrive in file CSV in una cartella scelta dall'utente, oppure in file .zip salvati dal browser, insieme a un file di riepilogo; non conserva copie di quelle righe nel proprio archivio. Questi record possono contenere dati personali dei contatti dell'utente (per esempio indirizzi e-mail): l'estensione li tratta solo per conto dell'utente e non li invia mai fuori dal browser e dall'account Marketing Cloud dell'utente.
- **Impostazioni di connessione**: non viene inserita né salvata alcuna credenziale: l'estensione usa la sessione di Marketing Cloud già aperta nel browser.
- **Registro modifiche**: per ogni business unit, le modifiche ai metadati qui sopra trovate dagli aggiornamenti dell'indice (per esempio il testo precedente e quello nuovo di una query), conservate nel browser per 90 giorni ed eliminate insieme all'indice locale.
- **Preferenze**: lingua dell'interfaccia, ultima scheda e connessione selezionate, opzioni dell'editor, la scelta sulle statistiche d'uso e, quando sono attive, il loro identificativo casuale.

## Dove vanno i dati

- Tutti i dati elencati sopra sono salvati **solo nel browser dell'utente** (`chrome.storage.local`, IndexedDB e `localStorage`).
- I dati di Marketing Cloud vengono scambiati **solo con l'istanza Salesforce Marketing Cloud dell'utente** (`*.exacttarget.com` e `*.marketingcloudapps.com`), con richieste GET (tra queste la ricerca delle Data Extension per nome, che invia il testo scritto dall'utente nella casella di ricerca o il nome di una tabella di una query che l'indice locale non ha, anche dalla palette di ricerca dentro Marketing Cloud, e la lettura, tramite il suo ID, di una Data Extension aperta in Marketing Cloud che l'indice non ha). Solo se l'utente attiva la modifica nelle Impostazioni, l'estensione invia anche all'istanza Marketing Cloud dell'utente il testo delle query, degli script e dei contenuti di Content Builder che salva, le righe delle Data Extension che modifica, aggiunge, importa o elimina e le query che esegue dall'editor SQL.
- **Non esiste un server di MC Navigator** e l'estensione non contiene pubblicità. Nessun dato di Marketing Cloud viene inviato allo sviluppatore o a terzi. Gli unici dati inviati a terzi sono le statistiche d'uso anonime (Google Analytics, un servizio di Google): un identificativo casuale, la versione dell'estensione, la lingua, quando l'estensione viene aperta e quale dei suoi elenchi viene aperto; come per ogni richiesta web, i server di Google ricevono anche l'indirizzo IP. Non includono mai nomi, codice, righe, identificativi di Business Unit né altri dati di Marketing Cloud. **Dopo la versione 1.33.0 l'estensione chiede prima il consenso e non invia nulla finché l'utente non accetta**; fino alla versione 1.33.0 le statistiche sono attive di default. La scelta si può cambiare in qualsiasi momento nelle Impostazioni (Preferenze) e spegnere le statistiche cancella l'identificativo. (La pagina dell'estensione sul Chrome Web Store ha inoltre le sue statistiche aggregate.)
- Senza quell'opzione l'estensione non modifica nulla in Marketing Cloud. Con l'opzione attiva modifica solo le query, gli script e i contenuti di Content Builder che l'utente modifica e salva esplicitamente, e le righe delle Data Extension che l'utente modifica, aggiunge, importa da un file CSV o segna da eliminare nel record viewer, dopo un riepilogo delle modifiche. Per eseguire una query dall'editor SQL crea una query e una Data Extension temporanee e le elimina subito dopo; "Salva in DE" crea la Data Extension e, se l'utente lo chiede, la Query Activity; "Clona" crea una copia di un'automation e delle sue attività. A parte le righe che l'utente elimina, non elimina mai nulla che non abbia creato. I file CSV vengono letti nel browser e le loro righe sono inviate solo all'account Marketing Cloud dell'utente.
- Gli export Excel e gli scarichi dei dati delle Data Extension vengono generati in locale e salvati solo sul computer dell'utente.

## Conservazione e cancellazione

I dati restano nel browser finché l'utente non li elimina. I risultati salvati dall'editor SQL vengono eliminati dopo 30 giorni. Dalle Impostazioni si può svuotare l'indice locale, oppure dimenticare un account o rimuovere una connessione insieme ai suoi indici, ai fogli SQL e ai risultati salvati. Disinstallando l'estensione vengono eliminati tutti i suoi dati. I file esportati o scaricati dall'utente non ne fanno parte: l'estensione non li elimina e la loro custodia spetta all'utente.

## Sicurezza

L'estensione non salva credenziali: lavora con la sessione di Marketing Cloud già aperta nel browser. (Le versioni precedenti alla 1.15 potevano conservare anche Client ID e Client Secret di un Installed Package, non cifrati: ora l'estensione li elimina dal browser quando viene aggiornata. Chi ha usato una connessione di quel tipo dovrebbe rigenerare quel Client Secret in Marketing Cloud.)

## Modifiche e contatti

Le modifiche a questa informativa saranno pubblicate in questa pagina. Per domande scrivi a: **fusi.danilo@gmail.com**.

MC Navigator è uno strumento indipendente, non affiliato, approvato o sponsorizzato da Salesforce, Inc. Salesforce e Marketing Cloud sono marchi di Salesforce, Inc.
