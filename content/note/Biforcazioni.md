---
title: "Biforcazioni"
tags:
  - biforcazioni
  - caos
aliases:
  - "Diagramma delle biforcazioni"
  - "Biforcazione"
source: "Lezione 03 - PLS FIS-STAT-SIST-COMPL"
---

# Biforcazioni

> [!definition] Definizione
> Una **biforcazione** è un cambiamento qualitativo nel comportamento dinamico di un sistema che si verifica quando un parametro di controllo viene variato attraverso un valore critico. Al passaggio per il valore critico, il numero, la stabilità o la periodicità delle soluzioni del sistema cambiano in modo brusco.

Le biforcazioni sono il meccanismo attraverso cui un sistema può transire da un comportamento regolare e periodico a uno caotico. Il diagramma delle biforcazioni è uno strumento grafico fondamentale che mostra, al variare di un parametro, i valori asintotici assi dal sistema, rivelando la struttura della transizione al caos.

L'esempio più celebre è la mappa logistica $x_{n+1} = r \cdot x_n (1 - x_n)$. Per valori bassi del parametro $r$, il sistema converge a un punto fisso. Aumentando $r$, si verifica una biforcazione: il punto fisso diventa instabile e il sistema oscilla tra due valori (biforcazione di dimezzamento del periodo). Procedendo ulteriormente, si susseguono biforcazioni successive fino alla comparsa del [[Caos Deterministico|caos]] deterministico. La sequenza dei valori critici di $r$ segue una legge universale nota come costante di Feigenbaum.

> [!info] Nota
> Il diagramma delle biforcazioni della mappa logistica mostra la ricchezza della dinamica [[Nonlinearità|nonlineare]]: regioni periodiche intervallate da finestre di periodicità anche nel regime caotico, evidenziando come ordine e caos coesistano nella stessa famiglia di sistemi al variare di un singolo parametro.

> [!info] Approfondimento
> La teoria delle biforcazioni si occupa dello studio dei cambiamenti qualitativi nella struttura topologica delle soluzioni di un'equazione differenziale o di una mappa. Si divide in biforcazioni locali, studiabili tramite linearizzazione del sistema, e biforcazioni globali, che richiedono strumenti più avanzati. Le principali biforcazioni locali sono: la biforcazione a nodo-sella, la biforcazione transcritica, la biforcazione a forcone (supercritica e subcritica) e la biforcazione di Hopf.
>
> Un punto di equilibrio si dice iperbolico se gli autovalori della matrice jacobiana calcolata in quel punto hanno parte reale non nulla. I punti iperbolici sono strutturalmente stabili: piccole variazioni dei parametri non ne modificano la natura qualitativa. Le biforcazioni avvengono proprio quando la linearizzazione non è sufficiente a determinare la stabilità, ovvero quando gli autovalori attraversano l'asse immaginario. Il teorema della funzione implicita garantisce che punti fissi iperbolici non possono essere rimossi con piccole variazioni dei parametri, mentre i punti non iperbolici sono i candidati naturali per l'insorgere di biforcazioni. In fisica, le biforcazioni sono analoghe alle transizioni di fase: la teoria delle catastrofi di René Thom fornisce un quadro classificatorio per questi fenomeni.

## Esempi

> [!example] Mappa logistica
> Per $r < 3$ la mappa logistica converge a un punto fisso stabile. A $r = 3$ avviene la prima biforcazione (periodo-2). Al crescere di $r$ si ha una cascata di biforcazioni di periodo raddoppiato ($2 \to 4 \to 8 \to \ldots$) fino al caos completo per $r \approx 3.57$.

## Collegamenti
- [[Caos Deterministico]]
- [[Nonlinearità]]
- [[Attrattori]]
- [[Esponenti di Lyapunov]]

## Riferimenti
- Strogatz, S.H. (1994). *Nonlinear Dynamics and Chaos*, Perseus Books, Cambridge.
- Ruelle, D. (1989). *Elements of Differentiable Dynamics and Bifurcation Theory*, Academic Press.
- Feigenbaum, M.J. (1978). *Quantitative universality for a class of nonlinear transformations*, Journal of Statistical Physics, 19(1), 25-52.
- Thom, R. (1972). *Stabilité structurelle et morphogénèse*, Benjamin, New York.
