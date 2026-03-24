---
title: "Dimensione Frattale"
tags:
  - dimensione-frattale
  - box-counting
aliases:
  - "Fractal Dimension"
  - "Box-Counting Dimension"
source: "Lezione 04 - PLS FIS-STAT-SIST-COMPL"
---

# Dimensione Frattale

> [!definition] Definizione
> La dimensione frattale (o dimensione box-counting) di un oggetto è definita come:
> $$d = \lim_{\varepsilon \to 0} \frac{\log N(\varepsilon)}{\log(1/\varepsilon)}$$
> dove $N(\varepsilon)$ è il numero minimo di "scatole" (o celle) di lato $\varepsilon$ necessarie per ricoprire completamente l'oggetto. Questa definizione estende il concetto di dimensione euclidea a oggetti con struttura complessa a tutte le scale.

Il concetto di dimensione non intera rappresenta una delle intuizioni più profonde della geometria dei [[Frattali|frattali]]. Si vuole introdurre il concetto di dimensione non intera utilizzando una "relazione di scaling" per definire la dimensione $d$ dell'oggetto nei casi in cui non la si conosce. Consideriamo un frattale come se giacesse su una griglia di passo uniforme e contiamo il numero di celle necessarie per ricoprirlo: come si vedrà, questo numero varia al diminuire della dimensione della griglia in modo caratteristico.

Per oggetti euclidei ordinari, la dimensione box-counting restituisce il risultato intuitivo:
- Un segmento di lunghezza $L$ richiede $N(\varepsilon) = L/\varepsilon$ scatole: $d = 1$
- Un quadrato di lato $L$ richiede $N(\varepsilon) = L^2/\varepsilon^2$ scatole: $d = 2$
- Un cubo di lato $L$ richiede $N(\varepsilon) = L^3/\varepsilon^3$ scatole: $d = 3$

> [!example] Dimensione dell'Insieme di Cantor
> L'[[Insieme di Cantor|insieme di Cantor]] $K$ è contenuto in $K_n$, composto da $2^n$ intervalli, ciascuno di lunghezza $1/3^n$. Il numero minimo di scatole di lato $\varepsilon = 3^{-n}$ necessarie per ricoprire $K$ è $N(3^{-n}) = 2^n$. Calcolando:
> $$d = \lim_{n \to \infty} \frac{\log 2^n}{\log 3^n} = \frac{\log 2}{\log 3} \approx 0{,}631$$
> La dimensione frattale dell'insieme di Cantor è circa $0{,}631$, un valore intermedio tra 0 (un punto) e 1 (un segmento).

Esiste una relazione tra dimensione box-counting e la proprietà di misura nulla. Un insieme con dimensione frattale $d < 1$ ha necessariamente misura nulla (lunghezza zero in una dimensione). Analogamente, un insieme con $d < 2$ ha area nulla nel piano. Questo collegamento mostra come la dimensione frattale catturi il grado di "porosità" o "frammentazione" di un insieme.

Esistono anche definizioni alternative di dimensione frattale, come la dimensione di correlazione $d_C$, definita come:
$$d_C = \lim_{\varepsilon \to 0} \frac{\log C(\varepsilon)}{\log \varepsilon}$$
dove $C(\varepsilon)$ è la funzione di correlazione che conta il numero di coppie di punti dell'insieme a distanza inferiore a $\varepsilon$. Questa definizione è spesso più semplice da calcolare numericamente e fornisce valori simili alla dimensione box-counting.

> [!info] Dimensione frattale degli attrattori
> Gli [[Attrattori|attrattori strani]] dei sistemi caotici hanno dimensione frattale non intera. Per l'[[Attrattore Strano|attrattore di Henon]] la dimensione è circa $1{,}261$, per l'[[Attrattore Strano|attrattore di Lorenz]] circa $2{,}06$. Questi valori riflettono la struttura "sottile" ma complessa degli attrattori, più di una superficie ma meno di un volume.

> [!info] Approfondimento
> Il concetto di dimensione frattale trae origine dal lavoro del matematico tedesco Felix Hausdorff (1868-1942), che nel 1918 introdusse la misura di Hausdorff, una generalizzazione della misura di Lebesgue a dimensioni non intere. La dimensione di Hausdorff è considerata la definizione più rigorosa di dimensione frattale, ma il suo calcolo diretto è spesso proibitivo. La dimensione box-counting, sviluppata a partire dagli anni '30 del Novecento, offre un'alternativa computazionalmente più accessibile, anche se occasionalmente fornisce risultati diversi dalla dimensione di Hausdorff.
>
> Il metodo box-counting è ampiamente utilizzato in pratica: si copre l'oggetto con una griglia di celle di lato $\varepsilon$, si conta il numero $N(\varepsilon)$ di celle occupate, e si ripete per valori decrescenti di $\varepsilon$. Il grafico di $\log N(\varepsilon)$ in funzione di $\log(1/\varepsilon)$ produce una retta di pendenza $d$. Per un oggetto autosimile formato da $a$ copie in scala di un fattore $k$, la dimensione di autosimilarità è $d = \log a / \log k$: questa coincide con la dimensione di Hausdorff quando il sistema soddisfa la condizione di apertura. Il valore di dimensione, anche per insiemi regolari, deve essere interpretato con cautela, poiché la box-counting è sensibile alla densità dei punti di accumulazione.

## Esempi

| Oggetto | Dimensione |
|---------|-----------|
| Punto | $d = 0$ |
| Segmento | $d = 1$ |
| [[Insieme di Cantor]] | $d = \log 2 / \log 3 \approx 0{,}631$ |
| Linea frattale (costa) | $1 < d < 2$ |
| Superficie frattale | $2 < d < 3$ |
| [[Attrattori\|Attrattore di Henon]] | $d \approx 1{,}261$ |

## Immagini

![[attachments/lezione-04/slide_10_img_003.png|400]]
![[attachments/lezione-04/slide_10_img_004.png|400]]
![[attachments/lezione-04/slide_12_img_005.png|400]]
![[attachments/lezione-04/slide_12_img_006.png|400]]
![[attachments/lezione-04/slide_13_img_007.png|400]]
![[attachments/lezione-04/slide_14_img_008.png|400]]
![[attachments/lezione-04/slide_14_img_009.png|400]]
![[attachments/lezione-04/slide_14_img_010.png|400]]

## Collegamenti

- [[Frattali]]
- [[Box-Counting]]
- [[Insieme di Cantor]]
- [[Mappa di Henon]]
- [[Self-Similarità]]
- [[Attrattori]]
- [[Attrattore Strano]]

## Riferimenti
- Hausdorff, F. (1918). *Dimension und äußeres Maß*, Mathematische Annalen, 79, 157-179.
- Mandelbrot, B. (1982). *The Fractal Geometry of Nature*, W.H. Freeman, New York.
- Falconer, K. (2003). *Fractal Geometry: Mathematical Foundations and Applications*, Wiley.
- Cattafi, M. (2024). *Nozioni di Dimensione Frattale*, tesi di laurea, Università di Pisa.
