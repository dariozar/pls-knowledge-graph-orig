---
title: "Coefficiente di Clustering"
tags:
  - clustering
  - reti
aliases:
  - "Clustering Coefficient"
  - "Coefficiente di Aggregazione"
source: "Lezione 07 - PLS FIS-STAT-SIST-COMPL"
---

# Coefficiente di Clustering

> [!definition] Definizione
> Il **coefficiente di clustering** misura la tendenza dei nodi di una [[Reti Complesse|rete]] a formare gruppi densamente connessi (triangoli). Esiste in due varianti: **locale** e **globale**.

## Coefficiente di Clustering Locale

> [!definition] Definizione locale
> Il coefficiente di clustering locale per un nodo $i$ è definito come la frazione di coppie di vicini di $i$ che sono anche collegati tra loro:
> $$C_i = \frac{2 \cdot \{e_{jk}\}}{k_i(k_i - 1)}$$
> dove $\{e_{jk}\}$ è il numero di archi osservati tra le coppie di vertici $j, k$ collegati a $i$, e $k_i$ è il [[Degree|grado]] del vertice $i$.

Il denominatore $k_i(k_i - 1)/2$ rappresenta il numero massimo di collegamenti possibili tra i $k_i$ vicini del nodo $i$. Il coefficiente di clustering locale misura quindi quanto i vicini di un nodo sono connessi tra loro, ovvero quanto è "compatto" il vicinato locale.

> [!info] Interpretazione
> - $C_i = 1$: tutti i vicini di $i$ sono collegati tra loro (vicinato completamente connesso)
> - $C_i = 0$: nessun vicino di $i$ è collegato agli altri (vicinato sparso)

## Coefficiente di Clustering Globale

> [!definition] Definizione globale
> Il coefficiente di clustering globale è definito come la frazione di cammini di lunghezza 2 nella rete che sono **chiusi** (formano un triangolo). Un **triangolo** contiene 3 triple connesse.

Il coefficiente globale si calcola come:
$$C = \frac{3 \times \text{numero di triangoli}}{\text{numero di triple connesse}}$$

Il fattore 3 appare perché ogni triangolo contiene 3 triple connesse (una per ogni vertice).

## Esempi

> [!example] Clustering nelle reti sociali
> Nelle reti sociali il coefficiente di clustering è tipicamente alto: se due persone sono amiche di una stessa persona, è probabile che si conoscano tra loro. Questo fenomeno riflette la tendenza naturale alla formazione di gruppi sociali compatti.

## Immagini
![[attachments/lezione-07/slide_32_img_034.png|400]]
![[attachments/lezione-07/slide_32_img_035.png|400]]
![[attachments/lezione-07/slide_33_img_036.png|400]]
![[attachments/lezione-07/slide_34_img_037.png|400]]
![[attachments/lezione-07/slide_34_img_038.png|400]]

## Collegamenti
- [[Reti Complesse]]
- [[Degree]]
- [[Betweenness Centrality]]
- [[Assortatività]]
- [[Modello Watts-Strogatz]]
- [[Diametro di una Rete]]

> [!info] Approfondimento
> Il coefficiente di clustering fu introdotto formalmente nel 1998 da Duncan Watts e Steven Strogatz nel loro modello small-world, sebbene il concetto di transitività nelle reti sociali fosse già stato studiato da Robert Luce e Albert Perry nel 1949. La transitività — la tendenza per cui "gli amici dei miei amici sono miei amici" — è un fenomeno osservato empiricamente nelle reti sociali, dove il coefficiente di clustering è tipicamente molto più alto che nelle reti casuali di pari dimensione.
>
> Il coefficiente di clustering misura la densità locale della rete: un valore alto indica che i vicini di un nodo tendono a formare triangoli (cricche). Nelle reti sociali, valori tipici di C sono compresi tra 0.1 e 0.5, mentre per reti Erdős-Rényi di pari dimensione C ~ p, dove p è la probabilità di connessione (tipicamente molto basso). Il processo di "triadic closure" — la chiusura spontanea di triadi aperte — è il meccanismo principale che genera clustering nelle reti sociali e nella crescita delle comunità. Recentemente, Benson, Gleich e Leskovec (2016) hanno esteso il concetto a strutture di ordine superiore, misurando la chiusura di cliques di dimensione crescente (quadrilateri, pentagoni, ecc.).

## Riferimenti

- Watts, D. J., & Strogatz, S. H. (1998). *Collective dynamics of 'small-world' networks*. Nature, 393(6684), 440-442.
- Luce, R. D., & Perry, A. D. (1949). *A method of matrix analysis of group structure*. Psychometrika, 14(2), 95-116.
- Newman, M. E. J. (2003). *The structure and function of complex networks*. SIAM Review, 45(2), 167-256.
- Benson, A. R., Gleich, D. F., & Leskovec, J. (2016). *Higher-order organization of complex networks*. Science, 353(6295), 163-166.
