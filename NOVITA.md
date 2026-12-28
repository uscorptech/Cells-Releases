# UScorp Workspace 1.4.7

Versione stabile per Windows 10 e 11 x64.

| ID | Modifica nativa | Prove e limiti |
|---|---|---|
| W02 | Tabulatori allineati a sinistra, al centro, a destra, al carattere decimale e barra verticale nell’editor e nell’anteprima. | Posizioni e cursore verificati, modifica senza sostituire i caratteri di tabulazione. Testo a capo, allineamenti di paragrafo non sinistri e altri font restano da ampliare. |
| W03 | Puntini, trattini e linee visibili nell’editor; corretti gli stili standard ODT. | DOCX e ODT riaperti in Word: tre riempimenti distinti e tabulatori a 180 pt. La barra verticale non è mantenuta in ODT: l’app avvisa prima di salvare e consente di annullare. |
| F16 | Filigrane con PNG/JPEG, oltre al testo. Posizione, larghezza, opacità, rotazione, intervallo di pagine e rimozione selettiva. | Anteprima e PDF riaperto: sole pagine 1 e 3, immagine condivisa, opacità 25%, rotazione 30°. File fino a 8 MB e 16 MP; SVG e dimensioni eccessive respinti. Verificare altri lettori e pagine già ruotate. |

Le funzioni indicate sono native. LibreOffice resta disponibile da Avanzato. La compatibilità completa con Office resta incompleta; OneDrive, SharePoint, Entra e Authenticode rimangono sospesi.

<a id="matrice-di-compatibilità-146"></a>

## Matrice di compatibilità 1.4.7

“Nativo” indica una funzione nell’editor Write, Cells, Slides o Folio. “Avanzato” apre il motore LibreOffice incluso in una finestra dedicata. “Conservato” significa che l’elemento rimane nel file senza diventare modificabile nell’editor. Un salvataggio conservativo può essere bloccato se non è possibile mantenere una parte; la conversione richiede una copia distinta e può perdere elementi.

| Formato o funzione | Nell’editor | Avanzato o conservazione | Esempi verificati e limiti |
|---|---|---|---|
| DOCX | Testo, tabelle, sezioni, rientri, tabulatori, campi ed equazioni supportati. | Parti non gestite conservate nel pacchetto. | Word riapre rientri, tabelle multipagina, quattro equazioni e controlli modulo. Impaginazione e oggetti complessi restano parziali. |
| DOCM e modelli OOXML | Sottoinsieme documentale del formato corrispondente. | Progetti VBA conservati come dati. | Prove sintetiche di conservazione del pacchetto. Esecuzione dei progetti VBA di Office incompleta. |
| XLSX | Celle, formule supportate, regole, grafici e pivot supportati; sistemi data 1900 e 1904. | Connessioni, parti pivot e oggetti non interpretati conservati quando il salvataggio è consentito. | Casi Excel con LET/LAMBDA, riferimento 3D, slicer e query locali; ulteriori 48 casi testo e 40 casi data. Non tutte le formule e strutture sono modificabili. |
| XLSM | Sottoinsieme delle funzioni XLSX. | Macro e parti estranee conservate. | Il sottoinsieme testuale di automazione locale richiede consenso; non esegue un progetto VBA binario. |
| XLSB | Anteprima e modifica di valori numerici supportati in copia. | Avanzato può aprire cartelle più complete. | Campione XLSB modificato e riaperto in Excel. Editing generale di formule e strutture binarie incompleto. |
| PPTX | Testo, oggetti, tabelle, grafici ed effetti supportati. | Oggetti non interpretati conservati quando possibile. | PowerPoint riconosce tabelle, connettori, movimenti, trigger, percorsi personalizzati e audio. Animazioni e oggetti complessi restano parziali. |
| PPTM e modelli di presentazione | Sottoinsieme del documento corrispondente. | Macro conservate senza esecuzione completa. | Conservazione sintetica del pacchetto. Non equivale alla compatibilità con componenti aggiuntivi o VBA. |
| DOC, XLS e PPT | Apertura e copia tramite i percorsi documentati del motore incluso. | Salvataggio nel formato storico tramite Avanzato. | Word, Excel e PowerPoint riaprono tre campioni di testo, valore e diapositive. Possibili perdite negli oggetti complessi. |
| ODT, ODS e ODP | Lettura e modifica del sottoinsieme supportato, con dati ODF standard. | Avanzato amplia le possibilità; parti non gestite conservate o conversione segnalata. | DOCX/ODT, XLSX/ODS e PPTX/ODP; convalide ODS verificate senza metadati Workspace; tre riempimenti di tabulazione ODT riaperti in Word. Le barre verticali dei tabulatori non sono mantenute in ODT e richiedono conferma. Alcune impaginazioni e formule differiscono fra i motori. |
| PDF | Pagine, annotazioni, moduli, segnalibri, OCR, filigrane testuali o con immagine e sostituzioni semplici del testo supportato. | Il resto del PDF originale viene mantenuto secondo l’operazione scelta. | Testo originale limitato a operatori e font standard dichiarati. Moduli XFA, font incorporati ed editing generale del testo restano incompleti. |
| Password e firme | Copie DOCX/XLSX/PPTX con password; copie PDF con password e permessi; verifica e firma PDF supportate. | Certificati Windows dell’utente. | Prove con password note e certificati temporanei. Copie di lavoro PDF e backup possono essere senza protezione, dopo avviso. Attendibilità, revoca e marca temporale non sono complete. |
| Salvataggi e recupero | Salvataggio atomico, controllo della copia, conflitti, SOFI Backup e anteprime. | Originali preservati nei test; copie distinte per conversioni rischiose. | Arresto forzato e recupero nelle quattro app. Prove su guasti a disco, PC puliti e interruzioni reali degli aggiornamenti ancora necessarie. |
| Cloud e collaborazione | Percorsi locali sincronizzati dal client cloud esterno. | Connessioni dirette e collaborazione simultanea incomplete. | OneDrive, SharePoint ed Entra sospesi. Account cloud, tenant aziendali e due client reali ancora da configurare. |

Le prove utilizzano campioni sintetici autorizzati, l’Office per Windows presente sul PC di sviluppo e il LibreOffice incluso. Non dimostrano compatibilità con ogni documento, versione Office, font o dispositivo.
