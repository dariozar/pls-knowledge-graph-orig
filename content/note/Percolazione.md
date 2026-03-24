---
title: "Percolazione"
tags:
  - percolazione
  - transizioni-di-fase
aliases:
  - "Percolation"
  - "Percolazione su Reticolo"
  - "Percolazione Continua"
source: "Lezione 06 - PLS FIS-STAT-SIST-COMPL"
---

# Percolazione

> [!definition] Definizione
> La percolazione è il fenomeno attraverso il quale un flusso (ad esempio di acqua) attraversa un mezzo poroso. Formalmente, si considera una roccia con molte piccole cavità e si ppongono casualmente cavità sferiche di raggio r in un mezzo, consentendo la sovrapposizione. La percolazione studia a quale frazione volumetrica di cavità l'acqua è in grado di percorrere distanze arbitrariamente lunghe attraverso il mezzo.

La teoria della percolazione fu formalizzata da S. R. Broadbent e J. M. Hammersley nel 1957 (Mathematical Proceedings of the Cambridge Philosophical Society, 53, 629-641). Esistono due grandi categorie di modelli di percolazione: la **percolazione continua**, in cui le cavità sono distribuite arbitrariamente nello spazio, e la **percolazione su reticolo**, in cui lo spazio è discretizzato in una griglia e ogni sito o legame può essere occupato con una certa probabilità.

> [!info] Percolazione su Reticolo
> Nella percolazione su reticolo, si considera una griglia quadrata dove ogni casella ha una probabilità fessa q di essere una "cavità". La domanda fondamentale è: qual è il valore di q tale che è possibile andare da un lato all'altro del reticolo? Nel contesto delle reti complesse, la percolazione si riferisce a un comportamento emergente probabilistico che coinvolge l'intera rete, causando la formazione di una componente gigante.

La percolazione su reticolo si suddivide in due varianti principali: la **percolazione per siti** (*site percolation*), in cui i nodi del reticolo possono essere aperti o chiusi, e la **percolazione per legami** (*bond percolation*), in cui sono i collegamenti tra i nodi a essere attivati o disattivati con una certa probabilità. In entrambi i casi, l'obiettivo è determinare se esiste un percorso continuo che attraversa l'intero sistema.

La frazione di mezzo occupata dalle cavità viene indicata come [[Parametro d'Ordine|parametro d'ordine]] ed è definita come r = V_cavity / V_medium. Quando questo parametro supera un valore critico, si forma un [[Cluster di Percolazione|cluster di percolazione]] che attraversa l'intero sistema, segnalando una [[Transizioni di Fase|transizione di fase]].

## Esempi

> [!example] Esempio
> Un esempio concreto è dato da uno studente che simula la percolazione su un reticolo bidimensionale nel corso di Informatica e Programmazione, mostrando come l'acqua fluisca da un lato all'altro attraverso i nodi occupati quando la probabilità di occupazione supera la [[Soglia di Percolazione|soglia critica]].

## Immagini

![[attachments/lezione-06/slide_03_img_002.png|400]]
![[attachments/lezione-06/slide_05_img_005.png|400]]
![[attachments/lezione-06/slide_06_img_006.png|400]]
![[attachments/lezione-06/slide_07_img_009.png|400]]
![[attachments/pnls-percolazione/slide_03_img_000.png|400]]
![[attachments/pnls-percolazione/slide_04_img_001.png|400]]

## Collegamenti

- [[Soglia di Percolazione]]
- [[Parametro d'Ordine]]
- [[Cluster di Percolazione]]
- [[Albero di Cayley]]
- [[Esponenti Critici]]

> [!info] Approfondimento
> La teoria della percolazione affonda le sue radici nel lavoro del 1940 di Paul Flory e Walter Stockmayer sulla polimerizzazione, ma fu formalizzata come disciplina autonoma nel 1957 da Simon Broadbent e John Hammersley nel loro articolo pionieristico su *Mathematical Proceedings of the Cambridge Philosophical Society*. Il termine "percolazione" deriva dal latino *percolatio* ("filtrare") e fu scelto in riferimento al passaggio di un fluido attraverso un materiale poroso, ma la teoria si rivelò applicabile a sistemi molto più vasti.
>
> Le applicazioni della percolazione spaziano dalla scienza dei materiali (conduzione elettrica in compositi conduttivi, adsorbimento di vapori in materiali porosi) alla biologia (formazione di cluster vegetali nelle foreste tropicali, diffusione di epidemie in reti sociali), dalla geologia (flusso di acqua nel sottosuolo) alla tecnologia delle reti (robustezza di Internet). Il testo di riferimento è *Introduction to Percolation Theory* di Dietrich Stauffer (1985, 2ª ed. 1994), che ha contribuito enormemente alla diffusione della teoria nella comunità dei fisici.

## Riferimenti

- Broadbent, S. R., & Hammersley, J. M. (1957). *Percolation processes*. Mathematical Proceedings of the Cambridge Philosophical Society, 53(3), 629-641.
- Stauffer, D. (1985). *Introduction to Percolation Theory*. Taylor & Francis.
- Grimmett, G. R. (1999). *Percolation* (2nd ed.). Springer.
- Kirkpatrick, S. (1973). *Percolation and conduction*. Reviews of Modern Physics, 45(4), 574-588.
