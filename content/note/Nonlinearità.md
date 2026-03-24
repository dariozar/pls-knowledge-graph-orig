---
title: "Nonlinearità"
tags:
  - nonlinearità
  - caos
aliases:
  - "Equazioni non lineari"
source: "Lezione 03 - PLS FIS-STAT-SIST-COMPL"
---

# Nonlinearità

> [!definition] Definizione
> La **nonlinearità** è la caratteristica delle equazioni del moto nei sistemi caotici per cui la sovrapposizione delle soluzioni non è valida: la somma di due soluzioni non è essa stessa una soluzione. Le equazioni non lineari sono alla base della generazione del [[Caos Deterministico|caos deterministico]] e dell'[[Effetto Farfalla|effetto farfalla]].

Nei sistemi lineari, piccole perturbazioni producono piccoli effetti proporzionali. Nei sistemi non lineari, invece, piccole perturbazioni possono essere amplificate in modo drammatico, portando a comportamenti qualitativamente diversi. Come discutono le slide di lezione (ispirate al lavoro di Angelo Vulpiani su "Caos, Caso e Complessità"), la nonlinearità è il meccanismo fondamentale attraverso il quale la sensibilità alle condizioni iniziali emerge nei sistemi dinamici.

La connessione tra nonlinearità e caos è quantificata dagli [[Esponenti di Lyapunov|esponenti di Lyapunov]], che misurano il tasso medio di separazione esponenziale di traiettorie infinitesimamente vicine nello spazio delle fasi. Un esponente di Lyapunov positivo indica che il sistema è caotico, ovvero che la nonlinearità delle equazioni del moto produce un'espansione delle distanze tra traiettorie vicine.

> [!info] Nota
> La nonlinearità è una condizione necessaria ma non sufficiente per il caos: esistono sistemi non lineari che mostrano comportamenti regolari o periodici. Tuttavia, tutti i sistemi caotici conosciuti sono governati da equazioni non lineari. Esempi classici includono il modello di Lorenz, la mappa logistica e la mappa di Hénon.

> [!info] Approfondimento
> Un sistema dinamico si dice lineare quando le equazioni che lo governano sono del tipo $\dot{x} = Ax + b$, dove la matrice $A$ e il vettore $b$ non dipendono da $x$. In un sistema lineare, il principio di sovrapposizione vale: se $x_1(t)$ e $x_2(t)$ sono soluzioni, allora anche $\alpha x_1(t) + \beta x_2(t)$ è una soluzione. Questa proprietà scompare nei sistemi non lineari, dove la dinamica è descritta da funzioni che contengono potenze superiori al primo, prodotti tra variabili o funzioni trascendenti delle variabili di stato.
>
> La linearizzazione è il principale strumento per studiare il comportamento locale di un sistema non lineare vicino a un punto di equilibrio: si espande il campo vettoriale in serie di Taylor al primo ordine, ottenendo un sistema lineare governato dalla matrice jacobiana. Se tutti gli autovalori della jacobiana hanno parte reale negativa, l'equilibrio è asintoticamente stabile (teorema di linearizzazione). Tuttavia, la linearizzazione è insufficiente per predire comportamenti globali come il caos: la complessità dei sistemi non lineari emerge proprio dalle proprietà globali dell'equazione, non dalla sua approssimazione locale. In fisica, sistemi non lineari si incontrano in meccanica dei fluidi (equazioni di Navier-Stokes), meccanica celeste (problema dei tre corpi), ottica non lineare, biologia (dinamica delle popolazioni) e chimica (reazioni oscillatorie).

## Esempi

> [!example] Mappa logistica
> La mappa logistica $x_{n+1} = r \cdot x_n (1 - x_n)$ è un esempio di equazione non lineare che, al variare del parametro $r$, mostra una transizione dal comportamento periodico al caos attraverso [[Biforcazioni|biforcazioni]]. La nonlinearietà del termine quadratico $x_n(1 - x_n)$ è responsabile della complessità dinamica osservata.

## Immagini
![[attachments/lezione-03/slide_11_img_003.png|400]]

![[attachments/lezione-03/slide_12_img_004.png|400]]

![[attachments/lezione-03/slide_13_img_005.png|400]]

## Collegamenti
- [[Caos Deterministico]]
- [[Esponenti di Lyapunov]]
- [[Effetto Farfalla]]
- [[Biforcazioni]]
- [[Attrattori]]

## Riferimenti
- Vulpiani, A. (1994). *Determinismo e Caos*, La Nuova Italia Scientifica, Roma.
- Strogatz, S.H. (1994). *Nonlinear Dynamics and Chaos*, Perseus Books, Cambridge.
- Bertuglia, C.S. e Vaio, F. (2003). *Non linearità, caos, complessità*, Bollati Boringhieri, Torino.
- Benettin, G. et al. dispense *Una passeggiata tra i Sistemi Dinamici*, Università di Padova.
