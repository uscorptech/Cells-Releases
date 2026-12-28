# UScorp Workspace 1.4.6

Versione stabile per Windows 10 e 11 x64.

| ID | Modifica nativa | Verifica e limiti |
|---|---|---|
| T12 | Anteprima grafica in SOFI Backup per documenti, fogli, slide e PDF, con scelta della pagina o del foglio prima di aprire la copia. | Arresto forzato di quattro processi Edge isolati. Recupero di bozze nuove mai salvate, esportazione e riapertura in Word, Excel, PowerPoint e Folio. La prima bozza viene conservata dopo 1,5 secondi senza modifiche. Guasti al disco o al profilo richiedono prove distinte. |
| C11, C14 | Funzioni di testo con parametri omessi, delimitatori multipli, ricerca inversa, gestione dei vuoti, riempimento ed errori. Nomi nelle cinque lingue. | 48 esempi confrontati con Excel e riaperti in XLSX, compresi tutti gli elementi delle matrici. Inserimento nell’editor Cells e regressione delle altre formule. |
| C17 | Conservazione del sistema di date 1900 o 1904 della cartella XLSX e dell’epoca 1904 standard in ODS. Correzione dei seriali iniziali del 1900. | Quaranta risultati confrontati con Excel e sei copie riaperte con l’epoca corretta. Ora, durate e spostamento tra cartelle con epoche differenti restano da approfondire. |
| W26 | Allineamento dei paragrafi uguali nel confronto DOCX. Inserimento, eliminazione o sostituzione selettiva dei paragrafi semplici. | Write e Word confermano i paragrafi inseriti ed eliminati senza alterare quelli circostanti. Tabelle, spostamenti fra sezioni e stili complessi richiedono ancora conservazione o interventi separati. |
| W29 | Filtro e ordinamento dei destinatari CSV nella stampa unione, anteprima aggiornata e blocco se nessun destinatario corrisponde. | Cinque lingue. DOCX riaperto in Word con il solo destinatario scelto. Campi condizionali, etichette e buste restano da aggiungere. |
| F06 | Password di apertura e dei permessi distinte, scelte per stampa, modifica e copia, AES-256 in memoria. | Interfaccia e contenuto del PDF verificati; le due password aprono il documento, i permessi risultano impostati e l’accessibilità resta abilitata. I permessi dipendono dal lettore PDF. |
| F12 | Importazione delle risposte da PDF oltre che da JSON, controllo dei tipi e raccolta in XLSX. | Folio ed Excel confermano testo, caselle e menu. I dati che assomigliano a formule vengono trattati come testo. Firme e moduli XFA non sono importabili come risposte. |
| F24 | Allineamento delle versioni PDF per testo o miniatura e visualizzazione delle pagine aggiunte o eliminate. | Una prima pagina aggiunta non fa risultare modificata la pagina successiva identica. Restano da estendere le prove alle scansioni e ai duplicati. |

Questi interventi usano il motore nativo delle app. LibreOffice resta disponibile da Avanzato per le funzioni documentate nelle versioni precedenti; la conservazione di un elemento non implica che sia modificabile.

La compatibilità totale con Office non è ancora raggiunta. Il registro privato per ID conserva prove, modalità e dipendenze. OneDrive, SharePoint, Entra e Authenticode rimangono sospesi.

## Matrice di compatibilità 1.4.6

“Nativo” indica una funzione nell’editor Write, Cells, Slides o Folio. “Avanzato” apre il motore LibreOffice incluso in una finestra dedicata. “Conservato” significa che l’elemento rimane nel file senza diventare modificabile nell’editor. Un salvataggio conservativo può essere bloccato se non è possibile mantenere una parte; la conversione richiede una copia distinta e può perdere elementi.

| Formato o funzione | Nell’editor | Avanzato o conservazione | Esempi verificati e limiti |
|---|---|---|---|
| DOCX | Testo, tabelle, sezioni, rientri, campi ed equazioni supportati. | Parti non gestite conservate nel pacchetto. | Word riapre rientri, tabelle multipagina, quattro equazioni e controlli modulo. Impaginazione e oggetti complessi restano parziali. |
| DOCM e modelli OOXML | Sottoinsieme documentale del formato corrispondente. | Progetti VBA conservati come dati. | Prove sintetiche di conservazione del pacchetto. Esecuzione dei progetti VBA di Office incompleta. |
| XLSX | Celle, formule supportate, regole, grafici e pivot supportati; sistemi data 1900 e 1904. | Connessioni, parti pivot e oggetti non interpretati conservati quando il salvataggio è consentito. | Casi Excel con LET/LAMBDA, riferimento 3D, slicer e query locali; ulteriori 48 casi testo e 40 casi data. Non tutte le formule e strutture sono modificabili. |
| XLSM | Sottoinsieme delle funzioni XLSX. | Macro e parti estranee conservate. | Il sottoinsieme testuale di automazione locale richiede consenso; non esegue un progetto VBA binario. |
| XLSB | Anteprima e modifica di valori numerici supportati in copia. | Avanzato può aprire cartelle più complete. | Campione XLSB modificato e riaperto in Excel. Editing generale di formule e strutture binarie incompleto. |
| PPTX | Testo, oggetti, tabelle, grafici ed effetti supportati. | Oggetti non interpretati conservati quando possibile. | PowerPoint riconosce tabelle, connettori, movimenti, trigger, percorsi personalizzati e audio. Animazioni e oggetti complessi restano parziali. |
| PPTM e modelli di presentazione | Sottoinsieme del documento corrispondente. | Macro conservate senza esecuzione completa. | Conservazione sintetica del pacchetto. Non equivale alla compatibilità con componenti aggiuntivi o VBA. |
| DOC, XLS e PPT | Apertura e copia tramite i percorsi documentati del motore incluso. | Salvataggio nel formato storico tramite Avanzato. | Word, Excel e PowerPoint riaprono tre campioni di testo, valore e diapositive. Possibili perdite negli oggetti complessi. |
| ODT, ODS e ODP | Lettura e modifica del sottoinsieme supportato, con dati ODF standard. | Avanzato amplia le possibilità; parti non gestite conservate o conversione segnalata. | DOCX/ODT, XLSX/ODS e PPTX/ODP; convalide ODS verificate senza metadati Workspace. Alcune impaginazioni e formule differiscono fra i motori. |
| PDF | Pagine, annotazioni, moduli, segnalibri, OCR e sostituzioni semplici del testo supportato. | Il resto del PDF originale viene mantenuto secondo l’operazione scelta. | Testo originale limitato a operatori e font standard dichiarati. Moduli XFA, font incorporati ed editing generale del testo restano incompleti. |
| Password e firme | Copie DOCX/XLSX/PPTX con password; copie PDF con password e permessi; verifica e firma PDF supportate. | Certificati Windows dell’utente. | Prove con password note e certificati temporanei. Copie di lavoro PDF e backup possono essere senza protezione, dopo avviso. Attendibilità, revoca e marca temporale non sono complete. |
| Salvataggi e recupero | Salvataggio atomico, controllo della copia, conflitti, SOFI Backup e anteprime. | Originali preservati nei test; copie distinte per conversioni rischiose. | Arresto forzato e recupero nelle quattro app. Prove su guasti a disco, PC puliti e interruzioni reali degli aggiornamenti ancora necessarie. |
| Cloud e collaborazione | Percorsi locali sincronizzati dal client cloud esterno. | Connessioni dirette e collaborazione simultanea incomplete. | OneDrive, SharePoint ed Entra sospesi. Account cloud, tenant aziendali e due client reali ancora da configurare. |

Le prove utilizzano campioni sintetici autorizzati, l’Office per Windows presente sul PC di sviluppo e il LibreOffice incluso. Non dimostrano compatibilità con ogni documento, versione Office, font o dispositivo.
