---
title: "Assortatività"
tags:
  - assortatività
  - reti
aliases:
  - "Assortativity"
source: "Lezione 07 - PLS FIS-STAT-SIST-COMPL"
---

# Assortatività

> [!definition] Definizione
> L'**assortatività** è la preferenza dei nodi di una [[Reti Complesse|rete]] di connettersi ad altri nodi simili in qualche aspetto, ad esempio lo stesso [[Degree|grado]] $k$. Una rete è detta *assortativa* se i nodi con grado alto tendono a connettersi ad altri nodi con grado alto, e *disassortativa* nel caso contrario.

## Funzione del Grado Medio dei Vicini

> [!definition] Average Nearest Neighbour Degree
> Un metodo per valutare l'assortatività di una rete è considerare la funzione del grado medio dei vicini più prossimi $k_{nn}(k)$:
> $$k_{nn}(k) = \frac{1}{N_k} \sum_{i: k_i=k} k_{nn,i}$$
> dove $k_{nn,i}$ è il grado medio dei vicini più prossimi del nodo $i$, e $N_k$ è il numero nodi di grado $k$.

Se $k_{nn}(k)$ è una funzione crescente di $k$, la rete è **assortativa**: i nodi con alto grado si connettono preferenzialmente ad altri nodi con alto grado. Se $k_{nn}(k)$ è decrescente, la rete è **disassortativa**.

> [!info] Esempi notevoli
> - Le **reti sociali** tendono ad essere assortative (persone con molti amici tendono ad avere amici con molti amici)
> - Le **reti biologiche** (interazione proteina-proteina) tendono ad essere disassortative
> - Le **reti tecnologiche** (Internet) sono generalmente disassortative

## Esempi

> [!example] Assortatività nelle reti scale-free
> Nelle reti scale-free, l'assortatività influenza fortemente la struttura delle comunità. Le reti assortative mostrano una maggiore resistenza alla rimozione mirata di nodi rispetto a quelle disassortative.

## Immagini
![[attachments/lezione-07/slide_35_img_041.png|400]]
![[attachments/lezione-07/slide_35_img_042.png|400]]

## Collegamenti
- [[Reti Complesse]]
- [[Degree]]
- [[Betweenness Centrality]]
- [[Coefficiente di Clustering]]
- [[Modello Barabási-Albert]]

> [!info] Approfondimento
> L'assortatività è una proprietà strutturale delle reti che influenza profondamente la loro resilienza e la dinamica dei processi che vi si propagano. Il coefficiente di assortatività (o coefficiente di mixing) fu formalizzato da M. E. J. Newman (2002) come la correlazione di Pearson tra i gradi dei nodi collegati da un arco. Un valore positivo indica assortatività, un valore negativo indica disassortatività. Le reti assortative mostrano una maggiore resistenza alla rimozione mirata dei nodi hub, poiché le connessioni tra nodi ad alto grado formano una sorta di "nucleo" robusto.
>
> Una scoperta sorprendente è che le reti sociali sono sistematicamente assortative, mentre le reti biologiche (interazione proteina-proteina) e tecnologiche (Internet) sono tipicamente disassortative. Questa differenza ha conseguenze importanti: le reti assortative favoriscono la formazione di comunità distinte e sono più resistenti alla frammentazione, mentre quelle disassortative tendono ad avere una struttura più gerarchica e sono più vulnerabili alla rimozione strategica dei nodi più connessi.

## Riferimenti

- Newman, M. E. J. (2002). "Assortative Mixing in Networks". *Physical Review Letters*, 89(20), 208701.
- Pastor-Satorras, R. et al. (2001). "Epidemic spreading in scale-free networks". *Physical Review Letters*, 86(14), 3200.
- Barabási, A.-L. (2016). *Network Science*. Cambridge University Press.
