# 21 LEZ UNIVERSITA' – Unioni e intersezioni di aperti, insiemi chiusi, intorni, chiusura e punti aderenti, punti di accumulazione

- **Docente:** prof. Lorenzo Freddi – Analisi Matematica 1, Università di Udine, a.a. 2026/27
- **Data della lezione:** 27/10/2026, videolezioni ore 8:31 (1 h 10 min) e ore 9:51 (27 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Ripasso: punti interni e insiemi aperti
2. Lemma: l'unione di una famiglia qualunque di aperti è aperta (con dimostrazione)
3. Intersezioni: un controesempio infinito; le intersezioni finite sono aperte
4. Insiemi chiusi: definizione tramite il complementare, esempi
5. Unioni e intersezioni di chiusi (leggi di De Morgan)
6. Intorni di un punto e famiglia degli intorni $\mathcal{U}(x_0)$
7. Chiusura di un insieme e punti aderenti
8. Esempio: la chiusura di $\mathbb{Q}$ è $\mathbb{R}$; insiemi densi
9. Punti di accumulazione e punti isolati; esempio $\{1/n\}$

## Materiali su Drive (solo link)

- Cartella [ANALISI 1 PROF. LORENZO FREDDI](https://drive.google.com/drive/folders/1OgQIBe9c9f1YIxR2XMhxxLRMG_xvAXVC) – slide del prof. Freddi (topologia della retta reale)
- Cartella [ANALISI 1](https://drive.google.com/drive/folders/1FPDiiLj8EaTNsb37LCXdhxmXUU1IMb--) – contiene la trascrizione delle videolezioni (lezione del 27/10)

---

## 1. Ripasso

- $(x_0 - \varepsilon, x_0 + \varepsilon)$ con $\varepsilon > 0$ è l'**$\varepsilon$-intorno** di $x_0$.
- $x_0 \in A$ è **interno** se c'è un $\varepsilon$-intorno di $x_0$ tutto contenuto in $A$.
- $A$ è **aperto** se è vuoto o se ogni suo punto è interno. Esempi: $\emptyset$, $\mathbb{R}$, gli intervalli aperti. $[a, b]$ non è aperto ($b$ non è interno); togliendo gli estremi lo diventa.

---

## 2. L'unione di aperti è aperta

**Lemma.** Se $\{A_i\}_{i \in I}$ è una famiglia qualunque di aperti ($I$ insieme di indici qualsiasi, anche infinito), allora $\bigcup_{i \in I} A_i$ è aperto.

**Dimostrazione** (usa solo le definizioni).

- Se tutti gli $A_i$ sono vuoti, l'unione è vuota, quindi aperta.
- Altrimenti prendo $x_0 \in \bigcup A_i$. Allora esiste un indice $i_0$ con $x_0 \in A_{i_0}$.
- $A_{i_0}$ è aperto per ipotesi, quindi $x_0$ è interno ad $A_{i_0}$: esiste $\varepsilon > 0$ con $(x_0 - \varepsilon, x_0 + \varepsilon) \subseteq A_{i_0}$.
- Ma $A_{i_0} \subseteq \bigcup A_i$, quindi lo stesso intorno sta nell'unione: $x_0$ è interno all'unione.

Ogni punto dell'unione è interno, quindi l'unione è aperta. $\square$

**Esempio di famiglia infinita.** $A_i = (-i, i^2)$, $i \in \mathbb{N} \setminus \{0\}$: $A_1 = (-1, 1)$, $A_2 = (-2, 4)$, … L'unione è tutto $\mathbb{R}$.

---

## 3. Le intersezioni: solo finite

**Controesempio.** $A_i = \left(-\frac1i, \frac1i\right)$, $i \ge 1$: intervalli aperti centrati in $0$ sempre più stretti.

- L'unione è $A_1 = (-1, 1)$ (il più grande li contiene tutti): aperta, ma non tutto $\mathbb{R}$.
- L'intersezione contiene i punti che stanno in **tutti** gli $A_i$. Se $x_0 \neq 0$, per $i$ abbastanza grande $\frac1i < |x_0|$ e $x_0 \notin A_i$. Resta solo lo $0$:

$$\bigcap_{i \ge 1} \left(-\tfrac1i, \tfrac1i\right) = \{0\}$$

$\{0\}$ non è aperto: nessun intorno $(-\varepsilon, \varepsilon)$ sta dentro un insieme fatto da un solo punto.

**Proposizione.** L'intersezione di un numero **finito** di aperti è aperta. (Esercizio: adattare la dimostrazione del lemma; con un numero finito di insiemi non "ci si stringe" attorno a un punto.)

---

## 4. Insiemi chiusi

**Definizione.** $C \subseteq \mathbb{R}$ è **chiuso** se il suo complementare $\mathbb{R} \setminus C$ è aperto.

Attenzione: la definizione non dice "chiuso = non aperto".

**Conseguenza** (il prof la fa emergere da una domanda in aula): $A$ è aperto $\iff$ $\mathbb{R} \setminus A$ è chiuso, perché il complementare del complementare è l'insieme di partenza.

**Esempi.**

| insieme | complementare | conclusione |
|---|---|---|
| $\mathbb{R}$ | $\emptyset$ (aperto) | $\mathbb{R}$ è chiuso |
| $\emptyset$ | $\mathbb{R}$ (aperto) | $\emptyset$ è chiuso |
| $\mathbb{R} \setminus (a, b) = (-\infty, a] \cup [b, +\infty)$ | $(a, b)$ (aperto) | chiuso |
| $[a, b]$ | $(-\infty, a) \cup (b, +\infty)$: unione di aperti | $[a, b]$ è chiuso |
| $(0, 1]$ | $(-\infty, 0] \cup (1, +\infty)$: $0$ non è interno, non aperto | $(0, 1]$ non è chiuso |

Quindi $\emptyset$ ed $\mathbb{R}$ sono **sia aperti sia chiusi**; gli intervalli aperti sono aperti, quelli chiusi sono chiusi, $(0, 1]$ non è né aperto né chiuso: la terminologia è coerente.

---

## 5. Unioni e intersezioni di chiusi

Per i chiusi le proprietà si scambiano:

- l'intersezione di una famiglia **qualunque** di chiusi è chiusa;
- l'unione di un numero **finito** di chiusi è chiusa (le unioni infinite possono non esserlo).

**Perché.** Passando al complementare unione e intersezione si scambiano (leggi di De Morgan):

$$\mathbb{R} \setminus \bigcup_i A_i = \bigcap_i (\mathbb{R} \setminus A_i), \qquad \mathbb{R} \setminus \bigcap_i A_i = \bigcup_i (\mathbb{R} \setminus A_i)$$

**Consiglio del prof.** A lezione si dicono le idee e le cose più importanti; molte proprietà si scoprono studiando, e fare domande aiuta a scoprirle già in aula.

---

## 6. Intorni

**Definizione.** Dato $x_0 \in \mathbb{R}$, un insieme $U \subseteq \mathbb{R}$ è un **intorno** di $x_0$ se esiste un aperto $A$ con

$$x_0 \in A \subseteq U$$

(l'inclusione non è stretta: si può avere $A = U$).

**Esempi di intorni di $x_0$.**

- Gli $\varepsilon$-intorni (si prende $A = U$): la terminologia è coerente.
- Ogni aperto che contiene $x_0$, anche non simmetrico e non intervallo.
- Ogni insieme che contiene un intorno di $x_0$ (anche un chiuso): se $U$ è intorno e $V \supseteq U$, l'aperto che sta in $U$ sta anche in $V$.
- Unioni di intorni e intersezioni **finite** di intorni (le intersezioni infinite possono non esserlo).

**I simboli del prof.** $\mathcal{U}(x_0)$ (U corsivo) è la **famiglia di tutti gli intorni** di $x_0$: i suoi elementi sono sottoinsiemi di $\mathbb{R}$. "$U \in \mathcal{U}(x_0)$" si legge "$U$ è un intorno di $x_0$".

---

## 7. Chiusura e punti aderenti

**L'idea.** $(a, b]$ non è chiuso; "chiuderlo" vuol dire passare a $[a, b]$, che è il **più piccolo chiuso che lo contiene**, oppure l'intersezione di tutti i chiusi che lo contengono.

**Definizione.** La **chiusura** di $A \subseteq \mathbb{R}$ è

$$\bar A := \bigcap \{C : C \text{ chiuso},\ C \supseteq A\} = \min\{C : C \text{ chiuso},\ C \supseteq A\}$$

(il minimo rispetto all'inclusione, che è una relazione d'ordine).

**Definizione.** $x \in \mathbb{R}$ è **aderente** ad $A$ se

$$U \cap A \neq \emptyset \qquad \forall\, U \in \mathcal{U}(x)$$

cioè ogni intorno di $x$ contiene punti di $A$. I punti "lontani" da $A$ non sono aderenti (c'è un intorno che non tocca $A$); i punti di $A$ lo sono sempre ($x$ stesso sta in $U \cap A$); anche gli estremi di un intervallo lo sono.

**Teorema.** $x \in \bar A \iff x$ è aderente ad $A$. Cioè la chiusura è l'insieme dei punti aderenti.

La dimostrazione è sulle slide; il prof la salta. **Sull'esame:** nella parte di teoria chiede le dimostrazioni solo di una **lista di 14 teoremi**. Le cose più importanti sono le **definizioni** (senza, non si capisce di cosa si parla) e gli **enunciati** (sono gli attrezzi per risolvere i problemi); le dimostrazioni servono a convincersi e fanno da esercizio.

---

## 8. La chiusura di $\mathbb{Q}$

$\mathbb{R}$ è un chiuso che contiene $\mathbb{Q}$, ma è il più piccolo? Più facile usare il teorema: quali $x \in \mathbb{R}$ sono aderenti a $\mathbb{Q}$?

**Il ragionamento.** Sia $U$ un intorno di $x$. Contiene un aperto $A \ni x$, e $x$ è interno ad $A$: c'è $(x - \varepsilon, x + \varepsilon) \subseteq U$. Per la **densità di $\mathbb{Q}$ in $\mathbb{R}$** (tra due reali $a < b$ c'è sempre un razionale) questo intervallo contiene un razionale. Quindi $U \cap \mathbb{Q} \neq \emptyset$ per ogni intorno: ogni reale è aderente.

$$\bar{\mathbb{Q}} = \mathbb{R}, \qquad \overline{\mathbb{R} \setminus \mathbb{Q}} = \mathbb{R}$$

(anche gli irrazionali sono densi, stesso ragionamento).

**Definizione.** $D \subseteq \mathbb{R}$ è **denso** in $\mathbb{R}$ se $\bar D = \mathbb{R}$.

---

## 9. Punti di accumulazione

**Definizione.** $x \in \mathbb{R}$ è **di accumulazione** per $A$ se

$$U \cap (A \setminus \{x\}) \neq \emptyset \qquad \forall\, U \in \mathcal{U}(x)$$

cioè ogni intorno di $x$ contiene punti di $A$ **diversi da $x$**. È poco più che "aderente", ma con grandi conseguenze. L'insieme dei punti di accumulazione si indica con $A'$. Un punto di $A$ che non è di accumulazione si dice **isolato**.

**Esempio.** $A = \left\{\frac1n : n \in \mathbb{N},\ n \neq 0\right\} = \left\{1, \frac12, \frac13, \dots\right\}$.

- $1$ è aderente, ma con un intorno abbastanza piccolo $U \cap A = \{1\}$; togliendo $1$ resta il vuoto: **isolato**. Lo stesso per $\frac12, \frac13, \dots$: tutti i punti di $A$ sono isolati.
- $0 \notin A$, ma ogni intorno di $0$ contiene un $(-\varepsilon, \varepsilon)$, e per $n$ abbastanza grande $\frac1n < \varepsilon$: dentro ci sono punti di $A$. Quindi $0$ è di accumulazione, ed è l'unico: $A' = \{0\}$.

Un punto di accumulazione **non deve per forza appartenere** ad $A$. Il nome è coerente: i punti di $A$ si accumulano verso $0$.

**Perché conta.** Nella definizione di limite il punto verso cui si fa il limite dovrà essere di accumulazione: devono esserci punti dell'insieme che gli si avvicinano sempre di più.

---

## Esercizi proposti dal prof (da fare)

- Trovare una famiglia infinita di aperti la cui unione non sia tutto $\mathbb{R}$.
- Dimostrare che l'intersezione di un numero finito di aperti è aperta.
- Verificare con De Morgan le proprietà di unioni e intersezioni di chiusi; trovare un'unione infinita di chiusi che non è chiusa.
- Verificare che le intersezioni finite di intorni sono intorni.
- Verificare che la chiusura è il minimo chiuso che contiene $A$, e che $A$ è chiuso $\iff A = \bar A$.
- Dimostrare il teorema "$x \in \bar A \iff x$ aderente" (dimostrazione sulle slide).
- Tabella delle slide: verificare l'insieme dei punti di accumulazione degli insiemi indicati, più l'esercizio che segue.
