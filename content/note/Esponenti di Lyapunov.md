---
title: "Esponenti di Lyapunov"
tags:
  - esponenti-di-lyapunov
  - caos
aliases:
  - "Esponente di Lyapunov"
source: "Lezione 03 - PLS FIS-STAT-SIST-COMPL"
---

# Esponenti di Lyapunov

> [!definition] Definizione
> Gli **esponenti di Lyapunov** sono quantità che misurano il tasso medio di separazione esponenziale di traiettorie infinitesimamente vicine nello spazio delle fasi di un sistema dinamico. Un esponente di Lyapunov positivo è la firma caratteristica del [[Caos Deterministico|caos deterministico]].

Formalmente, dati due stati iniziali vicini $x(0)$ e $x'(0)$, la distanza tra le rispettive traiettorie evolve nel tempo come:

$$|x(t) - x'(t)| \approx |x(0) - x'(0)| \cdot e^{\lambda t}$$

dove $\lambda$ è l'esponente di Lyapunov. Se $\lambda > 0$, le traiettorie divergono esponenzialmente, indicando la presenza di caos. Se $\lambda < 0$, le traiettorie convergono, indicando stabilità. Il valore massimo degli esponenti di Lyapunov corrisponde alla massima dilatazione dello spazio delle fasi ed è quello più rilevante per la caratterizzazione del caos.

Gli esponenti di Lyapunov quantificano l'[[Effetto Farfalla|effetto farfalla]]: l'impossibilità di effettuare [[Previsione|previsioni]] a lungo termine è direttamente legata alla crescita esponenziale dell'errore misurata da $\lambda$. La [[Nonlinearità|nonlinearità]] delle equazioni del moto è il meccanismo che produce questa crescita.

> [!info] Teorema di Pesin
> Il **teorema di Pesin** stabilisce una connessione fondamentale tra esponenti di Lyapunov ed [[Entropia|entropia]]: l'entropia di Kolmogorov-Sinai di un sistema caotico è data dalla somma di tutti gli esponenti di Lyapunov positivi. Questo legame unisce la prospettiva probabilistica (evoluzione delle traiettorie) con quella geometrica (struttura dello spazio delle fasi).

> [!info] Approfondimento
> Gli esponenti di Lyapunov prendono il nome dal matematico russo Aleksandr Michajlovič Ljapunov (1857-1918), che sviluppò la teoria della stabilità dei sistemi dinamici alla fine dell'Ottocento. Il concetto fu poi esteso e formalizzato nel contesto della teoria del caos da vari autori tra gli anni '60 e '80 del Novecento. Per un sistema discreto unidimensionale, l'esponente di Lyapunov si calcola come media dei logaritmi delle derivate della mappa lungo l'orbita: $\lambda(x_0) = \lim_{n \to \infty} \frac{1}{n} \sum_{k=0}^{n-1} \log |T'(x_k)|$.
>
> In sistemi multidimensionali, esistono $m$ esponenti di Lyapunov per un sistema di dimensione $m$, ordinati in senso decrescente: $\lambda_1 \geq \lambda_2 \geq \ldots \geq \lambda_m$. La direzione associata al primo esponente (il massimo) determina se le traiettorie vicine si allontanano ($\lambda_1 > 0$) o si avvicinano ($\lambda_1 < 0$) in media. Per sistemi dissipativi con attrattori, la somma di tutti gli esponenti è negativa (il volume si contrae), ma la presenza di almeno un esponente positivo indica caos. Il metodo numerico più noto per il calcolo è quello di Wolf et al. (1985), che traccia l'evoluzione di orbite vicine e calcola la divergenza media.

## Esempi

> [!example] Mappa logistica
> Per la mappa logistica con $r = 4$, l'esponente di Lyapunov è $\lambda = \ln 2$, confermando che il sistema è caotico. Questo significa che l'errore sulla previsione raddoppia ad ogni iterazione.

## Immagini
![[attachments/lezione-03/slide_12_img_004.png|400]]

![[attachments/lezione-03/slide_15_img_007.png|400]]

## Collegamenti
- [[Caos Deterministico]]
- [[Entropia]]
- [[Nonlinearità]]
- [[Effetto Farfalla]]
- [[Previsione]]
- [[Biforcazioni]]

## Riferimenti
- Ljapunov, A.M. (1892). *Obshchaya zadacha ob ustoychivosti dvizheniya* (Il problema generale della stabilità del moto).
- Wolf, A. et al. (1985). *Determining Lyapunov Exponents from a Time Series*, Physica D, 16, 285-317.
- Pesin, Ya.B. (1977). *Characteristic Lyapunov Exponents and Smooth Ergodic Theory*, Russian Mathematical Surveys, 32(4), 55-114.
- Vulpiani, A. voce *Esponenti di Lyapunov*, Enciclopedia della Scienza e della Tecnica (2008), Treccani.
