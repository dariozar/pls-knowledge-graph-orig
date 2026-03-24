---
title: "Diametro di una Rete"
tags:
  - diametro
  - reti
aliases:
  - "Network Diameter"
  - "Diametro"
source: "Lezione 07 - PLS FIS-STAT-SIST-COMPL"
---

# Diametro di una Rete

> [!definition] Definizione
> La **distanza** tra due vertici di un [[Grafi|grafo]] è definita come la lunghezza del cammino minimo (*shortest path*) tra i due vertici. Il **diametro** di una rete è la lunghezza massima dei cammini minimi, ovvero la distanza tra la coppia di nodi più lontana nella rete.

Il diametro fornisce una misura della "larghezza" della rete e indica quanti passaggi al massimo sono necessari per raggiungere un nodo qualsiasi da un altro nodo qualsiasi, seguendo il percorso più breve.

> [!info] Metriche correlate
> - **Distanza media** (*average path length*): la media delle distanze tra tutte le coppie di nodi
> - **Diametro**: la distanza massima tra coppie di nodi

Nell'esempio riportato nelle slide, una rete di 19 nodi ha distanza media 3.053 e diametro 7. I percorsi dal nodo 60 al nodo 76 illustrano il caso del diametro.

> [!example] Diametro nelle reti small-world
> Una delle proprietà sorprendenti delle reti [[Modello Watts-Strogatz|small-world]] è il basso diametro nonostante le connessioni prevalentemente locali. Nella rete sociale mondiale, il fenomeno dei "six degrees of separation" suggerisce che due persone qualsiasi sono connesse in media da soli 6 passaggi.

## Immagini
![[attachments/lezione-07/slide_31_img_033.png|400]]

## Collegamenti
- [[Reti Complesse]]
- [[Grafi]]
- [[Componenti Connesse]]
- [[Betweenness Centrality]]
- [[Modello Watts-Strogatz]]
- [[Coefficiente di Clustering]]

> [!info] Approfondimento
> Il diametro di una rete fornisce una misura fondamentale della sua "dimensione informativa": indica il numero massimo di passaggi necessari per trasmettere informazioni da un nodo a un altro lungo il percorso più breve. Nelle reti reali, il diametro è spesso sorprendentemente piccolo rispetto alla dimensione della rete — il fenomeno noto come "small-world property" o mondo piccolo. Stanley Milgram lo dimostrò sperimentalmente negli anni '60, mostrando che due individui qualsiasi negli Stati Uniti sono collegati in media da sole 6 catene di conoscenze ("six degrees of separation").
>
> Un risultato fondamentale della teoria delle reti è che le reti random di Erdős-Rényi hanno diametro che scala come ln(N)/ln(z), dove N è il numero di nodi e z il grado medio. Questo significa che anche reti enormi possono avere diametro piccolo. Le reti scale-free (come il World Wide Web o le reti sociali) hanno un diametro ancora più piccolo, che scala come ln(N)/ln(ln(N)), grazie alla presenza di hub che fungono da "scorciatoie" globali. Tuttavia, il diametro medio (la distanza media tra tutte le coppie di nodi) è spesso una metrica più significativa per le applicazioni pratiche.

## Riferimenti

- Milgram, S. (1967). "The Small World Problem". *Psychology Today*, 2(1), 60-67.
- Watts, D. J. & Strogatz, S. H. (1998). "Collective dynamics of 'small-world' networks". *Nature*, 393, 440-442.
- Barabási, A.-L. & Albert, R. (1999). "Emergence of Scaling in Random Networks". *Science*, 286(5439), 509-512.
