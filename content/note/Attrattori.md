---
title: "Attrattori"
tags:
  - attrattori
  - caos
aliases:
  - "Attrattore"
  - "Attrattore strano"
source: "Lezione 03 - PLS FIS-STAT-SIST-COMPL"
---

# Attrattori

> [!definition] Definizione
> Un **attrattore** è un insieme $A$ nello spazio delle fasi verso cui tutte le traiettorie nelle vicinanze convergono. Formalmente, un attrattore soddisfa tre proprietà: (1) è un insieme invariante — ogni traiettoria che parte da $A$ resta in $A$ per sempre; (2) attrae un insieme aperto di condizioni iniziali — esiste un intorno $U$ di $A$ tale che le traiettorie partenti da $U$ si avvicinano arbitrariamente ad $A$; (3) è minimale — non contiene sottoinsiemi propri che soddisfano le proprietà precedenti.

Il più grande insieme $U$ che viene attratto verso $A$ è detto **bacino di attrazione** dell'attrattore. I tipi più comuni di attrattori includono punti fissi (sistemi che convergono a uno stato stazionario), cicli limite (sistemi che convergono a un'oscillazione periodica) e tori (sistemi quasi-periodici).

Nei [[Caos Deterministico|sistemi caotici]] si osservano **attrattori strani**: attrattori con dimensione frattale e struttura auto-simile che ospitano una dinamica caotica. L'attrattore strano più celebre è l'attrattore di Lorenz, associato al modello di Lorenz per la convezione atmosferica, che ha una struttura a forma di ali di farfalla. Le traiettorie sull'attrattore strano non si ripetono mai e non convergono a un punto o a un ciclo, ma restano confinate in una regione di spazio dalla geometria frattale, dove si verificano continue separazioni e riavvicinamenti di traiettorie vicine, misurati dagli [[Esponenti di Lyapunov|esponenti di Lyapunov]].

> [!info] Nota
> Gli attrattori strani sono un ponte tra il [[Caos Deterministico|caos]] e la geometria: la loro struttura frattale rivela un ordine nascosto nell'imprevedibilità, dimostrando che anche i sistemi caotici possiedono proprietà geometriche e topologiche ben definite.

> [!info] Approfondimento
> Il concetto di attrattore strano fu introdotto formalmente dal matematico belga David Ruelle e dal fisico olandese Floris Takens nel 1971, nel loro articolo *On the Nature of Turbulence*, in cui proponevano che la turbolenza nei fluidi potesse essere descritta da attrattori con geometria frattale anziché da tori di dimensione crescente. Il termine "strano" fu scelto proprio per sottolineare la natura controintuitiva di questi insiemi, che combinano determinismo e imprevedibilità.
>
> Un attrattore strano è caratterizzato dal fatto che la mappa associata al sistema possiede dipendenza sensibile dalle condizioni iniziali ed è topologicamente transitiva, ovvero esiste un'orbita densa nell'attrattore stesso. Operativamente, un attrattore strano è un insieme frattale e invariante associato a un comportamento caotico. I tre principali tipi di attrattori ordinari — punti fissi, cicli limite e tori — corrispondono rispettivamente a dimensioni 0, 1 e intere superiori, mentre gli attrattori strani hanno dimensione frattale non intera, riflettendo la loro struttura complessa e autosimilare a tutte le scale.

## Esempi

> [!example] Attrattore di Lorenz
> L'attrattore associato al modello di Lorenz ($\sigma = 10$, $\rho = 28$, $\beta = 8/3$) è un insieme frattale tridimensionale a forma di ali di farfalla. Le traiettorie ruotano attorno a due centri, saltando casualmente tra di essi senza mai ripetere esattamente lo stesso percorso.

## Immagini
![[attachments/lezione-03/slide_28_img_020.png|400]]

## Collegamenti
- [[Caos Deterministico]]
- [[Esponenti di Lyapunov]]
- [[Nonlinearità]]
- [[Biforcazioni]]
- [[Entropia]]

## Riferimenti
- Ruelle, D. e Takens, F. (1971). *On the Nature of Turbulence*, Communications in Mathematical Physics, 20(3), 167-192.
- Lorenz, E.N. (1963). *Deterministic Nonperiodic Flow*, Journal of the Atmospheric Sciences, 20(2), 130-141.
- Ratti, S.P. (2011). *Il caos e gli attrattori strani*, in *Introduzione ai frattali in fisica*, UNITEXT, Springer, Milano.
- Branchesi, A. (2024). *Sistemi dinamici e teoria del caos: il modello di Lorenz*, tesi di laurea, Università di Bologna.
