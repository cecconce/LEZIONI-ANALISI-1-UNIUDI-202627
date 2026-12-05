# 36 LEZ UNIVERSITA' – Derivata, derivabile ⇒ continua, regole di derivazione, funzione composta e inversa

- **Docente:** prof. Lorenzo Freddi – Analisi Matematica 1, Università di Udine, a.a. 2026/27
- **Data della lezione:** 18/11/2026, videolezioni ore 8:31 (1 h 2 min) e ore 9:44 (31 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Dalla velocità media alla velocità istantanea
2. Definizione di funzione derivabile e di derivata, rapporto incrementale
3. Derivata delle funzioni affini; $|x|$ non è derivabile in $0$ (punto angoloso)
4. Teorema: derivabile $\Rightarrow$ continua (non viceversa)
5. Derivata di somma, multiplo, prodotto e quoziente
6. Derivate di $x^n$, $a^x$, $\sin$, $\cos$, $\tan$
7. Derivata della funzione composta
8. Derivata della funzione inversa: arcoseno, logaritmo; derivata di $x^\alpha$ con $\alpha$ reale

## Materiali su Drive (solo link)

- Cartella [ANALISI 1 PROF. LORENZO FREDDI](https://drive.google.com/drive/folders/1OgQIBe9c9f1YIxR2XMhxxLRMG_xvAXVC) – slide del prof. Freddi (calcolo differenziale, tabella delle derivate)
- Cartella [ANALISI 1](https://drive.google.com/drive/folders/1FPDiiLj8EaTNsb37LCXdhxmXUU1IMb--) – contiene la trascrizione delle videolezioni (lezione del 18/11)

---

## 1. L'idea fisica

Un corpo cade: all'istante $t_0$ è alla quota $q(t_0)$, dopo un tempo $h$ alla quota $q(t_0 + h)$. La **velocità media** è variazione di quota su variazione di tempo:

$$\frac{q(t_0 + h) - q(t_0)}{h}$$

Più piccolo è $h$, più la media si avvicina alla velocità "nell'istante $t_0$". Facendo $h \to 0$ si ottiene una forma $\frac00$, ma il limite può esistere: i fisici lo chiamano **velocità istantanea**, gli analisti **derivata** $q'(t_0)$.

---

## 2. Definizione

Sia $f : A \to \mathbb{R}$ e $x_0 \in A$ di accumulazione per $A$ (un po' più del solito: $x_0$ deve stare **anche nel dominio**). $f$ è **derivabile in $x_0$** se esiste **ed è finito**

$$f'(x_0) := \lim_{h \to 0} \frac{f(x_0 + h) - f(x_0)}{h} = \lim_{x \to x_0} \frac{f(x) - f(x_0)}{x - x_0}$$

(seconda forma col cambio di variabile $x = x_0 + h$). Il rapporto si chiama **rapporto incrementale** ($h$ è l'incremento); è **sempre** una forma $\frac00$.

**Altri simboli:** $\frac{df}{dx}(x_0)$ (per la quota: $\frac{dq}{dt}$), $Df(x_0)$.

$f$ è derivabile in un insieme se lo è in ogni suo punto (come per la continuità).

---

## 3. Primi esempi

**Funzioni affini** $f(x) = mx + q$:

$$\frac{m(x_0 + h) + q - mx_0 - q}{h} = \frac{mh}{h} = m$$

Derivabili ovunque con derivata $m$. Casi particolari: costante $\to 0$, identità $\to 1$.

**Valore assoluto** $f(x) = |x|$, per casi:
- $x_0 > 0$: in un intorno di $x_0$ anche $x > 0$, il rapporto è $\frac{x - x_0}{x - x_0} = 1$. Derivata $1$ (vicino a $x_0$, $|x|$ coincide con l'identità).
- $x_0 < 0$: allo stesso modo derivata $-1$.
- $x_0 = 0$: $\frac{|x|}{x}$ ha limite destro $1$ e sinistro $-1$, quindi **il limite non esiste**: $|x|$ non è derivabile in $0$. È un **punto angoloso**: derivata destra e sinistra finite ma diverse.

Il prof insiste: per togliere un valore assoluto l'idea standard è **ragionare per casi** sul segno (già usata molte volte), non le disuguaglianze triangolari né elevare al quadrato.

---

## 4. Derivabile $\Rightarrow$ continua

**Teorema.** Se $f$ è derivabile in $x_0$, allora è continua in $x_0$. (Dimostrazione richiesta all'esame: brevissima.)

**Dimostrazione.** Divido e moltiplico per $x - x_0$:

$$\lim_{x \to x_0} \big(f(x) - f(x_0)\big) = \lim_{x \to x_0} \frac{f(x) - f(x_0)}{x - x_0} \cdot (x - x_0) = f'(x_0) \cdot 0 = 0$$

Quindi $f(x) \to f(x_0)$. **Punto delicato da scrivere all'esame:** $f'(x_0) \cdot 0 = 0$ solo perché $f'(x_0)$ è **finito** (altrimenti sarebbe una forma indeterminata): è qui che serve il "finito" della definizione.

**Il viceversa è falso:** $|x|$ è continua in $0$ ma non derivabile. Quindi le derivabili sono un sottoinsieme **proprio** delle continue (se fossero uguali, la derivata non sarebbe un concetto nuovo).

---

## 5. Regole di derivazione

Se $f$, $g$ sono derivabili in $x$ e $\alpha \in \mathbb{R}$:

$$(f + g)' = f' + g', \qquad (\alpha f)' = \alpha f', \qquad (fg)' = f'g + fg', \qquad \left(\frac fg\right)' = \frac{f'g - fg'}{g^2} \ \ (g(x) \ne 0)$$

- **Somma:** riordinando, il rapporto incrementale di $f + g$ è la somma dei due rapporti incrementali; il limite della somma è la somma dei limiti.
- **Prodotto: non è il prodotto delle derivate.** Moltiplicando i due rapporti incrementali vengono un $h^2$ e termini misti che non si semplificano. Si aggiunge e toglie il termine misto $f(x + h)g(x)$:

$$\frac{f(x+h)g(x+h) - f(x)g(x)}{h} = f(x + h)\,\frac{g(x+h) - g(x)}{h} + \frac{f(x+h) - f(x)}{h}\, g(x) \to f(x)g'(x) + f'(x)g(x)$$

usando che $f(x + h) \to f(x)$ perché $f$, derivabile, è continua (teorema appena visto).
- **Quoziente:** si può vedere $\frac fg = f \cdot \frac1g$ (da fare).

---

## 6. Derivate delle funzioni elementari

- $(x^2)' = (x \cdot x)' = 1 \cdot x + x \cdot 1 = 2x$; $(x^3)' = (x^2 \cdot x)' = 2x \cdot x + x^2 = 3x^2$; $(x^4)' = 4x^3$. In generale $(x^n)' = n x^{n-1}$, da dimostrare **per induzione** (come la definizione $x^{n+1} = x^n \cdot x$).
- $(a^x)' = a^x \log a$; in particolare $(e^x)' = e^x$: l'esponenziale in base $e$ non cambia derivando. Si usa il limite fondamentale $\frac{a^x - 1}{x} \to \log a$.
- $(\sin x)' = \cos x$ (con $\frac{\sin x}{x} \to 1$), $(\cos x)' = -\sin x$.
- $(\tan x)' = \frac1{\cos^2 x} = 1 + \tan^2 x$ (regola del quoziente).

Tutte vanno in una **tabella delle derivate** (sulle slide anche le iperboliche e le loro inverse) da tenere sott'occhio.

---

## 7. Derivata della funzione composta

$\cos(x^3)$ non è un prodotto: è una composizione. Se $g$ è derivabile in $x$ e $f$ è derivabile in $g(x)$:

$$\big(f(g(x))\big)' = f'(g(x)) \cdot g'(x)$$

La derivata del "prodotto di composizione" è il prodotto delle derivate, ciascuna **nel suo punto**: $f'$ va calcolata in $g(x)$, non in $x$, che potrebbe non stare nemmeno nel dominio di $f$. Esempio: $g(x) = -x$ su $(-\infty, 0)$, $f(y) = \sqrt y$; $f(g(x)) = \sqrt{-x}$ ha senso, $f(x)$ no.

**Dimostrazione.** Divido e moltiplico per $g(x) - g(x_0)$:

$$\frac{f(g(x)) - f(g(x_0))}{x - x_0} = \frac{f(g(x)) - f(g(x_0))}{g(x) - g(x_0)} \cdot \frac{g(x) - g(x_0)}{x - x_0} \to f'(g(x_0))\, g'(x_0)$$

---

## 8. Derivata della funzione inversa

**Ripasso.** $\arcsin$ è l'inversa del seno **ristretto** a $[-\pi/2, \pi/2]$.

**Il trucco.** $\sin(\arcsin x) = x$. Derivo entrambi i membri (a sinistra con la regola della composta):

$$\cos(\arcsin x) \cdot (\arcsin x)' = 1 \quad \Longrightarrow \quad (\arcsin x)' = \frac{1}{\cos(\arcsin x)} = \frac{1}{\sqrt{1 - x^2}}$$

(l'ultima uguaglianza viene dall'identità fondamentale, era un esercizio della lezione 11).

**In generale** (formula di derivazione della funzione inversa, con denominatore $\ne 0$):

$$(f^{-1})'(x) = \frac{1}{f'(f^{-1}(x))}$$

Se si dimentica, si ricava in due passaggi da $f(f^{-1}(x)) = x$. Con $e^{\log x} = x$ si ottiene $(\log x)' = \frac1x$.

**Potenze a esponente reale.** Per $x > 0$, $\alpha \in \mathbb{R}$: $x^\alpha = e^{\alpha \log x}$, quindi

$$(x^\alpha)' = e^{\alpha \log x} \cdot \frac{\alpha}{x} = x^\alpha \cdot \frac\alpha x = \alpha x^{\alpha - 1}$$

la stessa formula degli esponenti naturali.

---

## Esercizi proposti dal prof (da fare)

- Calcolare la derivata di $x^2$ con il limite del rapporto incrementale.
- Dimostrare $(\alpha f)' = \alpha f'$ e la regola del quoziente (anche come $f \cdot \frac1g$).
- Dimostrare per induzione $(x^n)' = n x^{n-1}$.
- Dimostrare $(a^x)' = a^x \log a$, $(\sin x)' = \cos x$, $(\cos x)' = -\sin x$ con il rapporto incrementale e i limiti fondamentali; ricavare $(\tan x)'$.
- Calcolare la derivata dell'arcoseno con il rapporto incrementale (cambio di variabile).
- Ricavare $(\log x)' = \frac1x$ con la formula della funzione inversa.
- Calcolare le derivate di arcocoseno e arcotangente e confrontarle con la tabella.
- Esercizio sulla slide: studiare continuità, derivabilità e continuità della derivata di una funzione definita per casi.
