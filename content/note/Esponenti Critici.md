---
title: "Esponenti Critici"
tags:
  - esponenti-critici
  - transizioni-di-fase
aliases:
  - "Critical Exponents"
  - "Esponenti di Percolazione"
source: "Lezione 06 - PLS FIS-STAT-SIST-COMPL"
---

# Esponenti Critici

> [!definition] Definizione
> Gli esponenti critici descrivono il comportamento delle grandezze fisiche in prossimità della [[Soglia di Percolazione|soglia di percolazione]] p_c. Essi caratterizzano le divergenze e le transizioni a zero attraverso leggi a potenza del tipo (p - p_c)^α.

Nella [[Percolazione|percolazione]], gli esponenti critici governano il comportamento di diverse grandezze fisiche vicino al punto critico. L'analisi degli esponenti critici sull'[[Albero di Cayley|albero di Cayley]] permette di ottenere risultati esatti, data la natura esattamente risolubile di tale modello.

> [!info] Principali Esponenti Critici
> - **Esponente β** (parametro d'ordine): la probabilità di appartenenza al cluster percolante scala come P_∞ ~ (p - p_c)^β
> - **Esponente γ** (dimensione media dei cluster): la dimensione media dei [[Cluster di Percolazione|cluster]] diverge come χ ~ |p - p_c|^{-γ}
> - **Esponente τ** (distribuzione dei cluster): il numero di cluster di dimensione s per sito scala come n_s ~ s^{-τ}
> - **Esponente di Fisher**: lega la distribuzione dei cluster alla dimensione del sistema

Il calcolo degli esponenti critici sull'albero di Cayley si basa sull'ansatz che in prossimità di p_c le grandezze fisiche seguano leggi a potenza. Espandendo con Taylor la probabilità di attraversamento Q = (1-p) + pQ^(z-1) attorno a p_c, si trobra che la probabilità di attraversamento svanisce con una legge a potenza, confermando che β = 1 per il reticolo di Bethe.

Per la dimensione media dei cluster, si definisce T come il numero medio di nodi occupati connessi a un nodo origine attraverso un ramo. La relazione T = p + (z-1)pT mostra che T diverge al avvicinarsi di p_c, con l'esponente γ che descrive questa divergenza.

> [!info] Universalità
> Gli esponenti critici sono grandezze universali: non dipendono dai dettagli microscopici del sistema ma solo dalla dimensionalità e dalla simmetria del problema. Questo significa che sistemi fisici molto diversi, purché condividano le stesse proprietà di dimensionalità e simmetria, presenteranno gli stessi esponenti critici.

La distribuzione dei cluster di dimensione s è data da:

$$n_s = g_s \, p^s (1-p)^{s(z-2)+2}$$

dove g_s è il numero di configurazioni possibili con s nodi occupati e (1-p)^(s(z-2)+2) rappresenta la probabilità che tutti i siti perimetrali siano vuoti. Il rapporto tra cluster di dimensioni successive permette di ricavare l'esponente τ, che descrive come i cluster si distribuiscono in funzione della loro dimensione.

## Esempi

> [!example] Esponenti nel Reticolo di Bethe
> Per il reticolo di Bethe, gli esponenti critici possono essere calcolati esattamente. In prossimità di p_c, le grandezze seguono comportamenti tipo power-law, con esponenti che dipendono unicamente dal numero di coordinazione z del reticolo.

## Immagini

![[attachments/lezione-06/slide_14_img_014.png|400]]
![[attachments/lezione-06/slide_19_img_019.png|400]]
![[attachments/lezione-06/slide_19_img_020.png|400]]
![[attachments/lezione-06/slide_20_img_021.png|400]]
![[attachments/lezione-06/slide_21_img_022.png|400]]

## Collegamenti

- [[Percolazione]]
- [[Soglia di Percolazione]]
- [[Parametro d'Ordine]]
- [[Cluster di Percolazione]]
- [[Albero di Cayley]]

> [!info] Approfondimento
> Il concetto di universalità degli esponenti critici fu formalizzato da Leo Kadanoff negli anni '60 e reso rigoroso da Kenneth Wilson con la teoria del gruppo di rinormalizzazione (Nobel per la fisica 1982). L'idea fondamentale è che i dettagli microscopici del sistema (tipo di reticolo, percolazione per siti o legami) non influenzano il comportamento critico: ciò che conta è la dimensionalità e la simmetria del problema. Per la percolazione in 2D (classe universale IP), gli esponenti esatti includono β = 5/36, γ = 43/18, ν = 4/3, τ = 187/91, derivati dalla teoria di campo conforme. In 3D, gli esponenti sono noti numericamente ma non esattamente: β ≈ 0.418, γ ≈ 1.793, ν ≈ 0.876.
>
> Gli esponenti critici sono legati tra loro da relazioni di scala universali. Ad esempio, γ = (3 - τ)/σ e β = (τ - 2)/σ. Queste relazioni permettono di calcolare tutti gli esponenti conoscendone solo un paio indipendenti. La teoria dello scaling ipotizza che vicino al punto critico le grandezze fisiche siano funzioni omogenee di potenza di |p - p_c|, con esponenti determinati dalle dimensioni spaziali e dalla natura della transizione. Il concetto di classe universale è stato esteso con successo a sistemi molto diversi, dalle transizioni magnetiche alla superfluidità, confermando il suo ruolo di principio organizzatore fondamentale della fisica statistica.

## Riferimenti

- Wilson, K. G. (1971). *Renormalization group and critical phenomena*. Physical Review B, 4(9), 3174-3205.
- Kadanoff, L. P. (1966). *Scaling laws for Ising models near T_c*. Physics, 2(6), 263-272.
- Stauffer, D., & Aharony, A. (1994). *Introduction to Percolation Theory* (2nd ed.). Taylor & Francis.
- Cardy, J. L. (1992). *Scaling and Renormalization in Statistical Physics*. Cambridge University Press.
