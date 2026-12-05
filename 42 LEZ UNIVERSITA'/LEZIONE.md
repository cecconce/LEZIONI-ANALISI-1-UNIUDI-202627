# 42 LEZ UNIVERSITA' – Funzioni convesse e concave, convessità in un punto, criterio della derivata seconda, primo studio di funzione

- **Docente:** prof. Lorenzo Freddi – Analisi Matematica 1, Università di Udine, a.a. 2026/27
- **Data della lezione:** 26/11/2026, videolezione ore 13:31 (48 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Insiemi convessi ed epigrafico
2. Tre modi di vedere la convessità vicino a un punto
3. Definizione di funzione convessa e concava su un intervallo
4. Funzione convessa in un punto (sopra la retta tangente)
5. Legame tra le due definizioni
6. Criterio della derivata seconda
7. Esempio di studio del grafico: $h(x) = (x^2 - 3x + 2)\,e^{2x}$

## Materiali su Drive (solo link)

- Cartella [ANALISI 1 PROF. LORENZO FREDDI](https://drive.google.com/drive/folders/1OgQIBe9c9f1YIxR2XMhxxLRMG_xvAXVC) – slide del prof. Freddi (funzioni convesse, studio del grafico)
- Cartella [ANALISI 1](https://drive.google.com/drive/folders/1FPDiiLj8EaTNsb37LCXdhxmXUU1IMb--) – contiene la trascrizione della videolezione (lezione del 26/11)

---

## 1. Insiemi convessi

**L'idea.** Un insieme del piano è **convesso** se, presi due suoi punti qualunque, il segmento che li unisce sta tutto dentro l'insieme. Se esistono due punti il cui segmento esce dall'insieme, l'insieme non è convesso.

Una funzione sarà convessa quando il suo **epigrafico** (la parte di piano sopra il grafico) è un insieme convesso. A parole povere: grafico "a U" come $x^2$ = convessa; "a U rovesciata" = concava.

---

## 2. Tre osservazioni

Vicino a un punto dove la funzione tende a "flettere verso l'alto":

1. la **parabola osculatrice** è rivolta verso l'alto (verso il basso dove flette in giù);
2. il grafico sta tutto **sopra la retta tangente**, localmente;
3. il **segmento** che unisce due punti del grafico sta sopra il grafico (il segmento, non tutta la retta).

Sono tre possibili definizioni. La prima richiede due derivate, la seconda una; quella col segmento non richiede derivabilità, quindi vale per più funzioni: è quella che si sceglie.

---

## 3. Definizione

**I simboli del prof.** Sia $I$ un intervallo e $f : I \to \mathbb{R}$. $f$ è **convessa in $I$** se

$$f\big(\lambda x + (1 - \lambda) y\big) \le \lambda f(x) + (1 - \lambda) f(y) \qquad \forall x, y \in I,\ \forall \lambda \in [0, 1]$$

**Cosa dice.** Al variare di $\lambda$, a destra c'è il segmento che unisce $(x, f(x))$ e $(y, f(y))$, a sinistra il valore di $f$ nei punti tra $x$ e $y$: il segmento sta sopra. Per $\lambda = 1$ o $\lambda = 0$ si ottiene $f(x) \le f(x)$ (gli estremi del segmento sono sul grafico).

- Se vale sempre l'**uguaglianza**, la funzione è omogenea e additiva: il grafico è una retta, e il segmento coincide col grafico.
- $f$ è **concava** se vale la disuguaglianza opposta ($\ge$).

---

## 4. Convessa in un punto

Nella definizione precedente servono due punti; in un solo punto si usa la tangente.

**I simboli del prof.** $f : I \to \mathbb{R}$ derivabile in $x_0$ (serve per avere la retta tangente) è **convessa in $x_0$** se esiste $\delta > 0$ tale che

$$f(x) \ge f(x_0) + f'(x_0)(x - x_0) \qquad \forall x \in I,\ |x - x_0| < \delta$$

La retta tangente sono i primi due termini della formula di Taylor. **Concava in $x_0$**: con $\le$ (sotto la tangente).

---

## 5. Legame tra le due definizioni

- "Convessa in ogni punto" $\Rightarrow$ "convessa in $I$" (con la derivabilità, che è già richiesta per parlare di convessità in un punto).
- Il viceversa **no**: $|x|$ è convessa su $\mathbb{R}$ (ogni segmento tra due punti del grafico sta sopra), ma non è derivabile in $0$, quindi non ha senso dire che è convessa in $0$.

**Teorema.** Se $f$ è derivabile in $I$: $f$ convessa in $I$ $\iff$ $f$ convessa in ogni $x_0 \in I$. Analogo per le concave. (Dimostrazione per esercizio: basta usare le definizioni.)

---

## 6. Criterio della derivata seconda

Per studiare il grafico conosco solo la legge, e la definizione col segmento è difficile da verificare. Conviene guardare la parabola osculatrice:

$$y = f(x_0) + f'(x_0)(x - x_0) + \frac{f''(x_0)}{2}(x - x_0)^2$$

È rivolta verso l'alto se $f''(x_0) > 0$, verso il basso se $f''(x_0) < 0$, è una retta (parabola degenere) se $f''(x_0) = 0$.

**Teorema.** Se $f$ è derivabile due volte nell'intervallo $I$:

$$f \text{ convessa in } I \iff f''(x) \ge 0 \ \ \forall x \in I, \qquad f \text{ concava in } I \iff f''(x) \le 0 \ \ \forall x \in I$$

---

## 7. Esempio: $h(x) = (x^2 - 3x + 2)\,e^{2x}$

- **Dominio:** $\mathbb{R} = (-\infty, +\infty)$; $h$ è continua.
- **Limiti:** per $x \to +\infty$, $(+\infty)\cdot(+\infty) = +\infty$. Per $x \to -\infty$ è $\infty \cdot 0$, forma indeterminata, ma per un limite fondamentale l'esponenziale "vince" sul polinomio: il limite è $0$.
- **Derivata prima** (prodotto e funzione composta):

$$h'(x) = (2x - 3)e^{2x} + (x^2 - 3x + 2)\,2e^{2x} = e^{2x}(2x^2 - 4x + 1)$$

$e^{2x} > 0$, quindi il segno è quello di $2x^2 - 4x + 1$, che si annulla in $x = 1 \pm \frac{1}{\sqrt2}$ (entrambi positivi). $h$ cresce fino a $1 - \frac{1}{\sqrt2}$ (massimo), decresce fino a $1 + \frac{1}{\sqrt2}$ (minimo), poi cresce.

- Il minimo è positivo o negativo? Basta calcolare il segno di $h\left(1 + \frac{1}{\sqrt2}\right)$: risulta **negativo**, quindi il grafico attraversa l'asse $x$.
- **Derivata seconda:** il segno dipende da un'altra disequazione di secondo grado; $h'' \ge 0$ fuori dall'intervallo tra $\frac{1 - \sqrt3}{2}$ e $\frac{1 + \sqrt3}{2}$. Quindi $h$ è **convessa** su $\left(-\infty, \frac{1-\sqrt3}{2}\right]$, **concava** in mezzo, di nuovo **convessa** su $\left[\frac{1+\sqrt3}{2}, +\infty\right)$.

Conti completi e grafico sono sulle slide.

**Schema.** Nello schema del dominio si segnano con linee tratteggiate i punti che dividono gli intervalli (tratteggiate = non esclusi dal dominio), e sotto il segno di $h'$ (o $h''$) e l'andamento.

---

## Esercizi proposti dal prof (da fare)

- Dimostrare il teorema: se $f$ è derivabile, convessa in $I$ $\iff$ convessa in ogni punto di $I$.
- Verificare con un limite fondamentale che $\lim_{x \to -\infty} (x^2 - 3x + 2)e^{2x} = 0$.
- Verificare che $h\left(1 + \frac{1}{\sqrt2}\right) < 0$.
- Calcolare $h''$, studiarne il segno e confrontare con il grafico delle slide.
