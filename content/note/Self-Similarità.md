---
title: "Self-Similarità"
tags:
  - self-similarità
  - frattali
aliases:
  - "Self-Similarity"
  - "Autosomiglianza"
source: "Lezione 04 - PLS FIS-STAT-SIST-COMPL"
---

# Self-Similarità

> [!definition] Definizione
> La self-similarità (o autosomiglianza) è la proprietà di un oggetto per cui le sue parti sono simili, a meno di una trasformazione geometrica di scala, all'oggetto stesso. Un oggetto è esattamente auto-simile se può essere scomposto in copie in scala ridotta di sé medesimo; è statisticamente auto-simile se le proprietà statistiche delle parti sono identiche a quelle dell'insieme a qualunque scala.

La self-similarità è una delle caratteristiche fondamentali dei [[Frattali|frattali]] e rappresenta il legame concettuale più diretto tra la geometria frattale e i fenomeni naturali. Mentre gli oggetti euclidei tradizionali (cerchi, quadrati, sfere) perdono la loro struttura caratteristica quando vengono ingranditi, i frattali mantengono la loro complessità a qualunque livello di dettaglio.

Si distinguono tre tipi principali di self-similarità:
- **Self-similarità esatta**: ogni parte dell'oggetto è identica al tutto a una trasformazione di scala (per esempio, l'[[Insieme di Cantor|insieme di Cantor]])
- **Self-similarità quasi-esatta**: l'oggetto è composto da parti che sono copie in scala leggermente distorte del tutto
- **Self-similarità statistica**: le proprietà statistiche delle parti sono le stesse dell'intero oggetto (per esempio, le coste frastagliate o i mercati finanziari)

> [!info] Self-similarità e attrattori
> Alcuni [[Attrattori|attrattori]] mostrano self-similarità, anche se non perfetta. L'[[Mappa di Henon|attrattore di Henon]], per esempio, presenta una struttura di lamelle ripiegate che si auto-similano a scale sempre più piccole. Questa proprietà è strettamente collegata alla natura [[Frattali|frattale]] degli attrattori strani e alla loro [[Dimensione Frattale|dimensione non intera]].

La self-similarità è legata al concetto di [[Invarianza di Scala|invarianza di scala]]: un sistema che mostra scaling non ha una dimensione tipica e tutte le scale sono presenti simultaneamente. Questo vale sia per la geometria (i frattali) sia per la dinamica (i sistemi alla criticità e il [[Caos Deterministico|caos]]).

Un esempio significativo di self-similarità nei sistemi naturali si osserva nella struttura dei sistemi biologici: i bronchi polmonari, i vasi sanguigni e le strutture dendritiche mostrano tutti una ramificazione auto-simile che permette un'efficiente copertura di volumi tridimensionali con una superficie estesa. Analogamente, le strutture geologiche (coste, montagne, fratture) presentano self-similarità statistica su un ampio intervallo di scale.

> [!info] Approfondimento
> Formalmente, uno spazio topologico compatto $X$ è auto-simile se esiste un insieme finito $S$ di indici e un insieme di omeomorfismi non suriettivi $\{f_s\}_{s \in S}$ tali che $X = \bigcup_{s \in S} f_s(X)$. Questa definizione formale, sviluppata nel contesto dei sistemi di funzioni iterate (IFS) da Hutchinson (1981), lega l'autosimilarità alla teoria dei frattali autosimili. Gli omeomorfismi possono essere iterati, dando origine a un monoide che, quando $|S|=2$, è detto monoide diadico e può essere rappresentato come un albero binario infinito.
>
> La self-similarità ha conseguenze importanti anche in ambito tecnologico: nell'ingegneria delle telecomunicazioni, il traffico di dati in reti a commutazione di pacchetto mostra proprietà autosimili, rendendo inadeguati i modelli tradizionali basati su Poisson. La teoria della turbolenza di Kolmogorov (1941) si basa sull'assunzione che il campo di velocità di un fluido turbolento possieda autosimilarità statistica, un assunto che fornisce alcune previsioni corrette ma altre errate, indicando che l'autosimilarità nei sistemi naturali è spesso solo approssimata.

## Esempi

> [!example] Esempi di self-similarità
> - **Insieme di Cantor**: ogni parte $K \cap [0, 1/3]$ è una copia esatta di $K$
> - **Triangolo di Sierpinski**: composto da tre copie in scala di sé stesso
> - **Curva di Koch**: ogni segmento è sostituito da una copia in scala della curva intera
> - **Coste geografiche**: la forma della costa, osservata a diverse altitudini, mostra la stessa frastagliatura statistica
> - **Azione di borsa**: le fluttuazioni dei prezzi su scale temporali diverse (minuti, giorni, anni) mostrano proprietà statistiche simili

## Immagini

![[attachments/lezione-04/slide_04_img_002.png|400]]
![[attachments/lezione-04/slide_16_img_011.png|400]]

## Collegamenti

- [[Frattali]]
- [[Dimensione Frattale]]
- [[Insieme di Cantor]]
- [[Mappa di Henon]]
- [[Attrattori]]
- [[Attrattore Strano]]
- [[Invarianza di Scala]]
- [[Caos Deterministico]]

## Riferimenti
- Mandelbrot, B. (1967). *How Long Is the Coast of Britain? Statistical Self-Similarity and Fractional Dimension*, Science, 156(3775), 636-638.
- Hutchinson, J. (1981). *Fractals and Self-Similarity*, Indiana University Journal of Mathematics, 30, 713-747.
- Kolmogorov, A.N. (1941). *The local structure of turbulence in incompressible viscous fluid for very large Reynolds numbers*, Doklady Akademii Nauk SSSR, 30, 299-303.
- Falconer, K. (2003). *Fractal Geometry: Mathematical Foundations and Applications*, Wiley.
