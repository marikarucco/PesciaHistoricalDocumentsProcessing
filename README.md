# Estrazione di informazioni dai documenti della Cartiera di Pescia

Pipeline per la digitalizzazione e la consultazione di documenti manoscritti storici della Cartiera di Pescia, sviluppata in Python tramite un Jupyter Notebook.

Il progetto ha l'obiettivo di trasformare le immagini dei manoscritti in un archivio digitale interrogabile, combinando tecniche di elaborazione delle immagini, riconoscimento dei caratteri (OCR), correzione delle trascrizioni ed estrazione di informazioni strutturate.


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

La correzione automatica è mirata ai nomi delle città e dei mesi, senza riscrivere la trascrizione. Si basa sulla distanza di Levenshtein, su dizionari di termini noti e su vincoli contestuali per limitare le sostituzioni errate.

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


### 4. Realizzazione dell'archivio digitale

L'ultima fase genera un'interfaccia web statica in HTML, CSS e JavaScript per esplorare i documenti elaborati. L'archivio permette di:

- visualizzare le immagini dei segmenti e le relative trascrizioni;
- ricercare termini nel testo e nelle informazioni estratte;
- filtrare i documenti per città, anno e tipologia documentaria;
- ordinare i risultati cronologicamente o secondo l'ordine originale;
- accedere al documento originale su Europeana, quando il relativo identificativo è disponibile;
- consultare progressivamente i risultati e utilizzare un'interfaccia adattabile allo schermo, con tema chiaro e scuro.


## Risultati della pipeline

A causa delle dimensioni complessive dei file generati, la cartella contenente i risultati intermedi e finali della pipeline è disponibile su Google Drive:

**[Scarica la cartella `pescia_segmentazione_new`](https://drive.google.com/drive/folders/1OnXXjeybJfqZYPzKm7mynwkhrzAdYLNo)**

```text
pescia_segmentazione_new/
├── segmenti/           # Immagini PNG dei segmenti
├── segmenti.jsonl      # Metadati della segmentazione
├── trascrizioni.jsonl  # Trascrizioni prodotte dall'OCR
├── entita.jsonl        # Trascrizioni corrette, entità e informazioni di revisione
└── archivio.html       # Archivio digitale interattivo
```

Il dataset originale dei manoscritti non è incluso nella cartella condivisa. Per rieseguire la pipeline a partire dalla segmentazione è necessario disporre delle immagini originali e inserirle nella directory `pescia_immagini/`.

### Consultazione dell'archivio

Per consultare l'archivio già generato è sufficiente scaricare il file `archivio.html` da Google Drive e aprirlo nel browser. Le trascrizioni, le entità estratte e le immagini dei segmenti, incorporate in Base64, sono contenute direttamente nel file HTML. La ricerca, il filtraggio e l'ordinamento vengono eseguiti localmente tramite JavaScript, senza necessità di eseguire il notebook, utilizzare una GPU o disporre di una connessione a Internet. I collegamenti ai documenti originali su Europeana richiedono invece una connessione.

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

6. Per rieseguire l'intera pipeline da zero, utilizzare una directory di output vuota (adattando tutti i percorsi nelle celle) ed eseguire le celle nell'ordine proposto. L'OCR salta infatti i segmenti già presenti in `trascrizioni.jsonl`.
7. Scaricare e aprire il file `archivio.html` nel browser. L'ultima cella del notebook consente di scaricarlo direttamente da Colab.

### Ripresa dell'elaborazione dai risultati disponibili

Per riprendere la pipeline senza ripetere tutte le fasi, scaricare la cartella `pescia_segmentazione_new/` dal link sopra riportato e inserirla nel proprio Google Drive, mantenendo la struttura interna e adattando i percorsi del notebook, se necessario. Dopo aver eseguito le celle di installazione, importazione e collegamento a Drive, è possibile avviare direttamente la fase desiderata:

- OCR: richiede `segmenti/` e `segmenti.jsonl`; i segmenti già presenti in `trascrizioni.jsonl` vengono saltati.
- Correzione post-OCR ed estrazione delle entità: richiede `trascrizioni.jsonl`.
- Generazione dell'archivio HTML: richiede `entita.jsonl` e le immagini nella cartella `segmenti/`.

## Limiti e sviluppi futuri

La pipeline è progettata per le caratteristiche dei manoscritti analizzati. Le prestazioni possono variare in presenza di immagini degradate, strutture documentarie differenti o grafie particolarmente difficili da riconoscere. La correzione e l'estrazione si basano su regole e dizionari predefiniti e non garantiscono l'identificazione di tutte le entità presenti nel testo.

Possibili sviluppi futuri includono l'utilizzo di modelli di maggiori dimensioni per l'OCR, la creazione di un dataset annotato per il fine-tuning, l'estrazione di altre entità e l'utilizzo di metriche per valutare i risultati ottenuti.

## Riferimenti

- [Churro-3B – Hugging Face](https://huggingface.co/stanford-oval/churro-3B)
- [Hugging Face Transformers](https://huggingface.co/docs/transformers/)
- [Europeana](https://www.europeana.eu/)
