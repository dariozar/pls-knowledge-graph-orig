---
title: "Entropia"
tags:
  - entropia
  - caos
  - informazione
aliases:
  - "Entropia di Kolmogorov-Sinai"
  - "Entropia KS"
source: "Lezione 03 - PLS FIS-STAT-SIST-COMPL"
---

# Entropia

> [!definition] Definizione
> Nel contesto dei sistemi caotici, l'**entropia di Kolmogorov-Sinai** (entropia KS) è una misura della quantità di informazione necessaria per descrivere lo stato futuro del sistema, legata alla geometria dello spazio delle fasi e al suo partizionamento in celle a cui associare una distribuzione di probabilità.

L'entropia e gli [[Esponenti di Lyapunov|esponenti di Lyapunov]] sono due prospettive complementari sulla complessità del caos. Gli esponenti di Lyapunov riguardano l'evoluzione probabilistica del sistema caotico, ovvero la crescita della distanza tra traiettorie vicine. L'entropia, invece, riguarda la geometria dello spazio delle fasi e la quantità di informazione persa nel corso dell'evoluzione del sistema.

> [!info] Teorema di Pesin
> Il **teorema di Pesin** stabilisce il legame formale tra le due quantità: l'entropia di Kolmogorov-Sinai è uguale alla somma di tutti gli [[Esponenti di Lyapunov|esponenti di Lyapunov]] positivi del sistema:
> $$h_{KS} = \sum_{\lambda_i > 0} \lambda_i$$
> Questo risultato è profondo perché connette la dinamica (crescita esponenziale delle perturbazioni) con la teoria dell'informazione (quantità di informazione generata dal sistema).

Un sistema con entropia KS nulla è periodico o quasi-periodico: la sua evoluzione è completamente prevedibile. Un sistema con entropia KS positiva genera continuamente informazione nuova, rendendo la [[Previsione|previsione]] a lungo termine impossibile. Più alto è il valore dell'entropia, più rapidamente il sistema diventa imprevedibile, come descritto dall'[[Effetto Farfalla|effetto farfalla]].

> [!info] Approfondimento
> L'entropia di Kolmogorov-Sinai fu introdotta dal matematico russo Andrej Nikolaevič Kolmogorov nel 1958 come invariante metrica dei sistemi dinamici transitivi, e fu poi sviluppata da Jakov Grigor'evič Sinai alla fine degli anni '50, che ne dimostrò la non trivialità. Per questo contributo, Sinai ricevette il premio Abel nel 2014. Intuitivamente, l'entropia KS misura la "caoticità" di un sistema dinamico: è nulla per sistemi ordinati come le rotazioni del cerchio, e positiva per sistemi caotici.
>
> Formalmente, data una partizione $\alpha$ dello spazio delle fasi, l'entropia del sistema rispetto a $\alpha$ è definita come $h(T, \alpha) = \lim_{n \to \infty} \frac{1}{n} H\left(\bigvee_{k=0}^{n-1} T^{-k} \alpha\right)$, dove $H$ è l'entropia di Shannon. L'entropia KS è il supremo di $h(T, \alpha)$ su tutte le partizioni finite. Un risultato fondamentale è il teorema di Sinai, che afferma che se $\alpha$ è una partizione generatrice, allora $h_{KS} = h(T, \alpha)$, permettendo il calcolo effettivo dell'entropia. L'entropia permutazione, introdotta da Bandt e Pompe (2002), è un'approssimazione numerica dell'entropia KS basata sull'ordinamento dei valori di una serie temporale, risultando uguale all'entropia KS per mappe unidimensionali.

## Immagini
![[attachments/lezione-03/slide_15_img_007.png|400]]

## Collegamenti
- [[Esponenti di Lyapunov]]
- [[Caos Deterministico]]
- [[Previsione]]
- [[Nonlinearità]]
- [[Attrattori]]

## Riferimenti
- Kolmogorov, A.N. (1958). *A new metric invariant of transitive dynamical systems and automorphisms in Lebesgue spaces*, Doklady Akademii Nauk SSSR, 119(5), 861-864.
- Sinai, Ya.G. (1959). *On the notion of entropy of a dynamical system*, Doklady Akademii Nauk SSSR, 124(4), 768-771.
- Pesin, Ya.B. (1977). *Characteristic Lyapunov Exponents and Smooth Ergodic Theory*, Russian Mathematical Surveys, 32(4), 55-114.
- Bandt, C. e Pompe, B. (2002). *Permutation Entropy: A Natural Complexity Measure for Time Series*, Physical Review Letters, 88(17), 174102.
- Vulpiani, A. voce *Entropia di Kolmogorov-Sinai*, Enciclopedia della Scienza e della Tecnica (2008), Treccani.
