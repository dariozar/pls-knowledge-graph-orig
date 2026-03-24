---
title: "Matrice di Adiacenza"
tags:
  - matrice-di-adiacenza
  - rappresentazione
aliases:
  - "Adjacency Matrix"
  - "Matrice di Adiacenza"
source: "Lezione 07 - PLS FIS-STAT-SIST-COMPL"
---

# Matrice di Adiacenza

> [!definition] Definizione
> La **matrice di adiacenza** $A_{ij}$ di un [[Grafi|grafo]] $G = (V, E)$ è una matrice quadrata dove $A_{ij} = 1$ se esiste uno spigolo tra il vertice $i$ e il vertice $j$, e $A_{ij} = 0$ altrimenti.

La matrice di adiacenza è una delle rappresentazioni matematiche più importanti delle [[Reti Complesse|reti complesse]]. Permette di esprimere in forma algebrica molte proprietà topologiche della rete.

> [!info] Proprietà per grafi non diretti
> - Per i **grafi non diretti**, la matrice di adiacenza è **simmetrica**: $A_{ij} = A_{ji}$
> - La **somma per riga** della matrice fornisce il [[Degree|grado]] del corrispondente vertice
> - Per i **grafi diretti** (digraph), la matrice **non è simmetrica**: la somma per riga fornisce l'out-degree, la somma per colonna fornisce l'in-degree

## Potenze della Matrice di Adiacenza

> [!definition] Proprietà fondamentale
> L'elemento $A^r_{ij}$ della $r$-esima potenza della matrice di adiacenza fornisce il **numero di cammini di lunghezza $r$** tra i vertici $i$ e $j$.

Questa proprietà è estremamente utile per:
- Contare i cammini di data lunghezza tra due nodi
- Studiare la raggiungibilità dei nodi
- Analizzare la propagazione di fenomeni nella rete

## Lista di Adiacenza

Oltre alla matrice di adiacenza, esiste una rappresentazione alternativa tramite **lista di adiacenza**:

> [!info] Matrice vs Lista
> - **Matrice di adiacenza**: richiede $O(N_V^2)$ spazio di memoria
> - **Lista di adiacenza**: richiede $O(N_V + N_E)$ spazio di memoria

La lista di adiacenza è più efficiente per reti sparse (poche connessioni rispetto al massimo possibile), mentre la matrice di adiacenza è preferibile per reti dense.

## Immagini
![[attachments/lezione-07/slide_39_img_045.png|400]]
![[attachments/lezione-07/slide_39_img_046.png|400]]
![[attachments/lezione-07/slide_39_img_047.png|400]]
![[attachments/lezione-07/slide_40_img_048.png|400]]
![[attachments/lezione-07/slide_40_img_049.png|400]]
![[attachments/lezione-07/slide_40_img_050.png|400]]
![[attachments/lezione-07/slide_41_img_051.png|400]]
![[attachments/lezione-07/slide_41_img_052.png|400]]
![[attachments/lezione-07/slide_41_img_053.png|400]]

## Collegamenti
- [[Grafi]]
- [[Reti Complesse]]
- [[Degree]]
- [[Betweenness Centrality]]
- [[Componenti Connesse]]

> [!info] Approfondimento
> La matrice di adiacenza è una rappresentazione algebraica che permette di applicare gli strumenti dell'algebra lineare allo studio dei grafi. La sua importanza va oltre la semplice codifica della struttura: attraverso le proprietà spettrali della matrice (autovalori e autovettori) è possibile estrarre informazioni profonde sulla rete. Lo spettro della matrice di adiacenza determina, ad esempio, la conducibilità della rete, la presenza di comunità e la dinamica dei processi diffusivi. L'analisi spettrale dei grafi è un campo attivo con applicazioni nel ranking delle pagine web (il celebre algoritmo PageRank di Google), nella segmentazione di immagini e nell'analisi di dati biologici.
>
> Oltre alla matrice di adiacenza binaria esistono generalizzazioni importanti: la matrice dei pesi (per grafi pesati), la matrice Laplaciana (definita come D - A, dove D è la matrice diagonale dei gradi), e la matrice Laplaciana normalizzata. Il secondo autovettore del Laplaciano, detto vettore di Fiedler, fornisce una partizione naturale del grafo in due comunità ed è alla base degli algoritmi di spectral clustering. Queste connessioni tra algebra lineare e teoria dei grafi rendono la matrice di adiacenza uno degli strumenti più potenti nell'analisi delle reti complesse.

## Riferimenti

- Estrada, E. (2012). *The Structure of Complex Networks: Theory and Applications*. Oxford University Press.
- Chung, F. R. K. (1997). *Spectral Graph Theory*. American Mathematical Society.
- Menczer, F., Fortunato, S., & Davis, C. A. (2020). *A First Course in Network Science*. Cambridge University Press.
