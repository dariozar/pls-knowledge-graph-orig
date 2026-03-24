---
title: "Mappa Logistica"
tags:
  - mappa-logistica
  - caos
  - dinamica-nonlineare
aliases:
  - "Logistic Map"
  - "Mappa logistica"
source: "Lezione 03 - PLS FIS-STAT-SIST-COMPL"
---

# Mappa Logistica

> [!definition] Definizione
> La mappa logistica è una funzione iterata unidimensionale definita come $x_{n+1} = r \cdot x_n \cdot (1 - x_n)$, dove $r$ è un parametro reale positivo e $x_n \in [0,1]$. Pur essendo un modello matematico semplice, descrive come una popolazione evolve nel tempo in condizioni di crescita limitata e mostra un comportamento straordinariamente complesso.

La mappa logistica è un esempio paradigmatico di come un sistema [[Dinamica Nonlineare|dinamico nonlineare]] possa generare comportamenti caotici a partire da una regola di evoluzione estremamente semplice. Originariamente introdotta nel contesto della modellazione della crescita di popolazioni biologiche, essa cattura l'idea che la crescita sia limitata dalla capacità dell'ambiente: il termine $(1-x_n)$ rappresenta la frazione di risorse ancora disponibili.

Al variare del parametro $r$, la mappa logistica attraversa diverse fasi dinamiche. Per valori piccoli di $r$ (inferiori a 1), la popolazione si estingue. Per $1 < r < 3$, la popolazione converge verso un equilibrio stabile. Per valori di $r$ leggermente superiori a 3, il sistema inizia a subire [[Biforcazioni|biforcazioni]]: il punto fisso diventa instabile e l'orbita oscilla tra due valori (biforcazione di periodo 2), poi quattro, otto, e così via in una cascata di period-doubling che converge alla cosiddetta costante di Feigenbaum.

Quando $r \approx 3{,}57$, la cascata di biforcazioni raggiunge un punto critico e il sistema entra nel regime caotico. Per $r = 4$, l'intero intervallo $[0,1]$ è visitato dall'orbita e la distribuzione dei valori di $x_n$ segue una distribuzione nota, mostrando un comportamento apparentemente stocastico nonostante la determinatezza della regola di evoluzione.

> [!example] Diagramma delle biforcazioni
> Il diagramma delle biforcazioni della mappa logistica è una delle immagini più iconiche della teoria del [[Caos Deterministico|caos deterministico]]. Sull'asse delle ascisse è riportato il parametro $r$, sull'asse delle ordinate i valori asintotici di $x_n$. Si osserva una struttura auto-simile con regioni di periodicità alternate a finestre caotiche, evidenziando la natura [[Frattali|frattale]] della struttura.

Il diagramma delle biforcazioni rivela anche la presenza di finestre periodiche all'interno del regime caotico: per esempio, attorno a $r \approx 3{,}83$ si apre una finestra di periodo 3, fenomeno collegato al teorema di Li-Yorke secondo cui "period three implies chaos".

La mappa logistica è un ottimo esempio di come la [[Nonlinearità]] possa generare complessità. Esistono strumenti interattivi per esplorare il suo comportamento, come la visualizzazione disponibile su https://chaos-visualization.streamlit.app/, che permette di osservare serie temporali, istogrammi e grafici cobweb al variare del parametro $r$.

> [!info] Approfondimento
> La mappa logistica fu introdotta nel contesto della biologia da Pierre François Verhulst negli anni 1830 come modello di crescita di popolazioni con risorse limitate, nota come equazione logistica. La sua riscoperta come esempio di caos si deve al lavoro del biologo Robert May, che nel 1976 pubblicò l'articolo fondamentale *Simple mathematical models with very complicated dynamics* sulla rivista Nature, mostrando come questa semplice equazione potesse generare comportamenti dinamici incredibilmente complessi.
>
> Il contributo decisivo alla comprensione della universalità della transizione al caos fu quello di Mitchell Feigenbaum, che nel 1978 scoprì che la cascata di biforcazioni di periodo raddoppiato segue una legge universale: il rapporto tra le distanze successive dei punti di biforcazione converge alla costante $\delta \approx 4,669$. Questa costante, nota come costante di Feigenbaum, appare in moltissimi sistemi dinamici non lineari che mostrano una transizione al caos tramite period-doubling, indipendentemente dalla specifica forma delle equazioni: è una proprietà universale della dinamica non lineare.

## Esempi

> [!info] Proprietà della mappa logistica
> - Per $r = 4$, la distribuzione asintotica dei valori di $x_n$ è $p(x) = \frac{1}{\pi \sqrt{x(1-x)}}$
> - Il grafico cobweb (o a ragnatela) costruisce iterativamente le iterazioni della mappa tracciando linee verticali e orizzontali tra la curva $y = r \cdot x \cdot (1-x)$ e la retta $y = x$, evidenziando cicli, attrattori o comportamenti caotici
> - La cascata di period-doubling mostra scaling universale descritto dalla costante di Feigenbaum $\delta \approx 4{,}669$

## Immagini

![[attachments/lezione-03/slide_19_img_008.png|400]]
![[attachments/lezione-03/slide_19_img_009.png|400]]
![[attachments/lezione-03/slide_19_img_010.png|400]]
![[attachments/lezione-03/slide_20_img_011.png|400]]
![[attachments/lezione-03/slide_20_img_012.png|400]]
![[attachments/lezione-03/slide_20_img_013.png|400]]
![[attachments/pnls-mappa-logistica/slide_03_img_000.png|400]]
![[attachments/pnls-mappa-logistica/slide_03_img_001.png|400]]
![[attachments/pnls-mappa-logistica/slide_04_img_002.png|400]]

## Collegamenti

- [[Caos Deterministico]]
- [[Biforcazioni]]
- [[Esponenti di Lyapunov]]
- [[Attrattori]]
- [[Frattali]]
- [[Mappa di Henon]]
- [[Modello di Lorenz]]
- [[Dinamica Nonlineare]]

## Riferimenti
- May, R.M. (1976). *Simple mathematical models with very complicated dynamics*, Nature, 261(5560), 459-467.
- Feigenbaum, M.J. (1978). *Quantitative universality for a class of nonlinear transformations*, Journal of Statistical Physics, 19(1), 25-52.
- Li, T.-Y. e Yorke, J.A. (1975). *Period Three Implies Chaos*, American Mathematical Monthly, 82(10), 985-992.
- Verhulst, P.F. (1838). *Notice sur la loi que la population poursuit dans son accroissement*, Correspondance Mathématique et Physique, 10, 113-121.
