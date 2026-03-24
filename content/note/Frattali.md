---
title: "Frattali"
tags:
  - frattali
  - geometria
aliases:
  - "Fractal"
  - "Frattale"
source: "Lezione 04 - PLS FIS-STAT-SIST-COMPL"
---

# Frattali

> [!definition] Definizione
> Un frattale è un oggetto geometrico che possiede alcune o tutte le seguenti proprietà: una struttura complessa su un'ampia gamma di scale di lunghezza; la ripetizione di strutture a scale diverse ([[Self-Similarità|self-similarità]]); una [[Dimensione Frattale|dimensione frattale]] che non è un numero intero.

Il termine "frattale" fu coniato nel 1975 dal matematico Benoît Mandelbrot nel libro *Les Objets Fractals: Forme, Hasard et Dimension*, per descrivere comportamenti matematici che sembravano avere un andamento "caotico". La parola deriva dal latino *fractus* (rotto, spezzato), evocando la natura irregolare e frammentaria di questi oggetti geometrici.

I frattali si distinguono dalle figure geometriche euclidee tradizionali (linee, piani, solidi) per la loro complessità a tutte le scale di osservazione. Mentre un cerchio, ingrandito sufficientemente, appare come una linea retta, un frattale mantiene la sua complessità qualunque sia il livello di ingrandimento. Questa proprietà li rende particolarmente adatti a descrivere molti fenomeni naturali: coste frastagliate, formazioni nuvolose, strutture biologiche (come i bronchi polmonari o i vasi sanguigni), distribuzione delle galassie.

Misurare la grandezza di un oggetto significa prendere uno strumento che rappresenta una certa unità di misura e riportarlo tante volte sull'oggetto sinché non lo si è ricoperto tutto. Per un frattale, questa operazione rivela una proprietà sorprendente: la misura dipende dalla scala dello strumento utilizzato, e non converge a un valore finito quando la scala tende a zero. La lunghezza di una linea frattale, per esempio, cresce indefinitamente al diminuire della scala di misura.

> [!example] Proprietà dei frattali
> - **Complessità a tutte le scale**: ingrandendo una qualsiasi parte dell'oggetto, si osserva una struttura non meno complessa dell'insieme originale
> - **Self-similarità**: le parti sono simili al tutto, eventualmente a meno di trasformazioni geometriche
> - **Dimensione non intera**: la [[Dimensione Frattale|dimensione]] dell'oggetto è un numero reale non intero, indicando un grado di complessità intermedio tra le dimensioni euclidee

Il più semplice esempio di frattale è l'[[Insieme di Cantor|insieme di Cantor]], un oggetto geometrico ottenuto ricorsivamente rimuovendo il terzo centrale di ogni intervallo. L'insieme di Cantor mostra tutte le proprietà tipiche dei frattali: self-similarità perfetta, dimensione non intera ($d = \log 2 / \log 3 \approx 0{,}631$) e misura nulla.

> [!info] Frattali e caos
> Esiste una profonda connessione tra [[Frattali]] e [[Caos Deterministico|caos]]. Gli [[Attrattori|attrattori]] dei sistemi caotici, come l'[[Attrattore Strano|attrattore strano]], presentano una struttura frattale. Entrambi i concetti condividono la proprietà di non avere una scala tipica: nel caso dei frattali questa è una proprietà geometrica, nel caso del caos è una proprietà dinamica legata alla sensibilità alle condizioni iniziali.

> [!info] Approfondimento
> Benoît Mandelbrot (1924-2010), matematico polacco naturalizzato francese, fu il primo a introdurre il termine "frattale" e a formalizzarne le proprietà, pur essendo questi oggetti noti anche ai matematici delle generazioni precedenti. Nel 1967 pubblicò l'articolo seminale *How Long Is the Coast of Britain? Statistical Self-Similarity and Fractional Dimension*, in cui dimostrò che la lunghezza misurata di una costa dipende dalla scala dello strumento di misura. Nell'opera successiva *The Fractal Geometry of Nature* (1982), Mandelbrot mise in evidenza i legami tra frattali e forme naturali, rivoluzionando la geometria.
>
> I frattali trovano applicazione in moltissimi ambiti: dalla biologia (struttura dei bronchi polmonari, dei vasi sanguigni, delle reti neuronali) alla geologia (coste, montagne, fratture), dalla fisica (turbolenza, aggregazione di particelle) alla tecnologia (antenne frattali, compressione delle immagini). In natura, ogni ramo di un albero è approssimativamente simile all'albero stesso, e ogni rametto è simile al proprio ramo: questa autosimilarità è il segno distintivo della geometria frattale del mondo naturale.

## Esempi

- **Insieme di Cantor**: ottenuto rimuovendo iterativamente il terzo centrale degli intervalli
- **Triangolo di Sierpinski**: triangolo equilatero con un triangolo centrale rimosso ricorsivamente
- **Curva di Koch**: linea retta trasformata in una curva dalla lunghezza infinita
- **Insieme di Mandelbrot**: frontiera tra convergenza e divergenza nella mappa $z \to z^2 + c$

## Immagini

![[attachments/lezione-04/slide_04_img_002.png|400]]

## Collegamenti

- [[Insieme di Cantor]]
- [[Dimensione Frattale]]
- [[Box-Counting]]
- [[Self-Similarità]]
- [[Mappa di Henon]]
- [[Caos Deterministico]]
- [[Attrattori]]
- [[Attrattore Strano]]

## Riferimenti
- Mandelbrot, B. (1975). *Les Objets Fractals: Forme, Hasard et Dimension*, Flammarion, Parigi.
- Mandelbrot, B. (1982). *The Fractal Geometry of Nature*, W.H. Freeman, New York.
- Mandelbrot, B. (1967). *How Long Is the Coast of Britain? Statistical Self-Similarity and Fractional Dimension*, Science, 156(3775), 636-638.
- Falconer, K. (2003). *Fractal Geometry: Mathematical Foundations and Applications*, Wiley.
- Peitgen, H.-O., Jürgens, H. e Saupe, D. (2004). *Chaos and Fractals: New Frontiers of Science*, Springer.
