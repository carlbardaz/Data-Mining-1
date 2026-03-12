# 🎵 Spotify Data Mining Analysis

![Project Banner](immagine.png)

## 📖 Abstract
Questo repository contiene il progetto finale per il corso di **Data Mining** (A.A. 2023/2024) presso l'**Università di Pisa**. 

L'obiettivo dello studio è l'applicazione di tecniche avanzate di *Knowledge Discovery* su un dataset di brani musicali di **Spotify**. Attraverso l'analisi delle feature audio (come *valence, loudness, acousticness*), il progetto mira a scoprire pattern nascosti, segmentare i brani in cluster omogenei e sviluppare modelli predittivi per attributi chiave come la *Danceability* e la *Popularity*.

## 🔍 Fasi del Progetto

L'analisi è strutturata in quattro fasi principali, seguendo le best practice della Data Science:

### 1. Data Understanding & Preparation
* **Esplorazione:** Analisi semantica, studio delle distribuzioni e delle statistiche descrittive delle feature musicali.
* **Data Quality:** Pulizia approfondita del dato (gestione di *missing values*, rimozione di duplicati e identificazione degli *outliers*).
* **Feature Engineering:** Trasformazione delle variabili e studio delle correlazioni (Pearson, Spearman) per la selezione degli attributi ottimali.

### 2. Clustering (Apprendimento Non Supervisionato)
Segmentazione del dataset per individuare raggruppamenti naturali di brani musicali:
* **Metodi Basati su Centroidi:** K-means, Bisecting K-means, X-means.
* **Metodi Basati su Densità:** DBSCAN, OPTICS.
* **Clustering Gerarchico:** Analisi dei dendrogrammi per comprendere le relazioni gerarchiche tra i cluster.

### 3. Classification (Apprendimento Supervisionato)
Sviluppo di modelli per la classificazione delle tracce musicali.
* **Modelli addestrati:** K-Nearest Neighbors (K-NN), Decision Tree, Naïve Bayes.
* **Valutazione:** Confronto quantitativo delle performance tramite Confusion Matrix, Accuracy, Precision, Recall, F1-Score e curve ROC.

### 4. Pattern Mining & Regression
* **Association Rules:** Estrazione di *Frequent Patterns* e regole di associazione (variando supporto e confidenza) per scoprire correlazioni inaspettate tra le caratteristiche dei brani.
* **Regressione:** Modelli univariati e multivariati (Linear, Ridge, Lasso, Decision Tree Regressor) per stimare metriche continue, con un focus sul rapporto tra *Danceability*, *Valence* e *Loudness*.

## 🗂️ Contenuto della Repository
* 📄 **`DM1_SPOTIFY_ENG.pdf`**: Il report finale completo (in lingua inglese). Contiene le metodologie dettagliate, le visualizzazioni grafiche e l'interpretazione tecnica dei risultati.
* *(Aggiungi qui i file di codice, es: 💻 **`Analisi_Spotify.ipynb`**: Notebook Jupyter contenente il codice sorgente in Python per la pipeline di Data Mining).*

## 🧑‍💻 Autori
Progetto realizzato con orgoglio dal team:
* **Carlo Bardazzi**
* **Virginia Martini**
* **Alma Stira**

---
🎓 *Progetto sviluppato per il corso di Data Mining - Università di Pisa (UniPi).*