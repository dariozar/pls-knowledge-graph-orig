---
title: "Modello di Ising"
tags:
  - modello-di-ising
  - transizioni-di-fase
  - magnetismo
aliases:
  - "Ising Model"
  - "Modello Ising"
source: "Lezione 05 - PLS FIS-STAT-SIST-COMPL"
---

# Modello di Ising

> [!definition] Definizione
> Il modello di Ising è un modello fisico utilizzato per studiare i fenomeni di magnetismo nei materiali. Si considera un reticolo di N spin, ciascuno capace di assumere due valori: +1 ("su") o -1 ("giù"). L'energia totale del sistema è data da H = −Σ J_ij s_i s_j, dove la somma scorre sulle coppie di spin primi vicini e J_ij rappresenta la costante di accoppiamento.

Il modello di Ising è un esempio paradigmatico di [[Transizioni di Fase|transizione ordine-disordine]]. Gli spin interagiscono con i loro vicini: tendono ad allinearsi per abbassare l'energia del sistema. Le proprietà macroscopiche del materiale, come la magnetizzazione, emergono dalle interazioni microscopiche tra gli atomi. Ogni spin è energeticamente spinto ad allinearsi con i propri primi vicini, e il sistema può trovarsi in due stati ordinati possibili: tutti gli spin positivi o tutti negativi.

La temperatura gioca un ruolo cruciale nel determinare il comportamento del sistema. A basse temperature, la tendenza all'ordine vince: gli spin restano allineati e il materiale risulta magnetizzato. A temperature elevate, l'agitazione termica inietta fluttuazioni che distruggono l'ordine, portando il sistema in uno stato disordinato. La temperatura critica T_c segna il punto di transizione: sotto T_c si stabilisce un ordine a lungo raggio nel sistema, mentre sopra T_c il sistema rimane macroscopicamente disordinato. È importante sottolineare che sopra T_c non si stabilisce alcun ordine a raggio infinito, ma su scale spaziali ridotte gli spin risultano correlati, formando domini di spin +1 e −1 di dimensione finita. Sotto T_c invece queste regioni ordinate si estendono all'infinito, pur presentando alcune fluttuazioni disordinate su piccola scala.

> [!info] Simulazione Monte Carlo
> Ogni mossa elementare, ovvero ogni singolo ribaltamento di uno spin, viene accettata con probabilità exp(−ΔE/k_B T), dove ΔE è la variazione di energia e T è la temperatura. Questa metodologia Monte Carlo permette di simulare la dinamica del sistema e osservare la transizione ordine-disordine.

## Esempi

> [!example] Magnetizzazione spontanea
> In un sistema di Ising simulato, si osserva che a temperature inferiori a T_c la magnetizzazione spontanea M ≠ 0: il sistema sceglie una delle due direzioni di magnetizzazione. Alla temperatura critica, il calore specifico C_v diverge, caratterizzando una transizione di fase del secondo ordine.

> [!example] Ordine e disordine
> A basse temperature gli spin sono allineati (magnetizzazione positiva), mentre a temperature elevate gli spin sono orientati casualmente (magnetizzazione nulla). La transizione tra i due regimi è un fenomeno collettivo emergente dalle interazioni locali.

## Immagini

![[attachments/lezione-05/slide_03_img_002.gif|400]]
![[attachments/lezione-05/slide_03_img_003.png|400]]
![[attachments/lezione-05/slide_03_img_004.png|400]]
![[attachments/lezione-05/slide_03_img_005.png|400]]
![[attachments/lezione-05/slide_04_img_006.png|400]]
![[attachments/lezione-05/slide_06_img_007.png|400]]
![[attachments/lezione-05/slide_07_img_008.png|400]]
![[attachments/lezione-05/slide_07_img_009.png|400]]
![[attachments/lezione-05/slide_07_img_010.png|400]]
![[attachments/lezione-05/slide_08_img_011.png|400]]
![[attachments/pnls-ising/slide_03_img_000.png|400]]
![[attachments/pnls-ising/slide_04_img_001.png|400]]
![[attachments/pnls-ising/slide_04_img_002.png|400]]
![[attachments/pnls-ising/slide_05_img_003.png|400]]
![[attachments/pnls-ising/slide_05_img_004.png|400]]
![[attachments/pnls-ising/slide_06_img_005.png|400]]
![[attachments/pnls-ising/slide_06_img_006.gif|400]]
![[attachments/pnls-ising/slide_06_img_007.gif|400]]
![[attachments/pnls-ising/slide_07_img_008.png|400]]
![[attachments/pnls-ising/slide_07_img_009.png|400]]

## Collegamenti

- [[Transizioni di Fase]]
- [[Ordine e Disordine]]
- [[Sistemi Complessi]]
- [[Toy Models]]

> [!info] Approfondimento
> Il modello fu concepito nel 1920 da Wilhelm Lenz e assegnato come problema di tesi al suo studente Ernst Ising, che nel 1924 ne pubblicò la soluzione completa nel caso monodimensionale, dimostrando l'assenza di transizioni di fase a temperatura non nulla. Ising, nato a Colonia nel 1900 e scomparso nel 1998 a Peoria (Illinois), abbandonò la ricerca fisica dopo la sua tesi, convinto che il modello fosse inadeguato per descrivere il ferromagnetismo. Solo nel 1944 Lars Onsager dimostrò che il modello bidimensionale presenta una transizione di fase esatta, un risultato che segnò una pietra miliare nella meccanica statistica. Il nome "modello di Ising" fu coniato formalmente nel 1936 da Rudolf Peierls nel suo studio pionieristico sui contorni di spin.
>
> Oltre al magnetismo, il modello di Ising ha trovato applicazioni sorprendenti in ambiti interdiscipllinari: dalla formazione di leghe metalliche alla condensazione di Bose-Einstein, dalle reti neurali artificiali (il modello di Hopfield del 1982 è una diretta derivazione) ai sistemi sociali e all'evoluzione dell'opinione pubblica. Nel 2024, in occasione del centenario della soluzione unidimensionale, sono stati pubblicati numerosi studi celebrativi sulla versatilità del modello, confermandone il ruolo di paradigma fondamentale della fisica statistica. Il premio Nobel 2024 per la fisica, assegnato a John Hopfield, è direttamente legato alle reti neurali derivate dal modello di Ising.

## Riferimenti

- Ising, E. (1925). *Beitrag zur Theorie des Ferromagnetismus*. Zeitschrift für Physik, 31, 253-258.
- Onsager, L. (1944). *Crystal statistics. I. A two-dimensional model with an order-disorder transition*. Physical Review, 65(3-4), 117-149.
- Brush, S. G. (1967). *History of the Lenz-Ising model*. Reviews of Modern Physics, 39(4), 883-893.
- Budrikis, Z. (2024). *100 years of the Ising model*. Nature Reviews Physics, 6, 530.
- Parisi, G. (1988). *Statistical Field Theory*. Addison-Wesley.
