# UScorp Workspace 1.4.9

Versione stabile per Windows 10 e 11 x64. Riprende la distribuzione dalla 1.4.7; la 1.4.8 era stata preparata solo localmente per gli installer.

| ID | Modifica nativa | Prove e limiti |
|---|---|---|
| W14 | Font installati su Windows disponibili nel selettore. Nomi fuori dall’elenco storico conservati in DOCX, ODT e PPTX. Due anteprime multipagina prima/dopo la sostituzione, senza cambiare il documento prima della conferma. | Cinque lingue; font installato Abduction2002 e sostituzione Courier New. Sei pagine in anteprima e in Word per DOCX/ODT. Oggetti complessi e geometria completa restano parziali. |
| A10, W02 | Lettura degli stili ODF comuni, automatici, predefiniti, ereditati e con prefissi XML diversi. Tabulatori ODT riferiti correttamente al rientro; distanza predefinita distinta. | ODT/ODS/ODP standard senza metadati Uscorp, modifica nell’editor e riapertura in Office. Word: rientri 27/9/13,5 pt e tabulatore 207 pt. Schemi ODF validi. |
| C42 | Vista foglio XLSX esplicita per evitare che Excel ricalcoli l’altezza manuale; correzione anche sulle copie di file precedenti prive di vista. Stili e dimensioni ODS ereditati. | Excel conferma 30 pt, formula B1=31 dopo modifica di A1 a 15,5 e tre decimali. Copie conservative mantengono le parti estranee. |
| S03 | Stili ODP ereditati e proprietà esplicite di carattere. PPTX conserva anche la disattivazione esplicita del grassetto e del corsivo. | PowerPoint riapre ODP e PPTX; Arial e span in corsivo senza grassetto. Schemi/layout completi ancora parziali. |
| F16 | Dopo un’immagine filigrana non valida si può passare a una filigrana testuale e salvarla. Selettore bloccato durante la preparazione dell’immagine. | Test Folio completo, inclusa riapertura e rimozione. |
| Distribuzione | Scelta della cartella per nuove installazioni, con Sfoglia. Aggiornamenti e riparazione recuperano il percorso registrato. | Cinque setup, lingue, riparazione, rimozione, controlli dei percorsi e motore incluso verificati in ambiente isolato. Per spostare una copia esistente occorre disinstallarla prima. |

Il controllo dei salvataggi resta attivo. I campioni sono sintetici e gli originali non vengono sovrascritti. Sono verificati il bridge reale Windows per i font, salvataggi atomici, conflitti, recupero, motore incluso e regressione LAMBDA bloccata. Le anteprime dei font sono in sola lettura; lo stesso numero di pagine non dimostra una resa identica su ogni documento.

Restano aperti riferimenti ODS relativi, stili complessi, font in oggetti non interpretati e differenze fra importatori. Nel campione ODT originale Word mantiene un grassetto ereditato che lo stile standard disattiva: la copia esportata esplicita segue la disattivazione. I tabulatori a barra non sono mantenuti in ODT e richiedono avviso e conferma.

Registro: **23 requisiti verificati, 135 parziali, 6 bloccati**. Nessuna dichiarazione di compatibilità Office al 100%. Installazione reale sul PC rinviata, perché il proprietario è lontano; nessun nuovo UAC avviato. PC puliti Windows 10–11, altre versioni Office, documenti reali approvati, timestamp e hardware esterno richiedono ancora prove/accessi. OneDrive, SharePoint, Entra e Authenticode sospesi.

## Matrice di compatibilità 1.4.9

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
| ODT, ODS e ODP | Lettura e modifica del sottoinsieme supportato, con dati ODF standard. | Avanzato amplia le possibilità; parti non gestite conservate o conversione segnalata. | DOCX/ODT, XLSX/ODS e PPTX/ODP; convalide ODS verificate senza metadati Workspace; stili ODF ereditati, tre riempimenti e tabulatori con rientro riaperti in Word; font, dimensioni e riferimenti assoluti verificati anche in Excel e PowerPoint. I nomi ODS relativi restano rifiutati. Le barre verticali dei tabulatori non sono mantenute in ODT e richiedono conferma. Alcune impaginazioni e formule differiscono fra i motori. |
| PDF | Pagine, annotazioni, moduli, segnalibri, OCR, filigrane testuali o con immagine e sostituzioni semplici del testo supportato. | Il resto del PDF originale viene mantenuto secondo l’operazione scelta. | Testo originale limitato a operatori e font standard dichiarati. Moduli XFA, font incorporati ed editing generale del testo restano incompleti. |
| Password e firme | Copie DOCX/XLSX/PPTX con password; copie PDF con password e permessi; verifica e firma PDF supportate. | Certificati Windows dell’utente. | Prove con password note e certificati temporanei. Copie di lavoro PDF e backup possono essere senza protezione, dopo avviso. Attendibilità, revoca e marca temporale non sono complete. |
| Salvataggi e recupero | Salvataggio atomico, controllo della copia, conflitti, SOFI Backup e anteprime. | Originali preservati nei test; copie distinte per conversioni rischiose. | Arresto forzato e recupero nelle quattro app. Prove su guasti a disco, PC puliti e interruzioni reali degli aggiornamenti ancora necessarie. |
| Cloud e collaborazione | Percorsi locali sincronizzati dal client cloud esterno. | Connessioni dirette e collaborazione simultanea incomplete. | OneDrive, SharePoint ed Entra sospesi. Account cloud, tenant aziendali e due client reali ancora da configurare. |

Le prove utilizzano campioni sintetici autorizzati, l’Office per Windows presente sul PC di sviluppo e il LibreOffice incluso. Non dimostrano compatibilità con ogni documento, versione Office, font o dispositivo.
