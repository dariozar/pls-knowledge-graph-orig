---
title: "Modello SIR"
tags:
  - modello-sir
  - epidemiologia
  - diffusione
aliases:
  - "SIR Model"
  - "Susceptible-Infected-Recovered"
source: "Lezione 07 - PLS FIS-STAT-SIST-COMPL"
---

# Modello SIR

> [!definition] Definizione
> Il **modello SIR** è un modello epidemiologico compartimentale che descrive la diffusione di una malattia attraverso tre compartimenti: **S**usceptible (suscettibili), **I**nfected (infetti) e **R**ecovered (guariti/rimossi).

Il modello SIR rappresenta un'evoluzione del modello SI, aggiungendo il compartimento R che include sia gli individui guariti dalla malattia sia quelli deceduti. In entrambi i casi, questi individui non possono più far parte dei comparti S e I.

> [!info] Equazioni del modello
> Assumendo che la popolazione totale $N(t) = N_0$ rimanga costante e definendo $s$, $i$, $r$ come le frazioni della popolazione suscettibile, infetta e rimossa:
> $$\frac{ds}{dt} = -\beta s i$$
> $$\frac{di}{dt} = \beta s i - \gamma i$$
> $$\frac{dr}{dt} = \gamma i$$
> dove $\beta$ è il numero medio di contatti per unità di tempo e $\gamma$ è il tasso di guarigione (inverso del tempo medio di infezione).

## Numero di Riproduzione di Base

> [!definition] Basic Reproduction Number
> Il numero di riproduzione di base $R_0 = \beta / \gamma$ determina se un'epidemia si sviluppa o meno. Se $R_0 > 1$, l'epidemia si diffonde; se $R_0 < 1$, l'epidemia si estingue.

## Evoluzione Temporale

L'evoluzione tipica del modello SIR mostra un picco di infetti seguito da un declino. Il valore asintotico di $r$ può essere ottenuto ponendo $dr/dt = 0$.

## Modello SIR su Rete

> [!info] Versione network
> Il modello SIR classico assume un approccio *fully-mixing*: ogni individuo interagisce potenzialmente con tutti gli altri con la stessa probabilità. Tuttavia, nella realtà le persone interagiscono attraverso [[Reti Complesse|reti di contatto]]: reti sociali in cui ogni individuo è connesso solo a una piccola frazione del totale. Queste reti di contatto giocano un ruolo cruciale nella diffusione delle epidemie.

La versione su rete del modello SIR tiene conto della topologia della rete di contatti, rendendo il modello più realistico. La diffusione dell'epidemia dipende dalla struttura della rete, in particolare dalla presenza di un componente connesso gigante.

## Immagini
![[attachments/lezione-07/slide_53_img_064.png|400]]
![[attachments/lezione-07/slide_56_img_065.png|400]]

## Collegamenti
- [[Reti Complesse]]
- [[Immunizzazione nelle Reti]]
- [[Componenti Connesse]]
- [[Modello Watts-Strogatz]]
- [[Modello Barabási-Albert]]

> [!info] Approfondimento
> Il modello SIR fu sviluppato nel 1927 da William Ogilvy Kermack e Anderson Gray McKendrick nel loro articolo pionieristico "A Contribution to the Mathematical Theory of Epidemics", pubblicato su *Proceedings of the Royal Society*. Questo lavoro pose le basi per l'epidemiologia matematica moderna e formulò il "Teorema di soglia": esiste un valore critico della densità dei suscettibili sotto il quale un'epidemia non può propagarsi. Kermack e McKendrick applicarono il modello all'epidemia di peste a Bombay del 1906, ottenendo un adattamento sorprendente ai dati osservati.
>
> Il concetto di numero di riproduzione di base $R_0$ è diventato uno strumento fondamentale nella sanità pubblica. Durante la pandemia di COVID-19, le stime di $R_0$ e delle sue varianti efficaci ($R_t$) sono state cruciali per le decisioni di contenimento. Il modello SIR originale assume un approccio "fully-mixing" (ogni individuo può interagire con tutti gli altri), un'assunzione che la versione su reti complesse corregge tenendo conto della topologia dei contatti reali. Esistono numerose estensioni: il modello SEIR (con compartimento Esposo), il modello SIRS (con immunità temporanea), e i modelli stocastici che catturano la variabilità individuale.

## Riferimenti

- Kermack, W. O., & McKendrick, A. G. (1927). *A contribution to the mathematical theory of epidemics*. Proceedings of the Royal Society A, 115(772), 700-721.
- Anderson, R. M., & May, R. M. (1991). *Infectious Diseases of Humans: Dynamics and Control*. Oxford University Press.
- Pastor-Satorras, R., & Vespignani, A. (2001). *Epidemic spreading in scale-free networks*. Physical Review Letters, 86(14), 3200-3203.
- Hethcote, H. W. (2000). *The mathematics of infectious diseases*. SIAM Review, 42(4), 599-653.
