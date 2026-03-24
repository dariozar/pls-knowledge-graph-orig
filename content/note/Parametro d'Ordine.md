---
title: "Parametro d'Ordine"
tags:
  - parametro-d-ordine
  - transizioni-di-fase
aliases:
  - "Order Parameter"
  - "Parametro d'Ordine di Percolazione"
source: "Lezione 06 - PLS FIS-STAT-SIST-COMPL"
---

# Parametro d'Ordine

> [!definition] Definizione
> Il parametro d'ordine è una grandezza fisica che caratterizza il grado di ordine all'interno di un sistema e che varia continuamente attraverso una [[Transizioni di Fase|transizione di fase]]. Nel contesto della [[Percolazione|percolazione]], il parametro d'ordine è definito come la frazione di mezzo occupata dalle cavità:
> $$r = \frac{V_{cavity}}{V_{medium}}$$

Il parametro d'ordine nella percolazione rappresenta la probabilità che un sito appartenga al [[Cluster di Percolazione|cluster di percolazione]] che attraversa l'intero sistema (cluster percolante o spanning cluster). Quando il parametro d'ordine è nullo, il sistema non presenta alcun percorso continuo; quando diventa non nullo, si è superata la [[Soglia di Percolazione|soglia di percolazione]] e il sistema attraversa una transizione di fase.

> [!info] Comportamento Critico
> Il parametro d'ordine è strettamente legato agli [[Esponenti Critici|esponenti critici]] del sistema. In prossimità della soglia di percolazione p_c, il parametro d'ordine si annulla secondo una legge a potenza:
> $$P_\infty \sim (p - p_c)^\beta$$
> dove β è l'esponente critico associato al parametro d'ordine. Per il reticolo di Bethe (Bethe lattice), il valore esatto è β = 1.

Il concetto di parametro d'ordine è universale nella fisica delle transizioni di fase: appare nel modello di Ising (magnetizzazione), nella transizione liquido-gas (densità) e nella transizione superconduttiva (ampiezza della funzione d'onda di Cooper). In tutti questi casi, il parametro d'ordine è zero nella fase disordinata e non zero nella fase ordinata.

## Esempi

> [!example] Esempio
> In una simulazione di percolazione su reticolo bidimensionale, si osserva che per p < p_c il parametro d'ordine è nullo: non esiste un cluster attraversante. Per p > p_c, una frazione crescente di siti appartiene alla componente gigante, e il parametro d'ordine cresce con la probabilità di occupazione.

## Immagini

![[attachments/lezione-06/slide_03_img_002.png|400]]
![[attachments/lezione-06/slide_03_img_003.gif|400]]

## Collegamenti

- [[Percolazione]]
- [[Soglia di Percolazione]]
- [[Cluster di Percolazione]]
- [[Esponenti Critici]]
- [[Transizioni di Fase]]

> [!info] Approfondimento
> Il concetto di parametro d'ordine fu introdotto da Lev Landau nel 1937 nel contesto della sua teoria delle transizioni di fase continue. Landau propose di descrivere ogni transizione di fase mediante una grandezza fisica che assumesse valore zero nella fase disordinata e un valore non nullo nella fase ordinata. Questa grandezza — il parametro d'ordine — cattura la principale differenza qualitativa tra le due fasi e permette di classificare le transizioni: del primo ordine (con salto discontinuo del parametro) o del secondo ordine (con variazione continua).
>
> Il parametro d'ordine è una variabile normalizzata: il valore 0 indica disordine completo, il valore assoluto 1 indica ordine completo (secondo la definizione IUPAC). Esempi includono la magnetizzazione nel modello di Ising (ordinamento degli spin), la densità nella transizione liquido-gas, l'ampiezza della funzione d'onda di Cooper nella transizione superconduttiva e il modulo di taglio nella transizione solido-liquido. In meccanica quantistica, la scoperta dei parametri d'ordine per sistemi quantistici molti-corpi è un problema aperto di grande attualità, affrontato con tecniche di machine learning e suscettibilità di fidelità.

## Riferimenti

- Landau, L. D. (1937). "On the Theory of Phase Transitions". *Zhurnal Eksperimental'noi i Teoreticheskoi Fiziki*, 7, 19-32.
- IUPAC. "Order parameter". *Compendium of Chemical Terminology* (Gold Book).
- Brézin, É. (2007). "Transizioni di fase e punti critici". *Enciclopedia della Scienza e della Tecnica*, Treccani.
