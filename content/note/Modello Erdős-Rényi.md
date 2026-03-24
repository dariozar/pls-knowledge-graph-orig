---
title: "Modello Erdős-Rényi"
tags:
  - erdos-renyi
  - reti-random
aliases:
  - "Erdős-Rényi Model"
  - "ER Model"
  - "Random Graph"
source: "Lezione 07 - PLS FIS-STAT-SIST-COMPL"
---

# Modello Erdős-Rényi

> [!definition] Definizione
> Il **modello Erdős-Rényi** (ER) è un modello di [[Reti Complesse|rete]] casuale in cui ogni coppia di $n$ nodi viene collegata con probabilità $p$, indipendentemente dalle altre coppie.

Questo è il modello più semplice di rete casuale, spesso usato come punto di riferimento (*baseline*) per confrontare le proprietà di reti reali.

> [!info] Proprietà del modello ER
> - Il grado medio è $\langle d \rangle = z = p(n-1)$
> - La **distribuzione dei gradi** segue una **distribuzione di Poisson** per $n$ grande e $z$ costante
> - La coda della distribuzione dei gradi decade rapidamente
> - Non esistono nodi con grado significativamente più alto della media

## Distribuzione dei Gradi

La distribuzione dei gradi di Poisson nel modello ER implica che quasi tutti i nodi hanno un grado vicino al valore medio. Non si osservano hub (nodi con grado molto elevato) come nelle reti reali.

> [!example] Esempio
> Per $p = 1/6$ e $n = 10$, il grado medio è $\langle d \rangle = 1/6 \times 9 = 1.5$. La rete risultante ha una struttura molto diversa dalle reti biologiche o sociali reali, dove si osservano distribuzioni dei gradi molto più eterogenee.

## Limiti del Modello

Il modello Erdős-Rényi è importante dal punto di vista teorico ma presenta limiti significativi nella rappresentazione di reti reali:
- Non genera hub
- Il coefficiente di clustering è basso (pari a $p$)
- Non cattura la eterogeneità delle reti reali

Per superare questi limiti sono stati sviluppati il [[Modello Barabási-Albert]] e il [[Modello Watts-Strogatz]].

## Immagini
![[attachments/lezione-07/slide_44_img_057.png|400]]
![[attachments/lezione-07/slide_44_img_058.png|400]]
![[attachments/lezione-07/slide_44_img_059.png|400]]

## Collegamenti
- [[Reti Complesse]]
- [[Modello Barabási-Albert]]
- [[Modello Watts-Strogatz]]
- [[Degree]]
- [[Coefficiente di Clustering]]
- [[Immunizzazione nelle Reti]]

> [!info] Approfondimento
> Il modello di grafo casuale fu proposto indipendentemente da Paul Erdős e Alfréd Rényi nel 1959 su *Publicationes Mathematicae*, sebbene una formulazione equivalente fosse già stata introdotta da Edgar Gilbert nel 1959. Paul Erdős (1913-1996), matematico ungherese tra i più prolifici della storia, pubblicò circa 1.500 articoli con oltre 500 collaboratori; Alfréd Rényi (1921-1970), anch'egli ungherese, contribuì in modo fondamentale alla teoria dell'informazione e alla combinatoria.
>
> Il modello ER presenta una transizione di fase sorprendente: quando il grado medio $z = p(n-1)$ supera 1, appare una componente connessa gigante che contiene una frazione macroscopica dei nodi. La distribuzione dei gradi segue una Poisson, il che significa che tutti i nodi hanno circa lo stesso numero di connessioni — un'assunzione in netto contrasto con le reti reali, dove si osservano hub con gradi enormemente superiori alla media. Nonostante i suoi limiti descrittivi, il modello ER resta fondamentale come *null model* di riferimento e come base per la teoria della percolazione su reti.

## Riferimenti

- Erdős, P., & Rényi, A. (1959). *On random graphs*. Publicationes Mathematicae, 6, 290-297.
- Erdős, P., & Rényi, A. (1960). *On the evolution of random graphs*. Publications of the Mathematical Institute of the Hungarian Academy of Sciences, 5, 17-61.
- Gilbert, E. N. (1959). *Random graphs*. Annals of Mathematical Statistics, 30(4), 1141-1144.
- Bollobás, B. (2001). *Random Graphs* (2nd ed.). Cambridge University Press.
