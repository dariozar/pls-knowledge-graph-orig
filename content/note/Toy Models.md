---
title: "Toy Models"
tags:
  - toy-models
  - modellizzazione
aliases:
  - "Modelli Giocattolo"
  - "Modelli Semplificati"
source: "Lezione 05 - PLS FIS-STAT-SIST-COMPL"
---

# Toy Models

> [!definition] Definizione
> I toy models (modelli giocattolo) in fisica sono modelli estremamente semplici e altamente idealizzati che cercano di catturare il comportamento empiricamente osservato di un sistema reale, considerando solo un piccolo sottoinsieme delle molte caratteristiche che contribuiscono a determinarne la dinamica.

I toy models si caratterizzano per avere pochi parametri regolabili che possono essere opportunamente sintonizzati per studiare la dinamica del sistema. Questi modelli sono particolarmente apprezzati quando i parametri sono associati a specifiche caratteristiche dei sistemi considerati, responsabili a loro volta di aspetti particolari della dinamica del sistema. L'[[Modello di Ising]] e il [[Modello di Schelling]] sono due esempi celebri di toy model: il primo riduce il magnetismo a un reticolo di spin con interazioni locali, il secondo riduce la segregazione urbana a un insieme di agenti su una griglia con preferenze di vicinato.

La possibilità di associare aspetti specifici della dinamica del sistema a caratteristiche precisamente identificate del sistema reale consente di eseguire simulazioni di scenario associate a esperimenti virtuali "what-if": si possono condurre controllati esperimenti in cui, modificando uno dei parametri regolabili del modello, è possibile tracciare quale sia il ruolo delle caratteristiche associate a quel parametro sulla dinamica del sistema. Questa capacità rende i toy models strumenti fondamentali per la comprensione dei [[Sistemi Complessi|sistemi complessi]], dove l'analisi puramente analitica è spesso impossibile.

> [!info] Potere della semplificazione
> Paradossalmente, la forza dei toy models risiede proprio nella loro estrema semplificazione: eliminando dettagli superflui, questi modelli permettono di isolare i meccanismi essenziali responsabili dei fenomeni osservati. Come nel caso del modello di Ising, un sistema con pochi parametri può catturare la fisica fondamentale delle [[Transizioni di Fase|transizioni di fase]].

## Esempi

> [!example] Modello di Ising
> Il [[Modello di Ising]] è un toy model che riduce il fenomeno del magnetismo a un reticolo di N spin ±1 con interazioni tra primi vicini. Con un unico parametro (la temperatura T), il modello è in grado di riprodurre la transizione ordine-disordine osservata nei materiali ferromagnetici.

> [!example] Modello di Schelling
> Il [[Modello di Schelling]] è un toy model sociologico che dimostra come preferenze individuali moderate riguardo al vicinato possano generare segregazione urbana macroscopica. Poche regole microscopiche producono un fenomeno emergente complesso.

## Collegamenti

- [[Modello di Ising]]
- [[Modello di Schelling]]
- [[Sistemi Complessi]]
- [[Fenomeni Emergenti]]
- [[Transizioni di Fase]]

> [!info] Approfondimento
> Il concetto di toy model è centrale nella filosofia della scienza contemporanea. Come osservato da Alexander Reutlinger e colleghi (2018), i toy models si collocano in una posizione epistemologica peculiare: non mirano alla rappresentazione accurata di un sistema specifico, ma alla comprensione di meccanismi universali. Il [[Modello di Ising]] ne è l'esempio paradigmatico: inizialmente concepito come modello approssimato del ferromagnetismo, fu successivamente riconosciuto come un modello giocattolo dopo la scoperta dell'interazione di scambio (1928), ma la sua validità come strumento concettuale fu confermata dalla soluzione esatta di Onsager (1944).
>
> La forza dei toy models risiede nel bilanciamento tra semplicità e potenza esplicativa: eliminando i dettagli irrilevanti, questi modelli permettono di isolare i meccanismi essenziali responsabili dei fenomeni osservati. Come scrisse Giorgio Parisi, il modello di Ising è "il filo conduttore più ingannevolmente semplice e profondamente influente della fisica teorica". Altri toy models celebri includono il modello di percolazione (transizioni di fase in mezzi disordinati), il modello di Schelling (segregazione sociale), il modello dei predatori-prey di Lotka-Volterra, e il gioco della vita di Conway (automi cellulari). La versatilità dei toy models li rende strumenti indispensabili per la didattica e la ricerca nei sistemi complessi.

## Riferimenti

- Parisi, G. (2024). *Foreword to Ising model centennial*. In *The Ising Model* (Springer).
- Reutlinger, A., Hangleiter, D., & Hartmann, S. (2018). *Understanding (with) toy models*. The British Journal for the Philosophy of Science, 69(4), 1025-1053.
- Batterman, R. W. (2002). *The Devil in the Details: Asymptotic Reasoning in Explanation, Reduction, and Emergence*. Oxford University Press.
