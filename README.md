# Elaborazione Dati HR con AI

Questo repository contiene un flusso di automazione n8n preimpostato per l'elaborazione dei CV e l'estrazione di dati strutturati per processi HR. Il flusso utilizza intelligenza artificiale per l'analisi ed estrazione di testo.

## Configurazione del flusso n8n

Per motivi di sicurezza, dal file `Caricamento anagrafiche database.json` sono state rimosse tutte le informazioni sensibili come gli ID delle cartelle su Google Drive, i riferimenti ai Fogli Google personali e le chiavi API utilizzate nel processo originale.

Per utilizzare correttamente questo flusso, segui questi passaggi per riattivare e configurare i nodi:

### 1. Requisiti e Credenziali
All'interno di n8n, dovrai configurare le seguenti **credenziali** e collegarle nei nodi rispettivi:
- **Google Drive**: per l'accesso e la lettura dei file da processare.
- **Google Sheets**: per la scrittura e l'aggiornamento dei dati estratti sulle tue tabelle.
- **OpenRouter (o altro provider LLM compatibile)**: per il nodo _AI Agent_ in modo da attivare l'agente conversazionale.
- **Mistral OCR**: Una chiave API (HTTP Bearer Auth) nel nodo _Caricamento API Mistral_ per estrarre in modo affidabile il testo dai documenti.

### 2. Sostituzione di ID e URL personali (Target File)
Entra in n8n, apri il flusso e in alcuni nodi noterai dei placeholder o messaggi di errore (come `INSERIRE_ID_CARTELLA_DRIVE_QUI`, ecc.). Dovrai sostituire questi valori inserendo i tuoi ID effettivi. 

**Nel Nodo Google Drive ("Search files and folders"):**
- Seleziona e inserisci l'**ID della tua cartella Google Drive** da cui il flusso scaricherà ciclicamente i file.

**Nei Nodi Google Sheets:**
- Sostituisci l'ID del foglio Database con l'**ID del tuo Google Sheet** di destinazione in cui desideri salvare le anagrafiche dei docenti estratti.
- Sostituisci l'ID del foglio Log personale per tracciare il momento dei caricamenti.
- Assicurati di selezionare i nomi o gli ID (GID) corretti dei rispettivi fogli di lavoro al loro interno.

### 3. Inserimento e Struttura Dati Corretta
Il flusso è progettato per mappare e inserire dati strutturati direttamente nel tuo Foglio Google. Affinché la mappatura funzioni, il file Google Sheets di destinazione per i **Docenti** deve necessariamente contenere le seguenti intestazioni di colonna:
- `Docente_ID` (Utilizzato come identificatore per determinare se aggiornare o aggiungere la riga)
- `Nome`
- `Cognome`
- `Anagrafica`
- `Contatti`
- `Inquadramento_professionale`
- `Esperienze_professionali`
- `Docenza_formazione_erogata`
- `Formazione_titoli`
- `Certificazioni_abilitazioni`
- `Competenze_trasversali`
- `ESG_sostenibilita`
- `Amministrativo_privacy`
- `Gestione_documentale`
- `Note`

Una volta configurati tutti gli accessi, le chiavi API e le strutture dei fogli con le stesse colonne del template, sarai in grado di eseguire il flusso con successo inserendo un CV nella cartella Google Drive di input!
