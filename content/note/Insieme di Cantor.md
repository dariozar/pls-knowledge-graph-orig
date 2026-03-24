---
title: "Insieme di Cantor"
tags:
  - insieme-di-cantor
  - frattale
aliases:
  - "Cantor Set"
  - "Terzo Medio di Cantor"
  - "Cantor Dust"
source: "Lezione 04 - PLS FIS-STAT-SIST-COMPL"
---

# Insieme di Cantor

> [!definition] Definizione
> L'insieme di Cantor (o terzo medio di Cantor) è un [[Frattali|frattale]] costruito ricorsivamente partendo dall'intervallo $[0,1]$: ad ogni passo si rimuove il terzo centrale di ciascun intervallo rimanente. Dopo $n$ passi si ottiene l'insieme $K_n$, composto da $2^n$ intervalli ciascuno di lunghezza $1/3^n$. L'insieme di Cantor $K$ è definito come l'intersezione di tutti gli $K_n$.

L'insieme di Cantor, introdotto da Georg Cantor nel 1883, è forse il più semplice oggetto geometrico che merita il nome di frattale. Esso possiede proprietà sorprendenti e contro-intuitive che lo rendono un esempio fondamentale nella teoria dei frattali e nella teoria della misura.

La costruzione procede nel modo seguente:
1. **Passo 0**: si parte dall'intervallo $K_0 = [0,1]$
2. **Passo 1**: si rimuove il terzo centrale, ottenendo $K_1 = [0, 1/3] \cup [2/3, 1]$ (2 intervalli di lunghezza $1/3$)
3. **Passo 2**: si rimuove il terzo centrale di ciascun intervallo, ottenendo $K_2$ (4 intervalli di lunghezza $1/9$)
4. **Passo $n$**: $K_n$ consiste di $2^n$ intervalli, ciascuno di lunghezza $1/3^n$

> [!info] Proprietà sorprendenti
> L'insieme di Cantor possiede diverse proprietà apparentemente paradossali:
> - **Misura zero**: la lunghezza totale di $K_n$ è $(2/3)^n$, che tende a zero per $n \to \infty$. Quindi $K$ ha misura nulla.
> - **Innumerabile**: nonostante la misura zero, l'insieme di Cantor è innumerabile (non può essere messo in corrispondenza biunivoca con i numeri naturali). Contiene tanti punti quanti l'intero intervallo $[0,1]$.
> - **Nessun intervallo**: $K$ non contiene alcun intervallo di lunghezza positiva (è "totaleente disconnesso").

La dimostrazione dell'innumerabilità segue un argomento diagonale simile a quello di Cantor per i numeri reali: ogni punto dell'insieme può essere rappresentato in base 3 usando solo le cifre 0 e 2 (mai la cifra 1), e l'insieme di tutte le sequenze infinite di due simboli è innumerabile.

L'insieme di Cantor mostra [[Self-Similarità|self-similarità]] perfetta: ogni parte di $K$ (per esempio, $K \cap [0, 1/3]$) è una copia in scala di $K$ stesso. La [[Dimensione Frattale|dimensione frattale]] di Cantor è $d = \log 2 / \log 3 \approx 0{,}631$, un valore intermedio tra 0 (un punto isolato) e 1 (un segmento continuo), riflettendo la natura "polverizzata" ma infinitamente ramificata dell'insieme.

> [!info] Approfondimento
> Georg Cantor (1845-1918), matematico tedesco, introdusse questo insieme nel 1883 nel contesto della teoria degli insiemi e della topologia, come esempio di insieme chiuso, non numerabile e di misura nulla. L'insieme di Cantor fu uno dei primi oggetti matematici a sfidare l'intuizione sulla nozione di dimensione e di grandezza.
>
> Topologicamente, l'insieme di Cantor è un sottoinsieme compatto e perfetto di $[0,1]$ (ogni suo punto è punto di accumulazione e appartiene all'insieme stesso), totalmente disconnesso (non contiene alcun intervallo) e omeomorfo al prodotto di una quantità numerabile di copie dello spazio discreto $\{0, 1\}$. Sorprendentemente, è anche omeomorfo al prodotto di due insiemi di Cantor. Come spazio topologico, è omogeneo: da un punto di vista topologico tutti i suoi punti sono indistinguibili, esiste cioè per ogni coppia di punti un omeomorfismo dell'insieme che scambia i due punti. Queste proprietà lo rendono un oggetto fondamentale nella topologia generale e nella teoria della misura.

## Esempi

> [!example] Rappresentazione ternaria
> Ogni punto dell'insieme di Cantor può essere identificato con un numero in $[0,1]$ la cui rappresentazione ternaria (in base 3) non contiene la cifra 1. Per esempio, $1/3 = 0{,}1_3$ non appartiene a $K$, mentre $1/4 = 0{,}020202\ldots_3$ appartiene a $K$.

## Immagini

![[attachments/lezione-04/slide_12_img_005.png|400]]
![[attachments/lezione-04/slide_12_img_006.png|400]]

## Collegamenti

- [[Frattali]]
- [[Dimensione Frattale]]
- [[Box-Counting]]
- [[Self-Similarità]]

## Riferimenti
- Cantor, G. (1883). *Über unendliche, lineare Punktmannigfaltigkeiten*, Mathematische Annalen, 21, 545-591.
- Cantor, G. (1884). *De la puissance des ensembles parfaits de points*, Acta Mathematica, 4, 381-392.
- Falconer, K. (2003). *Fractal Geometry: Mathematical Foundations and Applications*, Wiley.
- Peitgen, H.-O., Jürgens, H. e Saupe, D. (2004). *Chaos and Fractals: New Frontiers of Science*, Springer.
