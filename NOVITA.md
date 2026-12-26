# UScorp Workspace 1.4.3

Versione stabile per Windows 10 e 11 x64.

| Funzione | Disponibilità | Prove |
|---|---|---|
| Write · sezioni DOCX | Inizio continuo, alla pagina successiva, pari o dispari. Orientamento, colonne e vincoli di paragrafo. | Word ha riaperto una seconda sezione orizzontale a due colonne su pagina dispari, con tre pagine totali. |
| Cells · XLSB e grandi XLSX | Nel primo foglio, seleziona un numero per cambiarlo in una copia. Le formule conservano i risultati precedenti fino al ricalcolo in Excel. | Excel ha ricalcolato B2 a 42 nell’XLSB e D120001 a 18,75 nell’XLSX da 480.004 celle. |
| Cells · grafici XLSX | Colonne e linea su asse destro, titoli degli assi e scelta delle due serie. | Riapertura in Cells ed Excel con due serie e asse secondario. |
| Slides · dispense | In Relatore, scegli Dispense e note. Anteprima A4 con 2, 3, 4, 6 o 9 slide oppure una slide per pagina con note. | Stampa PDF di quattro diapositive con tutti e sei i formati. |
| Folio · firme PDF | Verifica delle firme CMS compatibili, intervallo coperto, dati successivi e attendibilità locale. Per firmare, scegli una copia e un certificato Windows. | Prova con certificato temporaneo autofirmato e controllo del riquadro di firma. |

Cells modifica soltanto numeri esistenti in file compatibili fino a 24 MB. Per XLSB e grandi XLSX il primo foglio mostra fino a 600.000 celle. Folio firma una copia di un PDF privo di firme, con pagina non ruotata, usando l’orologio del PC. La verifica offline dipende dai certificati disponibili sul sistema.

Il supporto Office resta parziale. Per i formati storici DOC, XLS e PPT è disponibile la conversione con LibreOffice. VBA, Power Query, DAX, documenti protetti da criteri aziendali e componenti aggiuntivi hanno limitazioni. Conserva gli originali.
