# Cells 1.6.0 · Guida

# Workspace 1.6.0

Windows 10–11 x64, gratuito proprietario. Write, Cells, Slides e Folio restano applicazioni indipendenti, con un gestore comune e quattordici Language Pack condivisi, aggiornati a 1.553 testi.

## Novità native

- **Interfaccia:** menu Convert comune alle quattro app; uscita con Annulla, Bozza, Salva e Chiudi. Chiudi non avvia un nuovo salvataggio o una bozza ritardata.
- **Installer:** elenco Language Pack richiudibile anche con Escape, contenuto nel proprio spazio per lasciare raggiungibile Sfoglia.
- **Cells:** menu contestuale su celle e intervalli, anche con Maiusc+F10. Diciannove comandi operativi: appunti e incolla speciale, righe/colonne, cancellazione, analisi, filtri, ordinamento, formato celle, elenco valori e nomi definiti.

- **Write:** revisioni più precise e commenti collegati al testo selezionato, conversazioni e risoluzione; formule matematiche annidate/in linea nei DOCX; revisione linguistica, dizionario personale e controlli della dettatura.
- **Cells:** riferimenti 3D rettangolari e riordino dei fogli, riferimenti e convalida durante le modifiche strutturali; formule matriciali localizzate, completamento nella cella e barra delle formule. Correzioni dei separatori nelle proposte SOFI.
- **Cells:** formati scientifici, frazionari, orari e calendari più fedeli; filtri, gruppi e subtotali collegati alle righe visibili. Filtri ODS standard nei casi supportati.
- **Cells:** sparkline multiple e tra fogli; scenari numerici nominati con anteprima del risultato. Collegamenti persistenti a CSV, JSON e tabelle locali, trasformazioni di tipo/spazi e aggiornamento manuale con anteprima.
- **Slides:** eredità dei font nei PPTX, livelli ODP, sfumature e ombre standard supportate; ritagli proporzionali e punto focale delle immagini, mantenuti anche nei fotogrammi video supportati.
- **Folio:** modifica di frammenti di testo e immagini originali nei casi riconosciuti, trasparenza e orientamento JPEG; regole persistenti dei moduli. Ritaglio relativo alla pagina ruotata, anteprima e possibilità di adeguare il formato al ritaglio.
- **Folio:** evidenziazioni, sottolineature e barrature ruotate con aspetto PDF standard. Modifica ed eliminazione dei commenti importati, comprese risposte, stato e popup, con protezione degli oggetti condivisi e dei riferimenti esterni.

I salvataggi conservativi mantengono le parti estranee riconosciute; le conversioni a rischio richiedono un avviso e una scelta esplicita. Le operazioni non supportate possono essere bloccate per conservare l’originale. I backup personali restano nel profilo Windows.

## Compatibilità e limiti

Il registro dei 164 interventi conta **28 verificati, 131 parziali e 5 bloccati**. La suite non dichiara compatibilità Office totale. I confronti effettuati con Office, gli schemi e i parser PDF coprono i campioni indicati nel registro; non dimostrano equivalenza su ogni documento, versione o font.

Le funzioni elencate sopra sono native entro i limiti dichiarati nei controlli. **Avanzato** usa il motore LibreOffice incluso per modificare una copia. VBA, Power Query/DAX completi, componenti aggiuntivi, collaborazione simultanea e tutti gli oggetti complessi non diventano nativi con questo aggiornamento. Alcuni elementi importati vengono soltanto conservati nel pacchetto.

I collegamenti CSV/JSON/tabelle locali si aggiornano in Cells: i valori sono celle standard, il collegamento è un metadato Workspace. Excel lo mantiene negli XLSX, ma lo elimina quando risalva in ODS. Un altro PC o un file spostato richiede il ricollegamento. Nessuna lettura automatica delle origini.

Il menu contestuale copre i comandi elencati: note/commenti, collegamenti ipertestuali e inserimento/eliminazione con spostamento di singole celle restano da aggiungere. La trasposizione delle formule modificabili è bloccata con un avviso; è disponibile quella dei valori.

Scenari: massimo 100 per foglio, 32 celle numeriche ciascuno; tabelle dati dinamiche native ancora da completare. Sparkline ODS, alcuni effetti/ritagli ODP e formule matematiche ODT possono richiedere un formato alternativo o una conversione con perdita dichiarata. La rimozione dei commenti PDF non è redazione forense.

Google Drive, OneDrive e Dropbox richiedono ancora registrazioni delle app e accessi reali; le prove dei servizi cloud non equivalgono a una sincronizzazione di tutti gli account. SharePoint e Authenticode rimangono sospesi. La dettatura dipende dal servizio e dai permessi del dispositivo; più monitor/audio fisici, PC Windows puliti, UAC reale e revisione madrelingua completa restano da collaudare.

## Installazione e aggiornamento

Il setup permette di scegliere applicazioni, cartella e più Language Pack, e scarica da uscorp.it soltanto i componenti mancanti, verificandone dimensioni e SHA-256 prima dell’installazione. Il motore comune viene riutilizzato quando è identico. Il gestore permette di modificare o rimuovere le app; i documenti personali sono conservati.

Per aggiornare: **Impostazioni → Controlla ora → Aggiorna**. Gli installer sono senza Authenticode e Windows può mostrare un avviso. Conservare una copia degli originali e verificare i documenti complessi prima di sostituirli.

[Download e Language Pack](https://www.uscorp.it/apps/workspace/downloads/#language-packs)


## Installazione e lingue

Scarica il setup, scegli le applicazioni e la cartella, quindi seleziona i Language Pack desiderati. Attendi il download verificato e autorizza Windows quando richiesto. Per modificare o rimuovere le app usa il gestore Workspace nelle Impostazioni di Windows.

I Language Pack autonomi si installano per l’utente Windows corrente. Da Impostazioni → Lingua scegli la lingua comune alle quattro app. I pacchetti non traducono i documenti.

## Documenti

Apri Write, Cells, Slides o Folio dal relativo collegamento. Conserva gli originali, controlla gli avvisi di compatibilità e salva copie dei documenti complessi. Avanzato apre una copia nel motore LibreOffice incluso. I backup personali restano nel profilo Windows.
