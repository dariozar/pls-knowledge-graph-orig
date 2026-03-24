---
title: "Transizioni di Fase"
tags:
  - transizioni-di-fase
  - termodinamica
aliases:
  - "Phase Transitions"
  - "Transizione di Fase"
source: "Lezione 05 - PLS FIS-STAT-SIST-COMPL"
---

# Transizioni di Fase

> [!definition] Definizione
> Una transizione di fase è un cambiamento qualitativo nelle proprietà macroscopiche di un sistema fisico, che si verifica al variare di un parametro di controllo come la temperatura o la pressione. Esempi classici includono il passaggio da stato solido a liquido, da liquido a gassoso, o la transizione da uno stato magnetizzato a uno non magnetizzato nel [[Modello di Ising]].

Le transizioni di fase si classificano in base al comportamento delle grandezze termodinamiche al punto critico. Nelle transizioni del primo ordine si osserva una discontinuità nelle grandezze estensive (come il volume o l'entropia), accompagnata da un calore latente. Nelle transizioni del secondo ordine, o continue, la transizione è caratterizzata dalla divergenza di quantità come il calore specifico C_v, mentre le grandezze estensive variano in modo continuo ma la loro derivata diverge.

Un concetto fondamentale nello studio delle transizioni è quello di parametro d'ordine: una grandezza fisica che è nulla nella fase disordinata e non nulla nella fase ordinata. Nel [[Modello di Ising]], il parametro d'ordine è la magnetizzazione spontanea M: sotto la temperatura critica T_c il sistema sviluppa una magnetizzazione non nulla, mentre sopra T_c la magnetizzazione media è nulla. La temperatura critica T_c rappresenta il punto esatto in cui il sistema passa da uno stato ordinato a uno disordinato.

> [!info] Coesistenza
> Al punto di transizione possono coesistere due fasi distinte. Ad esempio, durante la fusione del ghiaccio, acqua solida e liquida coesistono a 0°C fino a quando tutto il ghiaccio non si è sciolto. In questo intervallo la temperatura rimane costante, poiché il calore latente viene assorbito per rompere i legami cristallini.

## Esempi

> [!example] Transizione nel modello di Ising
> Nella simulazione del modello di Ising, al variare della temperatura si osserva una transizione di fase del secondo ordine: a T < T_c il sistema è magnetizzato (ordine a lungo raggio), a T > T_c il sistema è disordinato. Il calore specifico diverge in corrispondenza di T_c.

> [!example] Transizioni nella materia
> Le transizioni di fase sono onnipresenti in natura: fusione e solidificazione dell'acqua, ebollizione e condensazione, transizioni magnetiche nei materiali ferromagnetici. Ciascuna di queste transizioni comporta un cambiamento qualitativo nelle proprietà collettive del sistema.

## Immagini

![[attachments/lezione-05/slide_03_img_002.gif|400]]
![[attachments/lezione-05/slide_03_img_003.png|400]]
![[attachments/lezione-05/slide_03_img_004.png|400]]
![[attachments/lezione-05/slide_03_img_005.png|400]]
![[attachments/lezione-05/slide_04_img_006.png|400]]
![[attachments/lezione-05/slide_06_img_007.png|400]]

## Collegamenti

- [[Modello di Ising]]
- [[Ordine e Disordine]]
- [[Sistemi Complessi]]
- [[Fenomeni Emergenti]]

> [!info] Approfondimento
> Le transizioni di fase furono classificate per la prima volta in modo sistematico da Paul Ehrenfest, che le raggruppò in base all'ordine della derivata dell'energia libera di Gibbs che presenta una discontinuità al punto critico: le transizioni del primo ordine coinvolgono un calore latente e una discontinuità nelle grandezze estensive (volume, entropia), mentre le transizioni continue o del secondo ordine sono caratterizzate dalla divergenza di grandezze come il calore specifico o la suscettibilità magnetica. La classificazione moderna, basata sulla teoria del gruppo di rinormalizzazione sviluppata da Kenneth Wilson (Nobel 1982), supera il limite dello schema di Ehrenfest introducendo il concetto di classe di universalità: sistemi fisici molto diversi condividono gli stessi esponenti critici se appartengono alla stessa classe universale, definita dalla dimensionalità e dalla simmetria del problema.
>
> Le transizioni di fase sono onnipresenti in natura e in tecnologia: dalla fusione e ebollizione dell'acqua alla transizione superconduttiva nei metalli sotto una temperatura critica, dalla condensazione di Bose-Einstein osservata sperimentalmente nel 1995 alla rottura spontanea di simmetria nelle leggi fisiche durante il raffreddamento dell'universo primordiale. Il concetto di parametro d'ordine, introdotto da Lev Landau nel 1937, fornisce il linguaggio universale per descrivere queste transizioni: ogni fase è caratterizzata dal valore assunto dal parametro d'ordine, che è nullo nella fase disordinata e non nullo nella fase ordinata.

## Riferimenti

- Ehrenfest, P. (1933). *Phase transitions*. Proceedings of the Amsterdam Academy, 36, 153-157.
- Landau, L. D. (1937). *On the theory of phase transitions*. Zhurnal Eksperimental'noi i Teoreticheskoi Fiziki, 7, 19-32.
- Wilson, K. G. (1971). *Renormalization group and critical phenomena*. Physical Review B, 4(9), 3174-3205.
- Goldenfeld, N. (1992). *Lectures on Phase Transitions and the Renormalization Group*. Addison-Wesley.
