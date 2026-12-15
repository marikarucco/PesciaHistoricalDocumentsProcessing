# Estrazione di informazioni dai documenti della Cartiera di Pescia

Pipeline per la digitalizzazione e la consultazione di documenti manoscritti storici della Cartiera di Pescia, sviluppata in Python tramite un Jupyter Notebook.

Il progetto ha l'obiettivo di trasformare le immagini dei manoscritti in un archivio digitale interrogabile, combinando tecniche di elaborazione delle immagini, riconoscimento ottico dei caratteri (OCR), correzione automatica delle trascrizioni ed estrazione di informazioni strutturate.

## Pipeline

```mermaid
flowchart TD
    A[Immagini dei manoscritti] --> B[1. Segmentazione]
    B --> C[2. OCR con Churro-3B]
    C --> D[3. Correzione post-OCR]
    D --> E[3. Estrazione delle entità]
    E --> F[4. Archivio digitale HTML]
```

### 1. Segmentazione delle immagini

Le immagini delle pagine vengono suddivise in segmenti mediante il rilevamento delle linee di separazione presenti nei manoscritti. L'algoritmo utilizza:

- analisi delle immagini in scala di grigi;
- compensazione dell'inclinazione delle linee;
- analisi della luminosità e del contrasto rispetto allo sfondo locale;
- raggruppamento delle righe individuate e filtraggio in base allo spessore dei separatori e all'altezza dei segmenti.

I segmenti vengono salvati in formato PNG, insieme ai metadati che permettono di risalire alla pagina di origine e alla posizione del ritaglio.

### 2. OCR con Churro-3B

La trascrizione dei segmenti viene effettuata con [Churro-3B](https://huggingface.co/stanford-oval/churro-3B), un modello multimodale basato su Qwen2.5-VL e specializzato nella trascrizione di documenti manoscritti storici.

La pipeline utilizza il template XML di Churro per generare una rappresentazione strutturata del documento ed estrarre il testo degli elementi `Line`. Le trascrizioni vengono salvate progressivamente in un file JSONL, consentendo di riprendere l'elaborazione senza ripetere l'OCR sui segmenti già trascritti. Viene inoltre registrato un indicatore di possibile troncamento dell'output.

### 3. Correzione post-OCR ed estrazione delle entità

La correzione automatica è mirata ai nomi delle città e dei mesi, senza riscrivere integralmente la trascrizione. Si basa sulla **distanza di Levenshtein**, su dizionari di termini noti e su vincoli contestuali per limitare le sostituzioni errate.

- Per i mesi vengono considerate anche abbreviazioni e varianti storiche.
- Per le città vengono utilizzate la posizione nell'intestazione, la somiglianza ortografica e la frequenza nel corpus delle trascrizioni distinte.
- Le correzioni ambigue vengono evitate; testo originale, testo corretto e modifiche effettuate vengono conservati.

L'estrazione delle entità utilizza espressioni regolari e regole euristiche. Le prime sei righe non vuote costituiscono l'intestazione di riferimento per città e date.

| Campo | Descrizione |
| --- | --- |
| `cities` | Elenco delle città riconosciute nell'intestazione |
| `date` | Data individuata nel documento |
| `date_iso` | Rappresentazione normalizzata della data, quando possibile |
| `year` | Anno del documento, se disponibile |
| `document_type` | Tipologia documentaria: lettera, fattura o valore non assegnato |

Le trascrizioni contenenti residui di markup XML riconosciuti vengono escluse da questa fase. I record corretti, troncati o privi di testo vengono contrassegnati per una possibile revisione manuale (`needs_review`).

### 4. Realizzazione dell'archivio digitale

L'ultima fase genera un'interfaccia web statica in HTML, CSS e JavaScript per esplorare i documenti elaborati. L'archivio permette di:

- visualizzare le immagini dei segmenti e le relative trascrizioni;
- ricercare termini nel testo e nelle informazioni estratte;
- filtrare i documenti per città, anno e tipologia documentaria;
- ordinare i risultati cronologicamente o secondo l'ordine originale;
- accedere al documento originale su Europeana, quando il relativo identificativo è disponibile;
- consultare progressivamente i risultati e utilizzare un'interfaccia adattabile allo schermo, con tema chiaro e scuro.

Con l'opzione `embed_images=True`, le immagini disponibili vengono incorporate direttamente nel file HTML in formato JPEG codificato in Base64. L'archivio può quindi essere consultato offline senza un server web; i collegamenti a Europeana richiedono invece una connessione a Internet.

## Tecnologie utilizzate

- **Python** e **Google Colab / Jupyter Notebook**
- **NumPy**, **SciPy**, **Pillow** e **OpenCV** per l'elaborazione delle immagini
- **PyTorch**, **Hugging Face Transformers** e **churro-ocr** per l'OCR
- **Espressioni regolari** e distanza di Levenshtein per la correzione e l'estrazione delle entità
- **HTML, CSS e JavaScript** per l'interfaccia web
- **JSONL** per la memorizzazione dei risultati intermedi

## Installazione ed esecuzione

Il notebook è configurato per Google Colab e utilizza Google Drive per la memorizzazione dei dati. È consigliato un ambiente con GPU per l'inferenza di Churro-3B.

1. Aprire [`EstrazioneInformazioniDocumentiPescia.ipynb`](./EstrazioneInformazioniDocumentiPescia.ipynb) in Google Colab.
2. Selezionare un runtime con GPU.
3. Installare le dipendenze. La prima cella del notebook installa `churro-ocr`; se le altre librerie non sono già disponibili nell'ambiente, installarle con:

   ```bash
   pip install -U churro-ocr torch transformers accelerate numpy scipy pillow opencv-python
   ```

4. Collegare Google Drive eseguendo la cella contenente `drive.mount('/content/drive')`.
5. Inserire le immagini dei manoscritti (`.jpg`, `.jpeg` o `.png`) nella directory di input e adattare i percorsi nelle celle, se necessario:

   ```text
   Input:  /content/drive/MyDrive/pescia_immagini
   Output: /content/drive/MyDrive/pescia_segmentazione_new
   ```

6. Eseguire le celle nell'ordine proposto. La segmentazione è configurata per elaborare fino a 1.200 immagini; modificare `number_of_pages` per cambiare questo limite.
7. Scaricare e aprire il file `archivio.html` nel browser. L'ultima cella del notebook consente di scaricarlo direttamente da Colab.

## File generati

```text
pescia_segmentazione_new/
├── segmenti/           # Immagini PNG dei segmenti
├── segmenti.jsonl      # Metadati della segmentazione
├── trascrizioni.jsonl  # Trascrizioni prodotte dall'OCR
├── entita.jsonl        # Trascrizioni corrette, entità e informazioni di revisione
└── archivio.html       # Archivio digitale interattivo
```

Per eseguire un test della fase di estrazione su un sottoinsieme dei record, è possibile specificare il parametro `limit` nella funzione `extract_all()`: in questo caso il risultato viene salvato in `entita_test.jsonl`.

## Limiti e sviluppi futuri

La pipeline è progettata per le caratteristiche dei manoscritti analizzati. Le prestazioni possono variare in presenza di immagini degradate, strutture documentarie differenti o grafie particolarmente difficili da riconoscere. La correzione e l'estrazione si basano su regole e dizionari predefiniti e non garantiscono l'identificazione di tutte le entità presenti nel testo.

Possibili sviluppi futuri includono la valutazione quantitativa dell'OCR su trascrizioni di riferimento (CER e WER), la misurazione di precisione e richiamo delle entità estratte, l'ampliamento dei dizionari e l'introduzione di strumenti per la revisione manuale delle trascrizioni.

## Riferimenti

- [Churro-3B – Hugging Face](https://huggingface.co/stanford-oval/churro-3B)
- [Hugging Face Transformers](https://huggingface.co/docs/transformers/)
- [Europeana](https://www.europeana.eu/)

Prima di pubblicare le immagini originali o l'archivio generato, verificare le condizioni di riutilizzo dei materiali digitalizzati.
