---
title: "Caos Deterministico"
tags:
  - caos-deterministico
  - complessità
aliases:
  - "Caos"
source: "Lezione 03 - PLS FIS-STAT-SIST-COMPL"
---

# Caos Deterministico

> [!definition] Definizione
> Il **caos deterministico** è il comportamento di un sistema che, pur essendo governato da leggi deterministiche, mostra un'evoluzione imprevedibile a lungo termine a causa della estrema sensibilità alle condizioni iniziali. Il determinismo del sistema non implica quindi la possibilità di effettuare [[Previsione|previsioni]] accurate.

Il caos deterministico rappresenta una sfida profonda all'approccio riduzionista: anche in sistemi con un numero ridotto di variabili (ad esempio solo tre variabili $x$, $y$, $z$ come nel [[Attrattori|modello di Lorenz]]), la dinamica può essere incredibilmente complessa e imprevedibile. La differenza rispetto ad altri sistemi complessi (che mostrano [[Attrattori|fenomeni emergenti]], [[Biforcazioni|scaling]] o comportamenti collettivi) è che nei sistemi caotici la sensibilità alle condizioni iniziali è un aspetto cruciale e caratterizzante.

> [!info] Effetto farfalla
> Il termine [[Effetto Farfalla|effetto farfalla]] cattura l'idea centrale del caos deterministico: piccolissime deviazioni nelle condizioni iniziali possono portare a risultati enormemente diversi nel tempo. Questo fenomeno fu scoperto da Edward Lorenz negli anni '60 mentre studiava modelli meteorologici semplificati.

Le equazioni del moto nei sistemi caotici sono [[Nonlinearità|nonlineari]], e la loro soluzione analitica è generalmente impossibile. La crescita esponenziale delle perturbazioni è quantificata dagli [[Esponenti di Lyapunov|esponenti di Lyapunov]]: un esponente positivo indica che traiettorie infinitesimamente vicine divergono esponenzialmente, segnando la presenza di caos.

> [!info] Approfondimento
> Il concetto di caos deterministico affonda le sue radici storiche nel problema dei tre corpi della meccanica celeste, studiato già da Joseph-Louis Lagrange e Henri Poincaré nella seconda metà dell'Ottocento. Poincaré, nel suo *Science et Méthode* (1903), intuì che piccoli errori nelle condizioni iniziali potessero produrre errori enormi nelle previsioni, scrivendo: "un piccolo errore nelle prime produrrebbe un errore enorme nelle ultime. La predizione diventa allora impossibile e ci troviamo di fronte al fenomeno fortuito". Tuttavia, la nascita della teoria del caos come corpo di conoscenze esteso avvenne solo nel 1963, con la pubblicazione dell'articolo *Deterministic Nonperiodic Flow* di Edward Norton Lorenz.
>
> La scoperta del caos deterministico ha avuto un impatto rivoluzionario non solo in fisica e matematica, ma anche in biologia, chimica, economia e scienze sociali. Secondo la visione di Laplace, un'intelligenza che conoscesse tutte le forze della natura e le posizioni di tutti gli oggetti in un istante dato potrebbe prevedere ogni futuro. Il caos dimostra che questo sogno deterministico, pur essendo corretto ontologicamente, è irrealizzabile in pratica: il determinismo non equivale a prevedibilità. Tra i contributi fondamentali si ricordano anche quelli di David Ruelle e Floris Takens, pionieri della teoria degli attrattori strani negli anni '70.

## Esempi

> [!example] Modello di Lorenz
> Il modello di Lorenz è un sistema di tre equazioni differenziali ordinarie non lineari originariamente sviluppato per modellare la convezione atmosferica. Le sue soluzioni tracciano la celebre figura dell'attrattore strano a forma di farfalla nello spazio delle fasi, mostrando un comportamento caotico persistente.

> [!example] Mappa logistica
> La mappa logistica $x_{n+1} = r \cdot x_n (1 - x_n)$, al variare del parametro $r$, mostra una transizione dal comportamento periodico al caos attraverso una sequenza di [[Biforcazioni|biforcazioni]]. Questo semplice modello unidimensionale è uno degli esempi più studiati di caos deterministico.

## Collegamenti
- [[Determinismo]]
- [[Previsione]]
- [[Effetto Farfalla]]
- [[Nonlinearità]]
- [[Esponenti di Lyapunov]]
- [[Biforcazioni]]
- [[Attrattori]]

## Riferimenti
- Lorenz, E.N. (1963). *Deterministic Nonperiodic Flow*, Journal of the Atmospheric Sciences, 20(2), 130-141.
- Poincaré, H. (1903). *Science et Méthode*, Flammarion, Parigi.
- Vulpiani, A. (1994). *Determinismo e Caos*, La Nuova Italia Scientifica, Roma.
- Bertuglia, C.S. e Vaio, F. (2003). *Non linearità, caos, complessità*, Bollati Boringhieri, Torino.
- Gleick, J. (1987). *Caos: la nascita di una nuova scienza*, Rizzoli (ed. it. 1989).
