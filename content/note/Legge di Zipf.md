---
title: "Legge di Zipf"
tags:
  - legge-di-zipf
  - leggi-di-potenza
aliases:
  - "Zipf's Law"
  - "Zipf Law"
source: "Lezione 02 - PLS FIS-STAT-SIST-COMPL"
---

# Legge di Zipf

> [!definition] Definizione
> La legge di Zipf afferma che l'occorrenza di un certo evento P_i, in funzione del rango i, segue una legge di potenza: P_i ∝ 1/i^α, dove il rango è la posizione di un elemento in una lista ordinata dal maggiore al minore. Fu osservata per la prima volta nel campo della linguistica, contando l'occorrenza delle parole in un testo molto lungo, da George Kingsley Zipf nel 1949.

La legge di Zipf è un esempio di [[Leggi di Potenza|legge di potenza]] e rappresenta uno dei pattern più ubiquitari nei sistemi complessi. Per calcolare la legge di Zipf si costruisce l'istogramma delle occorrenze, si ordinano le parole secondo il numero (frequenza) di occorrenze, e si traccia un grafico delle occorrenze in funzione del rango. Il risultato è una retta in scala logaritmica, segno caratteristico di una legge di potenza.

Le applicazioni della legge di Zipf sono sorprendentemente diverse e trasversali: frequenza degli accessi alle pagine internet, frequenza delle parole in testi linguistici, note negli spartiti musicali, dimensione degli abitati e delle città, distribuzione dei redditi, distribuzione delle imprese, forza dei terremoti, e trascritti di singola cellula. Questa universalità suggerisce che la legge di Zipf riflette meccanismi fondamentali di organizzazione dei sistemi complessi, legati al principio del minimo sforzo formulato dallo stesso Zipf.

> [!info] Legge di Zipf nel DNA
> È possibile applicare l'analisi di Zipf anche alle sequenze genomiche. Per le sequenze codificanti, la scelta naturale sono i triplettoni (codoni), mentre per le sequenze non codificanti si utilizzano sequenze di n lettere (tipicamente n=6). Si osserva che le sequenze non codificanti di mammiferi mostrano un comportamento compatibile con la legge di Zipf con esponente α ≈ 0.283.

## Esempi

> [!example] Linguistica
> Nei testi scritti, la parola più frequente (ad esempio "the" in inglese) compare con una frequenza molto superiore alla seconda, la seconda alla terza, e così via. Il rapporto tra frequenza e rango segue approssimativamente la forma P_i ∝ 1/i, un caso particolare della legge di Zipf con esponente α = 1.

> [!example] Dimensione delle città
> La distribuzione delle dimensioni delle città segue la legge di Zipf: la città più grande è circa il doppio della seconda, la seconda circa il doppio della terza, ecc. Questa regolarità statistica è stata osservata in numerosi paesi e periodi storici.

## Immagini

![[attachments/lezione-02/slide_24_img_021.png|400]]
![[attachments/lezione-02/slide_26_img_022.png|400]]
![[attachments/lezione-02/slide_26_img_023.png|400]]
![[attachments/lezione-02/slide_27_img_024.png|400]]
![[attachments/lezione-02/slide_27_img_025.png|400]]
![[attachments/lezione-02/slide_30_img_026.png|400]]

## Collegamenti

- [[Leggi di Potenza]]
- [[Invarianza di Scala]]
- [[Sistemi Complessi]]
- [[Fenomeni Emergenti]]

> [!info] Approfondimento
> George Kingsley Zipf (1902-1950), linguista e filologo dell'Università di Harvard, formulò la sua legge nel 1949 nell'opera *Human Behavior and the Principle of Least Effort*, proponendo che la distribuzione non uniforme delle frequenze linguistiche sia il risultato del "principio del minimo sforzo": i parlanti tendono a minimizzare il lavoro cognitivo, producendo una distribuzione gerarchica delle parole. Tuttavia, una formulazione precedente della stessa legge era già stata osservata dal fisico Felix Auerbach nel 1913 nel contesto della distribuzione delle dimensioni delle città.
>
> La legge di Zipf appartiene alla famiglia delle leggi di potenza e si connette profondamente al concetto di invarianza di scala. Benoit Mandelbrot dimostrò nel 1953 che la legge di Zipf può essere derivata da principi di ottimizzazione dell'informazione. Le sue applicazioni moderne includono: l'analisi della distribuzione delle dimensioni aziendali, la struttura del genoma umano (con esponenti specifici per sequenze codificanti e non codificanti), la frequenza degli accessi web, e persino la distribuzione delle taglie nei mercati di massa. La pervasività della legge suggerisce che essa rifletta meccanismi universali di auto-organizzazione dei sistemi complessi.

## Riferimenti

- Zipf, G. K. (1949). *Human Behavior and the Principle of Least Effort*. Addison-Wesley.
- Mandelbrot, B. (1953). *An informational theory of the statistical structure of language*. Communication Theory, 84, 486-502.
- Newman, M. E. J. (2005). *Power laws, Pareto distributions and Zipf's law*. Contemporary Physics, 46(5), 323-351.
- Clauset, A., Shalizi, C. R., & Newman, M. E. J. (2009). *Power-law distributions in empirical data*. SIAM Review, 51(4), 661-703.
