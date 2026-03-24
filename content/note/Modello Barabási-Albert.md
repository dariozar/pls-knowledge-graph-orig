---
title: "Modello Barabási-Albert"
tags:
  - barabasi-albert
  - reti-scale-free
aliases:
  - "Barabási-Albert Model"
  - "BA Model"
  - "Preferential Attachment"
source: "Lezione 07 - PLS FIS-STAT-SIST-COMPL"
---

# Modello Barabási-Albert

> [!definition] Definizione
> Il **modello Barabási-Albert** (BA) è un modello di crescita delle [[Reti Complesse|reti]] basato sull'**attaccamento preferenziale**: i nuovi nodi che entrano nella rete si connettono con probabilità proporzionale al [[Degree|grado]] dei nodi già esistenti. Ogni nuovo nodo si connette a $m$ nodi esistenti.

Questo meccanismo è noto come *"chi è ricco diventa più ricco"* (*rich get richer*): i nodi con più connessioni hanno più probabilità di ricevere nuove connessioni, generando una distribuzione dei gradi molto disomogenea.

> [!info] Proprietà del modello BA
> - La **distribuzione dei gradi** segue una **legge di potenza** (*power law*): $P(k) \sim k^{-\gamma}$
> - La coda della distribuzione dei gradi decade lentamente
> - Esistono **hub**: nodi con grado significativamente più alto della media
> - Il modello genera reti **scale-free**

## Reti Scale-Free

Le reti generate dal modello BA sono dette **scale-free** (*invarianti di scala*) perché la distribuzione dei gradi a legge di potenza non ha una scala caratteristica: non esiste un "grado tipico" e si osservano nodi con gradi che variano su molti ordini di grandezza.

> [!example] Esempi nel mondo reale
> Molte reti reali mostrano proprietà scale-free:
> - La rete World Wide Web (alcune pagine hanno migliaia di link)
> - Le reti di citazioni scientifiche (alcuni articoli sono citati migliaia di volte)
> - Le reti di interazione proteina-proteina

Questo modello si differenzia profondamente dal [[Modello Erdős-Rényi]], che genera reti con distribuzione di Poisson, e dal [[Modello Watts-Strogatz]], che genera reti small-world.

## Immagini
![[attachments/lezione-07/slide_45_img_060.png|400]]
![[attachments/lezione-07/slide_45_img_061.png|400]]

## Collegamenti
- [[Reti Complesse]]
- [[Modello Erdős-Rényi]]
- [[Modello Watts-Strogatz]]
- [[Degree]]
- [[Assortatività]]
- [[Immunizzazione nelle Reti]]

> [!info] Approfondimento
> Il modello fu proposto nel 1999 da Albert-László Barabási e Réka Albert su *Science* (Emergence of Scaling in Random Networks), segnando una pietra miliare nella scienza delle reti. Il meccanismo dell'attaccamento preferenziale ("chi è ricco diventa più ricco") era stato in realtà anticipato nel 1976 da Derek de Solla Price, che lo chiamò "cumulative advantage" nel contesto delle reti di citazioni scientifiche, e ancor prima nel 1923 da György Pólya. Tuttavia, fu il lavoro di Barabási e Albert a dimostrare la presenza pervasiva di questo meccanismo in reti reali e a coniare il termine "preferential attachment".
>
> La distribuzione dei gradi generata dal modello BA segue una legge di potenza con esponente γ = 3, il che significa che non esiste un "grado tipico" — i nodi con poche connessioni sono molto numerosi, ma esistono anche hub con gradi enormemente superiori alla media. Questa proprietà scale-free conferisce alle reti una robustezza sorprendente contro la rimozione casuale di nodi, ma una vulnerabilità estrema agli attacchi mirati sugli hub. Il modello BA genera inoltre reti con basso coefficiente di clustering (C ~ ln(N)/N), una limitazione superata da modelli successivi come il modello Bianconi-Barabási che introduce un concetto di fitness.

## Riferimenti

- Barabási, A.-L., & Albert, R. (1999). *Emergence of scaling in random networks*. Science, 286(5439), 509-512.
- Price, D. J. de Solla (1976). *A general theory of bibliometric and other cumulative advantage processes*. Journal of the American Society for Information Science, 27(5), 292-306.
- Albert, R., & Barabási, A.-L. (2002). *Statistical mechanics of complex networks*. Reviews of Modern Physics, 74(1), 47-97.
