# Workspace 1.5.0

Quattordici Language Pack condivisi da Write, Cells, Slides e Folio. Selezione multipla nel setup e pacchetti autonomi per l’utente Windows; pagina download con un solo elenco a scorrimento. Nuovo setup scaricabile più piccolo, componenti scaricati in base alla selezione e verificati prima dell’installazione. Cartella personalizzabile e unica registrazione Workspace conservate. [Uso, prove e limiti](https://www.uscorp.it/apps/workspace/downloads/#language-packs).

Include il lavoro cumulativo precedente: riferimenti e campi Write, grafici multiserie Cells e Slides, modifica dei commenti PDF importati e collegamenti cloud. [Blocco nativo](https://www.uscorp.it/apps/workspace/) · [Cloud](https://www.uscorp.it/apps/workspace/). Google Drive, OneDrive e Dropbox richiedono le registrazioni dell’organizzazione, ancora assenti; iCloud usa il client ufficiale, MEGA usa MEGAcmd. SharePoint e Authenticode sospesi.

Compatibilità Office parziale. Le prove in Word, Excel e PowerPoint verificano i casi dichiarati, non una parità generale con Microsoft Office. Rimangono le dipendenze documentate nel [registro](https://www.uscorp.it/apps/workspace/), inclusi account reali, certificati, macchine pulite e hardware per il collaudo fisico. Traduzioni nuove automatiche; revisione madrelingua integrale da completare.

Distribuzione autorizzata dal proprietario per questa versione su uscorp.it e GitHub, sorgenti privati e release pubbliche. L’installazione reale sul PC del titolare resta rinviata.


# Language Pack condivisi · Workspace 1.5.0

Quattordici pacchetti: inglese, francese, tedesco, spagnolo, cinese mandarino in scrittura semplificata, giapponese, arabo, russo, polacco, portoghese, hindi, svedese, finlandese e greco. Italiano incluso. Le cinque lingue originarie restano integrate per non perdere funzionalità nelle installazioni senza rete.

Un pacchetto contiene 1.331 testi dell’interfaccia comune e delle quattro app. I dati sono JSON, senza codice eseguibile o traduzione dei documenti. Le nuove traduzioni sono automatiche; copertura e interfaccia sono collaudate, revisione integrale da parlanti nativi ancora da completare. Le formule mantengono gli identificativi supportati: installare una lingua non implementa nuovi dialetti delle formule Excel.

## Installazione

- Nel setup Workspace selezionare le app e più lingue nella lista con caselle. Il setup scarica componenti comuni, soli avviatori selezionati, motore necessario e pacchetti scelti. I componenti hanno URL di versione fisse, dimensioni e SHA-256 incorporati nel setup coperto dal catalogo di aggiornamento firmato. Download completati prima dell’unica elevazione richiesta per la transazione principale.
- Dal sito scegliere una lingua nel selettore a scorrimento. Il relativo EXE installa il pacchetto per l’utente Windows corrente e lo attiva per tutte e quattro le app, senza privilegi amministrativi. Serve Workspace 1.5.0 o successivo.
- Impostazioni → Lingua permette di cambiare tra lingue integrate e pacchetti validi installati. La scelta è condivisa; altre finestre si riallineano al focus o entro circa cinque secondi.

I pacchetti scelti nel setup sono comuni agli utenti dell’installazione. Quelli autonomi sono nel profilo personale. La preferenza personale può essere cambiata da qualsiasi app. Aggiornamenti e riparazioni conservano selezione e cartella. Una rimozione completa dal gestore elimina i pacchetti globali registrati; documenti e pacchetti personali restano nel profilo dell’utente. Il setup installato può disinstallare anche senza rete; aggiunta/riparazione possono richiedere Internet e usano i download verificati ancora presenti in cache.

Arabo: interfaccia RTL, controlli finestra e geometria dei documenti conservati. Font di sistema Windows per arabo, CJK e hindi; nessun font proprietario Microsoft ridistribuito. Per font assenti usare i controlli font già disponibili nell’app.

## Verifiche

`tests/languages.mjs`: 14 cataloghi completi, segnaposto, esclusione dei nomi font e degli identificativi formula, 56 avvii editor con bridge simulato. Screenshot arabo, cinese, giapponese e hindi. `tests/languages-native.cs`: convalida, installazione, preferenza condivisa, dati troncati e codici/percorso non validi, solo in cartelle isolate. `setup/build.ps1 -Test`: selezione multipla, ricevute precedenti/nuove, soli componenti richiesti, installazione di due lingue, riparazione, aggiornamento e rimozione con ripristino su errore.

Non collaudati qui: nuova installazione interattiva su Windows 10/11 puliti con UAC reale; revisione madrelingua completa. Nessuna installazione reale o modifica del profilo Workspace del titolare durante queste prove. Authenticode resta rinviato, quindi Windows può mostrare l’avviso di autore sconosciuto.
