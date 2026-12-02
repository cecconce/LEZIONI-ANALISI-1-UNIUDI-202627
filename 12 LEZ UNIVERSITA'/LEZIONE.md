# 12 LEZ UNIVERSITA' – Relazioni d'ordine, massimo e minimo, maggioranti e minoranti, estremo superiore e inferiore

- **Docente:** prof. Lorenzo Freddi – Analisi Matematica 1, Università di Udine, a.a. 2026/27
- **Data della lezione:** 14/10/2026, videolezioni ore 8:29 (1 h) e ore 9:40 (40 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Cerchio, circonferenza, disco: le parole in italiano e in inglese
2. Relazioni tra due insiemi; le funzioni come relazioni particolari
3. Relazioni d'ordine: riflessiva, transitiva, antisimmetrica
4. Ordine totale e ordine parziale
5. Massimo e minimo di un insieme
6. Maggioranti e minoranti, insiemi limitati
7. Estremo superiore ed estremo inferiore

## Materiali su Drive (solo link)

- Cartella [ANALISI 1 PROF. LORENZO FREDDI](https://drive.google.com/drive/folders/1OgQIBe9c9f1YIxR2XMhxxLRMG_xvAXVC) – slide del prof. Freddi
- Cartella [ANALISI 1](https://drive.google.com/drive/folders/1FPDiiLj8EaTNsb37LCXdhxmXUU1IMb--) – contiene la trascrizione delle videolezioni (lezione del 14/10)

---

## 1. Una nota sulle parole

In italiano "cerchio" comprende l'interno e "circonferenza" è il bordo. In inglese *circle* è il **bordo**, *circumference* è la sua **lunghezza**, l'interno si chiama *disk* o *ball*. Nei testi di matematica si usa sempre più la terminologia inglese, quindi si parlerà di **palle** o dischi.

Il prof accenna anche a funzioni trigonometriche costruite su insiemi diversi dal cerchio, utili per esempio per una barca a vela, che non fa la stessa velocità in tutte le direzioni.

---

## 2. Relazioni

**L'idea.** Una funzione associa a ogni $x$ **un solo** $y$. Una relazione è più libera: un $x$ può essere legato a tanti $y$, a uno solo o a nessuno.

**I simboli del prof.** Dati $A, B$ non vuoti, una **relazione** tra $A$ e $B$ è un qualunque sottoinsieme

$$R \subseteq A \times B, \qquad (a, b) \in R \ \text{ si scrive anche } \ a\,R\,b \quad (\text{"$a$ è in relazione con $b$"})$$

Se $A = B$ si parla di relazione **in** $A$.

**Con i numeri.** $A = \{1, 2, 3\}$ e $M = \{(1,2), (1,3), (2,3)\}$.

- $M$ è una relazione in $A$: è il **minore stretto**, cioè $(x, y) \in M \iff x < y$.
- $M$ **non** è una funzione: a $1$ corrispondono due valori diversi, $2$ e $3$.
- Aggiungendo $(1,1), (2,2), (3,3)$ si ottiene il **minore o uguale**.

**Altri esempi.**

- il cerchio e il disco nel piano sono relazioni in $\mathbb{R}$, ma non funzioni
- una retta verticale è una relazione ma non una funzione (di $x$)
- il parallelismo e la perpendicolarità tra rette
- l'**inclusione** $X \subseteq Y$ in $\mathcal{P}(U)$, dove $U$ è un insieme universo fissato
- ogni funzione: è una relazione in cui per ogni $x \in A$ esiste **un unico** $y \in B$ con $(x, y)$ nella relazione

**Nel piano.** In $\mathbb{R}$ la relazione $x \le y$ è il semipiano che sta **sopra** la bisettrice $y = x$ (bisettrice compresa); $x = y$ è la bisettrice stessa.

---

## 3. Relazioni d'ordine

**L'idea.** Sono le relazioni che si comportano come "$\le$".

**I simboli del prof.** $R$ è **d'ordine** in $A$ se per ogni $x, y, z \in A$:

1. **riflessiva:** $x\,R\,x$ (nel disegno: $R$ contiene la diagonale)
2. **transitiva:** $x\,R\,y$ e $y\,R\,z \ \Rightarrow\ x\,R\,z$
3. **antisimmetrica:** $x\,R\,y$ e $y\,R\,x \ \Rightarrow\ x = y$

| Relazione | D'ordine? | Perché |
|---|:-:|---|
| $\le$ in $\mathbb{R}$ | sì | |
| $<$ in $\mathbb{R}$ | no | non è riflessiva |
| $\subseteq$ in $\mathcal{P}(U)$ | sì | |
| inclusione stretta | no | non è riflessiva |
| uguaglianza $x = y$ | sì | |
| $\le$ con aggiunto un "quadrato" sotto la bisettrice | no | salta l'antisimmetria |

Un insieme con una relazione d'ordine (simbolo generico $\preceq$, si legge "precede") si dice **insieme ordinato**.

---

## 4. Ordine totale

**I simboli del prof.** L'ordine è **totale** se due elementi sono sempre confrontabili: per ogni $x, y$ vale $x \preceq y$ oppure $y \preceq x$.

- $\le$ in $\mathbb{R}$: **totale**.
- Uguaglianza: non totale ($1$ e $2$ non sono uguali).
- Inclusione: non totale. Due insiemi possono non essere contenuti l'uno nell'altro: non sono confrontabili.

---

## 5. Massimo e minimo

**I simboli del prof.** $\bar a$ è **massimo** di $A$ se $\bar a \in A$ e $a \preceq \bar a$ per ogni $a \in A$. È **minimo** se $\bar a \in A$ e $\bar a \preceq a$ per ogni $a \in A$. **Devono appartenere all'insieme.**

| Insieme (in $\mathbb{R}$ con $\le$) | Massimo | Minimo |
|---|:-:|:-:|
| $]a, b]$ | $b$ | non esiste ($a$ è fuori) |
| $\mathbb{N}$ (parte da $0$) | non esiste | $0$ |
| $\mathbb{Z}$ | non esiste | non esiste |
| $\left\{\frac1n : n \in \mathbb{N},\ n \neq 0\right\}$ | $1$ | non esiste ($0$ non è raggiunto) |

---

## 6. Maggioranti e minoranti

**L'idea.** Un maggiorante è un "tetto": sta sopra tutti gli elementi, ma **può stare fuori** dall'insieme.

**I simboli del prof.** Sia $A \subseteq X$, con $X$ ordinato (di solito $X = \mathbb{R}$).

- $x \in X$ è **maggiorante** di $A$ se $a \le x$ per ogni $a \in A$; se ne esiste almeno uno, $A$ è **limitato superiormente**.
- $x \in X$ è **minorante** di $A$ se $x \le a$ per ogni $a \in A$; se ne esiste almeno uno, $A$ è **limitato inferiormente**.

**Con i numeri.** $A = \left\{1, \frac12, \frac13, \dots\right\}$: i maggioranti sono $[1, +\infty[$, i minoranti sono $]-\infty, 0]$.

**Osservazione.** $x$ è massimo di $A$ $\iff$ $x$ è maggiorante di $A$ e $x \in A$. Lo stesso per minimo e minoranti.

---

## 7. Estremo superiore e inferiore

**L'idea.** $0$ non è il minimo di $\{1, \frac12, \frac13, \dots\}$, ma è il **più grande dei minoranti**. Merita un nome.

**I simboli del prof.**

$$\sup A := \text{minimo dei maggioranti di } A, \qquad \inf A := \text{massimo dei minoranti di } A \qquad (\text{se esistono})$$

- Se $M = \sup A$: allora $M \in A \iff M = \max A$.
- Se $m = \inf A$: allora $m \in A \iff m = \min A$.

| Insieme | $\inf$ | $\min$ | $\sup$ | $\max$ |
|---|:-:|:-:|:-:|:-:|
| $[a, b]$ | $a$ | $a$ | $b$ | $b$ |
| $]a, b[$ | $a$ | no | $b$ | no |
| $]a, b]$ | $a$ | no | $b$ | $b$ |
| $\mathbb{N}$ | $0$ | $0$ | nessuno in $\mathbb{R}$ (si può porre $+\infty$) | no |

**A cosa serve.** Massimo e minimo possono mancare; in $\mathbb{R}$, invece, gli estremi superiore e inferiore ci saranno sempre (eventualmente infiniti). In $\mathbb{Q}$ no: se ne parla nella lezione 14.

---

## Esercizi proposti dal prof (da fare)

- Sia $A$ un insieme di due elementi: scrivere **tutte** le relazioni d'ordine in $A$ e vedere se ce ne sono altre oltre a quelle già note.
- Dimostrare in generale (per un qualunque $A \subseteq X$) le due proposizioni che legano $\sup$ e $\max$, $\inf$ e $\min$.
- Completare l'esercizio delle slide su $\sup$, $\inf$, $\max$, $\min$ con gli insiemi rimasti (trascrizione incerta sul testo degli insiemi).
