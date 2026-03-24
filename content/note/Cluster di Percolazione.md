---
title: "Cluster di Percolazione"
tags:
  - cluster
  - percolazione
aliases:
  - "Percolation Cluster"
  - "Spanning Cluster"
  - "Cluster Percolante"
  - "Componente Gigante"
source: "Lezione 06 - PLS FIS-STAT-SIST-COMPL"
---

# Cluster di Percolazione

> [!definition] Definizione
> Un cluster di percolazione è un gruppo di siti occupati adiacenti tra loro. La massa M di un cluster di percolazione è definita come il numero totale di siti che ne fanno parte, o equivalentemente, la sua area. Un cluster percolante (spanning cluster) è un cluster che connette i lati opposti del reticolo.

Il comportamento dei cluster di percolazione è profondamente diverso a seconda che la probabilità di occupazione p sia inferiore, uguale o superiore alla [[Soglia di Percolazione|soglia critica]] p_c. In un reticolo bidimensionale di dimensione L, la massa M scala come:

- Se p > p_c: M ~ L² (il cluster riempie lo spazio)
- Se p = p_c: M ~ L^D con D < d (struttura frattale)
- Se p < p_c: M ~ ln L (cluster di dimensioni finite)

> [!info] Dimensione Frattale
> A p = p_c, il [[Cluster di Percolazione|cluster percolante]] ha una struttura frattale con dimensione D ≈ 1.89 in 2D. La dimensione frattale D è una proprietà geometrica dei cluster ed è sempre minore della dimensione euclidea d del sistema.

Il motivo per cui D < d ha un'intuizione fisica chiara: nel cluster percolante ci sono molti siti, ma il numero non può essere proporzionale a L². Se lo fosse, i nodi sarebbero distribuiti uniformemente. Poiché l'unico requisito per il cluster percolante è che connetta le parti superiore e inferiore del reticolo, esso non deve necessariamente crescere uniformemente in entrambe le direzioni. Si tratta di oggetti ramificati, non compatti: i "buchi" (holes) all'interno del cluster sono la ragione per cui D < d.

All'aumentare della probabilità p, i piccoli cluster iniziano a unirsi tra loro fino a quando resta un unico cluster gigante che fagocita tutti gli altri. La seconda componente più grande cresce alla stessa probabilità critica, quando tutti i piccoli cluster iniziano a fondersi, per poi scomparire quando resta solo la componente gigante.

> [!example] Visualizzazione Interattiva
> Utilizzando la simulazione interattiva (https://2dpercolation-visualization.streamlit.app/) si può osservare come i vengono evidenziati nello stesso colore i cluster, ovvero le zone connesse sopra, sotto, a destra o a sinistra. All'aumentare della probabilità resta un solo cluster dominante. La dimensione media delle altre componenti segue una power-law e si presenta come una retta in scala log-log, con un massimo proprio vicino al punto critico.

## Esempi

> [!example] Effetti di Dimensione Finita
> Per reticoli di dimensione piccola (ad esempio 20×20), gli effetti di misura finita rendono la transizione poco definita. Per reticoli grandi (1000×1000), la soglia diventa molto più netta e il picco della seconda componente più grande si restringe notevolmente.

## Immagini

![[attachments/lezione-06/slide_08_img_010.png|400]]
![[attachments/lezione-06/slide_09_img_011.png|400]]
![[attachments/pnls-percolazione/slide_07_img_004.png|400]]
![[attachments/pnls-percolazione/slide_07_img_005.png|400]]
![[attachments/pnls-percolazione/slide_07_img_006.png|400]]
![[attachments/pnls-percolazione/slide_08_img_007.png|400]]
![[attachments/pnls-percolazione/slide_08_img_008.png|400]]

## Collegamenti

- [[Percolazione]]
- [[Soglia di Percolazione]]
- [[Parametro d'Ordine]]
- [[Albero di Cayley]]
- [[Esponenti Critici]]

> [!info] Approfondimento
> La dimensione frattale dei cluster di percolazione è una grandezza universale: in due dimensioni, il cluster incipiente percolante (quello che appare esattamente alla soglia critica p_c) ha dimensione frattale D = 91/48 ≈ 1.896. Questo valore esatto fu derivato mediante argomenti di gas di Coulomb e teoria conforme dei campi, e dimostrato rigorosamente sul reticolo triangolare da Smirnov (2001, Medaglia Fields 2010). L'universalità significa che il valore di D è lo stesso per tutti i reticoli bidimensionali, indipendentemente dalla geometria locale e dal tipo di percolazione (sito o legame).
>
> In dimensione superiore, il cluster percolante ha dimensione frattale d_f ≈ 2.53 nel caso tridimensionale. Il principio di universalità afferma che il valore numerico della soglia critica p_c dipende dalla struttura locale del grafo, ma il comportamento al punto critico è descritto da esponenti critici universali. La distribuzione delle dimensioni dei cluster al punto critico decade come legge di potenza con lo stesso esponente τ per tutti i reticoli di data dimensione. Queste proprietà rendono la percolazione un modello paradigmatico per lo studio delle transizioni di fase e delle strutture frattali nei sistemi complessi.

## Riferimenti

- Stauffer, D. & Aharony, A. (1994). *Introduction to Percolation Theory*. Taylor & Francis.
- Smirnov, S. (2001). "Critical percolation in the plane". *Comptes Rendus de l'Académie des Sciences*, 333, 239-244.
- Cirigliano, L., Timár, G., & Castellano, C. (2024). "Scaling and universality for percolation in random networks". *Physical Review E*, 110, 064303.
