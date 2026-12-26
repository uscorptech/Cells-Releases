# UScorp Workspace 1.4.2

Versione stabile per Windows 10 e 11 x64.

| Funzione | Disponibilità | Prove |
|---|---|---|
| Password Office | Write, Cells e Slides aprono DOCX, XLSX e PPTX protetti con password nota. Per salvare, scegliere una nuova copia protetta. SOFI Backup è sospeso per i documenti aperti con password. | Controllo in memoria dei byte della copia prima del salvataggio. Word, Excel e PowerPoint hanno riaperto i campioni protetti. |
| Firme Office | Verifica locale delle firme dei pacchetti tramite Windows. Il pannello mostra separatamente l’integrità e l’attendibilità del certificato. | Un certificato autofirmato di prova ha dato integrità verificata e attendibilità non confermata. |
| Formati storici | In Avanzato, LibreOffice crea una copia DOC, XLS o PPT dopo conferma. La conversione può modificare o omettere elementi avanzati. | I tre campioni sono stati riaperti in Workspace e Office. |

Per i file con password la suite utilizza msoffcrypto-tool e il runtime Python incluso nel motore documentale. I documenti protetti da criteri aziendali richiedono i servizi del titolare. Conservare il file originale e la password.
