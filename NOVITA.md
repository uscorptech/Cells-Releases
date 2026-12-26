# UScorp Workspace 1.3.4

Versione per Windows 10 e 11 x64. Write, Cells, Slides e Folio si installano insieme o singolarmente. La suite e i pacchetti singoli includono LibreOffice per gli strumenti avanzati.

## Compatibilità verificata

| Formato | Funzione | Risultato sui campioni sintetici |
|---|---|---|
| DOCX, ODT | Rientri di prima riga e destra | Modifica dai righelli e riapertura in Write. Word ha letto entrambi i rientri da 27 punti nel DOCX. |
| XLSX | Riferimenti 3D, LET, LAMBDA, XLOOKUP e SEQUENCE | Dopo la modifica di B2, Excel ha restituito 61, 21, 5, 20 e 210. |
| XLSX | Slicer esistente | Selezione multipla in Cells. Excel ha riaperto la pivot filtrata su Nord e Sud. Il risultato della pivot si aggiorna in Excel. |
| XLSX | Power Query | Conservazione della definizione originale. Cells legge tabelle locali letterali e proiezioni di colonne. Excel ha riaperto la query CampioneLocale con le righe Nord 100 e Sud 200 importate nel foglio. |
| PPTX | Livelli | Rinomina, visibilità e blocco di spostamento e ridimensionamento. Riapertura verificata in Slides. |
| PDF | Ritaglio | Regolazione del CropBox per intervallo di pagine. La riapertura conferma le dimensioni. Il ritaglio lascia il contenuto nel PDF. |

## Salvataggio

Workspace verifica la copia prima di sostituire il file. I pacchetti Office e OpenDocument vengono riaperti e il programma controlla le parti scritte. Windows rilegge il file temporaneo prima della sostituzione. Le conversioni richiedono una conferma quando possono perdere dati.

Il motore avanzato può produrre risultati diversi da Excel. Sui campioni con LAMBDA, slicer e Power Query, la conversione automatica in XLSX viene bloccata quando rileva nuovi errori di formula o parti mancanti o alterate. Per conservare gli elementi originali usa il salvataggio nel formato di partenza.

La compatibilità Office resta parziale. Le macro VBA sono conservate nei pacchetti compatibili, senza esecuzione. DAX, le fonti M esterne e la creazione di slicer richiedono strumenti dedicati. Il programma di installazione è privo di firma Authenticode. I cataloghi di aggiornamento sono firmati.
