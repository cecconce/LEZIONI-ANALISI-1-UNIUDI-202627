# 24 LEZ UNIVERSITA' – Successioni monotone, limiti per x → −∞ e al finito, definizione unificata di limite

- **Docente:** prof. Lorenzo Freddi – Analisi Matematica 1, Università di Udine, a.a. 2026/27
- **Data della lezione:** 02/11/2026, videolezioni ore 8:33 (1 h 1 min) e ore 9:45 (35 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Successioni monotone: definizione con $a_n$ e $a_{n+1}$
2. Teorema sul limite delle successioni monotone (con dimostrazione, nella lista d'esame)
3. Limiti per $x \to -\infty$ ($+\infty$, $-\infty$, $L$)
4. Limite $+\infty$ per $x \to x_0$: perché si esclude il punto $x_0$
5. Limite $-\infty$ e limite $L$ per $x \to x_0$
6. Esempio: $\lim_{x \to 0} x\sin\frac1x = 0$
7. Le nove definizioni in una sola, con gli intorni; intorni di $\pm\infty$ in $\overline{\mathbb{R}}$

## Materiali su Drive (solo link)

- Cartella [ANALISI 1 PROF. LORENZO FREDDI](https://drive.google.com/drive/folders/1OgQIBe9c9f1YIxR2XMhxxLRMG_xvAXVC) – slide del prof. Freddi (limiti)
- Cartella [ANALISI 1](https://drive.google.com/drive/folders/1FPDiiLj8EaTNsb37LCXdhxmXUU1IMb--) – contiene la trascrizione delle videolezioni (lezione del 02/11)

---

## 1. Successioni monotone

Per una funzione, (debolmente) crescente vuol dire $x_1 < x_2 \Rightarrow f(x_1) \le f(x_2)$. Per le successioni si può semplificare: dopo $a_n$ c'è il **successivo** $a_{n+1}$ (tra due naturali consecutivi non c'è nulla, tra due reali ce ne sono infiniti). Quindi:

| successione | condizione per ogni $n$ |
|---|---|
| crescente (debolmente) | $a_n \le a_{n+1}$ |
| strettamente crescente | $a_n < a_{n+1}$ |
| decrescente (debolmente) | $a_n \ge a_{n+1}$ |
| strettamente decrescente | $a_n > a_{n+1}$ |

"Crescente" senza altro vuol dire debolmente crescente.

---

## 2. Le successioni monotone hanno sempre limite

**Teorema.** Ogni successione monotona ha limite (finito o infinito). Inoltre

$$a_n \text{ crescente} \Rightarrow \lim_{n \to \infty} a_n = \sup_n a_n, \qquad a_n \text{ decrescente} \Rightarrow \lim_{n \to \infty} a_n = \inf_n a_n$$

dove $\sup_n a_n$ è l'estremo superiore dell'immagine $\{a_n : n \in \mathbb{N}\}$. È nella **lista dei teoremi con dimostrazione** d'esame.

**Dimostrazione (caso crescente, $S = \sup_n a_n \in \mathbb{R}$).** Tesi:

$$\forall \varepsilon > 0\ \ \exists\, n_\varepsilon : \ S - \varepsilon < a_n < S + \varepsilon \quad \forall n > n_\varepsilon$$

- **Destra, gratis.** $S$ è un maggiorante, quindi $a_n \le S < S + \varepsilon$ per **ogni** $n$.
- **Sinistra.** $S$ è il **minimo** dei maggioranti, quindi $S - \varepsilon$ (più piccolo) **non** è un maggiorante. Negando "$S - \varepsilon \ge a_n$ per ogni $n$":

$$\exists\, n_\varepsilon \in \mathbb{N} : a_{n_\varepsilon} > S - \varepsilon$$

Graficamente: per quanto stretta sia la striscia tra $S - \varepsilon$ e $S$, ci cade sempre un termine; i termini si accumulano verso $S$.

- **Qui serve la monotonia** (finora si era usato solo che $S$ è il sup): per $n \ge n_\varepsilon$, $a_n \ge a_{n_\varepsilon} > S - \varepsilon$.

Quindi $S - \varepsilon < a_n < S + \varepsilon$ per ogni $n \ge n_\varepsilon$. $\square$

- Il caso $S = +\infty$ si fa per esercizio, con la definizione di limite $+\infty$.
- $S = -\infty$ è impossibile per una successione crescente.
- Il caso decrescente è analogo.

---

## 3. Limiti per $x \to -\infty$

Il dominio $A$ deve essere **non limitato inferiormente**. Le tre definizioni sono quelle per $x \to +\infty$ con "$x > x_M$" sostituito da "$x < x_M$":

$$\lim_{x \to -\infty} f(x) = +\infty \iff \forall M\ \exists\, x_M : f(x) > M\ \ \forall x \in A,\ x < x_M$$

$$\lim_{x \to -\infty} f(x) = -\infty \iff \forall M\ \exists\, x_M : f(x) < M\ \ \forall x \in A,\ x < x_M$$

$$\lim_{x \to -\infty} f(x) = L \iff \forall \varepsilon > 0\ \exists\, x_\varepsilon : L - \varepsilon < f(x) < L + \varepsilon\ \ \forall x \in A,\ x < x_\varepsilon$$

**Osservazione.** Per ogni $L \in \overline{\mathbb{R}}$:

$$\lim_{x \to -\infty} f(x) = L \iff \lim_{x \to +\infty} f(-x) = L$$

($f(-x)$ inverte l'asse $x$). Scrivendo le due definizioni si **osserva** che dicono la stessa cosa. Si può prendere questa equivalenza come definizione: si fa prima, e copre tutti e tre i casi in un colpo.

---

## 4. Limite $+\infty$ per $x \to x_0$

**L'esempio.** Il grafico di $f(x) = \frac{1}{(x-1)^2}$: dominio $\mathbb{R} \setminus \{1\} = (-\infty, 1) \cup (1, +\infty)$ ($1$ non ha nessuna immagine, e per essere una funzione ogni punto del dominio deve averne una), immagine $(0, +\infty)$. Avvicinandosi a $1$ da entrambe le parti i valori diventano grandissimi: fissato un qualunque livello $M$, c'è un intorno $(1 - \delta_M, 1 + \delta_M)$ dove $f > M$. Più $M$ è grande, più $\delta_M$ è piccolo.

**Ipotesi.** $x_0$ deve essere un **punto di accumulazione** di $A$: in ogni intorno di $x_0$ ci devono essere punti del dominio. Non serve che $x_0 \in A$.

**Il problema del punto $x_0$.** Se la funzione fosse definita anche in $x_0$, con un valore $f(x_0)$ "basso", per $M > f(x_0)$ la condizione fallirebbe proprio in $x_0$. Vogliamo dire comunque che il limite è $+\infty$? È una **scelta**: alcuni testi direbbero che il limite non esiste; la maggioranza, e tutti i libri di Analisi 1, **non guardano cosa succede in $x_0$**. Il prof adotta questa convenzione (chi vuole usarne un'altra deve dirlo, se no non ci si capisce).

**Definizione.**

$$\lim_{x \to x_0} f(x) = +\infty \iff \forall M \in \mathbb{R}\ \exists\, \delta_M > 0 : \ x \in A,\ 0 < |x - x_0| < \delta_M \Rightarrow f(x) > M$$

Il "$0 <$" è proprio la condizione $x \neq x_0$: si toglie dal dominio l'eventuale punto $x_0$. Se $x_0 \notin A$ non si toglie niente.

**Limite $-\infty$:** $\lim_{x \to x_0} f(x) = -\infty \iff \lim_{x \to x_0} (-f(x)) = +\infty$ (presa come definizione; esplicitandola si ottiene quella delle slide con $f(x) < M$).

---

## 5. Limite finito $L$ per $x \to x_0$

$$\lim_{x \to x_0} f(x) = L \iff \forall \varepsilon > 0\ \exists\, \delta > 0 : \ x \in A,\ 0 < |x - x_0| < \delta \Rightarrow |f(x) - L| < \varepsilon$$

Per ogni $\varepsilon$-intorno di $L$ c'è un $\delta$-intorno di $x_0$ dove (tolto $x_0$) i valori di $f$ cadono nell'$\varepsilon$-intorno. Anche qui l'eventuale valore $f(x_0)$ **non influenza** il limite. È la nona definizione di limite.

Come prima: basta verificarla per $0 < \varepsilon \le \varepsilon_0$ (fissato); per i limiti infiniti basta $M \ge M_0$ (o $M \le M_0$ per $-\infty$).

---

## 6. Esempio: $\lim_{x \to 0} x\sin\frac1x = 0$

- Dominio $A = \mathbb{R} \setminus \{0\}$; $0$ è di accumulazione.
- La funzione è **pari**: $f(-x) = -x\sin\left(-\frac1x\right) = x\sin\frac1x$ (il seno è dispari).
- Da verificare: $\forall \varepsilon\ \exists\, \delta : 0 < |x| < \delta \Rightarrow \left|x\sin\frac1x\right| < \varepsilon$.

**L'osservazione chiave.** Se $|x| < \delta$, siccome $\left|\sin\frac1x\right| \le 1$ qualunque cosa ci sia dentro,

$$\left|x\sin\tfrac1x\right| = |x|\left|\sin\tfrac1x\right| < \delta$$

Quindi basta prendere $\delta = \varepsilon$ (o qualunque numero positivo più piccolo, come $\varepsilon/2$). Nessun conto lungo.

Il prof suggerisce di fare gli esercizi delle slide, soprattutto il secondo, dove serve un'idea simile: saper riusare un'idea in un contesto diverso è l'esperienza che serve per i problemi nuovi, anche all'esame.

---

## 7. Una sola definizione per tutti i casi

**L'idea.** Nella definizione con $L, x_0 \in \mathbb{R}$, $\varepsilon$ individua un $\varepsilon$-intorno $U$ di $L$ e $\delta$ un $\delta$-intorno $V$ di $x_0$. Riscritta:

$$\forall\, U \in \mathcal{U}(L)\ \ \exists\, V \in \mathcal{U}(x_0) : \quad f\big(A \cap V \setminus \{x_0\}\big) \subseteq U$$

"Per ogni intorno di $L$ esiste un intorno di $x_0$ tale che l'immagine dei punti del dominio che stanno in $V$, tolto $x_0$, sta in $U$." Siccome $\varepsilon$ e $\delta$ non compaiono più, si possono usare **intorni qualunque** (ogni intorno contiene un $\varepsilon$-intorno).

**Il problema.** Un intorno di $x_0 \in \mathbb{R}$ è un insieme che contiene un aperto contenente $x_0$. Ma nessun aperto di $\mathbb{R}$ contiene $+\infty$: per $x_0 = \pm\infty$ (o $L = \pm\infty$) la definizione non ha senso.

**La soluzione: topologia di $\overline{\mathbb{R}}$.**

- **Intorno di $+\infty$**: qualunque sottoinsieme di $\overline{\mathbb{R}}$ che contiene un intervallo $(a, +\infty] = (a, +\infty) \cup \{+\infty\}$.
- **Intorno di $-\infty$**: qualunque sottoinsieme di $\overline{\mathbb{R}}$ che contiene un intervallo $[-\infty, a)$.

Con questi intorni la definizione incorniciata ha **la stessa forma in tutti i nove casi** ($x_0$ e $L$ ciascuno in $\mathbb{R}$, $+\infty$ o $-\infty$): li riassume tutti.

---

## Esercizi proposti dal prof (da fare)

- Teorema sulle successioni monotone: completare il caso $\sup_n a_n = +\infty$.
- Disegnare le definizioni di limite per $x \to -\infty$.
- Scrivere le definizioni di $\lim_{x \to -\infty} f(x) = L$ e di $\lim_{x \to +\infty} f(-x) = L$ e osservare che coincidono.
- Verificare con la definizione che $\lim_{x \to 1} \frac{1}{(x-1)^2} = +\infty$ (per ogni $M$ trovare $\delta_M$).
- Esplicitare la definizione di limite $-\infty$ per $x \to x_0$ partendo da $\lim (-f) = +\infty$.
- Esercizi delle slide sui limiti per $x \to x_0$ (soprattutto il secondo).
