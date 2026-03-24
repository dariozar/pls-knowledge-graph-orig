---
title: "Modello di Schelling"
tags:
  - modello-di-schelling
  - segregazione
  - sociologia
aliases:
  - "Schelling Segregation Model"
  - "Modello di Schelling-Sen"
source: "Lezione 05 - PLS FIS-STAT-SIST-COMPL"
---

# Modello di Schelling

> [!definition] Definizione
> Il modello di Schelling è un modello computazionale di segregazione residenziale proposto da Thomas Schelling. Si considera una città rappresentata come un reticolo, dove ogni casella può essere occupata da un agente appartenente a uno di due gruppi diversi. Ogni agente si sposta in una casella vuota se il numero di vicini dello stesso gruppo è inferiore a una soglia di tolleranza.

Il modello di Schelling è un esempio celebre di [[Toy Models|toy model]] applicato alla sociologia. Schelling dimostrò che la segregazione residenziale non si verifica solo in casi di estrema intolleranza: anche una piccola preferenza individuale per vicini "simili" genera effetti macroscopici di segregazione. Nel modello, ogni agente è rappresentato su una griglia bidimensionale quadrata e, a ogni iterazione, decide se cambiare posizione in base al numero di primi vicini appartenenti a un gruppo diverso. Se il numero di vicini simili è inferiore a una certa percentuale (ad esempio il 50%), l'agente si trasferisce in una casella vuota dove risulta più "felice".

La simulazione termina quando tutti gli agenti della griglia sono soddisfatti del proprio vicinato, ovvero quando nessuno ha più necessità di spostarsi. Il risultato sorprendente è che, partendo da una distribuzione casuale e uniforme dei due gruppi, si formano cluster omogenei: il sistema evolve spontaneamente verso uno stato segregato. Questo fenomeno emergente non è prevedibile dalle sole preferenze individuali, ma nasce dalle interazioni collettive tra gli agenti. Il modello mostra come interazioni microscopiche semplici possano generare pattern macroscopici complessi, analogamente a come le interazioni tra spin nel [[Modello di Ising]] producono magnetizzazione spontanea.

> [!info] Preferenze microscopiche, segregazione macroscopica
> La lezione fondamentale del modello di Schelling è che la segregazione macroscopica non richiede pregiudizi forti: anche una preferenza individuale moderata per il vicinato simile è sufficiente per generare una segregazione quasi completa della popolazione. Questo dimostra il potere dei [[Fenomeni Emergenti|fenomeni emergenti]] nei sistemi complessi.

## Esempi

> [!example] Simulazione su griglia
> In una simulazione tipica, due gruppi di agenti (rappresentati con colori diversi) sono inizialmente distribuiti casualmente su una griglia. Con una soglia di tolleranza del 50%, dopo poche iterazioni si formano cluster omogenei ben distinti, nonostante nessun agente desideri esplicitamente la segregazione totale.

> [!example] Strumento interattivo
> È possibile sperimentare il modello di Schelling interattivamente al sito http://ncase.me/polygons-it/, che permette di variare la proporzione tra i due gruppi, la soglia di tolleranza e la soglia di diversità, osservando in tempo reale l'evoluzione del sistema.

## Immagini

![[attachments/lezione-05/slide_13_img_012.png|400]]
![[attachments/lezione-05/slide_13_img_013.png|400]]
![[attachments/lezione-05/slide_13_img_014.png|400]]
![[attachments/lezione-05/slide_15_img_015.jpg|400]]
![[attachments/lezione-05/slide_16_img_016.jpg|400]]
![[attachments/lezione-05/slide_16_img_017.png|400]]
![[attachments/lezione-05/slide_17_img_018.png|400]]
![[attachments/lezione-05/slide_17_img_019.png|400]]
![[attachments/pnls-schelling/slide_03_img_000.png|400]]
![[attachments/pnls-schelling/slide_03_img_001.png|400]]
![[attachments/pnls-schelling/slide_04_img_002.png|400]]
![[attachments/pnls-schelling/slide_05_img_003.png|400]]

## Collegamenti

- [[Toy Models]]
- [[Sistemi Complessi]]
- [[Fenomeni Emergenti]]
- [[Modello di Ising]]
- [[Modelli ad Agente]]

> [!info] Approfondimento
> Thomas Schelling (1921-2016) sviluppò il modello originariamente nel 1969-1971, scrivendo a mano le prime simulazioni con X e O su carta durante un volo aereo. Economista e stratega nucleare, Schelling condivise il premio Nobel per l'Economia nel 2005 con Robert Aumann "per aver migliorato la nostra comprensione dei conflitti e della cooperazione attraverso l'analisi della teoria dei giochi". La sua opera *Micromotives and Macrobehavior* (1978) resta uno dei testi fondanti della modellizzazione dei sistemi sociali complessi.
>
> Il modello ha ispirato un vasto filone di ricerca interdiscipllinare. È considerato uno dei primi esempi di modelli ad agente (ABM) e ha dimostrato che la segregazione macroscopica emerge come fenomeno collettivo anche da preferenze individuali deboli: un "punto di rottura" (*tipping point*) produce un salto improvviso nel grado di segregazione quando la soglia di tolleranza supera un valore critico. Il modello è stato paragonato al [[Modello di Ising]] bidimensionale, con gli agenti che fungono da "spin sociali" e la preferenza per i vicini simili che agisce come interazione di scambio. Varianti del modello sono state applicate alla biologia, all'arte generativa e allo studio della polarizzazione politica.

## Riferimenti

- Schelling, T. C. (1971). *Dynamic models of segregation*. Journal of Mathematical Sociology, 1(2), 143-186.
- Schelling, T. C. (1978). *Micromotives and Macrobehavior*. Norton, New York.
- Stauffer, D., & Schulze, C. (2005). *Microscopic and macroscopic simulation of opinion dynamics*. Physics of Life Reviews, 2(2), 89-116.
- Clark, W. A. V., & Fossett, M. (2008). *Understanding the social context of the Schelling segregation model*. Proceedings of the National Academy of Sciences, 105(11), 4109-4114.
