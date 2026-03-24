---
title: "Mappa di Henon"
tags:
  - mappa-di-henon
  - attrattore
  - frattale
aliases:
  - "Henon Map"
  - "Attrattore di Henon"
source: "Lezione 03 - PLS FIS-STAT-SIST-COMPL"
---

# Mappa di Henon

> [!definition] Definizione
> La mappa di Henon è un attrattore bidimensionale definito dal sistema di equazioni:
> $$x_{n+1} = 1 - a \cdot x_n^2 + y_n$$
> $$y_{n+1} = b \cdot x_n$$
> dove i valori classici dei parametri sono $a = 1{,}4$ e $b = 0{,}3$.

La mappa di Henon fu introdotta da Michel Hénon nel 1976 come modello semplificato del [[Modello di Lorenz|modello di Lorenz]]. Rappresenta una delle più studiate mappe discrete bidimensionali che generano [[Caos Deterministico|caos deterministico]], e il suo [[Attrattori|attrattore]] strano è uno dei più noti esempi di struttura [[Frattali|frattale]] nell'ambito della dinamica nonlineare.

A differenza della [[Mappa Logistica|mappa logistica]], che è unidimensionale, la mappa di Henon opera in due dimensioni, il che le conferisce un comportamento dinamico più ricco. L'attrattore risultante ha una struttura complessa che appare come una curva ripiegata su sé stessa su più scale: ingrandendo una qualsiasi regione dell'attrattore, si osserva una struttura che ricorda quella globale, manifestando la proprietà di [[Self-Similarità|self-similarità]].

> [!example] Stima della dimensione frattale
> La dimensione frattale dell'attrattore di Henon può essere stimata tramite il metodo del box-counting. La procedura consiste nel ricoprire l'attrattore con quadratini di dimensione variabile $\varepsilon$, contare il numero $N(\varepsilon)$ di quadratini necessari per ogni $\varepsilon$, e calcolare il coefficiente angolare della retta $N(\varepsilon)$ in scala log-log. Il valore teorico della [[Dimensione Frattale|dimensione frattale]] dell'attrattore di Henon è circa $1{,}261$.

Il metodo del box-counting applicato alla mappa di Henon è un esperimento significativo del corso PLS: gli studenti misurano il numero di quadratini necessari a ricoprire l'attrattore per diverse dimensioni $\varepsilon$ (tipicamente 10mm, 5mm e 1mm). Mediando le misure effettuate da tutti i gruppi, si ottengono punti da riportare su un grafico in cui sull'asse delle ordinate è $\log N(\varepsilon)$ e sull'asse delle ascisse è $\log(1/\varepsilon)$. Il coefficiente angolare della retta interpolante corrisponde alla dimensione frattale, e il valore ottenuto sperimentalmente è molto vicino al valore teorico di $1{,}261$.

La mappa di Henon è caotica per i parametri classici, con un esponente di [[Esponenti di Lyapunov|Lyapunov]] massimo positivo, indicando una divergenza esponenziale delle orbite vicine. Questo comportamento rende impossibile la previsione a lungo termine del sistema, nonostante la natura interamente deterministica delle equazioni.

> [!info] Approfondimento
> La mappa fu ideata da Michel Hénon, astronomo dell'Osservatorio di Nizza, nel contesto di uno studio sulle orbite celesti. Hénon osservò che per determinati valori di energia le intersezioni tra le orbite degli oggetti celesti e un piano immaginario davano luogo a forme geometriche regolari, mentre per energie più elevate le orbite diventavano caotiche. L'idea di creare una mappa bidimensionale semplificata nacque da una suggestione di Yves Pomeau e Jean-Luc Ibanez, che nel 1976 studiarono numericamente il sistema di Lorenz tramite sezioni di Poincaré e proposero che la sua dinamica potesse essere compresa attraverso una mappa discreta più semplice.
>
> Hénon descrisse il procedimento in modo suggestivo: "disegnò un ovale piano su un foglio di carta. Per stirarlo, prese una breve funzione numerica che spostasse ogni punto dell'ovale in un nuovo punto appartenente a una forma stirata verso l'al centro: un arco. Poi scelse una seconda rappresentazione, una contrazione che comprimesse l'arco verso l'interno. E poi una terza mappa che ruotasse l'arco reso più stretto sul fianco". La composizione di queste tre operazioni — stiramento, contrazione e ripiegamento — produce la mappa famosa. La struttura frattale dell'attrattore è visibile ingrandendo le linee che appaiono uniche: esse sono in realtà composte da due linee distinte, che a loro volta diventano quattro, otto, e così via, rivelando una struttura di tipo Cantor.

## Esempi

> [!info] Proprietà dell'attrattore di Henon
> - La mappa contrae l'area nel piano di un fattore $|b| = 0{,}3$ ad ogni iterazione (determinante della matrice jacobiana)
> - L'attrattore ha dimensione frattale $d \approx 1{,}261$, intermedia tra una curva (dimensione 1) e una superficie (dimensione 2)
> - La struttura dell'attrattore mostra multiple lamelle ripiegate che si auto-similano a scale sempre più fini

## Immagini

![[attachments/lezione-03/slide_22_img_014.png|400]]
![[attachments/lezione-03/slide_22_img_015.png|400]]
![[attachments/lezione-03/slide_22_img_016.png|400]]
![[attachments/pnls-henon/slide_03_img_000.png|400]]
![[attachments/pnls-henon/slide_03_img_001.png|400]]
![[attachments/pnls-henon/slide_04_img_002.png|400]]
![[attachments/pnls-henon/slide_04_img_003.png|400]]
![[attachments/pnls-henon/slide_05_img_004.png|400]]
![[attachments/pnls-henon/slide_05_img_005.png|400]]
![[attachments/pnls-henon/slide_06_img_006.png|400]]
![[attachments/pnls-henon/slide_06_img_007.png|400]]
![[attachments/pnls-henon/slide_06_img_008.png|400]]

## Collegamenti

- [[Mappa Logistica]]
- [[Modello di Lorenz]]
- [[Caos Deterministico]]
- [[Attrattori]]
- [[Attrattore Strano]]
- [[Frattali]]
- [[Dimensione Frattale]]
- [[Box-Counting]]
- [[Self-Similarità]]
- [[Esponenti di Lyapunov]]

## Riferimenti
- Hénon, M. (1976). *A two-dimensional mapping with a strange attractor*, Communications in Mathematical Physics, 50(1), 69-77.
- Hénon, M. e Pomeau, Y. (1976). *Two strange attractors with a simple structure*, in Turbulence and Navier Stokes Equations, Springer, Lecture Notes in Mathematics.
- Gleick, J. (1987). *Caos: la nascita di una nuova scienza*, Rizzoli (ed. it. 1989), cap. 1.
