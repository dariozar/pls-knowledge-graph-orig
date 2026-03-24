---
title: "Modelli ad Agente"
tags:
  - modelli-ad-agente
  - simulazione
aliases:
  - "Agent-Based Models"
  - "ABM"
  - "Modello ad Agente"
source: "Lezione PLS FIS-STAT-SIST-COMPL"
---

# Modelli ad Agente

> [!definition] Definizione
> I modelli ad agente sono una classe di modelli computazionali per eseguire simulazioni atte allo studio di problemi difficilmente risolvibili analiticamente. Un agente è un'entità che obbedisce a una quantità limitata di semplici regole; un sistema composto da diverse di queste entità genera un modello ad agente.

Secondo Nigel Gilbert, "agent-based modeling is a computational method that enables a researcher to create, analyze, and experiment with models composed of agents that interact within an environment." La natura delle regole degli agenti dipende dal tipo di sistema che si intende analizzare, ma in generale esse saranno eseguite all'interno di un ambiente chiuso e limitato.

I modelli ad agente iniziarono a diventare popolari nelle comunità accademiche e di ricerca nei primi anni '90 del secolo scorso, incorporando concetti e strumenti della teoria della complessità, della teoria del caos, dell'informatica e degli automi cellulari. Tra gli antenati più celebri vi è il modello di Schelling sulla segregazione razziale nelle città.

## Principi Fondamentali

Il principio chiave dei modelli ad agente è che il comportamento macroscopico del sistema emerge dalle interazioni microscopiche tra gli agenti. Ogni agente segue poche regole semplici, ma il comportamento collettivo risultante può essere sorprendentemente complesso e non deducibile dalle regole individuali. Questo li rende strumenti ideali per lo studio dei [[Fenomeni Emergenti]] e dei [[Fenomeni Collettivi]].

> [!info] Modello di Schelling
> Il modello di Schelling dimostra che la segregazione residenziale non si verifica solo in caso di estrema intolleranza. Anche con una piccola preferenza individuale per vicini "simili", si creano effetti macroscopici di segregazione. Ogni agente si sposta se la frazione di vicini simili è inferiore a una soglia, producendo pattern di segregazione a livello di quartiere.

## Esempi

- **Flocking**: stormi di uccelli che formano pattern coordinati seguendo semplici regole di allineamento, separazione e coesione (modello Boids)
- **Modello di Schelling**: segregazione residenziale emergente da preferenze individuali deboli
- **Mercati finanziari**: trader con strategie semplici che producono dinamiche di mercato complesse ([[Herding]])

## Immagini

![[attachments/lezione-01/slide_26_img_033.png|400]]
![[attachments/lezione-01/slide_26_img_034.png|400]]
![[attachments/lezione-01/slide_26_img_035.png|400]]

## Collegamenti

- [[Sistemi Complessi]]
- [[Fenomeni Emergenti]]
- [[Fenomeni Collettivi]]
- [[Herding]]
- [[Istogrammi]]

> [!info] Approfondimento
> I modelli ad agente (Agent-Based Models, ABM) traggono le loro origini dai lavori degli anni '70 sulla segregazione residenziale di Thomas Schelling (1971) e James Sakoda (1971), e dalla simulazione della cooperazione di Robert Axelrod e W.D. Hamilton (1981). Il termine "agent-based modeling" si consolidò negli anni '90, quando strumenti informatici sempre più potenti permisero la simulazione di sistemi con migliaia o milioni di agenti. Nigel Gilbert definì l'ABM come "un metodo computazionale che consente a un ricercatore di creare, analizzare e sperimentare modelli composti da agenti che interagiscono all'interno di un ambiente".
>
> Gli ABM trovano applicazione in un numero sorprendente di discipline: economia (modelli di mercato e comportamento dei trader), ecologia (distribuzione di specie e dinamiche predatorie), urbanistica (formazione e crescita delle città), epidemiologia (diffusione di malattie in reti sociali), scienze politiche (polarizzazione dell'opinione pubblica), e persino nella filosofia della scienza (studio dei processi di produzione della conoscenza). Piattaforme come NetLogo, sviluppato alla Northwestern University da Uri Wilensky, hanno reso gli ABM accessibili anche a non programmatori, contribuendo alla loro diffusione nell'ambito dell'educazione alla complessità.

## Riferimenti

- Schelling, T. C. (1978). *Micromotives and Macrobehavior*. Norton, New York.
- Axelrod, R. (1997). *The Complexity of Cooperation: Agent-Based Models of Competition and Collaboration*. Princeton University Press.
- Epstein, J. M., & Axtell, R. (1996). *Growing Artificial Societies: Social Science from the Bottom Up*. MIT Press.
- Gilbert, N. (2008). *Agent-Based Models*. Sage Publications.
