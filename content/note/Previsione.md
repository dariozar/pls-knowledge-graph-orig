---
title: "Previsione"
tags:
  - previsione
  - caos
aliases:
  - "Previsione dei sistemi"
source: "Lezione 03 - PLS FIS-STAT-SIST-COMPL"
---

# Previsione

> [!definition] Definizione
> La **previsione** è la capacità di determinare lo stato futuro di un sistema a partire dalla conoscenza del suo stato attuale e delle leggi che ne governano l'evoluzione. A differenza del [[Determinismo|determinismo]], che è una proprietà intrinseca del sistema, la previsione dipende dalle capacità dell'osservatore.

La distinzione tra determinismo e previsione è fondamentale nella fisica dei sistemi complessi. Un sistema è deterministico se esiste una regola di evoluzione univoca, ma ciò non garantisce che sia possibile prevedere con accuratezza il suo stato futuro. La previsione richiede infatti la conoscenza esatta delle condizioni iniziali, che nella pratica sperimentale è sempre affetta da un margine di incertezza.

Nei sistemi caotici, piccole differenze nelle condizioni iniziali producono differenze enormi nei risultati finali. Come evidenziato nella lezione, un piccolo errore nella conoscenza dello stato iniziale si amplifica esponenzialmente nel tempo, rendendo la previsione impossibile a lungo termine e trasformando il fenomeno in uno apparentemente stocastico. Questo fenomeno è noto come [[Effetto Farfalla|effetto farfalla]].

> [!info] Nota
> La previsione impossibile non è dovuta alla mancanza di leggi fisiche, ma alla intrinseca sensibilità alle condizioni iniziali dei [[Caos Deterministico|sistemi caotici]]. Anche con un supercomputer, la precisione della previsione è limitata dalla conoscenza approssimativa dello stato iniziale, e la crescita esponenziale degli errori rende inutilizzabili le previsioni dopo un certo orizzonte temporale.

## Esempi

> [!example] Roulette
> Puntando sistematicamente 1 Euro sull'uscita di un numero $X$ alla roulette, il capitale dopo $t$ giocate è $x_t = x_0 + \delta_1 + \delta_2 + \ldots + \delta_t$, dove $\delta_j = 35$ se esce il numero $X$ (probabilità $1/37$) oppure $\delta_j = -1$ se non esce (probabilità $36/37$). Le variabili $\delta_j$ sono indipendenti. Sebbene le palline della roulette obbediscano alle leggi della meccanica di Newton, nessuno tenta di risolvere le equazioni del moto per prevedere l'esito: il sistema è caotico e la previsione è impraticabile.

> [!example] Problema dei tre corpi
> Anche conoscendo perfettamente le leggi della natura, la previsione del moto di un satellite tra due pianeti può risultare impossibile a causa della sensibilità alle condizioni iniziali tipica del problema dei tre corpi.

## Collegamenti
- [[Determinismo]]
- [[Caos Deterministico]]
- [[Effetto Farfalla]]
- [[Esponenti di Lyapunov]]
