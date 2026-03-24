---
title: "Istogrammi"
tags:
  - istogrammi
  - statistica
aliases:
  - "Histograms"
  - "Istogramma"
source: "Lezione PLS FIS-STAT-SIST-COMPL"
---

# Istogrammi

> [!definition] Definizione
> Un istogramma è un metodo per rappresentare la distribuzione di un insieme di misure. Si costruisce dividendo l'intervallo dei valori in bin (intervalli) e contando le occorrenze in ciascun bin.

Gli istogrammi sono uno strumento fondamentale della statistica e della fisica sperimentale per rappresentare visivamente la distribuzione delle misure. L'esempio didattico proposto nel corso prevede che ciascuno studente misuri il diametro di una moneta da 2 Euro due volte, usando un vecchio righello di legno, e si costruisca l'istogramma delle misure riportate.

## Costruzione dell'Istogramma

Dato un insieme di N misure con valore minimo m e valore massimo M, l'intervallo viene suddiviso in nbin bin di ampiezza Δx = (M-m)/nbin. I bordi dei bin sono definiti come g[j] = m + j·Δx per j = 0, ..., nbin. Per ciascun bin si conta il numero di misure che ricadono al suo interno.

A partire dall'istogramma si possono calcolare misure sintetiche dell'informazione raccolta: la media aritmetica delle misure e la deviazione standard (scarto quadratico medio), che quantificano rispettivamente il valore centrale e la dispersione dei dati.

## Dall'Istogramma alla Distribuzione di Probabilità

Nel limite in cui si effettuano molte misure (N → ∞) e si affinano i bin (nbin → ∞), la distribuzione rappresentata dall'istogramma tende a una funzione continua p(x), che rappresenta la distribuzione di probabilità della grandezza misurata. Questo passaggio dal discreto al continuo è fondamentale per la connessione tra statistica sperimentale e teoria della probabilità.

> [!info] Assenza di scala tipica
> Come osservato nell'esperimento del corso, le misure variano ma la probabilità di trovare misure molto più grandi o molto più piccole della media non è trascurabile. Quando ciò accade, non esiste una scala tipica di fluttuazioni, e la distribuzione può seguire una [[Leggi di Potenza|legge di potenza]] piuttosto che una gaussiana.

Gli istogrammi sono strumenti essenziali per identificare il tipo di distribuzione sottostante ai dati: distribuzioni gaussiane, esponenziali, o a legge di potenza. Nel contesto dei [[Sistemi Complessi]], spesso le distribuzioni osservate seguono leggi di potenza, rivelando l'[[Invarianza di Scala]] del sistema studiato.

## Immagini

![[attachments/lezione-02/slide_17_img_016.png|400]]
![[attachments/lezione-02/slide_18_img_017.png|400]]

## Collegamenti

- [[Leggi di Potenza]]
- [[Invarianza di Scala]]
- [[Sistemi Complessi]]
- [[Fenomeni Emergenti]]

> [!info] Approfondimento
> Karl Pearson introdusse formalmente il termine "istogramma" nel 1895 nel contesto della sua opera sulla teoria della distribuzione. L'istogramma è uno strumento di statistica descrittiva che consente di approssimare la funzione di densità di probabilità sottostante a un insieme di osservazioni. La scelta del numero di bin e dell'ampiezza Δx influenza significativamente la forma dell'istogramma: troppo pochi bin nascondono le caratteristiche della distribuzione, troppi introducono rumore. Regole euristiche come la regola di Sturges (nbin ≈ 1 + 3.322 log₂N) o la regola di Scott (Δx = 3.49σ N^(-1/3)) forniscono indicazioni per una scelta ottimale.
>
> Nel limite continuo (N → ∞, nbin → ∞, Δx → 0), l'istogramma converge alla funzione di densità di probabilità p(x). Questo passaggio dal discreto al continuo è alla base dell'inferenza statistica: confrontando l'istogramma osservato con distribuzioni teoriche (gaussiana, esponenziale, legge di potenza) è possibile identificare il modello più appropriato per i dati. Nel contesto dei sistemi complessi, l'analisi degli istogrammi rivela spesso distribuzioni a legge di potenza: rappresentando i dati su scala logaritmica, una relazione di potenza appare come una retta, facilitando l'identificazione dell'invarianza di scala del sistema studiato.

## Riferimenti

- Pearson, K. (1895). "Contributions to the Mathematical Theory of Evolution". *Philosophical Transactions of the Royal Society*, 186, 343-414.
- Sturges, H. A. (1926). "The Choice of a Class Interval". *Journal of the American Statistical Association*, 21(153), 65-66.
- Scott, D. W. (1979). "On Optimal and Data-Based Histograms". *Biometrika*, 66(3), 605-610.
