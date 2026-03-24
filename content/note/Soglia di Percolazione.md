---
title: "Soglia di Percolazione"
tags:
  - soglia-di-percolazione
  - punto-critico
aliases:
  - "Percolation Threshold"
  - "Soglia Critica"
  - "p_c"
source: "Lezione 06 - PLS FIS-STAT-SIST-COMPL"
---

# Soglia di Percolazione

> [!definition] Definizione
> La soglia di percolazione (p_c) è il valore critico della probabilità di occupazione p al quale appare per la prima volta un [[Cluster di Percolazione|cluster di percolazione]] che attraversa l'intero sistema, ovvero un cluster che connette i lati opposti del reticolo.

La soglia di percolazione è un concetto centrale nella teoria della [[Percolazione|percolazione]] e rappresenta un punto critico in cui il sistema subisce una [[Transizioni di Fase|transizione di fase]]. Per un reticolo quadrato, il consenso generale nella comunità scientifica è che la soglia di percolazione sia:

$$p_c \approx 0.59274605$$

Questo valore indica che, per un reticolo quadrato infinito, è necessario che circa il 60% dei siti sia occupato affinché si formi un percorso continuo da un lato all'altro della griglia. Al di sotto di questa soglia, i [[Cluster di Percolazione|cluster]] rimangono isolati e di dimensioni finite.

> [!info] Soglia nell'Albero di Cayley
> Nell'[[Albero di Cayley|albero di Cayley]] (reticolo di Bethe), la soglia di percolazione può essere calcolata esattamente. Per un albero con numero di coordinazione z, la condizione per la formazione di un cluster percolante è p(z-1) ≥ 1, da cui si ottiene:
> $$p_c = \frac{1}{z-1}$$
> Per z=3, si ha p_c = 1/2.

La soglia di percolazione è un concetto universale: al variare della dimensione del reticolo, la transizione diventa sempre più netta. Per reticoli piccoli, gli effetti di dimensione finita rendono la soglia meno definita, mentre per reticoli grandi (ad esempio 1000×1000) la transizione è molto più marcata.

## Esempi

> [!example] Esempio Interattivo
> Utilizzando la simulazione interattiva (https://2dpercolation-visualization.streamlit.app/) si può osservare come la componente più grande del cluster diventa improvvisamente grande a una probabilità specifica corrispondente alla soglia di percolazione. La linea rossa nei grafici indica il valore p_c = 0.5927. All'aumentare della dimensione del reticolo, la soglia diventa più netta e gli effetti di misura finita diminuiscono.

## Immagini

![[attachments/lezione-06/slide_05_img_005.png|400]]
![[attachments/lezione-06/slide_11_img_012.png|400]]
![[attachments/pnls-percolazione/slide_09_img_009.png|400]]

## Collegamenti

- [[Percolazione]]
- [[Albero di Cayley]]
- [[Cluster di Percolazione]]
- [[Parametro d'Ordine]]
- [[Esponenti Critici]]

> [!info] Approfondimento
> La soglia di percolazione varia significativamente con la topologia del reticolo. Per il reticolo triangolare (percolazione per siti), il valore esatto è p_c = 1/2, un risultato dimostrato da Sykes e Essam nel 1964 utilizzando la dualità del reticolo. Per il reticolo esagonale (site), p_c ≈ 0.6962, mentre per il reticolo quadrato (site) p_c ≈ 0.592746. La percolazione per legami (bond) ha soglie diverse: p_c = 1/2 per il quadrato, p_c = 2 sin(π/18) ≈ 0.3473 per l'esagonale, e p_c = 2 cos(π/18) ≈ 0.6527 per il triangolare. Robert Ziff e colleghi hanno recentemente esteso il numero di reticoli con soglie esatte note, utilizzando la trasformazione stella-triangolo e nuovi metodi analitici.
>
> La soglia di percolazione non è un concetto confinato alla fisica: in epidemiologia, la soglia epidemica in una rete scale-free è strettamente legata alla condizione di Molloy-Reed, e la sua comprensione è fondamentale per le strategie di immunizzazione. Nelle reti di telecomunicazioni, la soglia di percolazione determina il punto in cui una rete diventa vulnerabile alla disconnessione dopo la rimozione di nodi.

## Riferimenti

- Sykes, M. F., & Essam, J. W. (1964). *Exact critical percolation probabilities for site and bond problems in two dimensions*. Journal of Mathematical Physics, 5(8), 1117-1127.
- Ziff, R. M., & Scullard, C. R. (2006). *Exact bond percolation thresholds in two dimensions*. Journal of Physics A, 39(49), 15083-15090.
- Suding, P. N., & Ziff, R. M. (1999). *Site percolation thresholds for Archimedean lattices*. Physical Review E, 60(1), 275.
