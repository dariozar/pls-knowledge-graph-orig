---
title: "Betweenness Centrality"
tags:
  - betweenness
  - centralità
  - reti
aliases:
  - "Centralità di Intermediazione"
source: "Lezione 07 - PLS FIS-STAT-SIST-COMPL"
---

# Betweenness Centrality

> [!definition] Definizione
> La **betweenness centrality** è una misura di centralità di un vertice all'interno di un [[Grafi|grafo]]: per ogni coppia di vertici $(s, t)$, si calcolano tutti i cammini minimi tra loro; si determina la frazione di cammini minimi che passano attraverso il vertice in esame; si somma questa frazione su tutte le coppie di vertici $(s, t)$.

La betweenness centrality identifica i **nodi ponte** (*bridge nodes*): quei nodi che fungono da intermediari essenziali per la comunicazione tra diverse parti della [[Reti Complesse|rete]]. Un nodo con alta betweenness, anche se non necessariamente con alto [[Degree|grado]], può essere cruciale per il funzionamento della rete.

> [!info] Intuizione
> La betweenness distingue tra nodi di passaggio (*go-through nodes*) e nodi di partenza/arrivo (*departure/arrival nodes*). Un nodo che si trova su molti cammini minimi tra altre coppie di nodi ha un'alta betweenness, indipendentemente da quanti vicini diretti possiede.

## Edge Betweenness

Il concetto di betweenness può essere esteso anche agli **spigoli**:

> [!definition] Edge Betweenness
> Per ogni coppia di vertici $(s, t)$, si calcolano tutti i cammini minimi tra loro. Si determina la frazione di cammini minimi che passano attraverso lo spigolo in esame. Si somma questa frazione su tutte le coppie di vertici.

L'edge betweenness è particolarmente utile per identificare i collegamenti critici nella rete e per algoritmi di rilevamento delle comunità.

## Esempi

> [!example] Esempio dalla rete stradale
> Nelle immagini si confrontano due nodi: Piazza Indipendenza e Belgio/Strasburgo. Mentre il primo rappresenta un nodo di passaggio con alta betweenness (molti percorsi lo attraversano), il secondo è più un nodo di partenza/arrivo. Questa distinzione è fondamentale nell'urbanistica e nella pianificazione dei trasporti.

## Immagini
![[attachments/lezione-07/slide_27_img_028.png|400]]
![[attachments/lezione-07/slide_28_img_029.png|400]]
![[attachments/lezione-07/slide_28_img_030.png|400]]
![[attachments/lezione-07/slide_29_img_031.png|400]]
![[attachments/lezione-07/slide_30_img_032.png|400]]

## Collegamenti
- [[Reti Complesse]]
- [[Degree]]
- [[Grafi]]
- [[Diametro di una Rete]]
- [[Coefficiente di Clustering]]
- [[Componenti Connesse]]

> [!info] Approfondimento
> Il concetto di betweenness fu formalizzato nel 1977 da Linton C. Freeman su *Sociometry*, basandosi sulle intuizioni precedenti di Alex Bavelas (1948) e Alvin Shimbel (1953) sulla centralità nelle reti di comunicazione. Freeman distinse tra "nodi di passaggio" (*go-through nodes*), che si trovano su molti cammini minimi tra altre coppie di nodi, e "nodi di partenza/arrivo" (*departure/arrival nodes*): la betweenness misura specificamente il primo tipo, identificando i "broker" o nodi ponte che controllano il flusso di informazioni nella rete.
>
> La betweenness centrality ha applicazioni cruciali in urbanistica (identificazione di nodi stradali critici), biologia (geni essenziali nelle reti metaboliche), sociologia (individuazione di ponti tra comunità), e crittografia (analisi della vulnerabilità delle reti di comunicazione). L'estensione "edge betweenness" è alla base dell'algoritmo di Girvan-Newman (2002) per il rilevamento delle comunità: rimuovendo iterativamente gli spigoli con la betweenness più alta, la rete si separa naturalmente nei suoi cluster costitutivi. Mark Granovetter ha mostrato empiricamente che gli spigoli con alta betweenness tendono a essere *weak ties* — connessioni che uniscono gruppi sociali distinti.

## Riferimenti

- Freeman, L. C. (1977). *A set of measures of centrality based on betweenness*. Sociometry, 40(1), 35-41.
- Girvan, M., & Newman, M. E. J. (2002). *Community structure in social and biological networks*. Proceedings of the National Academy of Sciences, 99(12), 7821-7826.
- Brandes, U. (2001). *A faster algorithm for betweenness centrality*. Journal of Mathematical Sociology, 25(2), 163-177.
