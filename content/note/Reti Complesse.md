---
title: "Reti Complesse"
tags:
  - reti-complesse
  - teoria-dei-grafi
aliases:
  - "Complex Networks"
  - "Networks"
source: "Lezione 07 - PLS FIS-STAT-SIST-COMPL"
---

# Reti Complesse

> [!definition] Definizione
> Una rete complessa è un [[Grafi|grafo]] che rappresenta un sistema del mondo reale, composto da nodi (entità) e collegamenti (relazioni). La topologia della rete — ovvero il modo in cui i nodi sono connessi tra loro — è fondamentale per comprendere le proprietà emergenti del sistema.

Le reti complesse sono onnipresenti nella natura e nella società. Si trovano in ambiti molto diversi tra loro: dalla rete Internet alle reti sociali, dalla rete di trasporto urbano alle reti biologiche di interazione proteina-proteina, dalla rete di voli aerei alle connessioni tra pagine web. In tutti questi sistemi, ciò che conta è la **topologia**: non solo quali entità sono presenti, ma soprattutto come sono connesse tra loro.

> [!info] Concetti chiave
> - **Nodi** (*Nodes*): rappresentano le entità del sistema (persone, aeroporti, proteine, pagine web)
> - **Collegamenti** (*Links*): rappresentano le relazioni tra le entità (amicizie, rotte aeree, interazioni fisiche, hyperlink)
> - **Topologia**: l'organizzazione strutturale delle connessioni, che determina le proprietà globali della rete

L'analisi delle reti complesse si concentra su diverse metriche fondamentali, tra cui il [[Degree|grado dei nodi]], la [[Betweenness Centrality|centralità di intermediazione]], il [[Coefficiente di Clustering|coefficiente di clustering]] e l'[[Assortatività|assortatività]]. La rappresentazione matematica più comune delle reti è la [[Matrice di Adiacenza|matrice di adiacenza]].

## Modelli di Rete

Esistono diversi modelli matematici che descrivono la formazione e l'evoluzione delle reti complesse:

- **[[Modello Erdős-Rényi]]**: reti casuali dove ogni coppia di nodi si connette con probabilità p
- **[[Modello Barabási-Albert]]**: reti scale-free con attaccamento preferenziale (*"chi è ricco diventa più ricco"*)
- **[[Modello Watts-Strogatz]]**: reti small-world con connessioni locali e ricablaggio casuale

## Esempi

> [!example] Esempi di reti complesse
> - La rete Internet (mappa parziale da opte.org)
> - Le reti di collaborazione scientifica
> - Le reti di trasporto aereo
> - Le reti di interazione sociale

## Immagini
![[attachments/lezione-07/slide_04_img_002.png|400]]
![[attachments/lezione-07/slide_05_img_003.png|400]]
![[attachments/lezione-07/slide_07_img_004.jpg|200]]
![[attachments/lezione-07/slide_07_img_005.jpg|200]]
![[attachments/lezione-07/slide_07_img_006.jpg|200]]

## Collegamenti
- [[Grafi]]
- [[Degree]]
- [[Betweenness Centrality]]
- [[Coefficiente di Clustering]]
- [[Assortatività]]
- [[Matrice di Adiacenza]]
- [[Componenti Connesse]]
- [[Diametro di una Rete]]
- [[Modello Erdős-Rényi]]
- [[Modello Barabási-Albert]]
- [[Modello Watts-Strogatz]]
- [[Modello SIR]]
- [[Immunizzazione nelle Reti]]

> [!info] Approfondimento
> La scienza delle reti moderna trae le sue origini dal lavoro di Leonhard Euler sui ponti di Königsberg (1736), considerato il primo teorema della teoria dei grafi. Tuttavia, è solo a partire dagli anni '90 del Novecento, con i lavori pionieristici di Albert-László Barabási, Duncan Watts e Steven Strogatz, che l'analisi delle reti si è evoluta in una disciplina interdiscipllinare autonoma. Barabási, fisico ungherese di origine transilvana e professore alla Northeastern University, ha diretto il Center for Complex Network Research e pubblicato il libro divulgativo *Link. La scienza delle reti* (Einaudi), che ha contribuito a diffondere il paradigma delle reti complesse.
>
> Le reti complesse si trovano in ogni sistema naturale e artificiale: la rete Internet, le reti sociali, le reti metaboliche, le reti di trasporto, le reti di citazioni scientifiche. Un risultato fondamentale della scienza delle reti è la scoperta che queste reti non sono casuali né regolari, ma presentano proprietà universali come le distribuzioni dei gradi a legge di potenza, i bassi diametri (proprietà small-world) e gli alti coefficienti di clustering. Queste proprietà emergono da meccanismi di crescita e attaccamento preferenziale, come dimostrato dal modello [[Modello Barabási-Albert]].

## Riferimenti

- Barabási, A.-L. (2016). *Network Science*. Cambridge University Press.
- Barabási, A.-L. (2002). *Linked: The New Science of Networks*. Perseus Publishing. (Trad. it.: *Link. La scienza delle reti*, Einaudi, 2022.)
- Newman, M. E. J. (2010). *Networks: An Introduction*. Oxford University Press.
- Boccaletti, S., et al. (2006). *Complex networks: Structure and dynamics*. Physics Reports, 424(4-5), 175-308.
