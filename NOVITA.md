# Aggiornamento 1.3.1 beta

La distribuzione corrente è 1.3.1. Include le dieci librerie Microsoft Visual C++ x64 originali del pacchetto ufficiale del motore, installate nella cartella del motore stesso: non dipende dalla presenza di Visual C++ già installato. Le librerie e la licenza Microsoft restano originali. I pacchetti 1.3.0 già caricati sono conservati senza sovrascrittura. Tutte le modifiche e i limiti descritti sotto restano applicabili. Il setup riprova per un tempo limitato gli spostamenti di file momentaneamente occupati, mantenendo rollback e controlli dei documenti aperti. Il collaudo include un blocco transitorio simulato.

# Workspace 1.3.0 beta

La pubblicazione su uscorp.it e GitHub è autorizzata dal proprietario. Questo documento descrive le funzioni implementate; la conferma di pubblicazione va registrata soltanto dopo le verifiche remote. La stabile precedente resta 1.1.2.

## Interfaccia e documenti

- Comandi minimizza, ingrandisci/ripristina e chiudi nella testata dell'app. Aree di trascinamento WebView2 native, menu di sistema e doppio clic; il controllo X conserva la conferma per i documenti modificati. Ridimensionamento e area massimizzata verificati nel test Windows; DPI diversi e più monitor fisici non collaudati.
- SOFI flottante dentro l'area del documento: scorrimento alla sua destra e barra inferiore continua. 32 combinazioni di app, dimensioni e palette verificate, più il test contestuale di selezione/anteprima/backup/annullamento.
- Accesso rapido e personalizzazione nella riga delle schede, senza riga aggiuntiva. Gruppi del ribbon adattivi con menu nelle finestre strette, gallerie e comandi di ricerca conservati.
- Write: navigazione per titoli, pagine e risultati; righelli orizzontale e verticale in centimetri, allineati alla pagina durante zoom e scorrimento. Il rientro sinistro si regola dal marcatore, anche con la tastiera. Il modello attuale limita il rientro a otto livelli da 18 pt; non è il sistema completo di tabulatori e margini indipendenti di Word.
- Cells: foglio bianco anche con interfaccia scura, densità più vicina a Excel, bordi delle intestazioni trascinabili e adattamento al doppio clic. Dimensioni salvate nei formati nativi XLSX e ODS, anche sulle righe vuote; conservazione del pacchetto sorgente e spostamento delle dimensioni durante inserimento/rimozione. Il motore di scorrimento usa indici sparsi. Autoadattamento delle celle unite limitato, come indicato dalle prove; non si deducono dimensioni dalle celle unite.
- Slides: tema classico bianco, suggerimenti di titolo e sottotitolo nell'editor, miniature a sinistra e note sotto. Gli elementi decorativi degli altri temi restano disponibili. Questi suggerimenti visivi non equivalgono alla gestione completa dei segnaposto PowerPoint.
- Folio: Noto CJK incorporato in sottoinsiemi per nuovi testi cinesi, giapponesi e coreani, oltre a latino/greco/cirillico. Font originali nei PDF non sono tutti modificabili dal lettore ordinario.

## Motore incluso

[LibreOffice 26.8.4.1](https://www.libreoffice.org/licenses/) è incluso senza modificare i binari originali, con licenze e attribuzioni. Avanzato apre una copia in SOFI Backup in una finestra LibreOffice distinta: non è incorporato nell'editor HTML. Le conversioni PDF del documento completo e XLSX ricalcolate lavorano in un processo dedicato. Il percorso interattivo ammette file fino a 512 MB; ritorno e operazioni automatiche restano limitati a 24 MB.

La differenza di stampa sul campione con unioni vuote è stata ricondotta all'estensione stampabile e al filtro delle pagine vuote. Il ponte passa a Calc l'opzione corretta anche durante l'esportazione PDF, senza modificare i valori né aggiungere celle fittizie. Il confronto verifica dimensioni, numero delle pagine e testo estratto; l'ordine del testo nel PDF può differire dalla sequenza di estrazione Office. Non è una prova universale di equivalenza visiva.

Nove file sintetici creati con Excel installato: riferimenti 3D/LET/LAMBDA/XLOOKUP, grafico combinato, pivot/slicer, XLSB, collegamenti locali, definizione Power Query, stampa con unioni e 480.004 celle. Il motore apre e risalva i nove campioni; il grafico combinato e la pivot hanno parti native. LAMBDA produce un errore nuovo nel campione, gli slicer non sono conservati e Power Query non è eseguito. Il client scarta le copie ricalcolate che introducono nuovi errori rispetto ai risultati sorgenti. I dati sono sintetici, non documenti reali di clienti.

## Ambiti ancora incompleti

VBA eseguibile, componenti aggiuntivi Microsoft, OLE modificabile dentro Workspace, Power Query/DAX e modelli dati, protezioni aziendali/IRM, collaborazione simultanea, OneDrive diretto, equivalenza completa di animazioni/transizioni/video, firme PDF crittografiche, PDF/UA e certificazione PDF/A. La funzione PDF/A-2 con tag imposta le opzioni del motore: nessuna convalida indipendente completa è stata conclusa.

La suite non ha compatibilità Office al 100%. L'editor avanzato può convertire o omettere funzioni Microsoft. Gli originali devono restare conservati. I test su PC puliti Windows 10–11, installazione/UAC reale, più monitor e audio fisico restano aperti. Authenticode è rinviato dal proprietario.

## Distribuzione

Cinque installer, selezione dei componenti e rimozione parziale/totale; le app restano indipendenti. La beta aggiorna l'installazione comune, non si installa affiancata alla stabile; usa però un profilo dati separato. Catalogo preview distinto e firmato, sorgenti GitHub privati e release pubbliche come Shield. Nessuna sostituzione di installer già pubblicati a uno stesso URL. Il passaggio iniziale richiede il pacchetto manuale e spazio per il motore più la preparazione e il ripristino.
