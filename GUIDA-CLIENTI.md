# Workspace 1.3.3

Versione stabile con [motore documentale incluso](https://www.libreoffice.org/licenses/), pulsanti della finestra integrati, ribbon a gruppi adattivi e SOFI dentro l'area di lavoro. Write ha righelli sui due assi e spostamento; Cells righe e colonne ridimensionabili con adattamento al doppio clic e salvataggio XLSX/ODS; Slides un tema classico con titolo e sottotitolo, miniature e note; Folio font CJK. [Dettagli e limiti](NOVITA.md). Il lavoro complessivo rimane aperto. OneDrive e Authenticode sono rinviati. Le app usano il profilo Windows Workspace e il canale stabile di uscorp.it.

Software gratuito proprietario per Windows 10–11 x64. **Workspace gestisce Write, Cells, Slides e Folio**, quattro applicazioni indipendenti. Nessun account obbligatorio per lavorare sui documenti. Italiano, inglese, spagnolo, francese e tedesco; temi Predefinito e Uscorp Tech, chiaro/scuro/automatico.

[Download ufficiale](https://www.uscorp.it/apps/workspace/downloads/) · [Singole app](https://www.uscorp.it/apps/workspace/downloads/) · [Funzioni e limiti](NOVITA.md) · [SOFI](NOVITA.md)

## Installazione e gestione

L’installer generale permette di scegliere le app; i pacchetti singoli preselezionano l’app richiesta. In Windows compare una sola voce Uscorp Workspace, con percorso `%ProgramFiles%/Uscorp Tech/Workspace`. Il desktop contiene soltanto i collegamenti **Write, Cells, Slides e Folio** scelti durante l’installazione. La voce **Workspace** del menu Start apre il gestore per aggiungere, riparare o rimuovere i componenti. Il motore comune non costituisce un’app editor separata.

I vecchi collegamenti con prefisso Uscorp vengono rimossi soltanto se puntano ai programmi della suite. I collegamenti personali in conflitto sono conservati. La rimozione mantiene documenti e copie personali. Le associazioni facoltative presentano nomi brevi e icone specifiche: una pagina con il piccolo simbolo dell’app. La scelta dell’app predefinita rimane nelle impostazioni di Windows; il setup non forza UserChoice.

Servono .NET Framework 4.8 e WebView2. Se manca WebView2, il setup propone il bootstrapper Microsoft verificato; richiede Internet per quel componente. Per .NET mancante indica il download Microsoft. Il motore avanzato include le proprie librerie Microsoft Visual C++ x64 originali, con licenza, nella sua cartella. Authenticode rimane rinviato dal proprietario; i cataloghi degli aggiornamenti sono firmati con la chiave di distribuzione originale.

## Novità e compatibilità

| App | Funzioni |
| --- | --- |
| Write | Pagine automatiche, colonne, celle unite e intestazioni ripetute; commenti, note, sommario e revisioni per paragrafo. Stili DOCX ereditati, proprietà predefinite, formattazione diretta e collegamenti web/email conservati nei passaggi DOCX/ODT. Ctrl+clic apre i collegamenti supportati. |
| Cells | 172 funzioni nel catalogo, formule fra fogli, ricerche, date e matrici dinamiche; tabelle, filtri, condizioni e convalida. Quattro tipi di grafico a una serie, fino a 12 voci. PivotTable e cache native XLSX. I grafici esterni vengono associati tramite le relazioni del file, senza assumere nomi o numeri delle parti. |
| Slides | Oggetti liberi, gruppi e livelli, allineamenti, distribuzione e guide; schema comune; Comparsa e Dissolvenza al clic; MP4/MP3/WAV incorporati; vista relatore e proiezione su schermo scelto. |
| Folio | OCR Windows, moduli compilabili, link e segnalibri; unione, estrazione, rimozione e duplicazione delle pagine, conservando i campi supportati. |
| Tutte | Barra e accesso rapido personalizzabili, incolla formattato sanificato, rapporto di compatibilità, SOFI Backup e pannello SOFI flottante. |

La compatibilità con Office e OpenDocument è **parziale**. Il pulsante Avanzato apre una copia completa in un editor LibreOffice separato, incluso nell'installer; dalla Home si possono scegliere anche file XLSB o documenti fino a 512 MB per quel percorso. L'editor Workspace ordinario conserva il limite di 24 MB. VBA, Power Query/DAX, slicer e altre funzioni Microsoft non hanno parità completa; il corpus Excel ha confermato una differenza LAMBDA del motore avanzato. Un ricalcolo che introduce nuovi errori viene scartato. Master multipli sono supportati, con limiti sugli elementi complessi. I connettori cloud diretti e la collaborazione simultanea non sono inclusi.

## SOFI contestuale

Collega facoltativamente il tuo server personale con `.sofi-connection`. Le credenziali restano cifrate con Windows DPAPI e non passano al renderer. Le azioni contestuali acquisiscono solo il testo o le celle scelti: riscrittura, correzione, traduzione, analisi o spiegazione di formule, proposte di formule, note della diapositiva e riassunto della pagina PDF.

Prima dell’invio puoi leggere/modificare la richiesta e il testo da condividere. Una proposta che modifica il documento apre il confronto Prima/Proposta; può essere modificata o annullata. Prima di applicarla viene salvata una copia in SOFI Backup. Ctrl+Z annulla la modifica; le revisioni Write restano attive. Le proposte vengono bloccate se il documento cambia. Cells calcola il risultato della formula prima dell’applicazione e rifiuta formule non supportate o malformate. Nessun codice, HTML o comando restituito dal modello viene eseguito.

Il server personale può usare il proprio provider autorizzato. Il collegamento ChatGPT diretto richiede ancora l’abilitazione del client proprietario da OpenAI. Nei test è stato usato un server simulato: nessuna credenziale personale o chiamata IA a pagamento.

## Modelli e aggiornamenti

Il [catalogo firmato](https://www.uscorp.it/download/workspace/) offre 60 modelli, 12 per ciascuna lingua. Il client verifica firma, dimensione e SHA-256 prima dell’apertura come copia. I documenti personali non vengono caricati. Offline rimangono i modelli inclusi e la cache valida.

Da Impostazioni scegli **Controlla ora**, poi **Aggiorna**. Il primo download è un piccolo programma che verifica l’installer completo e chiede conferma per scaricarlo (circa 539 MB). Salva i documenti e chiudi le app prima di proseguire. Anche chi usa la 1.1.2 può aggiornare da qui. Le versioni di prova precedenti passano al profilo stabile, con le impostazioni di Workspace. Il profilo di prova conserva i suoi dati.

