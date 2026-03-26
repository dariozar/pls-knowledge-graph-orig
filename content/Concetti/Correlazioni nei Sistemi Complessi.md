---
title: "Correlazioni nei Sistemi Complessi"
tags:
  - correlazioni
  - sistemi-finanziari
  - clustering-gerarchico
aliases:
  - "Correlazioni"
  - "Stock Correlations"
source: "Lezione 01 - PLS FIS-STAT-SIST-COMPL"
---

# Correlazioni nei Sistemi Complessi

> [!definition] Definizione
> Le correlazioni nei sistemi complessi si riferiscono allo studio del comportamento collettivo di un insieme di N componenti, come ad esempio azioni quotate simultaneamente in un mercato finanziario. Per ogni coppia di componenti si può calcolare il coefficiente di correlazione di Pearson, che misura la dipendenza lineare tra le loro serie temporali.

Consideriamo il caso di un mercato azionario: sia S(t) il prezzo di un'azione e r(t) i rendimenti calcolati come variazioni percentuali del prezzo. Studiare il comportamento collettivo di un insieme di N azioni simultaneamente scambiate in un certo mercato azionario può essere fatto considerando, per ogni coppia di azioni, il coefficiente di correlazione di Pearson, che quantifica quanto due serie temporali si muovono insieme.

La matrice di correlazione risultante contiene informazioni preziose ma complesse da interpretare direttamente, soprattutto quando N è grande. Per questo motivo è utile utilizzare tecniche di filtraggio dell'informazione.

## Struttura Gerarchica

> [!info] Clustering Gerarchico
> Al fine di studiare le caratteristiche fondamentali del sistema, è utile utilizzare delle tecniche di filtraggio dell'informazione, come ad esempio tecniche di clustering gerarchico. Queste tecniche permettono di raggruppare le componenti del sistema in base alla similarità delle loro correlazioni.

Una tecnica fondamentale è il **dendrogramma** (o albero gerarchico), che rappresenta visivamente la struttura di raggruppamento delle componenti. In questo caso l'informazione sul sistema è molto più sinteticamente rappresentata e la gerarchia tra gli elementi del sistema è chiaramente visibile. Il dendrogramma permette di identificare gruppi di azioni che tendono a muoversi in modo simile, rivelando strutture nascoste nei dati di mercato.

Questo approccio è strettamente connesso allo studio delle [[Reti e Topologia|reti]], poiché la matrice di correlazione può essere interpretata come una rete in cui i nodi sono le azioni e i legami sono le correlazioni tra di esse.

## Immagini

![[attachments/lezione-01/slide_23_img_025.png|400]]
*Prezzi azionari S(t) e rendimenti r(t): base per il calcolo delle correlazioni*

## Collegamenti
- [[Sistemi Complessi]]
- [[Reti e Topologia]]
- [[Fenomeni Collettivi]]
- [[Herding]]

> [!info] Approfondimento
> Lo studio delle correlazioni nei mercati finanziari ha ricevuto un impulso decisivo dal lavoro di Laloux, Cizeau, Bouchaud e Potters (1999), che mostrarono come la matrice di correlazione degli rendimenti azionari contenga un unico autovalore dominante (associato al "mercato") immerso in un rumore quasi bianco. Questo risultato, basato sulla teoria delle matrici random di Wigner, dimostra che la maggior parte della struttura di correlazione nei mercati è compatibile con fluttuazioni casuali, salvo una componente sistematica legata al mercato complessivo.
>
> Il clustering gerarchico applicato alla matrice di correlazione permette di rivelare strutture organizzate nascoste nei dati di mercato. Il dendrogramma risultante raggruppa le azioni in base alla similarità delle loro correlazioni, spesso riproducendo raggruppamenti settoriali (banche, tecnologia, energia) che riflettono la struttura economica sottostante. Questo approccio è alla base della costruzione di portafogli "min-variance" e di strategie di allocazione basate sulla topologia della rete di correlazioni. La connessione tra matrici di correlazione e teoria delle reti ha aperto un campo di ricerca noto come "finanza di rete", che studia come le interconnessioni tra agenti finanziari possano generare fragilità sistemica.

## Riferimenti

- Laloux, L., Cizeau, P., Bouchaud, J.-P., & Potters, M. (1999). "Noise Dressing of Financial Correlation Matrices". *Physical Review Letters*, 83(7), 1467.
- Mantegna, R. N. & Stanley, H. E. (2000). *An Introduction to Econophysics*. Cambridge University Press.
- Tumminello, M., Aste, T., Di Matteo, T., & Mantegna, R. N. (2005). "A tool for filtering information in complex systems". *PNAS*, 102(30), 10421-10426.
