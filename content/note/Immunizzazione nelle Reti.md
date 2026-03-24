---
title: "Immunizzazione nelle Reti"
tags:
  - immunizzazione
  - epidemiologia
  - reti
aliases:
  - "Immunizzazione"
  - "Network Immunization"
source: "Lezione 07 - PLS FIS-STAT-SIST-COMPL"
---

# Immunizzazione nelle Reti

> [!definition] Definizione
> L'**immunizzazione nelle reti** è il problema di determinare quanti e quali nodi rimuovere da una [[Reti Complesse|rete]] per impedire la diffusione di un'epidemia descritta dal [[Modello SIR|modello SIR]]. La rimozione di un nodo (immunizzazione) è equivalente a rimuovere tutti i suoi collegamenti dalla rete.

Il problema dell'immunizzazione è strettamente legato alla teoria della **percolazione**: si chiede se, rimuovendo una certa frazione di nodi, esista ancora un cammino che connette la maggior parte degli individui del sistema (componente connesso gigante).

> [!info] Connessione con la percolazione
> - In una rete, rimuovere una frazione $\pi$ di nodi è equivalente a una percolazione nodale
> - La domanda chiave: esiste ancora un **componente connesso gigante** dopo la rimozione?
> - Se il componente gigante scompare, l'epidemia non può diffondersi a tutta la popolazione

## Condizione di Molloy-Reed

> [!definition] Condizione per il componente gigante
> La condizione per l'esistenza di un componente connesso gigante in una rete con distribuzione dei gradi $P(d)$ è:
> $$\sum_d d(d-2)P(d) > 0$$
> Dopo la rimozione di una frazione $\pi$ di nodi, la distribuzione dei gradi diventa $P_\pi(d)$ e la condizione cambia di conseguenza.

## Immunizzazione Casuale vs Mirata

> [!example] Esempio a) Rete regolare
> Per una rete regolare con grado $d_1$: se $d_1 = 2$ (rete unidimensionale), allora $\pi = 0$ (basta rimuovere un singolo nodo per spezzare la rete). Per $d_1 = 3$, il componente gigante esiste se meno della metà della popolazione è immune ($\pi < 1/2$).

> [!example] Esempio b) Rete Erdős-Rényi
> Per una rete [[Modello Erdős-Rényi|Erdős-Rényi]], la soglia di percolazione dipende dal grado medio della rete.

> [!example] Esempio c) Rete scale-free
> Per una rete [[Modello Barabási-Albert|scale-free]], $\langle d^2 \rangle$ diverge, portando al limite $\pi = 1$: in una rete scale-free infinita, tutti i nodi devono essere immunizzati per eliminare il componente gigante. Per reti finite, il numero di nodi da immunizzare è grande ma inferiore al 100%.

## Immagini
![[attachments/lezione-07/slide_60_img_066.png|400]]
![[attachments/lezione-07/slide_67_img_068.png|400]]

## Collegamenti
- [[Reti Complesse]]
- [[Modello SIR]]
- [[Componenti Connesse]]
- [[Modello Erdős-Rényi]]
- [[Modello Barabási-Albert]]
- [[Degree]]

> [!info] Approfondimento
> Il problema dell'immunizzazione nelle reti è emerso come una delle applicazioni più importanti della scienza delle reti complesse. La strategia "immunizzazione random" (vaccinare una frazione casuale della popolazione) è estremamente inefficace nelle reti scale-free: come dimostrato da Pastor-Satorras e Vespignani (2001), in reti con distribuzione dei gradi a legge di potenza il valore asintotico di $\pi$ tende a 1, ovvero servirebbe immunizzare quasi l'intera popolazione per eliminare la componente gigante.
>
> Al contrario, l'"immunizzazione mirata" (*targeted immunization*) — vaccinare sistematicamente i nodi con grado più alto — si è rivelata enormemente più efficace. Cohen, Havlin e ben-Avraham (2003) dimostrarono che nelle reti scale-free è sufficiente immunizzare una piccola frazione degli hub per spezzare la componente connessa. Questa strategia è stata implementata con successo nella lotta a diverse epidemie, dove l'identificazione dei super-spreader (individui con alta connettività) è diventata prioritaria. La connessione con la percolazione fornisce un quadro matematico rigoroso: la rimozione di nodi è equivalente a una percolazione nodale, e la scomparsa della componente gigante coincide con il punto in cui l'epidemia non può più diffondersi globalmente.

## Riferimenti

- Pastor-Satorras, R., & Vespignani, A. (2001). *Epidemic spreading in scale-free networks*. Physical Review Letters, 86(14), 3200-3203.
- Cohen, R., Havlin, S., & ben-Avraham, D. (2003). *Efficient immunization strategies for computer networks and populations*. Physical Review Letters, 91(24), 247901.
- Pastor-Satorras, R., et al. (2015). *Epidemic processes in complex networks*. Reviews of Modern Physics, 87(3), 925-979.
