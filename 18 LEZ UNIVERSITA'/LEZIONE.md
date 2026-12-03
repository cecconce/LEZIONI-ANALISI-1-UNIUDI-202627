# 18 LEZ UNIVERSITA' – Teorema fondamentale dell'algebra, molteplicità, polinomi a coefficienti reali, equazioni in campo complesso

- **Docente:** prof. Lorenzo Freddi – Analisi Matematica 1, Università di Udine, a.a. 2026/27
- **Data della lezione:** 22/10/2026, videolezione ore 13:31 (44 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Ripasso: equazione di secondo grado in $\mathbb{C}$
2. Polinomi di grado $n$ a coefficienti complessi
3. Teorema fondamentale dell'algebra: fattorizzazione in fattori di grado 1
4. Confronto con $\mathbb{R}$: $ax^2 + bx + c = a(x - x_1)(x - x_2)$ solo se $\Delta \ge 0$
5. Molteplicità delle soluzioni
6. Coefficienti reali: se $z$ è soluzione lo è anche $\bar z$ (con dimostrazione)
7. Esercizi: $z^6 - z^3 + 1 = 0$, coniugato di un quoziente, equazioni con modulo e parte reale

## Materiali su Drive (solo link)

- Cartella [ANALISI 1 PROF. LORENZO FREDDI](https://drive.google.com/drive/folders/1OgQIBe9c9f1YIxR2XMhxxLRMG_xvAXVC) – slide del prof. Freddi (numeri complessi)
- Cartella [ANALISI 1](https://drive.google.com/drive/folders/1FPDiiLj8EaTNsb37LCXdhxmXUU1IMb--) – contiene la trascrizione delle videolezioni (lezione del 22/10)

---

## 1. Ripasso: il secondo grado in $\mathbb{C}$

Un'equazione si dice **algebrica** quando è "polinomio $= 0$". Per $az^2 + bz + c = 0$ con $a, b, c \in \mathbb{C}$ anche $\Delta = b^2 - 4ac$ è complesso, e vale la formula $z = \frac{-b + \sqrt{\Delta}}{2a}$ con la radice quadrata complessa (due valori). Se $\Delta$ è reale negativo: $z = \frac{-b \pm i\sqrt{|\Delta|}}{2a}$.

---

## 2. Teorema fondamentale dell'algebra

**I simboli del prof.** Un polinomio di grado $n$ nella variabile complessa $z$:

$$P_n(z) = a_n z^n + a_{n-1} z^{n-1} + \dots + a_1 z + a_0, \qquad a_0, \dots, a_n \in \mathbb{C},\ a_n \neq 0$$

**Teorema.** Esistono $n$ numeri complessi $z_1, \dots, z_n$ tali che

$$P_n(z) = a_n (z - z_1)(z - z_2)\cdots(z - z_n)$$

Cioè ogni polinomio complesso si scrive come prodotto di fattori di grado 1. Non si dimostra in questo corso, ma verrà usato.

**L'idea.** Scrivere il polinomio così vuol dire dire chi sono le soluzioni: se metto $z = z_j$ un fattore si annulla e quindi $P_n(z_j) = 0$.

---

## 3. In $\mathbb{R}$ non sempre si può

**Con i numeri.** Se $ax^2 + bx + c = 0$ (tutto reale) ha due soluzioni $x_1, x_2$ (cioè $\Delta \ge 0$), allora

$$ax^2 + bx + c = a(x - x_1)(x - x_2)$$

Si verifica sostituendo $x_{1,2} = \frac{-b \mp \sqrt\Delta}{2a}$ e svolgendo i prodotti.

**Controesempio.** $x^2 + 1$ ha $\Delta = -4 < 0$: non ci sono soluzioni reali, quindi non si può scrivere come $(x - x_1)(x - x_2)$ con $x_1, x_2$ reali (sarebbero soluzioni). Si dice **irriducibile** in $\mathbb{R}$.

**La differenza.** In $\mathbb{C}$ la fattorizzazione esiste **sempre**: questa è l'importanza del teorema. Per $n = 2$ gli $z_1, z_2$ sono proprio le due soluzioni date dalla formula.

---

## 4. Molteplicità

Gli $z_1, \dots, z_n$ non devono essere distinti.

- $(z - i)^{13}$: polinomio di grado 13 con $z_1 = z_2 = \dots = z_{13} = i$.
- $(z - 3)^2 (z + 2) (z + 1)^3$: grado $2 + 1 + 3 = 6$. Soluzioni: $3$ con **molteplicità** 2, $-2$ con molteplicità 1, $-1$ con molteplicità 3.

La molteplicità è il numero di volte in cui una soluzione compare nella fattorizzazione.

**Riassunto.** In $\mathbb{C}$ ogni equazione algebrica di grado $n$ ha esattamente $n$ soluzioni, **contate con la loro molteplicità** (quindi almeno una e al massimo $n$ distinte).

---

## 5. Polinomi a coefficienti reali: soluzioni coniugate

**Proposizione.** Se $a_0, \dots, a_n \in \mathbb{R}$ e $P(z) = 0$, allora anche $P(\bar z) = 0$.

**L'idea.** Nel secondo grado si vedeva già: con $\Delta < 0$ le due soluzioni $\frac{-b \pm i\sqrt{|\Delta|}}{2a}$ sono una la coniugata dell'altra. La proposizione dice che succede per ogni grado.

**Dimostrazione** (con le proprietà del coniugio della lezione 17). Ipotesi: $P(z) = 0$. Tesi: $P(\bar z) = 0$.

$$P(\bar z) = \sum_{k=0}^{n} a_k \bar z^{\,k} \overset{(3)}{=} \sum_{k=0}^{n} a_k \overline{z^k} \overset{(2)}{=} \sum_{k=0}^{n} \overline{a_k z^k} \overset{(1)}{=} \overline{\sum_{k=0}^{n} a_k z^k} = \overline{P(z)} = \bar 0 = 0$$

- (3): $\bar z^{\,k} = \overline{z^k}$;
- (2): $a_k$ è **reale**, quindi $a_k \overline{w} = \overline{a_k w}$ (qui serve l'ipotesi sui coefficienti);
- (1): somma dei coniugati = coniugato della somma.

Il prof la chiama "un giochetto di logica": la dimostrazione è una riga.

---

## 6. Esercizi visti in aula (con le idee del prof)

**$z^6 - z^3 + 1 = 0$.** Ci aspettiamo 6 soluzioni contate con molteplicità. Non c'è una formula per il grado 6, e non è un problema di radici n-esime (lo sarebbe $z^6 + 1 = 0$, cioè le radici seste complesse di $-1$). **Idea:** porre $w = z^3$:

$$w^2 - w + 1 = 0, \qquad z^3 = w$$

Si risolve prima l'equazione di secondo grado in $w$, poi si prendono le radici cubiche di ciascuna soluzione. Alla fine si può verificare sostituendo.

**Coniugato di $z = \dfrac{2 - 3i}{1 - i}$.** Non è scritto in forma algebrica, quindi non si può "cambiare segno" a caso al numeratore e al denominatore. Prima si scrive $z = x + iy$, poi $\bar z = x - iy$.

**Un'equazione con il modulo** (testo sulle slide, trascrizione incerta). Non è un polinomio, perché contiene $|z|$. Si può usare la forma algebrica ($|z|^2 = x^2 + y^2$, poi parti reali e immaginarie uguali) oppure le coordinate polari.

**$\operatorname{Re}\!\left(z^5 \bar z - z^4\right) = 0$.** Anche questa non è un polinomio. Il prof imposta così:

- raccolgo $z^4$: $\operatorname{Re}\!\big(z^4 (z\bar z - 1)\big) = 0$;
- $z\bar z = |z|^2$ è **reale**, quindi $|z|^2 - 1$ esce dalla parte reale: $(|z|^2 - 1)\operatorname{Re}(z^4) = 0$;
- prodotto nullo: $|z| = 1$ (tutta la circonferenza unitaria è soluzione) **oppure** $\operatorname{Re}(z^4) = 0$.

**Un esercizio con $z^n$ generico** (testo sulle slide): il suggerimento è usare le coordinate polari.

---

## Esercizi proposti dal prof (da fare)

- Verificare $ax^2 + bx + c = a(x - x_1)(x - x_2)$ sostituendo la formula risolutiva.
- Risolvere $z^6 - z^3 + 1 = 0$ con la sostituzione $w = z^3$ e verificare le soluzioni.
- Scrivere in forma algebrica $\frac{2 - 3i}{1 - i}$ e trovarne il coniugato.
- Risolvere l'equazione con il modulo delle slide.
- Finire $\operatorname{Re}(z^5\bar z - z^4) = 0$: trovare gli $z$ con $\operatorname{Re}(z^4) = 0$.
- L'ultimo esercizio delle slide, in coordinate polari.
