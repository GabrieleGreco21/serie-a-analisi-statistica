# Serie A 2020/21 — Analisi statistica dei calciatori

Progetto di tesi triennale in Scienze statistiche di Gabriele Greco. L'analisi, svolta in R, descrive i profili dei calciatori di Serie A e studia la relazione tra prestazioni in campo e valore di mercato.

## Dati

Il campione comprende 176 calciatori di movimento con almeno 15 presenze nella stagione 2020/21. Il dataset, indicato nella tesi come proveniente da Kickest, contiene 17 variabili tra ruolo, squadra, età, valore di mercato e statistiche di gioco come minuti, gol, assist e contrasti vinti.

## Metodi e risultati

| Metodo | Risultato |
| --- | --- |
| Statistiche descrittive e correlazioni | Presenze, partite da titolare e minuti giocati sono fortemente correlati. Lo stesso vale per gol, tiri e tiri nello specchio. |
| Test di Mann–Whitney | Il confronto del valore di mercato tra attaccanti e difensori non ha rilevato una differenza statisticamente significativa (p ≈ 0,14). |
| Analisi delle componenti principali (PCA) | Le prime due componenti spiegano circa il 75% della varianza delle statistiche di gioco incluse nell'analisi. |
| Clustering gerarchico | Il metodo di Ward, applicato alle statistiche di gioco standardizzate, individua quattro gruppi di calciatori. |
| Regressione lineare multipla con selezione stepwise | Nel modello sul logaritmo del valore di mercato, l'età è associata negativamente alla valutazione. Gol e assist mostrano un'associazione positiva. |

Lo studio riguarda una sola stagione e un campione selezionato. Il modello non include fattori come la durata del contratto, che possono contribuire al valore di mercato.

## File del progetto

- [Script R](tesi_triennale.R) — importazione dei dati, analisi e grafici.
- [Dataset Excel](Statistiche_Calciatori.xls) — dati utilizzati nella tesi.
- [Tesi](ANALISI%20CALCIATORI%20SERIE%20A_corretto.docx) — metodologia, grafici e discussione dei risultati.

## Come eseguire l'analisi

1. Clona o scarica il repository e apri `tesi_triennale.R` in RStudio. Imposta come directory di lavoro la cartella che contiene lo script e il dataset.
2. Sostituisci il percorso assoluto nella chiamata a `read_excel()` con il nome del file nella cartella del progetto.

   ```r
   calciatori <- readxl::read_excel("Statistiche_Calciatori.xls")
   ```

3. Esegui lo script per sezioni in una sessione interattiva. Lo script contiene comandi di installazione e caricamento dei pacchetti, tra cui l'installazione di `ggbiplot` da GitHub. Se un pacchetto richiamato con `library()` manca, installalo prima di eseguire la sezione corrispondente.

Lo script risale al lavoro di tesi e non fissa le versioni delle dipendenze. Con versioni recenti di R o dei pacchetti può richiedere adattamenti.
