# Serie A 2020/21 — Analisi statistica dei calciatori

Progetto di tesi triennale in Scienze statistiche di Gabriele Greco. L'analisi, svolta in R, descrive i profili dei calciatori di Serie A e studia la relazione tra prestazioni in campo e valore di mercato.

## Dati

Il campione comprende 176 calciatori di movimento con almeno 15 presenze nella stagione 2020/21. Il dataset contiene 17 variabili tra ruolo, squadra, età, valore di mercato e statistiche di gioco come minuti, gol, assist e contrasti vinti. La tesi attribuisce i dati a [Kickest](https://www.kickest.it/).

## Metodi e risultati

| Metodo | Risultato |
| --- | --- |
| Statistiche descrittive e correlazioni | Presenze, partite da titolare e minuti giocati sono fortemente correlati. Lo stesso vale per gol, tiri e tiri nello specchio. |
| Test di Mann–Whitney | Il confronto del valore di mercato tra attaccanti e difensori non ha rilevato una differenza statisticamente significativa (p ≈ 0,14). |
| Analisi delle componenti principali (PCA) | Le prime due componenti spiegano circa il 75% della varianza delle statistiche di gioco incluse nell'analisi. |
| Clustering gerarchico | Il metodo di Ward, applicato alle statistiche di gioco standardizzate, individua quattro gruppi di calciatori. |
| Regressione lineare multipla con selezione stepwise | Nel modello sul logaritmo del valore di mercato, l'età è associata negativamente alla valutazione. Gol e assist mostrano un'associazione positiva. |

Lo studio riguarda una sola stagione e un campione selezionato. Il modello non include fattori come la durata del contratto, che possono contribuire al valore di mercato.

![Quattro gruppi di calciatori visualizzati sulle prime due componenti principali](cluster.png)

*Grafico originale della tesi (Figura 8). I colori distinguono i quattro gruppi ottenuti con il metodo di Ward sulle prime due componenti principali.*

## File del progetto

- [Script R](tesi_triennale.R) — importazione dei dati, analisi e grafici.
- [Dataset Excel](Statistiche_Calciatori.xls) — dati utilizzati nella tesi.
- [Tesi](ANALISI%20CALCIATORI%20SERIE%20A_corretto.docx) — metodologia, grafici e discussione dei risultati.
- [Presentazione](Presentazione_Serie_A.pptx) — sintesi del lavoro per la discussione.

## Come eseguire l'analisi

Clona o scarica il repository. Usa una versione recente di R e apri R o RStudio con la cartella del progetto come directory di lavoro, così lo script può trovare il file Excel.

Installa una volta i pacchetti richiesti da CRAN.

```r
install.packages(c(
  "readxl", "fBasics", "psych", "ggbiplot", "reshape2", "ggplot2",
  "factoextra", "dplyr", "PerformanceAnalytics", "car"
))
```

Esegui quindi lo script. In RStudio puoi anche eseguirlo per sezioni per consultare i grafici man mano che vengono prodotti.

```r
source("tesi_triennale.R", encoding = "UTF-8", print.eval = TRUE)
```

Le versioni delle dipendenze possono differire da quelle usate per la tesi.
