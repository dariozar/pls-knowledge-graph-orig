---
title: "Modello Watts-Strogatz"
tags:
  - watts-strogatz
  - small-world
aliases:
  - "Watts-Strogatz Model"
  - "Small-World Model"
source: "Lezione 07 - PLS FIS-STAT-SIST-COMPL"
---

# Modello Watts-Strogatz

> [!definition] Definizione
> Il **modello Watts-Strogatz** genera reti **small-world** partendo da un reticolo regolare con connessioni locali e introducendo un **ricablaggio casuale** (*random rewiring*) di una frazione $p$ degli spigoli.

Il modello produce reti che combinano due proprietà apparentemente in contrasto:
- Alto [[Coefficiente di Clustering|coefficiente di clustering]] (alta compattezza locale)
- Bassa lunghezza media dei cammini (piccolo [[Diametro di una Rete|diametro]])

> [!info] Meccanismo del modello
> 1. Si parte da un reticolo regolare ad anello dove ogni nodo è connesso ai $k$ vicini più prossimi
> 2. Ogni spigolo viene riconnesso casualmente con probabilità $p$
> 3. Per $p = 0$: reticolo regolare (alto clustering, alto diametro)
> 4. Per $p = 1$: grafo casuale (basso clustering, basso diametro)
> 5. Per valori intermedi di $p$: rete small-world (alto clustering, basso diametro)

## Weak Ties

Le connessioni "riconnesse" casualmente fungono da **weak ties** (*legami deboli*): collegano gruppi localmente connessi tra loro, permettendo di raggiungere nodi lontani in pochi passaggi. Queste connessioni a lungo raggio sono fondamentali per la proprietà small-world.

> [!example] Esempio intuitivo
> Nelle reti sociali, le weak ties sono le conoscenze occasionali che ci collegano a gruppi sociali diversi dai nostri. Sebbene questi legami siano meno intensi delle amicizie strette, sono cruciali per la diffusione di informazioni e epidemie attraverso la rete.

## Immagini
![[attachments/lezione-07/slide_46_img_062.png|400]]

## Collegamenti
- [[Reti Complesse]]
- [[Modello Erdős-Rényi]]
- [[Modello Barabási-Albert]]
- [[Coefficiente di Clustering]]
- [[Diametro di una Rete]]
- [[Modello SIR]]

> [!info] Approfondimento
> Duncan Watts e Steven Strogatz proposero il loro modello nel 1998 su *Nature* nel celebre articolo "Collective dynamics of 'small-world' networks", uno dei contributi più citati nella storia della scienza delle reti. Il modello spiega il paradosso dei "sei gradi di separazione" (concetto reso popolare da Stanley Milgram negli anni '60): come è possibile che in una rete con milioni di nodi, ciascun individuo sia raggiungibile in pochi passaggi? La risposta sta nella presenza di pochi collegamenti a lungo raggio ("weak ties") che collegano regioni localmente dense della rete.
>
> Il concetto di weak ties fu teorizzato sociologicamente da Mark Granovetter nel 1973, ma Watts e Strogatz ne diedero una base formale mostrando che anche una piccolissima frazione di ricablaggi casuali ($p \ll 1$) è sufficiente per ridurre drasticamente il diametro della rete mantenendo alto il coefficiente di clustering. Questa proprietà ha profonde implicazioni: nella diffusione di epidemie, le weak ties accelerano enormemente la propagazione del contagio; nella diffusione dell'informazione, le connessioni casuali tra gruppi sociali facilitano la trasmissione innovativa. Il modello WS non genera reti scale-free (non produce hub), ma cattura perfettamente la coesistenza di compattezza locale e efficienza globale.

## Riferimenti

- Watts, D. J., & Strogatz, S. H. (1998). *Collective dynamics of 'small-world' networks*. Nature, 393(6684), 440-442.
- Milgram, S. (1967). *The small world problem*. Psychology Today, 1(1), 60-67.
- Granovetter, M. S. (1973). *The strength of weak ties*. American Journal of Sociology, 78(6), 1360-1380.
- Watts, D. J. (1999). *Small Worlds: The Dynamics of Networks between Order and Randomness*. Princeton University Press.
