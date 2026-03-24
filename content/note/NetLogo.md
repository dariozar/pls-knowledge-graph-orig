---
title: "NetLogo"
tags:
  - netlogo
  - simulazione
  - programmazione
aliases:
  - "NetLogo Environment"
source: "Lezione 08 - PLS FIS-STAT-SIST-COMPL"
---

# NetLogo

> [!definition] Definizione
> NetLogo è un ambiente di programmazione che serve a simulare fenomeni naturali e sociali, come [[Modelli ad Agente|modelli ad agente]]. È stato creato da Uri Wilensky nel 1999 ed è in continuo sviluppo, essendo una piattaforma gratuita e open source con una community attiva per il supporto e il miglioramento dei modelli.

NetLogo è particolarmente indicato per modellizzare l'evoluzione di [[Sistemi Complessi|sistemi complessi]] nel corso del tempo. È possibile assegnare delle regole agli agenti affinché si comportino in modo indipendente e osservare se dalle loro interazioni emerge un pattern a livello macroscopico. Questa capacità di generare [[Fenomeni Emergenti|fenomeni emergenti]] a partire da regole microscopiche semplici rende NetLogo uno strumento fondamentale per lo studio della complessità.

NetLogo permette di creare i propri modelli ed effettuare simulazioni, esplorando il comportamento degli agenti e dell'ambiente in cui si trovano in diverse condizioni. È uno strumento utilizzato sia da studenti e insegnanti che da ricercatori in diversi campi.

## Interfaccia

L'interfaccia di NetLogo possiede una serie di elementi che permettono di interagire con il modello:

- **Button**: servono a settare il modello, inizializzarlo o stopparlo
- **Slider e Switch**: servono a cambiare i parametri
- **Monitors e Plots**: servono a mostrare i risultati della simulazione

## Ambiente e Agenti

L'ambiente in NetLogo è costituito dalla griglia su cui operano gli agenti. Gli agenti principali sono:

- **Turtles** (tartarughe): gli agenti che si muovono nell'ambiente
- **Patches** (caselle): le celle della griglia che costituiscono l'ambiente
- **Observer**: l'osservatore globale che controlla la simulazione

Ogni agente esegue un insieme di regole semplici, e il comportamento collettivo emerge dalle interazioni locali tra gli agenti stessi.

## Esempi

> [!example] Modelli implementati

- **Frattali**: generazione di strutture geometriche con autosimilarità, connesse al concetto di [[Scaling|scaling]] e invarianza di scala
- **Preferential Attachment**: modelli di crescita di [[Reti e Topologia|reti]] in cui i nuovi nodi tendono a connettersi ai nodi già connessi (meccanismo "il ricco diventa più ricco")
- **Preda-Predatore**: simulazione del ciclo Lotka-Volterra con dinamiche di interazione tra prede e predatori che mostrano oscillazioni collettive
- **Diffusione di Contagio**: modelli epidemiologici in cui gli agenti possono infettare i vicini, mostrando come una malattia si diffonda in una popolazione

## Collegamenti
- [[Modelli ad Agente]]
- [[Sistemi Complessi]]
- [[Fenomeni Emergenti]]
- [[Scaling]]
- [[Reti e Topologia]]

> [!info] Approfondimento
> NetLogo fu sviluppato da Uri Wilensky nel 1999 presso il Center for Connected Learning and Computer-Based Modeling della Northwestern University. È l'erede di StarLogo, un precedente ambiente di programmazione per la simulazione di sistemi complessi. Il linguaggio di programmazione di NetLogo è una variante del Logo, progettato per essere accessibile anche a studenti delle scuole superiori, pur offrendo la potenza necessaria per la ricerca accademica. La piattaforma include una libreria di modelli predefiniti (la Models Library) che copre fenomeni in fisica, biologia, chimica, economia e scienze sociali.
>
> Un aspetto fondamentale di NetLogo è il concetto di "programmazione basata su agenti" (agent-based programming): ogni agente (tartaruga, patch o link) esegue indipendentemente le proprie regole, e il comportamento globale emerge dall'aggregazione delle interazioni locali. Questo paradigma è particolarmente adatto per studiare fenomeni di emergenza, come la formazione di pattern spaziali, la diffusione di epidemie, la segregazione residenziale (modello di Schelling) e la dinamica dei mercati finanziari. NetLogo è gratuito e open source, con una community attiva che contribuisce alla creazione di nuovi modelli e alla documentazione.

## Riferimenti

- Wilensky, U. (1999). *NetLogo*. Center for Connected Learning and Computer-Based Modeling, Northwestern University.
- Tisue, S. & Wilensky, U. (2004). "NetLogo: A Simple Environment for Modeling Complexity". *International Conference on Complex Systems*, 16-21.
- Wilensky, U. & Rand, W. (2015). *An Introduction to Agent-Based Modeling*. MIT Press.
