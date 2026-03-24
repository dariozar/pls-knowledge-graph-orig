---
title: "Leggi di Potenza"
tags:
  - leggi-di-potenza
  - scaling
aliases:
  - "Power Laws"
  - "Legge di Potenza"
source: "Lezione PLS FIS-STAT-SIST-COMPL"
---

# Leggi di Potenza

> [!definition] Definizione
> Una legge di potenza è una relazione funzionale della forma y = ax^(-α), dove a è una costante e α è l'esponente caratteristico. Le leggi di potenza sono strettamente legate all'[[Invarianza di Scala]]: la forma funzionale non cambia se si scalano le variabili.

Le leggi di potenza sono onnipresenti nei [[Sistemi Complessi]] e rappresentano una delle manifestazioni più tipiche dell'[[Invarianza di Scala]]. A differenza delle distribuzioni esponenziali o gaussiane, le leggi di potenza non hanno una scala caratteristica: la probabilità di eventi molto grandi o molto piccoli non è trascurabile. Questo significa che non esiste una scala tipica di fluttuazioni nel sistema.

La connessione tra leggi di potenza e invarianza di scala è profonda: se una grandezza segue una legge di potenza, allora il sistema è invariante sotto trasformazioni di scala. In altre parole, ingrandendo o rimpicciolendo il sistema, le proprietà rimangono le stesse.

## La Legge di Zipf

La legge di Zipf è un esempio celebre di legge di potenza, osservata per la prima volta nella linguistica. Il rango di un elemento in una lista ordinata (dal maggiore al minore) e la sua occorrenza seguono una relazione di potenza. La legge fu formulata da G. K. Zipf nel 1949 nel libro "Human Behavior and the Principle of Least Effort".

> [!example] Applicazioni della Legge di Zipf
> La legge di Zipf si osserva in molti contesti: frequenza degli accessi alle pagine internet, frequenza delle parole nei testi, note negli spartiti musicali, dimensione degli abitati e delle città, distribuzione dei redditi, distribuzione delle imprese, forza dei terremoti, trascritti di singola cellula.

Anche nel campo della genomica la legge di Zipf si applica: analizzando sequenze genomiche con parole di n lettere (tipicamente n=6), le sequenze non codificanti di mammiferi mostrano una distribuzione Zipfiana, suggerendo strutture nascoste oltre il modello bernoulliano di DNA casuale. Questo è un esempio di [[Fenomeni Emergenti]]: la struttura emerge dalle interazioni tra le componenti del genoma.

## Immagini

![[attachments/lezione-02/slide_22_img_018.png|400]]
![[attachments/lezione-02/slide_24_img_021.png|400]]
![[attachments/lezione-02/slide_26_img_022.png|400]]

## Collegamenti

- [[Invarianza di Scala]]
- [[Sistemi Complessi]]
- [[Fenomeni Emergenti]]
- [[Istogrammi]]

> [!info] Approfondimento
> Le distribuzioni a legge di potenza si distinguono dalle distribuzioni gaussiane o esponenziali per la presenza di "code pesanti" (heavy tails): la probabilità di eventi estremamente grandi non è trascurabile. Questa proprietà ha conseguenze profonde: mentre una distribuzione gaussiana ha media e varianza ben definite, una legge di potenza p(x) = Cx^(-α) ha media finita solo se α > 2 e varianza finita solo se α > 3. La maggior parte delle leggi di potenza osservate in natura ha esponenti compresi tra 2 e 3, il che implica una distribuzione con media finita ma varianza infinita — un mondo radicalmente diverso da quello descritto dal teorema del limite centrale.
>
> La legge di Zipf e la legge di Pareto sono due manifestazioni della stessa famiglia matematica. Vilfredo Pareto scoprì alla fine del XIX secolo che la distribuzione del reddito seguiva una legge di potenza, con la famosa regola 80-20 (il 20% della popolazione detiene l'80% della ricchezza). George Kingsley Zipf osservò nel 1949 che la frequenza delle parole in un testo segue una relazione di potenza tra rango e occorrenza. Distinguere una vera legge di potenza da altre distribuzioni a coda pesanta (come la log-normale) è un problema statistico non banale, trattato nel lavoro classico di Clauset, Shalizi e Newman (2009).

## Riferimenti

- Newman, M. E. J. (2005). "Power laws, Pareto distributions and Zipf's law". *Contemporary Physics*, 46(5), 323-351.
- Clauset, A., Shalizi, C. R., & Newman, M. E. J. (2009). "Power-Law Distributions in Empirical Data". *SIAM Review*, 51(4), 661-703.
- Zipf, G. K. (1949). *Human Behavior and the Principle of Least Effort*. Addison-Wesley.
