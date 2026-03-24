---
title: "Degree"
tags:
  - degree
  - centralità
  - reti
aliases:
  - "Grado di un Nodo"
  - "Degree Centrality"
source: "Lezione 07 - PLS FIS-STAT-SIST-COMPL"
---

# Degree

> [!definition] Definizione
> Il **grado** (*degree*) di un vertice è il numero di spigoli incidenti su di esso. Due vertici $u, v \in V$ sono **adiacenti** se sono connessi da uno spigolo in $E$. Due spigoli $e_1, e_2 \in E$ sono adiacenti se sono connessi da un vertice in $V$.

Il grado è una metrica di [[Betweenness Centrality|centralità]] fondamentale nell'analisi delle [[Reti Complesse|reti complesse]]. Un nodo con grado elevato è un nodo altamente connesso e, quindi, potenzialmente molto influente all'interno della rete.

> [!info] Sequenza dei gradi
> La **sequenza dei gradi** (*degree sequence*) si ottiene disponendo il grado dei vertici in ordine non decrescente. Ad esempio, per il grafo mostrato nelle immagini: $\{1,1,1,1,1,1,1,2,2,2,2,2,2,3,3,4,4,5,6\}$

## In-Degree e Out-Degree

Nei [[Grafi|grafi diretti]] (digraph), il concetto di grado si specializza in due misure distinte:

- **In-degree**: numero di archi entranti in un vertice
- **Out-degree**: numero di archi uscenti da un vertice

Anche per i digraph si possono costruire le sequenze di in-degree e di out-degree, che forniscono informazioni complementari sulla struttura della rete.

## Grafi Pesati e Strength

> [!definition] Definizione
> Quando uno spigolo di un grafo ha associato un peso numerico, il grafo è detto **grafo pesato** (*weighted graph*). In questo caso, la lunghezza di un cammino è definita come la somma dei pesi degli spigoli che lo compongono.

La nozione di grado viene generalizzata per tenere conto dei pesi degli spigoli. Questa generalizzazione è chiamata **strength** (forza) del vertice ed è definita come la somma dei pesi di tutti gli spigoli incidenti.

> [!example] Degree vs Strength
> Un nodo con grado 3 e spigoli pesati 1, 2 e 3 ha strength = 1 + 2 + 3 = 6. Il grado conta solo il numero di connessioni, la strength considera anche la loro intensità.

## Immagini
![[attachments/lezione-07/slide_23_img_024.png|400]]
![[attachments/lezione-07/slide_24_img_025.png|400]]
![[attachments/lezione-07/slide_26_img_026.jpg|400]]

## Collegamenti
- [[Reti Complesse]]
- [[Grafi]]
- [[Betweenness Centrality]]
- [[Coefficiente di Clustering]]
- [[Assortatività]]
- [[Matrice di Adiacenza]]
