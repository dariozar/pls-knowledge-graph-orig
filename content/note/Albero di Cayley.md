---
title: "Albero di Cayley"
tags:
  - albero-di-cayley
  - reticolo-di-bethe
aliases:
  - "Cayley Tree"
  - "Bethe Lattice"
  - "Reticolo di Bethe"
source: "Lezione 06 - PLS FIS-STAT-SIST-COMPL"
---

# Albero di Cayley

> [!definition] Definizione
> Un albero di Cayley (o reticolo di Bethe) è un albero in cui ogni vertice non-foglia ha un numero costante di rami. Più formalmente, un grafo di Bethe con numero di coordinazione pari 2n è isomorfo al grafo di Cayley non orientato di un gruppo libero di rango n rispetto a un insieme di generatori liberi.

L'[[Percolazione|percolazione]] sull'albero di Cayley è particolarmente interessante perché ammette soluzioni esatte. Per ogni sito i già raggiunto partendo da un sito i_0, esistono z-1 rami dipartenti. In media, p(z-1) nodi vicini saranno occupati e permetteranno di espandere il [[Cluster di Percolazione|cluster]].

> [!info] Soglia di Percolazione Esatta
> Se p(z-1) ≥ 1, l'origine i_0 apparterrà al cluster percolante e si avrà un percorso continuo che si estende su tutto l'albero. La [[Soglia di Percolazione|soglia di percolazione]] è quindi esattamente:
> $$p_c = \frac{1}{z-1}$$
> Per z=3 (il caso più semplice), si ha p_c = 1/2.

La probabilità di attraversamento (*spanning probability*) può essere calcolata esattamente. Si definisce Q la probabilità che l'origine i_0 non appartenga al cluster percolante attraverso nessuno dei suoi rami. La probabilità che un nodo non sia connesso al cluster percolante attraverso un certo ramo è:

$$Q = (1-p) + pQ^{z-1}$$

dove (1-p) è la probabilità che il nodo adiacente non sia occupato e pQ^(z-1) è la probabilità che sia occupato ma non collegato al cluster percolante.

> [!example] Soluzione per z=3
> Quando z=3, l'equazione ammette due soluzioni: Q=1 (assurdo, corrisponderebbe a nessun percolazione mai) e Q = (1-p)/p. Espandendo con Taylor in prossimità di p_c, si trova che la probabilità di attraversamento svanisce con una legge a potenza, confermando la natura critica della transizione.

La dimensione media dei cluster sull'albero di Cayley può essere calcolata definendo T come il numero medio di nodi occupati a cui un nodo origine è connesso attraverso un certo ramo. Si ottiene la relazione:

$$T = p + (z-1)pT$$

valida per p < p_c, da cui si ricava che T diverge al avvicinarsi della soglia critica, un comportamento caratteristico delle transizioni di fase.

## Esempi

> [!example] Cluster e Perimetro
> Su un albero di Cayley, il perimetro di un cluster di dimensione s è dato da t = s(z-2) + 2. Questa relazione lineare tra dimensione e perimetro è una caratteristica unica degli alberi e permette calcoli esatti della distribuzione dei cluster.

## Immagini

![[attachments/lezione-06/slide_11_img_012.png|400]]
![[attachments/lezione-06/slide_13_img_013.png|400]]

## Collegamenti

- [[Percolazione]]
- [[Soglia di Percolazione]]
- [[Cluster di Percolazione]]
- [[Esponenti Critici]]
- [[Parametro d'Ordine]]

> [!info] Approfondimento
> L'albero di Cayley prende il nome dal matematico britannico Arthur Cayley (1821-1895), prolifico contributore alla teoria dei grafi e all'algebra astratta. Il nome "reticolo di Bethe" è dovuto a Hans Bethe, che nel 1935 utilizzò questa struttura nel contesto dell'approssimazione di campo medio per il modello di Ising: l'assenza di loop nel reticolo di Bethe permette calcoli esatti, rendendolo un banco di prova fondamentale per le teorie approssimate.
>
> L'importanza dell'albero di Cayley nella fisica statistica risiede nella sua risolubilità esatta: poiché non contiene cicli, ogni grandezza fisica (soglia di percolazione, esponenti critici, dimensione media dei cluster) può essere calcolata analiticamente. Questo lo rende il punto di riferimento per verificare le ipotesi di scala e le relazioni tra esponenti critici. Gli esponenti calcolati sull'albero di Cayley corrispondono a quelli della classe di universalità "campo medio" (*mean field*), validi per dimensioni spaziali superiori alla dimensione critica superiore (d_c = 6 per la percolazione). L'albero è anche alla base dell'approssimazione di Bethe-Peierls nei problemi di campo medio.

## Riferimenti

- Cayley, A. (1889). *A theorem on trees*. Quarterly Journal of Mathematics, 23, 376-378.
- Bethe, H. A. (1935). *Statistical theory of superlattices*. Proceedings of the Royal Society A, 150(871), 552-575.
- Stauffer, D., & Aharony, A. (1994). *Introduction to Percolation Theory* (2nd ed.). Taylor & Francis.
