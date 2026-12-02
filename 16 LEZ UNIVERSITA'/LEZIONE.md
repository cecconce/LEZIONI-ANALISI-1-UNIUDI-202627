# 16 LEZ UNIVERSITA' – Numeri complessi: operazioni, forma algebrica, coniugato e modulo, coordinate polari, forma esponenziale

- **Docente:** prof. Lorenzo Freddi – Analisi Matematica 1, Università di Udine, a.a. 2026/27
- **Data della lezione:** 20/10/2026, videolezioni ore 8:35 (55 min) e ore 9:41 (39 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Perché il prodotto termine a termine non va bene
2. Il prodotto giusto; parte reale e immaginaria, piano di Gauss
3. Forma algebrica $x + iy$ e $i^2 = -1$
4. Verifica che $\mathbb{C}$ è un campo: unità e inverso
5. Coniugato e modulo
6. $z^2 = |z|^2$ solo se $z$ è reale
7. Equazione $z^2 + 1 = 0$; radice aritmetica e radici algebriche
8. Coordinate polari, forma trigonometrica ed esponenziale

## Materiali su Drive (solo link)

- Cartella [ANALISI 1 PROF. LORENZO FREDDI](https://drive.google.com/drive/folders/1OgQIBe9c9f1YIxR2XMhxxLRMG_xvAXVC) – slide del prof. Freddi (numeri complessi)
- Cartella [ANALISI 1](https://drive.google.com/drive/folders/1FPDiiLj8EaTNsb37LCXdhxmXUU1IMb--) – contiene la trascrizione delle videolezioni (lezione del 20/10)

---

## 1. Il prodotto sbagliato

Somma di coppie: $(x_1, y_1) + (x_2, y_2) = (x_1 + x_2,\ y_1 + y_2)$. Va bene: gruppo commutativo, con zero $(0, 0)$.

Con il prodotto termine a termine $(x_1 x_2,\ y_1 y_2)$:

- commutativa e associativa: sì
- unità: $(1, 1)$
- **inverso: no.** $(1, 0) \neq (0, 0)$ dovrebbe avere inverso $\left(\frac11, \frac10\right)$, che non esiste. Ci sono infinite coppie non nulle senza inverso.

---

## 2. Il prodotto giusto

**I simboli del prof.** $\mathbb{C}$ è $\mathbb{R} \times \mathbb{R}$ con la somma di sopra e

$$(x_1, y_1) \cdot (x_2, y_2) = (x_1 x_2 - y_1 y_2,\ \ x_1 y_2 + x_2 y_1)$$

Per $z = (x, y)$: $x = \operatorname{Re} z$ è la **parte reale**, $y = \operatorname{Im} z$ la **parte immaginaria**. Il piano si chiama **piano complesso** (o di Gauss), con asse reale e asse immaginario.

---

## 3. Forma algebrica

**L'idea.** La formula del prodotto è scomoda da ricordare. Scrivo $z = x + iy$ al posto di $(x, y)$ e faccio i conti normali, ricordando solo che $i^2 = -1$:

$$(x_1 + iy_1)(x_2 + iy_2) = x_1x_2 + i x_1 y_2 + i y_1 x_2 + i^2 y_1 y_2 = (x_1x_2 - y_1y_2) + i(x_1y_2 + x_2y_1)$$

Torna proprio il prodotto definito sopra.

**Con i numeri.** $i = (0, 1)$ e $(0,1) \cdot (0,1) = (-1, 0) = -1$. Quindi $i^2 = -1$ non è un trucco: segue dalla definizione. I reali sono i punti $(x, 0)$ dell'asse reale.

---

## 4. $\mathbb{C}$ è un campo

**Unità.** $(1, 1)$ **non** funziona: $(x + iy)(1 + i) = (x - y) + i(x + y)$. Funziona $(1, 0) = 1$.

**Inverso.** Il conto chiave:

$$(x + iy)(x - iy) = x^2 + y^2$$

Non viene $1$, ma basta dividere per $x^2 + y^2$, che è diverso da $0$ per ogni $(x, y) \neq (0, 0)$:

$$(x + iy)^{-1} = \frac{x - iy}{x^2 + y^2} = \left(\frac{x}{x^2+y^2},\ \frac{-y}{x^2+y^2}\right)$$

---

## 5. Coniugato e modulo

**I simboli del prof.** Per $z = x + iy$:

$$\bar z = x - iy, \qquad |z| = \sqrt{x^2 + y^2}$$

- $|z|$ è la **distanza dall'origine** (Pitagora). Usa lo stesso simbolo del valore assoluto ma $z$ è un punto del piano.
- $z \cdot \bar z = |z|^2$
- $z^{-1} = \dfrac1z = \dfrac{\bar z}{z \bar z} = \dfrac{\bar z}{|z|^2}$

---

## 6. Attenzione: in generale $z^2 \neq |z|^2$

Nei reali $x^2 = |x|^2$ sempre. Nei complessi no. Risolvo $z^2 = |z|^2$ con $z = x + iy$:

$$x^2 - y^2 + 2ixy = x^2 + y^2 \iff \begin{cases} x^2 - y^2 = x^2 + y^2 \\ 2xy = 0 \end{cases}$$

(due complessi sono uguali se hanno uguali **sia** le parti reali **sia** quelle immaginarie). La prima dà $y^2 = 0$, cioè $y = 0$, e allora la seconda è soddisfatta. Soluzioni: **tutti e soli i numeri reali**.

Ricordo invece che $|z|^2 = z \bar z$ vale sempre. E $\mathbb{C}$ non è un campo ordinato, perché $i^2 + 1 = 0$ (lezione 14).

---

## 7. Equazione $z^2 + 1 = 0$

$$\begin{cases} x^2 - y^2 + 1 = 0 \\ 2xy = 0 \end{cases}$$

Dalla seconda (annullamento del prodotto) $x = 0$ **oppure** $y = 0$:

- $x = 0$: $\ y^2 = 1$, quindi $y = \pm 1$
- $y = 0$: $\ x^2 + 1 = 0$, impossibile con $x$ reale

Soluzioni: $\{i, -i\}$.

**Due significati di radice.**

| | Radice **aritmetica** (in $\mathbb{R}$) | Radici **algebriche** (in $\mathbb{C}$) |
|---|---|---|
| Che cos'è | una **funzione**: un solo valore | un **insieme**: le soluzioni di un'equazione |
| Esempio | $\sqrt1 = 1$ (le soluzioni di $x^2 = 1$ sono $\pm\sqrt1$) | $\sqrt{-1} = \{i, -i\}$ |

---

## 8. Coordinate polari

**L'idea.** Un punto si individua anche con la **distanza** dall'origine e l'**angolo** col semiasse reale positivo.

**I simboli del prof.** $\rho = |z|$ (modulo) e $\theta = \arg z$ (angolo o argomento):

$$x = \rho \cos\theta, \qquad y = \rho \sin\theta$$

- **Forma trigonometrica:** $z = \rho(\cos\theta + i \sin\theta)$
- **Forma esponenziale:** $z = \rho\, e^{i\theta}$, dove per ora $e^{i\theta}$ è **solo un simbolo** per $\cos\theta + i\sin\theta$

Scrivere $x + iy$ dice quali sono le coordinate **cartesiane**; scrivere $\rho e^{i\theta}$ dice quali sono quelle **polari**.

**Con i numeri.** $e^{i\theta}$ sta sulla circonferenza di raggio $1$, all'angolo $\theta$:

$$e^{i0} = 1, \qquad e^{i\pi/2} = i, \qquad e^{i\pi} = -1$$

L'ultima si scrive anche $e^{i\pi} + 1 = 0$ (formula di Eulero): in una riga compaiono $0$, $1$, $i$, $\pi$ ed $e$.

---

## Esercizi proposti dal prof (da fare)

- Verificare che il prodotto in $\mathbb{C}$ è commutativo e associativo e che $(1, 0)$ è neutro.
- Verificare con il conto che $z \cdot z^{-1} = 1$ con la formula dell'inverso.
- Scrivere in coordinate polari $1 - i$ e $1 + \sqrt3\, i$ (disegnandoli nel piano).
