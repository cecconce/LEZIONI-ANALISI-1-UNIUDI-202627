# 25 LEZ UNIVERSITA' – Limiti destro e sinistro, limiti di funzioni monotone, permanenza del segno, algebra dei limiti

- **Docente:** prof. Lorenzo Freddi – Analisi Matematica 1, Università di Udine, a.a. 2026/27
- **Data della lezione:** 03/11/2026, videolezioni ore 8:30 (circa 1 h 9 min) e ore 9:50 (circa 26 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Esempio guida: $\lim_{x\to0} \frac1x$ non esiste, ma esistono i limiti delle restrizioni
2. Limite destro e limite sinistro: definizione come limite di una restrizione
3. La funzione segno $\operatorname{sgn} x = \frac{x}{|x|}$
4. Il limite esiste $\iff$ esistono limite destro e sinistro e sono uguali
5. Limiti destro e sinistro delle funzioni monotone (sup e inf)
6. Teorema della permanenza del segno
7. Calcolo dei limiti: limite di somma, prodotto, quoziente; operazioni in $\overline{\mathbb{R}}$ e forme indeterminate
8. Il caso $\frac{1}{0}$: quando viene $+\infty$, $-\infty$ o non esiste
9. Lemma: $\lim f = 0 \iff \lim |f| = 0$

## Materiali su Drive (solo link)

- Cartella [ANALISI 1 PROF. LORENZO FREDDI](https://drive.google.com/drive/folders/1OgQIBe9c9f1YIxR2XMhxxLRMG_xvAXVC) – slide del prof. Freddi (limiti)
- Cartella [ANALISI 1](https://drive.google.com/drive/folders/1FPDiiLj8EaTNsb37LCXdhxmXUU1IMb--) – contiene la trascrizione delle videolezioni (lezione del 03/11)

---

## 1. L'esempio di $1/x$

**L'idea.** $f(x) = \frac1x$ ha dominio $\mathbb{R}\setminus\{0\} = (-\infty, 0) \cup (0, +\infty)$; $0$ non è nel dominio ma è un suo punto di accumulazione, quindi ha senso chiedersi se esiste $\lim_{x\to0} \frac1x$.

- Se mi avvicino a $0$ con le $x$ positive, i valori crescono senza limite: mi aspetto $+\infty$.
- Se mi avvicino con le $x$ negative, i valori scendono: mi aspetto $-\infty$.
- Una funzione non può avere due limiti diversi, quindi **sull'intero dominio il limite non esiste**.

Se però **restringo** la funzione a $(0, +\infty)$ (oppure a $(-\infty, 0)$), $0$ resta punto di accumulazione del nuovo dominio e il limite c'è: $+\infty$ (oppure $-\infty$).

---

## 2. Limite destro e limite sinistro

**I simboli del prof.** Siano $f : A \to \mathbb{R}$ e $x_0$ punto di accumulazione di $A \cap (x_0, +\infty)$. Il **limite destro** è il limite della restrizione:

$$\lim_{x\to x_0^+} f(x) := \lim_{x\to x_0} f|_{A\cap(x_0,+\infty)}(x)$$

Il "$+$" in $x_0^+$ è solo un modo veloce per dire "restringo agli $x > x_0$". Attenzione: la condizione giusta non è che $x_0$ sia di accumulazione per $A$, ma per il **dominio della restrizione**.

**Con $L \in \mathbb{R}$ la definizione diventa:**

$$\forall \varepsilon > 0\ \exists \delta > 0 : \quad L - \varepsilon < f(x) < L + \varepsilon \quad \forall x \in A,\ x_0 < x < x_0 + \delta$$

Rispetto alla definizione "senza segno" cambia solo una cosa: invece di $x_0 - \delta < x < x_0 + \delta$, $x \ne x_0$, basta scrivere $x_0 < x < x_0 + \delta$, perché sto già guardando solo gli $x$ a destra. Il **limite sinistro** $\lim_{x\to x_0^-}$ è del tutto analogo, con la restrizione a $A \cap (-\infty, x_0)$ e la condizione $x_0 - \delta < x < x_0$.

---

## 3. La funzione segno

$$\operatorname{sgn} x = \frac{x}{|x|} = \begin{cases} 1 & x > 0 \\ -1 & x < 0 \end{cases} \qquad \text{dominio } \mathbb{R}\setminus\{0\}$$

Restituisce solo il segno di $x$. Ristretta alle $x > 0$ è costante $1$, ristretta alle $x < 0$ è costante $-1$, quindi

$$\lim_{x\to0^+} \operatorname{sgn} x = 1, \qquad \lim_{x\to0^-} \operatorname{sgn} x = -1$$

mentre il limite "senza segno" non esiste: avvicinandomi a $0$ saltando di qua e di là, i valori oscillano tra $1$ e $-1$ (il prof gioca sulle parole: "limite senza segno della funzione segno").

---

## 4. Limite e limiti destro/sinistro

**Teorema.** Se $x_0$ è di accumulazione sia per $A \cap (x_0, +\infty)$ sia per $A \cap (-\infty, x_0)$, allora per $L \in \overline{\mathbb{R}}$

$$\lim_{x\to x_0} f(x) = L \iff \lim_{x\to x_0^-} f(x) = \lim_{x\to x_0^+} f(x) = L$$

Si dimostra scrivendo le definizioni: se la condizione vale a sinistra e a destra di $x_0$, vale in tutto l'intorno.

**A cosa serve.** È un modo semplice per dimostrare che un limite **non esiste**: se i limiti destro e sinistro esistono ma sono diversi (come per $\operatorname{sgn}$ e per $1/x$), il limite non può esistere. Il prof suggerisce di provare con $\lim_{x\to0} \frac{1}{\sin x}$.

---

## 5. Funzioni monotone

**L'idea.** Una funzione crescente può avere un "salto" in $x_0$ (una discontinuità): il limite in $x_0$ allora non esiste, ma i limiti destro e sinistro sì, proprio come per le successioni monotone.

**I simboli del prof.** Se $f$ è **crescente**:

$$\lim_{x\to x_0^-} f(x) = \sup\{f(x) : x \in A,\ x < x_0\}, \qquad \lim_{x\to x_0^+} f(x) = \inf\{f(x) : x \in A,\ x > x_0\}$$

Avvicinandomi a $x_0$ da sinistra i valori salgono verso l'estremo superiore (che c'è sempre, anche se il massimo può mancare); da destra scendono verso l'estremo inferiore. Se c'è il salto, $L^- \neq L^+$. Per $f$ **decrescente** sup e inf si scambiano (da ricavare per esercizio).

---

## 6. Permanenza del segno

**Teorema.** Siano $f : A \to \mathbb{R}$, $x_0$ di accumulazione per $A$ e $\lim_{x\to x_0} f(x) = L > 0$ (anche $L = +\infty$). Allora esiste un intorno $U$ di $x_0$ tale che

$$f(x) > 0 \qquad \forall x \in U \cap A,\ x \neq x_0$$

**L'idea.** Se una funzione ha limite positivo, vicino a $x_0$ è positiva. Nel punto $x_0$ stesso può valere qualunque cosa, anche un numero negativo: il valore in $x_0$ non conta per il limite.

**Dimostrazione (suggerita come esercizio).** Distinguere $L \in \mathbb{R}$ da $L = +\infty$. Nel caso finito, scrivere la definizione con $\varepsilon = |L| > 0$: quello che si ottiene contiene già la tesi.

---

## 7. Calcolo dei limiti: l'algebra dei limiti

**Il problema.** Verificare i limiti con la definizione richiede lunghi calcoli. Servono teoremi che permettano di **calcolarli**.

**Esercizio di base** (con $f, g : A \to \mathbb{R}$, $x_0$ di accumulazione per $A$):

1. se $f \to \alpha \in \mathbb{R}$ e $g \to \beta \in \mathbb{R}$, allora $f + g \to \alpha + \beta$;
2. se $f \to +\infty$ e $g \to \beta \in \mathbb{R}$, allora $f + g \to +\infty$;
3. se $f \to +\infty$ e $g \to -\infty$ non si può dire nulla.

Si dimostrano scrivendo le definizioni (buona pratica).

**Operazioni in $\overline{\mathbb{R}}$.** La somma è definita solo in $\mathbb{R}$: $+\infty$ non è un numero reale. Per ricordare il punto 2 si **estende** l'operazione ponendo per definizione $+\infty + \beta = +\infty$. Nel caso 3 invece non si definisce nulla, perché il risultato non è sempre lo stesso.

**Perché $+\infty - \infty$ è indeterminata.** Con $f(x) = \frac{1}{x^2}$ e $g(x) = -\frac{1}{x^2}$ per $x \to 0$: la somma è $0$. Con $f(x) = \frac{1}{x^2} + c$ la somma è $c$. Stesse ipotesi, risultati diversi (e il limite potrebbe anche non esistere): è una **forma indeterminata**.

**Tabella delle operazioni** ($c \in \mathbb{R}$):

| definite | indeterminate |
|---|---|
| $\pm\infty + c = \pm\infty$ | $+\infty - \infty$ |
| $+\infty + \infty = +\infty$, $\ -\infty - \infty = -\infty$ | $\pm\infty \cdot 0$ |
| $(+\infty)(+\infty) = (-\infty)(-\infty) = +\infty$, $\ (+\infty)(-\infty) = -\infty$ | $\frac{\pm\infty}{\pm\infty}$ |
| $\pm\infty \cdot c = \pm\infty$ se $c > 0$, $\mp\infty$ se $c < 0$ | $\frac00$ |

**Teorema (algebra dei limiti).** Se $\lim f = \alpha \in \overline{\mathbb{R}}$ e $\lim g = \beta \in \overline{\mathbb{R}}$ (anche $x_0$ può essere $\pm\infty$), allora

$$\lim (f + g) = \alpha + \beta, \qquad \lim (f g) = \alpha \beta, \qquad \lim \frac1f = \frac1\alpha \ (\alpha \neq 0)$$

ogni volta che l'operazione a destra è definita (cioè fuori dalle forme indeterminate). Come corollario, $\lim \frac gf = \frac\beta\alpha$ se $\alpha \neq 0$, a meno di forme indeterminate.

**Con i numeri.** Esempio dagli esercizi per casa (il limite atteso era $-1$; dalla trascrizione la funzione è $\frac{3x - 1}{x + 1}$ per $x \to 0$):

- $3x$: prodotto della costante $3$ per $x \to 0$, quindi tende a $3 \cdot 0 = 0$; il numeratore tende a $0 - 1 = -1$;
- il denominatore tende a $0 + 1 = 1 \neq 0$;
- quindi il limite è $\frac{-1}{1} = -1$, senza usare la definizione.

---

## 8. Il caso $\frac{1}{0}$

**Il problema.** Il teorema sul quoziente non dice nulla se $f \to 0$, perché il risultato cambia:

$$\lim_{x\to0} \frac1x \ \text{non esiste}, \qquad \lim_{x\to0} \frac{1}{x^2} = +\infty, \qquad \lim_{x\to0} \frac{1}{-x^2} = -\infty$$

Però qui, a differenza di $+\infty - \infty$, possono succedere **solo tre cose**: $+\infty$, $-\infty$ o limite inesistente (mai un numero reale). Decide il **segno** del denominatore vicino a $x_0$:

- se $f > 0$ in tutto un intorno di $x_0$ (escluso $x_0$): $\lim \frac1f = +\infty$;
- se $f < 0$ in tutto un intorno: $\lim \frac1f = -\infty$;
- se in ogni intorno $f$ assume valori sia positivi sia negativi: il limite non esiste.

**Con i numeri.**

- $\lim_{x\to-1} \frac{3x^2 - 1}{|1 + x|}$: numeratore $\to 3 - 1 = 2$, denominatore $\to 0$ restando positivo (è un valore assoluto): il limite è $+\infty$.
- Nel secondo esempio il denominatore tendeva a $0$ restando negativo vicino a $0$ (una quantità minore di $1$ meno $1$), quindi il limite è $-\infty$ (la formula esatta nella trascrizione è incerta).

---

## 9. Lemma: limite zero e valore assoluto

$$\lim_{x\to x_0} f(x) = 0 \iff \lim_{x\to x_0} |f(x)| = 0$$

**Dimostrazione (fatta in aula).** Scrivendo le due definizioni, l'unica differenza è $\big||f(x)| - 0\big| < \varepsilon$ contro $|f(x) - 0| < \varepsilon$; ma mettere il valore assoluto due volte è come metterlo una volta sola: è la stessa proposizione.

**Attenzione.** L'equivalenza vale **solo con limite $0$**. In generale vale solo un verso:

$$\lim f = L \implies \lim |f| = |L|$$

(una funzione che tende a $-1$ ha valore assoluto che tende a $1$). Il viceversa è falso.

**A cosa serve.** Il prof dice che lo useremo molto spesso: quando non si conosce il segno di $f$, si può calcolare il limite di $|f|$.

---

## Esercizi proposti dal prof (da fare)

- Limite destro e sinistro di una funzione decrescente: ricavare le formule con sup e inf.
- Dimostrare il teorema della permanenza del segno (suggerimento: $\varepsilon = |L|$).
- Studiare $\lim_{x\to0} \frac{1}{\sin x}$.
- Dimostrare con la definizione le parti 1 e 2 dell'esercizio sul limite della somma, e i risultati analoghi per il prodotto ($+\infty \cdot \beta$ con $\beta > 0$ e $\beta < 0$).
- Nel secondo esempio sul caso $\frac10$, trovare esplicitamente un intorno di $0$ in cui il denominatore è negativo.
- Trovare una funzione $f$ tale che $|f|$ abbia limite ma $f$ no.
