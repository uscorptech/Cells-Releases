# UScorp Workspace 1.4.5

Versione stabile per Windows 10 e 11 x64.

| Interventi | Disponibilità | Prove |
|---|---|---|
| A10, C20 · convalida ODS | La convalida numerica usa la sintassi standard con la virgola fra i limiti. Lettura anche dei file precedenti con punto e virgola. | ODS privo di metadati Workspace, convertito con LibreOffice. Excel riconosce le cinque regole, i limiti e il campo obbligatorio. |
| W01 · rientri | Sinistro preciso al punto, prima riga, destro e marcatore del rientro sporgente. Trascinamento e tastiera. | DOCX e ODT riaperti in Write. Word conferma 3 pt a sinistra e 26 pt di prima riga. |
| A03, W15, W17 · tabelle multipagina | Le tabelle vengono divise fra righe mantenendo celle unite, intestazioni ripetute e tabelle interne nelle rispettive celle. | Word riapre una tabella di 35 righe su almeno tre pagine. La tabella interna è conservata. Le righe più alte dell’area stampabile richiedono ancora un adattamento. |
| C19, C20 · formule delle regole | Riutilizzo del calcolatore di Cells per formule personalizzate ed elenchi dipendenti, anche con nomi e riferimenti ad altri fogli. Titolo e messaggio d’errore, interi e celle vuote. | Modifica nell’editor, blocco di valori non validi, salvataggio e riapertura in Excel. Excel aggiorna l’elenco quando cambia la cella di origine. |
| S16 · percorsi di movimento | Punti trascinabili e tastiera per fine percorso e curvatura. La curva è coerente fra proiezione, video e PPTX. | Modifica nella diapositiva, riapertura PPTX e riconoscimento del movimento in PowerPoint. |
| F17 · segnalibri PDF | Modifica e spostamento dei rami con coordinate XYZ, FitH e altri riquadri locali. Grassetto, corsivo, colore e apertura del ramo conservati. | PDF riaperto in Folio, titolo cambiato e coordinate, stili e gerarchia verificati nel file risultante. |
| T15 · modelli personali | Salvando con lo stesso nome e categoria puoi aggiornare il modello. La versione precedente resta in SOFI Backup. | Sostituzione nell’interfaccia, una sola scheda nel catalogo e ripristino della versione precedente. |

Le formule delle regole usano le funzioni supportate da Cells. Le destinazioni esterne dei segnalibri richiedono ancora la conservazione del PDF originale. La compatibilità completa con Office è ancora in sviluppo. Il registro per ID riporta i limiti e il lavoro residuo.
