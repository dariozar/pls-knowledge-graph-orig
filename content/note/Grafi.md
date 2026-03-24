---
title: "Grafi"
tags:
  - grafi
  - matematica
aliases:
  - "Graph"
  - "Teoria dei Grafi"
  - "Graph Theory"
source: "Lezione 07 - PLS FIS-STAT-SIST-COMPL"
---

# Grafi

> [!definition] Definizione
> Un grafo $G = (V, E)$ è un oggetto matematico composto da un insieme $V$ di **vertici** (o nodi) e un insieme $E$ di **spigoli** (o archi). Gli spigoli sono definiti come coppie non ordinate $\{u, v\}$ di vertici distinti $u, v \in V$.

Il numero di vertici $N_V$ è detto **ordine** del grafo, mentre il numero di spigoli $N_E$ è detto **dimensione** (size) del grafo. Questo formalismo matematico è alla base dell'analisi delle [[Reti Complesse|reti complesse]].

> [!info] Concetti fondamentali
> - **Sottografo**: un grafo $H = (V_H, E_H)$ è un sottografo di $G = (V_G, E_G)$ se $V_H \subseteq V_G$ e $E_H \subseteq E_G$
> - **Sottografo indotto**: un sottografo ottenuto selezionando un sottoinsieme di vertici e tutti gli spigoli tra di essi presenti nel grafo originale
> - **Grafo completo**: un grafo in cui ogni vertice è collegato a ogni altro vertice
> - **Grafo d-regolare**: un grafo in cui tutti i vertici hanno [[Degree|grado]] d
> - **Cliqua**: un sottografo completo

## Grafi Diretti e Multigrafi

Un grafo dove la relazione tra il vertice $u$ e il vertice $v$ presenta una direzionalità è chiamato **grafo diretto** (*directed graph* o *digraph*). In un grafo diretto, gli spigoli diretti sono detti **archi** (*arcs*) e l'arco $\{u, v\}$ è diverso da $\{v, u\}$. Convenzionalmente, il formalismo $\{u, v\}$ si legge: *coda u a testa v*.

> [!definition] Multigrafo
> Se il grafo presenta auto-collegamenti (*self-links*) tra lo stesso vertice e/o spigoli multipli tra la stessa coppia di vertici, viene chiamato **multigrafo** o **multiplex**. Quando in un digraph sono presenti entrambi gli archi diretti tra due vertici, questi sono detti **mutuali**.

## Walks, Paths e Cycles

> [!definition] Definizione
> Un **cammino** (*walk*) su un grafo G da $v_0$ a $v_n$ è la sequenza $v_0, e_1, v_1, e_2, ..., e_n, v_n$ dove l'arco $e_i$ connette i vertici $\{v_{i-1}, v_i\}$. Un cammino con $n$ archi ha **lunghezza** $n$.

Le diverse tipologie di cammino sono:

- **Trial**: un cammino senza archi ripetuti
- **Path** (percorso): un trial senza vertici ripetuti
- **Circuito** (*circuit*): un trial che inizia e termina nello stesso vertice
- **Ciclo** (*cycle*): un cammino di lunghezza almeno tre, che inizia e termina nello stesso vertice con tutti i vertici distinti tra loro
- **Grafo aciclico**: un grafo che non contiene cicli

## Esempi

> [!example] Esempio di grafo diretto
> In un grafo diretto che rappresenta una rete di segnalazione, l'arco $\{u, v\}$ indica che $u$ indica $v$ come connessione. La sequenza delle [[Componenti Connesse|componenti connesse]] e il [[Diametro di una Rete|diametro]] del grafo dipendono dalla direzionalità degli archi.

## Immagini
![[attachments/lezione-07/slide_12_img_011.png|400]]
![[attachments/lezione-07/slide_14_img_013.png|400]]

## Collegamenti
- [[Reti Complesse]]
- [[Degree]]
- [[Componenti Connesse]]
- [[Diametro di una Rete]]
- [[Matrice di Adiacenza]]

> [!info] Approfondimento
> La teoria dei grafi nacque nel 1736 dal celebre problema dei sette ponti di Königsberg: gli abitanti della città prussiana chiedevano se fosse possibile attraversare tutti i sette ponti una sola volta. Leonhard Euler dimostrò l'impossibilità del problema rappresentando le zone terrestri come punti e i ponti come linee, riducendo il quesito a una proprietà puramente topologica: un cammino euleriano esiste solo se il numero di nodi di grado dispari è zero o due. A Königsberg tutti e quattro i nodi avevano grado dispari, rendendo la sfida impossibile.
>
> Quella intuizione di Eulero pose le basi non solo della teoria dei grafi ma anche della topologia, la branca della matematica che studia le proprietà invarianti sotto deformazioni continue. Oggi i grafi sono lo strumento fondamentale per modellizzare le reti complesse: dalla rete Internet alle reti sociali, dalla struttura delle proteine alla diffusione di epidemie. La teoria dei grafi consente di formalizzare concetti come connettività, centralità, cammini minimi e comunità, fornendo un linguaggio matematico universale per lo studio delle relazioni tra entità.

## Riferimenti

- Euler, L. (1741). "Solutio problematis ad geometriam situs pertinentis". *Commentarii Academiae Scientiarum Petropolitanae*, 128-140.
- Saracco, A. (2023). *Rivoluzioni matematiche: il Teorema di Eulero sui grafi*. Le Scienze.
- Scientific American (2024). "How the Seven Bridges of Königsberg Spawned New Math".
