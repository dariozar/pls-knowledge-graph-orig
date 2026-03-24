---
title: "Ordine e Disordine"
tags:
  - ordine
  - disordine
  - termodinamica
aliases:
  - "Order and Disorder"
source: "Lezione 05 - PLS FIS-STAT-SIST-COMPL"
---

# Ordine e Disordine

> [!definition] Definizione
> Nei sistemi fisici, lo stato ordinato corrisponde a una configurazione in cui le componenti del sistema sono allineate o correlate a lungo raggio, mentre lo stato disordinato si caratterizza per orientazioni casuali e assenza di correlazioni a lunga distanza. La competizione tra tendenze all'ordine e fluttuazioni disordinate determina il comportamento collettivo del sistema.

Nel [[Modello di Ising]], il concetto di ordine e disordine assume una forma particolarmente chiara. Gli spin su un reticolo possono essere tutti allineati nella stessa direzione (stato ordinato, magnetizzazione M ≠ 0) oppure orientati casualmente (stato disordinato, magnetizzazione M = 0). Le interazioni ferromagnetiche tra spin primi vicini favoriscono l'allineamento e quindi l'ordine, mentre le fluttuazioni termiche introducono disordine nel sistema. La magnetizzazione è il parametro d'ordine che distingue le due fasi: quando M ≠ 0 il sistema è ordinato, quando M = 0 il sistema è disordinato.

È importante sottolineare che la distinzione tra ordine e disordine non è mai assoluta a temperatura finita. Sotto la temperatura critica T_c, il sistema presenta ordine a lungo raggio: le regioni ordinate si estendono all'infinito, anche se fluttuazioni disordinate sono presenti su piccola scala. Sopra T_c, non si stabilisce alcun ordine a raggio infinito, ma su scale spaziali ridotte gli spin risultano correlati, formando domini di spin +1 e −1 di dimensione finita.

> [!info] Competizione tra ordine e disordine
> Il bilanciamento tra le due tendenze è regolato dalla temperatura: a basse temperature l'ordine vince, a alte temperature il disordine prevale. La temperatura critica T_c segna il punto in cui il sistema transisce dall'uno all'altro regime, in un fenomeno collettivo che non ha controparte nel comportamento dei singoli componenti.

## Esempi

> [!example] Magnetizzazione nel modello di Ising
> Nelle simulazioni Monte Carlo del modello di Ising si osserva chiaramente la differenza tra stato ordinato e disordinato. A basse temperature gli spin sono allineati e si visualizza una magnetizzazione positiva uniforme. A temperature elevate gli spin sono orientati casualmente, producendo una configurazione "rumorosa" con magnetizzazione nulla.

> [!example] Transizione ordine-disordine
> Durante il raffreddamento di un materiale ferromagnetico, al di sotto di T_c si sviluppa spontaneamente una magnetizzazione macroscopica. Questo fenomeno è un esempio di [[Transizioni di Fase|transizione di fase]] in cui il sistema passa da uno stato disordinato a uno ordinato senza alcun cambiamento nella composizione chimica del materiale.

## Immagini

![[attachments/lezione-05/slide_03_img_002.gif|400]]
![[attachments/lezione-05/slide_07_img_008.png|400]]
![[attachments/lezione-05/slide_07_img_009.png|400]]
![[attachments/lezione-05/slide_07_img_010.png|400]]
![[attachments/lezione-05/slide_08_img_011.png|400]]

## Collegamenti

- [[Modello di Ising]]
- [[Transizioni di Fase]]
- [[Sistemi Complessi]]
- [[Fenomeni Emergenti]]

> [!info] Approfondimento
> In fisica, i termini ordine e disordine designano la presenza o l'assenza di simmetria o correlazione in un sistema a molte particelle. Nella fisica della materia condensata, i sistemi sono tipicamente ordinati a basse temperature; con il riscaldamento, essi subiscono una o più transizioni di fase in stati meno ordinati. Gli esempi classici includono la fusione del ghiaccio (transizione solido-liquido, con perdita dell'ordine cristallino) e la smagnetizzazione del ferro al di sopra della temperatura di Curie (transizione ferromagnetica-paramagnetica, con perdita dell'ordine magnetico). Il grado di ordine può essere traslazionale (come nei cristalli), rotazionale o magnetico.
>
> Il secondo principio della termodinamica stabilisce che l'entropia di un sistema isolato tende ad aumentare, ovvero il sistema evolve spontaneamente verso stati di maggior disordine. L'entropia, nella formulazione di Boltzmann S = k_B ln(W), misura il numero di microstati W compatibili con un dato macrostato. Tuttavia, nei sistemi complessi si osserva una coesistenza sottile tra ordine e disordine: strutture ordinate emergono spontaneamente dal disordine attraverso meccanismi di auto-organizzazione, in apparente contrasto con il secondo principio ma in realtà perfettamente coerenti con esso quando si considera l'entropia totale (sistema più ambiente).

## Riferimenti

- Wikipedia. "Ordine e disordine (fisica)". Enciclopedia libera.
- Boltzmann, L. (1877). "Über die Beziehung zwischen dem zweiten Hauptsatze der mechanischen Wärmetheorie und der Wahrscheinlichkeitsrechnung". *Wiener Berichte*, 76, 373-435.
- Rao, R. & Cecchi, G. A. (2024). "Sistemi complessi: dalla fisica alla società". *Nuova Rassegna di Studi Psichiatrici*, 28.
