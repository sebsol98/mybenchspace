---

editor_options: 
  markdown: 
    wrap: 72
---

<p align="center">

<img src="images/mascot.png" alt="Ranni, la mascotte di MyBenchSpace" width="150"/>

</p>

<h1 align="center">

MyBenchSpace

</h1>

<p align="center">

<b>Software per il laboratorio progettato e costruito da me, ricercatore senza formazione da programmatore, con l'IA come compagna di sviluppo.</b>

</p>

<p align="center">

<a href="README.md">🇬🇧 English version</a> · <a href="https://mybenchspace.app">mybenchspace.app</a>

</p>

------------------------------------------------------------------------

## Perché l'ho fatto

Lavoro al bancone. Quaderni di carta, fogli Excel per le master mix, scatole del congelatore segnate in tabelle che nessuno aggiorna. Gli strumenti in commercio erano troppo cari, troppo generici o troppo lenti per il lavoro di tutti i giorni.

Così ho costruito gli strumenti che mi servivano. Non avevo mai scritto un'app. In **circa tre mesi** (da settembre a dicembre 2026) ho imparato abbastanza da progettare, costruire, testare e distribuire tre app collegate tra loro, lavorando con assistenti di programmazione basati sull'IA (soprattutto [Claude Code](https://claude.com/claude-code); il primo prototipo di MyLIMS con Gemini e Bolt).

L'IA ha scritto gran parte del codice. **Io** ho deciso cosa costruire, come doveva comportarsi, cosa era sicuro e cosa era corretto, e l'ho verificato sul lavoro vero di laboratorio.

## Le app

``` mermaid
flowchart LR
    B["<b>MyBlot</b><br/>Western blot<br/>iOS · Android · Web"]
    N["<b>MyBenchBook</b><br/>Quaderno di laboratorio elettronico<br/>iOS · Android · macOS · Windows"]
    L["<b>MyLIMS</b><br/>Magazzino e gestione del laboratorio<br/>Web, server in sede"]
    B -- "pacchetto esperimento (.mywb)" --> N
    N -- "schede del magazzino" --> L
    N -- "quaderni di laboratorio (PDF + testo)" --> L
```

+---------------------------------------------------------------------------+--------------------------------------------------------------+------------------------------------------------------------+
|                                                                           |                                                              |                                                            |
+===========================================================================+==============================================================+============================================================+
| ![Logo MyBenchBook](images/mybenchbook-logo.png){alt="Logo MyBenchBook"}\ | ![Icona MyBlot](images/myblot-icon.png){alt="Icona MyBlot"}\ | ![Logo MyLIMS](images/mylims-logo.png){alt="Logo MyLIMS"}\ |
| **MyBenchBook**\                                                          | **MyBlot**\                                                  | **MyLIMS**\                                                |
| ~quaderno\ di\ laboratorio\ elettronico~                                  | ~compagna\ per\ il\ Western\ blot~                           | ~magazzino\ e\ gestione\ del\ laboratorio~                 |
+---------------------------------------------------------------------------+--------------------------------------------------------------+------------------------------------------------------------+

### 📓 MyBenchBook: un quaderno che ragiona come un ricercatore

Un quaderno sfogliabile a pagine A4 vere: **quello che vedi è esattamente quello che esporti** (PDF o Word modificabile).

- **Dettatura vocale tutta sul dispositivo** (Whisper): l'audio non lascia mai il telefono. Ho messo a punto il prompt con registrazioni vere finché non ha scritto bene "53 kDa", "20 µg", "4 °C" e i nomi dei geni.
- **Riorganizzazione degli appunti con l'IA** (Claude, tramite il mio backend: nessuna chiave nell'app), con quote mensili per piano.
- **Appunti scritti a mano → pagina ordinata**: una foto degli appunti di carta diventa titoli, tabelle e blocchi di calcolo. Le letture incerte sono evidenziate e l'IA segnala i calcoli che non tornano.
- **Calcolatori di reazione**: digestioni, PCR, ligazioni (rapporto inserto:vettore, fmol di estremità, verificate sulle formule di Promega BioMath), diluizioni, piastre da 6 a 96 pozzetti, ordine di caricamento del gel, master mix con scorta. La pagina salva una **fotografia dei risultati**: un quaderno non cambia da solo se un giorno cambia una formula.
- **Protocolli** salvati, **ricerca** in tutti i quaderni che apre la pagina giusta, **sincronizzazione cloud** tra dispositivi, **laboratori** con quaderni condivisi in sola lettura e vista del PI.

### 🧪 MyBlot: il Western blot passo per passo

App native per iPhone (Swift/SwiftUI) e Android (Kotlin), più una web app (React/TypeScript), sugli stessi dati. Quantificazione proteica con retta di taratura, volumi di campioni e master mix, corsie del gel, foto del Ponceau con le bande, anticorpi, esposizioni. Con un tocco l'esperimento arriva in MyBenchBook come pagina ordinata.

### 🧊 MyLIMS: dove sta ogni provetta

Un LIMS web (Python/FastAPI + PostgreSQL + React) per tutto il laboratorio: stanze → congelatori → rack → scatole → aliquote, campioni master e la loro genealogia, lotti di reagenti e ordini, import/export Excel, ruoli (PI / ricercatore / visitatore) e un **registro delle attività a prova di manomissione** (ogni voce è sigillata con l'impronta della precedente). Pensato per un server in sede, con HTTPS, backup e guida all'installazione. MyBenchBook si collega con un QR code per citare gli oggetti del magazzino negli esperimenti e per consegnare i quaderni del laboratorio.

## Come lavoro con l'IA

La competenza non è scrivere prompt: è **guidare un progetto** con un collaboratore velocissimo e molto letterale.

+------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| Cosa faccio                                                                                                      | Perché                                                                                                                                                                  |
+==================================================================================================================+=========================================================================================================================================================================+
| **Prima la specifica**: un documento di riferimento per ogni app e un prototipo HTML cliccabile prima del codice | L'IA costruisce quello che descrivi: la descrizione deve essere giusta                                                                                                  |
+------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| **Una memoria del progetto** (`CLAUDE.md` + un file di passaggio di consegne) con ogni decisione e il suo motivo | Ogni sessione dell'IA riparte da zero: le decisioni non devono perdersi o essere annullate senza accorgersene                                                           |
+------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| **Test su tutto**, e nessun "fatto" senza test                                                                   | \~1.400 test automatici mi permettono di cambiare le cose senza rompere quello che funziona                                                                             |
+------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| **Verifico con la realtà**, non sulla parola dell'IA                                                             | Audio vero per la dettatura, Word stesso per l'export .docx, formule pubblicate per i calcolatori, due dispositivi veri per la sincronizzazione                         |
+------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| **Le decisioni su sicurezza e privacy le prendo io**                                                             | Nessuna chiave segreta nelle app, sicurezza a livello di riga su ogni tabella, l'audio resta sul dispositivo, informativa aggiornata *prima* di aggiungere un fornitore |
+------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| **Un unico contratto tra le app**, modificato in un solo posto                                                   | Tre app in cinque linguaggi restano compatibili                                                                                                                         |
+------------------------------------------------------------------------------------------------------------------+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

<details>

<summary><b>Esempio: alcune righe della memoria del progetto</b></summary>

> - Ogni esperimento ha sempre una data. Se l'utente non la sceglie si usa quella di oggi; si può modificare.
> - Ogni esperimento inizia su una pagina A4 nuova. La vista quaderno mostra le pagine del PDF generato: quello che si vede è quello che si esporta.
> - Mai chiamate dirette dall'app ad API di IA a pagamento, mai chiavi segrete nell'app.
> - L'audio non lascia mai il dispositivo; al backend va solo testo.
> - Calcoli: la pagina salva gli input **e una fotografia dei risultati**, così editor, PDF e Word mostrano sempre gli stessi numeri anche se un giorno le formule cambiano (integrità del quaderno).
> - **Il testo è la parte più importante dell'app**: priorità a scrittura e modifica curate.

</details>

## In numeri

+-----------------------------------+-------------------------------------------------------------------------------------------------------------------+
|                                   |                                                                                                                   |
+===================================+===================================================================================================================+
| ⏱️ Tempo                          | \~3 mesi, insieme al lavoro in laboratorio (set → dic 2026)                                                       |
+-----------------------------------+-------------------------------------------------------------------------------------------------------------------+
| 📱 Piattaforme                    | iOS, Android, macOS, Windows, web                                                                                 |
+-----------------------------------+-------------------------------------------------------------------------------------------------------------------+
| 🧑‍💻 Linguaggi e framework          | Dart/Flutter, Swift/SwiftUI, Kotlin/Compose, TypeScript/React, Python/FastAPI, SQL                                |
+-----------------------------------+-------------------------------------------------------------------------------------------------------------------+
| 🗂️ Codice                         | \~175.000 righe in 6 repository, oltre 500 commit                                                                 |
+-----------------------------------+-------------------------------------------------------------------------------------------------------------------+
| ✅ Test                           | \~1.400 test automatici                                                                                           |
+-----------------------------------+-------------------------------------------------------------------------------------------------------------------+
| ☁️ Backend                        | Supabase (Postgres + sicurezza a livello di riga, Edge Functions in Deno), Whisper sul dispositivo, API di Claude |
+-----------------------------------+-------------------------------------------------------------------------------------------------------------------+
| 🌍 Lingue                         | Inglese e italiano ovunque, anche nelle email e nelle pagine legali                                               |
+-----------------------------------+-------------------------------------------------------------------------------------------------------------------+

## Screenshot

MyBenchBook su iPhone (dati di esempio):

+-------------------------------------+----------------------------------------------+--------------------------------------------+
|                                     |                                              |                                            |
+=====================================+==============================================+============================================+
| ![](screenshots/00-library.png)\    | ![](screenshots/02-editor.png)\              | ![](screenshots/04-a4-page.png)\           |
| ~Libreria~                          | ~Scrivere\ un\ esperimento~                  | ~La\ stessa\ pagina\ in\ A4\ (=\ il\ PDF)~ |
+-------------------------------------+----------------------------------------------+--------------------------------------------+
| ![](screenshots/03-calculator.png)\ | ![](screenshots/05-plate.png)\               | ![](screenshots/07-search.png)\            |
| ~Digestione\ con\ master\ mix~      | ~Schema\ di\ una\ piastra\ da\ 24\ pozzetti~ | ~Ricerca\ in\ tutti\ i\ quaderni~          |
+-------------------------------------+----------------------------------------------+--------------------------------------------+
| ![](screenshots/06-dictation.png)\  | ![](screenshots/01-welcome.png)\             |                                            |
| ~Dettatura\ sul\ dispositivo~       | ~Benvenuto~                                  |                                            |
+-------------------------------------+----------------------------------------------+--------------------------------------------+

MyBlot su iPhone (dati di esempio):

+--------------------------------------------+--------------------------------------------+
|                                            |                                            |
+============================================+============================================+
| ![](screenshots/myblot-01-experiment.png)\ | ![](screenshots/myblot-02-master-mix.png)\ |
| ~Un\ esperimento,\ sezione\ per\ sezione~  | ~Master\ mix:\ volumi\ per\ provetta~      |
+--------------------------------------------+--------------------------------------------+
| ![](screenshots/myblot-03-gel.png)\        | ![](screenshots/myblot-04-antibodies.png)\ |
| ~Gel\ e\ ordine\ di\ caricamento~          | ~Catalogo\ anticorpi~                      |
+--------------------------------------------+--------------------------------------------+

MyLIMS nel browser (laboratorio demo con dati inventati):

+----------------------------------------------------------------------------+---------------------------------------------+
|                                                                            |                                             |
+============================================================================+=============================================+
| ![](screenshots/mylims-01-locations.png)\                                  | ![](screenshots/mylims-03-tube.png)\        |
| ~Stanze,\ freezer,\ rack\ e\ scatole~                                      | ~Una\ provetta:\ dov'è\ e\ da\ dove\ viene~ |
+----------------------------------------------------------------------------+---------------------------------------------+
| ![](screenshots/mylims-02-registry.png)\                                   | ![](screenshots/mylims-04-reagents.png)\    |
| ~Registro\ dei\ campioni~                                                  | ~Reagenti\ con\ lotti\ e\ scadenze~         |
+----------------------------------------------------------------------------+---------------------------------------------+
| ![](screenshots/mylims-05-audit.png)\                                      |                                             |
| ~Registro\ delle\ operazioni\ con\ catena\ di\ sigilli\ anti-manomissione~ |                                             |
+----------------------------------------------------------------------------+---------------------------------------------+

## Codice sorgente

Le app sono un prodotto in sviluppo (in prova con colleghi di laboratorio), quindi i loro repository sono privati. **Sono felice di mostrare il codice, la memoria del progetto e le app stesse durante un colloquio o una condivisione schermo.**
