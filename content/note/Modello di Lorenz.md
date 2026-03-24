---
title: "Modello di Lorenz"
tags:
  - modello-di-lorenz
  - caos
  - attrattore-strano
aliases:
  - "Lorenz System"
  - "Attrattore di Lorenz"
source: "Lezione 03 - PLS FIS-STAT-SIST-COMPL"
---

# Modello di Lorenz

> [!definition] Definizione
> Il modello di Lorenz è un sistema di tre equazioni differenziali ordinarie non lineari accoppiate, originariamente sviluppato come semplificazione delle equazioni della convezione atmosferica:
> $$\frac{dx}{dt} = \sigma(y - x)$$
> $$\frac{dy}{dt} = x(\rho - z) - y$$
> $$\frac{dz}{dt} = xy - \beta z$$
> dove $\sigma$ è il numero di Prandtl, $\rho$ è il numero di Rayleigh normalizzato e $\beta$ è un parametro geometrico. I valori classici sono $\sigma = 10$, $\rho = 28$ e $\beta = 8/3$.

Il modello fu introdotto da Edward Lorenz nel 1963 nel contesto della meteorologia, con l'obiettivo di descrivere in forma semplificata i moti convettivi dell'atmosfera terrestre. Lorenz scoprì che questo apparentemente semplice sistema di sole tre equazioni poteva generare un comportamento dinamico estremamente complesso, imprevedibile e caotico, nonostante la completezza determinatezza delle equazioni stesse.

La scoperta del modello di Lorenz segnò un momento fondamentale nella storia della scienza e portò alla celebre domanda "Il battito d'ali di una farfalla in Brasile può provocare un tornado in Texas?", sintetizzando il concetto di [[Caos Deterministico|caos deterministico]] e la sensibilità alle condizioni iniziali. L'espressione "effetto farfalla" è divenuta emblematica della dipendenza esponenziale dalle condizioni iniziali nei sistemi caotici.

> [!info] Attrattore strano
> L'attrattore di Lorenz è uno dei più celebri esempi di [[Attrattori|attrattore strano]]: un insieme nello spazio delle fasi verso cui convergono tutte le orbite nelle vicinanze, ma che possiede una struttura [[Frattali|frattale]] e non è né un punto né un ciclo limite. L'attrattore ha la forma caratteristica di due "ali" simmetriche su cui l'orbita oscilla imprevedibilmente, passando da un'ala all'altra in modo irregolare.

Il modello di Lorenz è strettamente legato ai concetti di [[Nonlinearità]] e di [[Esponenti di Lyapunov|esponenti di Lyapunov]]. Almeno uno degli esponenti di Lyapunov del sistema è positivo per i parametri classici, confermando la natura caotica: orbite inizialmente vicine divergono esponenzialmente nel tempo, rendendo la previsione a lungo termine impossibile. Il [[Teorema di Pesin|teorema di Pesin]] collega l'entropia del sistema alla somma degli esponenti di Lyapunov positivi, quantificando il tasso di produzione di informazione.

Il modello è invariante per la trasformazione $(x,y,z) \to (-x,-y,z)$, il che conferisce all'attrattore la sua caratteristica simmetria. Il punto di origine $(0,0,0)$ è sempre un punto fisso, e per $\rho > 1$ compaiono due ulteriori punti fissi che rappresentano il centro dei due lobi dell'attrattore. La transizione al caos avviene attraverso una sequenza di [[Biforcazioni|biforcazioni]] al crescere del parametro $\rho$.

> [!info] Approfondimento
> Edward Norton Lorenz (1917-2008), matematico e meteorologo del MIT, sviluppò il modello nel contesto della ricerca sui moti convettivi in liquidi e gas poco profondi. Il primo modello per la convezione termica fu proposto all'inizio del Novecento dal fisico britannico John William Strutt (Lord Rayleigh), che introdusse il numero adimensionale che porta il suo nome. Lorenz ridusse le infinite equazioni della fluidodinamica a un sistema di sole tre equazioni, passando da un comportamento turbolento a un modello deterministico trascritto tramite un unico flusso valido per ogni tempo.
>
> L'articolo del 1963, *Deterministic Nonperiodic Flow*, fu pubblicato sul Journal of the Atmospheric Sciences e rappresenta uno dei contributi più influenti nella storia della fisica matematica. Il modello ha avuto un impatto enorme su tutti i campi in cui il futuro dipende dal presente, dalla meteorologia alla biologia, dall'ingegneria all'economia. La variabile $x$ rappresenta l'intensità della convezione, $y$ la differenza di temperatura tra correnti ascendenti e discendenti, e $z$ la deviazione del profilo di temperatura dalla linearità. Per $\rho < 1$ la convezione non avviene (origine stabile), per $\rho > 1$ inizia la convezione, e per $\rho > \rho_c \approx 24{,}74$ si instaura il regime caotico.

## Esempi

> [!example] Interpretazione fisica
> - La variabile $x$ rappresenta l'intensità della convezione
> - La variabile $y$ rappresenta la differenza di temperatura tra correnti ascendenti e discendenti
> - La variabile $z$ rappresenta la deviazione del profilo di temperatura dalla linearità
> - Per $\rho < 1$ la convezione non avviene (origine stabile)
> - Per $\rho > 1$ inizia la convezione con un equilibrio stabile
> - Per $\rho > \rho_c$ si instaura il regime caotico

## Immagini

![[attachments/lezione-03/slide_23_img_017.png|400]]
![[attachments/lezione-03/slide_23_img_018.png|400]]
![[attachments/lezione-03/slide_23_img_019.png|400]]

## Collegamenti

- [[Caos Deterministico]]
- [[Mappa Logistica]]
- [[Mappa di Henon]]
- [[Attrattori]]
- [[Attrattore Strano]]
- [[Esponenti di Lyapunov]]
- [[Teorema di Pesin]]
- [[Frattali]]
- [[Nonlinearità]]
- [[Biforcazioni]]

## Riferimenti
- Lorenz, E.N. (1963). *Deterministic Nonperiodic Flow*, Journal of the Atmospheric Sciences, 20(2), 130-141.
- Rayleigh, Lord (1916). *On convection currents in a horizontal layer of fluid*, Philosophical Magazine, 32, 529-546.
- Sparrow, C. (1982). *The Lorenz Equations: Bifurcations, Chaos, and Strange Attractors*, Springer, New York.
- Branchesi, A. (2024). *Sistemi dinamici e teoria del caos: il modello di Lorenz*, tesi di laurea, Università di Bologna.
