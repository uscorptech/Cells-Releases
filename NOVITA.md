# UScorp Workspace 1.3.7

Versione stabile per Windows 10 e 11 x64. La suite e le singole app includono LibreOffice per gli strumenti avanzati.

| Formato | Funzione nativa | Prove |
|---|---|---|
| DOCX e ODT | Margini per lato e numerazione per sezione, con prefisso e numeri romani o lettere | Riapertura in Write e Word. Verificati quattro margini e numerazione T-X. |
| XLSX | Formati personalizzati per positivi, negativi, zero e testo, colori e condizioni | Excel ha riaperto i valori (4,00), zero e ID B. |
| XLSX e XLSB | Anteprima del primo foglio in sola lettura fino a 64 MiB | Campione da 25 MiB, flusso chiuso dopo l’apertura. Provato anche l’annullamento. |
| PPTX | Percorsi personalizzati, diapositive nascoste e prova intervalli | PowerPoint ha riconosciuto il percorso Vendite, la seconda diapositiva nascosta e il tempo di avanzamento. |
| PDF e XLSX | Dati dei moduli in JSON, raccolta delle risposte in un foglio | Riapertura in Folio e due risposte in Excel, inclusa una stringa simile a una formula. |
| PDF | Oscuramento in una copia separata | Verifica dopo la riapertura di testo, annotazioni, moduli e allegati. |
| DOCX e PPTX | SOFI crea un documento o una presentazione dalla selezione di Cells | Riapertura in Word e PowerPoint con origine, formula e risultato. |

L’oscuramento trasforma tutte le pagine in immagini. La copia perde il testo ricercabile, i moduli, i collegamenti, le firme, gli allegati e i segnalibri. L’originale e le bozze locali conservano i dati. Il limite complessivo è 60 megapixel.

L’anteprima di Cells ha limiti di dimensione e di contenuto. I percorsi di Slides seguono l’ordine delle diapositive. La compatibilità Office resta parziale. Le macro VBA sono conservate nei pacchetti compatibili senza esecuzione. Le query M supportate in Cells sono limitate alle tabelle locali e alla selezione di colonne.

I cataloghi di aggiornamento sono firmati. Gli installer sono privi di firma Authenticode.
