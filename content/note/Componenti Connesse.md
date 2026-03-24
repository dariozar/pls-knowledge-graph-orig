---
title: "Componenti Connesse"
tags:
  - componenti-connesse
  - grafi
aliases:
  - "Connected Components"
source: "Lezione 07 - PLS FIS-STAT-SIST-COMPL"
---

# Componenti Connesse

> [!definition] Definizione
> Un [[Grafi|grafo]] $G$ è detto **connesso** se ogni vertice è raggiungibile da ogni altro vertice. Un vertice $v$ è raggiungibile da un vertice $u$ se esiste almeno un cammino che connette $u$ a $v$.

> [!definition] Componente connessa
> Una **componente** di un grafo è un sottografo **massimalmente connesso**, ovvero il più grande sottografo connesso che contiene un dato insieme di vertici. La componente con il maggior numero di vertici è detta **componente connessa più grande** (*largest connected component*).

Le componenti connesse sono fondamentali per comprendere la struttura delle [[Reti Complesse|reti complesse]]. La presenza di un componente connesso gigante indica che la maggior parte dei nodi della rete può raggiungersi reciprocamente, una proprietà cruciale per la diffusione di fenomeni (come descritto nel [[Modello SIR]]).

## Componenti Connesse nei Grafi Diretti

Nei [[Grafi|grafi diretti]] (digraph), il concetto di connettività si specializza in due casi:

> [!info] Connessione debole e forte
> - **Weakly connected** (debolmente connesso): un digraph è debolmente connesso se il grafo sottostante non diretto (ottenuto ignorando le direzioni degli archi) è connesso
> - **Strongly connected** (fortemente connesso): un digraph è fortemente connesso se ogni vertice $v$ è raggiungibile da ogni vertice $u$ attraverso un cammino diretto

La distinzione tra connessione debole e forte è importante perché un grafo debolmente connesso può non essere fortemente connesso: esistono coppie di nodi raggiungibili in una direzione ma non nell'altra.

## Immagini
![[attachments/lezione-07/slide_16_img_016.png|400]]
![[attachments/lezione-07/slide_17_img_017.png|400]]

## Collegamenti
- [[Grafi]]
- [[Reti Complesse]]
- [[Diametro di una Rete]]
- [[Modello SIR]]
- [[Immunizzazione nelle Reti]]
- [[Matrice di Adiacenza]]

> [!info] Approfondimento
> Il problema di trovare le componenti connesse in un grafo è uno dei problemi fondamentali dell'informatica e può essere risolto in tempo lineare O(N_V + N_E) utilizzando algoritmi come la ricerca in ampiezza (BFS) o la ricerca in profondità (DFS). L'algoritmo BFS esplora il grafo livello per livello partendo da un nodo sorgente, visitando tutti i nodi raggiungibili e identificando così un'intera componente connessa. Ripetendo il processo sui nodi non visitati si ottengono tutte le componenti.
>
> Il concetto di componente connessa gigante (giant component) è centrale nella teoria delle reti e nella percolazione. Nelle reti random di Erdős-Rényi, quando la connettività media supera il valore critico 1, emerge una componente gigante che contiene una frazione macroscopica dei nodi — una vera e propria transizione di fase. Questo fenomeno è direttamente collegato alla diffusione di epidemie nelle reti: il modello SIR prevede che un'epidemia diventi endemica solo se la componente connessa percorsa dal contagio supera una dimensione critica, analogamente al superamento della soglia di percolazione.

## Riferimenti

- Cormen, T. H. et al. (2009). *Introduction to Algorithms*. MIT Press, Cap. 22.
- Newman, M. E. J. (2010). *Networks: An Introduction*. Oxford University Press.
- Erdős, P. & Rényi, A. (1959). "On Random Graphs". *Publicationes Mathematicae*, 6, 290-297.
