# 39 LEZ UNIVERSITA' – Equazione differenziale y′ = y, derivata limitata ⇒ lipschitziana, criterio di monotonia, teorema di de l'Hôpital, approssimazione con la tangente

- **Docente:** prof. Lorenzo Freddi – Analisi Matematica 1, Università di Udine, a.a. 2026/27
- **Data della lezione:** 23/11/2026, videolezioni ore 8:33 (1 h 5 min) e ore 9:50 (29 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Equazioni differenziali: $y' = y$ e la sua soluzione generale
2. $y' = \lambda y$ e $y' = 0$
3. Derivata limitata $\Rightarrow$ funzione lipschitziana (esempi: $\sin$, $\arctan$, $\sqrt x$)
4. Criterio di monotonia
5. Disuguaglianze strette: $x^3$ è strettamente crescente ma $(x^3)'(0) = 0$
6. Teorema di de l'Hôpital (forma $\frac00$), esempio e idea della dimostrazione
7. Quando de l'Hôpital "sbaglia": ipotesi non soddisfatte
8. La retta tangente è la retta che approssima meglio il grafico

## Materiali su Drive (solo link)

- Cartella [ANALISI 1 PROF. LORENZO FREDDI](https://drive.google.com/drive/folders/1OgQIBe9c9f1YIxR2XMhxxLRMG_xvAXVC) – slide del prof. Freddi (conseguenze del teorema di Lagrange, de l'Hôpital)
- Cartella [ANALISI 1](https://drive.google.com/drive/folders/1FPDiiLj8EaTNsb37LCXdhxmXUU1IMb--) – contiene la trascrizione delle videolezioni (lezione del 23/11)

---

## 1. Equazioni differenziali: $y' = y$

**Cos'è un'equazione.** "Considero l'equazione" vuol dire "considero il problema di trovare tutte le soluzioni". In un'equazione **differenziale** l'incognita è una **funzione** e compare insieme alle sue derivate:

$$y' = y \quad \text{in } \mathbb{R}: \qquad S = \{y : \mathbb{R} \to \mathbb{R} \ \text{derivabili} : y'(x) = y(x)\ \forall x \in \mathbb{R}\}$$

Risolvere vuol dire rendere $S$ il più esplicito possibile.

**Si trovano soluzioni.** $e^x$ (la derivata è lei stessa), la funzione nulla $0$, e in generale $c\,e^x$ per ogni $c \in \mathbb{R}$ (comprende le due precedenti con $c = 0$ e $c = 1$). Quindi

$$\{c\,e^x : c \in \mathbb{R}\} \subseteq S$$

**Non ce ne sono altre** (inclusione opposta). Sia $y \in S$. Tesi: esiste $c$ con $y(x) = c\,e^x$, cioè (dividendo, $e^x > 0$) $\frac{y(x)}{e^x}$ è **costante**. Per il teorema "derivata nulla su un intervallo $\Rightarrow$ costante" basta derivare:

$$\left(\frac{y}{e^x}\right)' = \frac{y' e^x - y e^x}{e^{2x}} = \frac{y' - y}{e^x} = 0$$

perché $y' = y$ (ipotesi $y \in S$). Quindi $S = \{c\,e^x : c \in \mathbb{R}\}$: la **soluzione generale**, con infinite soluzioni (una per ogni costante).

Le equazioni differenziali sono ovunque (fisica, meccanica, elettrotecnica, fluidi…): forse il problema principale dell'analisi matematica; molte altre in Analisi 2.

---

## 2. $y' = \lambda y$ e $y' = 0$

- Con $\lambda = 2$: $e^x$ non è più soluzione ($e^x \ne 2e^x$), $0$ sì.
- Con $\lambda = 0$: $y' = 0$, le soluzioni sono tutte e sole le **costanti**.
- **In generale** (esercizio): la soluzione generale di $y' = \lambda y$ è $\{c\,e^{\lambda x} : c \in \mathbb{R}\}$ (per $\lambda = 1$ e $\lambda = 0$ si ritrovano i casi visti).

---

## 3. Derivata limitata $\Rightarrow$ lipschitziana

Generalizza "derivata nulla $\Rightarrow$ costante". Se $|f'(x)| \le M$ per ogni $x$ dell'intervallo, Lagrange su $[x, y]$ dà

$$|f(y) - f(x)| = |f'(\xi)|\,|y - x| \le M\,|y - x|$$

cioè $f$ è **lipschitziana**. Con questo diventa facile:
- $\sin$: $(\sin x)' = \cos x$ è limitata, quindi $\sin$ è lipschitziana (prima si era dovuto lavorare parecchio); lo stesso per $\cos$.
- $\arctan$: $0 < \frac{1}{1 + x^2} \le 1$, quindi lipschitziana.
- $\sqrt x$ su $[0, +\infty)$: $\frac{1}{2\sqrt x} \to +\infty$ per $x \to 0^+$, non limitata (e infatti $\sqrt x$ non è lipschitziana). Ma ristretta a $[1, +\infty)$ la derivata è $\le \frac12$: lì è lipschitziana. Il problema è solo vicino a $0$. (Il prof dice che sarà importante in Analisi 2.)

---

## 4. Criterio di monotonia

Sia $f$ derivabile sull'**intervallo** $(a, b)$. Allora

$$f'(x) \ge 0 \ \forall x \iff f \text{ debolmente crescente}, \qquad f'(x) \le 0 \ \forall x \iff f \text{ debolmente decrescente}$$

**Serve l'intervallo** (come per "derivata nulla $\Rightarrow$ costante").

**Significato geometrico.** Grafico senza punti angolosi (Rolle); se decresce, tutte le tangenti hanno pendenza negativa.

**Dimostrazione di "$f' \ge 0 \Rightarrow$ crescente"** (il resto per esercizio). Presi $x < y$ in $(a, b)$, Lagrange: $f(y) - f(x) = f'(c)(y - x) \ge 0$ perché $f'(c) \ge 0$ e $y - x > 0$. Quindi $f(y) \ge f(x)$.

---

## 5. E con le disuguaglianze strette?

Vale solo un verso: $f' > 0$ in $(a, b)$ $\Rightarrow$ $f$ strettamente crescente (e analogamente per $<$), ma **non viceversa**.

**Controesempio:** $x^3$ è strettamente crescente, ma $(x^3)' = 3x^2$ si annulla in $0$: lì la tangente è orizzontale.

---

## 6. Teorema di de l'Hôpital (forma $\frac00$)

**Enunciato.** Siano $x_0 \in [a, b]$ e $f, g : [a, b] \to \mathbb{R}$ con:
1. $f$, $g$ continue in $[a, b]$ e derivabili in $[a, b] \setminus \{x_0\}$ (in $x_0$ possono anche non esserlo: al limite non interessa);
2. $f(x_0) = g(x_0) = 0$ (quindi $\frac{f}{g}$ è una forma $\frac00$);
3. $g'(x) \ne 0$ per $x \ne x_0$;
4. esiste $\displaystyle\lim_{x \to x_0} \frac{f'(x)}{g'(x)} = L \in \overline{\mathbb{R}}$.

Allora anche $\displaystyle\lim_{x \to x_0} \frac{f(x)}{g(x)} = L$.

**Esempio.** $\displaystyle\lim_{x \to 0} \frac{2e^x - 2x - x^2 - 2}{x^3}$ è $\frac00$. Rapporto delle derivate: $\frac{2e^x - 2 - 2x}{3x^2}$, ancora $\frac00$. Derivo ancora: $\frac{2e^x - 2}{6x} = \frac{e^x - 1}{3x} \to \frac13$ (limite fondamentale). Risalendo con de l'Hôpital, il limite iniziale è $\frac13$.

**Idea della dimostrazione** (caso semplificato: $f$, $g$ derivabili in tutto $[a, b]$ con derivate continue). Tolgo $f(x_0) = 0$ e $g(x_0) = 0$ e divido sopra e sotto per $x - x_0$:

$$\frac{f(x)}{g(x)} = \frac{\dfrac{f(x) - f(x_0)}{x - x_0}}{\dfrac{g(x) - g(x_0)}{x - x_0}} \to \frac{f'(x_0)}{g'(x_0)}$$

Dal rapporto tra funzioni al rapporto tra rapporti incrementali. La dimostrazione generale (con Lagrange e le successioni) è sulle slide.

**Curiosità.** De l'Hôpital non ha dimostrato il "suo" teorema: lo ha comprato da un certo Giovanni (trascrizione incerta sul nome completo); era comunque un buon matematico.

Esiste un enunciato analogo per la forma $\frac{\infty}{\infty}$ (da scrivere per esercizio).

---

## 7. Quando de l'Hôpital "sbaglia"

- $\displaystyle\lim_{x \to 1} \frac{3x - 1}{x + 1}$: derivando verrebbe $3$, ma per continuità il limite è $\frac22 = 1$. **Non è una forma indeterminata** ($2/2$): l'ipotesi 2 non vale.
- $\displaystyle\lim_{x \to +\infty} \frac{3x + \cos x}{2x + 1}$ (forma $\frac\infty\infty$): il rapporto delle derivate $\frac{3 - \sin x}{2}$ **non ha limite**. Ma raccogliendo $x$: $\frac{3 + \frac{\cos x}{x}}{2 + \frac1x} \to \frac32$ (limitata per infinitesima). Manca l'ipotesi 4: se il limite delle derivate non esiste, il teorema non dice nulla.

---

## 8. La tangente approssima meglio di ogni altra retta

**Il problema.** Approssimare (cioè semplificare) il grafico vicino a $(x_0, f(x_0))$ con una retta. Le rette per quel punto sono

$$y(x) = m(x - x_0) + f(x_0), \qquad m \in \mathbb{R}$$

**Primo tentativo.** L'errore $f(x) - y(x)$ tende a $0$ per $x \to x_0$ **per ogni** $m$: non distingue le rette.

**Il confronto giusto.** Divido l'errore per $x - x_0$:

$$\lim_{x \to x_0} \frac{f(x) - y(x)}{x - x_0} = \lim_{x \to x_0} \left( \frac{f(x) - f(x_0)}{x - x_0} - m \right) = f'(x_0) - m$$

Vale $0$ **se e solo se** $m = f'(x_0)$: solo per la **retta tangente** l'errore tende a $0$ più velocemente di $x - x_0$. In questo senso è la retta che approssima meglio il grafico vicino al punto.

**Verso le parabole.** Ci si può chiedere quale parabola $y(x) = f(x_0) + m(x - x_0) + b(x - x_0)^2$ approssimi meglio; con lo stesso limite si scopre che le parabole con limite $0$ sono più di una. Si prosegue nella lezione successiva.

---

## Esercizi proposti dal prof (da fare)

- Dimostrare che la soluzione generale di $y' = \lambda y$ è $\{c\,e^{\lambda x} : c \in \mathbb{R}\}$.
- Dimostrare le altre implicazioni del criterio di monotonia.
- Scrivere l'enunciato del teorema di de l'Hôpital per la forma $\frac\infty\infty$.
- (Facoltativo) Dimostrare de l'Hôpital nel caso generale (traccia sulle slide).
- Trovare, tra le parabole per $(x_0, f(x_0))$, quelle per cui $\lim_{x \to x_0} \frac{f(x) - y(x)}{x - x_0} = 0$.
