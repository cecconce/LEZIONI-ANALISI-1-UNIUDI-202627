# 28 LEZ UNIVERSITA' – Teorema del confronto, limite fondamentale del seno, limiti di funzioni composte, cambio di variabile

- **Docente:** prof. Lorenzo Freddi – Analisi Matematica 1, Università di Udine, a.a. 2026/27
- **Data della lezione:** 06/11/2026, videolezioni ore 8:30 (circa 1 h 4 min) e ore 9:45 (circa 34 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica; nella seconda parte il microfono era spento all'inizio e la trascrizione è a tratti poco leggibile)

## Argomenti trattati

1. $\frac{\sin n}{n} \to 0$ per confronto
2. Limite fondamentale $\lim_{x\to0} \frac{\sin x}{x} = 1$
3. Conseguenze: $\frac{\tan x}{x} \to 1$ e $\frac{1 - \cos x}{x^2} \to \frac12$
4. Teorema del confronto (dei carabinieri)
5. Infinitesima per limitata: $x \sin\frac1x \to 0$
6. Limite di una funzione composta: quando si può "sostituire"
7. Cambio di variabile nei limiti: $\frac{\arcsin x}{x}$ e $\frac{\sin 3x}{\tan 5x}$
8. Anticipo: limiti e successioni

## Materiali su Drive (solo link)

- Cartella [ANALISI 1 PROF. LORENZO FREDDI](https://drive.google.com/drive/folders/1OgQIBe9c9f1YIxR2XMhxxLRMG_xvAXVC) – slide del prof. Freddi (calcolo dei limiti)
- Cartella [ANALISI 1](https://drive.google.com/drive/folders/1FPDiiLj8EaTNsb37LCXdhxmXUU1IMb--) – contiene la trascrizione delle videolezioni (lezione del 06/11)

---

## 1. $\frac{\sin n}{n}$

Il denominatore va a $+\infty$; di $\sin n$ non sappiamo bene cosa faccia (si dimostrerà più avanti che il limite non esiste: per ora "punto interrogativo"). Però di sicuro $-1 \le \sin n \le 1$; dividendo per $n > 0$ i versi restano:

$$-\frac1n \le \frac{\sin n}{n} \le \frac1n$$

Gli estremi tendono a $0$, quindi anche la successione in mezzo: $\frac{\sin n}{n} \to 0$ **per confronto**.

---

## 2. Il limite fondamentale

$$\lim_{x\to0} \frac{\sin x}{x} = 1$$

- Il seno è continuo (lo abbiamo dimostrato: è lipschitziano), quindi $\sin x \to \sin 0 = 0$: forma $\frac00$.
- **Primo tentativo, fallito.** Con $-1 \le \sin x \le 1$ e $x > 0$: $-\frac1x \le \frac{\sin x}{x} \le \frac1x$. Ma gli estremi vanno a $-\infty$ e $+\infty$: la funzione in mezzo potrebbe fare di tutto. Disuguaglianze vere ma inutili.
- **Secondo tentativo.** Si usa $|\sin x| \le |x| \le |\tan x|$ su $(-\pi/2, \pi/2)$. Dividendo per $|\sin x| > 0$ (si può: per il limite in $0$ il punto $0$ non conta):

$$1 \le \frac{|x|}{|\sin x|} \le \frac{1}{|\cos x|}$$

Per $x \to 0$, $|\cos x| \to |\cos 0| = 1$ (composizione di funzioni continue), quindi per confronto $\frac{|x|}{|\sin x|} \to 1$.

- **Togliere i valori assoluti.** Per $x \to 0^+$: $x > 0$ e $\sin x > 0$, quindi $\frac{\sin x}{x} = \frac{|\sin x|}{|x|} \to \frac11 = 1$ (è il reciproco). Per $x \to 0^-$: $x = -|x|$ e $\sin x = -|\sin x|$, i due meno si semplificano e si ottiene ancora $1$. Limiti destro e sinistro uguali: il limite è $1$.

**A cosa serve.** È il primo di una tabella di **limiti fondamentali**: non vanno ridimostrati ogni volta negli esercizi, si usano come le formule. Anche i limiti già calcolati si possono aggiungere alla propria tabella.

---

## 3. Conseguenze

**Tangente.**

$$\frac{\tan x}{x} = \frac{\sin x}{x} \cdot \frac{1}{\cos x} \to 1 \cdot \frac{1}{\cos 0} = 1$$

**Uno meno coseno.** $\frac{1 - \cos x}{x^2}$ è $\frac00$.

- Moltiplicando e dividendo per $1 + \cos x$ (vicino a $0$ vale circa $2$, quindi non si divide per $0$) il numeratore diventa $1 - \cos^2 x$: ancora $\frac00$.
- Ma $1 - \cos^2 x = \sin^2 x$ (identità fondamentale), quindi

$$\frac{1 - \cos x}{x^2} = \left(\frac{\sin x}{x}\right)^2 \cdot \frac{1}{1 + \cos x} \to 1 \cdot \frac12 = \frac12$$

Anche questo va nella tabella.

---

## 4. Teorema del confronto (dei carabinieri)

**Enunciato.** Siano $f, g, h : A \to \mathbb{R}$, $x_0$ di accumulazione per $A$, e sia $U$ un intorno di $x_0$ tale che

$$f(x) \le g(x) \le h(x) \qquad \forall x \in A \cap U,\ x \neq x_0$$

(basta "vicino a $x_0$", e in $x_0$ non serve). Allora:

1. se esistono i tre limiti, $\lim f \le \lim g \le \lim h$;
2. se $\lim g = -\infty$, allora $\lim f = -\infty$;
3. se $\lim g = +\infty$, allora $\lim h = +\infty$;
4. se $\lim f = \lim h = L$, allora anche $\lim g = L$.

Nei punti 2 e 3: chi sta sotto una funzione che va a $-\infty$ ci va anche lui, chi sta sopra una che va a $+\infty$ pure.

Il prof non lo dimostra (risultato intuitivo, dimostrazione lunghetta con le definizioni: esercizio facoltativo). Il nome: $f$ e $h$ sono i due carabinieri, $g$ il malvivente che deve andare dove vanno loro.

---

## 5. Infinitesima per limitata

**Proposizione.** Se $f$ e $g$ sono definite vicino a $x_0$ (anche $x_0 = \pm\infty$), $\lim_{x\to x_0} f(x) = 0$ e $g$ è limitata, allora

$$\lim_{x\to x_0} f(x)\,g(x) = 0$$

**Dimostrazione.** Se $|g| \le M$: $0 \le |f g| \le M |f| \to 0$, e per i carabinieri $|fg| \to 0$, quindi $fg \to 0$ (lemma della lezione 25).

**Con i numeri.** $\lim_{x\to0} x \sin\frac1x$: per $x \to 0^+$, $\frac1x \to +\infty$ e il seno oscilla, quindi $\sin\frac1x$ probabilmente non ha limite. Non importa: $x \to 0$ e $\left|\sin\frac1x\right| \le 1$, quindi il limite è $0$. Il prof lo rifà anche "a mano" con $0 \le \left|x \sin\frac1x\right| \le |x|$; con la proposizione questi conti si risparmiano. La useremo quasi ogni giorno.

---

## 6. Limite di una funzione composta

**L'idea.** Finora abbiamo ragionato così: in $\sqrt{x + \sqrt x}$ per $x \to 1$, l'argomento tende a $2$ e la radice è continua, quindi il limite è $\sqrt2$. È il limite di una funzione composta $f(g(x))$.

**Gli ingredienti.** $g : A \to B$, $f : C \to \mathbb{R}$ con $B \subseteq C$, $x_0$ di accumulazione per $A$, $\lim_{x\to x_0} g(x) = y_0$ (non necessariamente $g(x_0)$: $g$ può non essere continua), $y_0$ di accumulazione per $C$ ed esiste $\lim_{y\to y_0} f(y)$. La domanda è se

$$\lim_{x\to x_0} f(g(x)) \overset{?}{=} \lim_{y\to y_0} f(y)$$

**Controesempio.** Se $g$ è **costante** $= y_0$ e $f$ **non è continua** in $y_0$: a sinistra viene $f(y_0)$, a destra un limite diverso da $f(y_0)$ (o che non esiste). L'uguaglianza fallisce.

**Teorema.** Con gli ingredienti sopra, l'uguaglianza vale se **$f$ è continua** oppure **$g$ è invertibile** (una funzione invertibile non può essere costante). Basta una delle due. Sulle slide c'è la dimostrazione con la definizione unificata (tre slide), non fatta in aula.

**Conseguenza.** Se $f$ e $g$ sono continue, $\lim_{x\to x_0} f(g(x)) = f(g(x_0))$: la **composizione di funzioni continue è continua**, e per il limite basta sostituire.

---

## 7. Cambio di variabile

**L'idea.** Nel limite di $h(x)$ si sostituisce $x = q(y)$ con $q$ invertibile (vicino al punto): si passa a un limite in una **nuova variabile** $y$ che tende a un **nuovo punto** $y_0$, quello a cui tende $q^{-1}(x)$ quando $x \to x_0$. È un caso del teorema precedente (con $g$ invertibile). In pratica è più semplice della teoria.

**Esempio 1.**

$$\lim_{x\to0} \frac{\arcsin x}{x}$$

- L'arcoseno è continuo (inversa di una funzione continua), $\arcsin 0 = 0$: forma $\frac00$.
- Pongo $x = \sin y$, con il seno **ristretto** a $[-\pi/2, \pi/2]$ (lì è invertibile). Se $x \to 0$, $y = \arcsin x \to 0$.
- $\arcsin(\sin y) = y$, quindi il limite diventa $\lim_{y\to0} \frac{y}{\sin y} = 1$ (reciproco del limite fondamentale). Poiché $y \to 0$, la restrizione non dà fastidio: conta solo cosa succede vicino a $0$.
- Allo stesso modo si tratta $\frac{\arctan x}{x}$ (lasciato agli studenti).

**Esempio 2.**

$$\lim_{x\to0} \frac{\sin 3x}{\tan 5x}$$

- Forma $\frac00$. Scrivendo $\tan 5x = \frac{\sin 5x}{\cos 5x}$, il fattore $\cos 5x \to 1$ non dà problemi: basta calcolare $\lim \frac{\sin 3x}{\sin 5x}$.
- Moltiplico e divido per $3x$ e per $5x$:

$$\frac{\sin 3x}{\sin 5x} = \frac{\sin 3x}{3x} \cdot \frac{5x}{\sin 5x} \cdot \frac35$$

- $\frac{\sin 3x}{3x} \to 1$ con il cambio $y = 3x$ (invertibile; se $x \to 0$ anche $y \to 0$). Il limite è $\frac35$.

**Attenzione.** $\frac{\sin 3x}{x}$ non tende a $1$ ma a $3$: perché venga $1$ serve **lo stesso argomento** sopra e sotto.

---

## 8. Anticipo: limiti e successioni

**L'idea.** Se $\lim_{x\to+\infty} f(x) = L$ e prendo una qualunque successione $x_n \to +\infty$ di punti del dominio, allora $f(x_n) \to L$. Lo stesso per $x \to x_0$ (anche con limite $+\infty$).

**Il teorema (da dimostrare la settimana dopo).** Vale anche il viceversa:

$$\lim_{x\to x_0} f(x) = L \iff \text{per ogni successione } x_n \to x_0 \text{ (nel dominio, } x_n \neq x_0\text{)},\ f(x_n) \to L$$

(la condizione $x_n \neq x_0$ non è leggibile nella trascrizione, che qui è incerta). **A cosa servirà:** a dimostrare facilmente che certi limiti **non esistono**, come quelli lasciati finora con il punto interrogativo.

---

## Esercizi proposti dal prof (da fare)

- Dimostrare il teorema del confronto con le definizioni (facoltativo, "un po' lunghetto").
- Calcolare $\lim_{x\to0} \frac{\arctan x}{x}$ con un cambio di variabile.
