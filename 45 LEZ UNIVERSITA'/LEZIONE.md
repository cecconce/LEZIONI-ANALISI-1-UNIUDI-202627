# 45 LEZ UNIVERSITA' – Tutte le primitive su un intervallo, formula fondamentale del calcolo integrale, tabelle di primitive, integrazione per parti

- **Docente:** prof. Lorenzo Freddi – Analisi Matematica 1, Università di Udine, a.a. 2026/27
- **Data della lezione:** 01/12/2026, videolezioni ore 8:35 (57 min) e ore 9:43 (36 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Senza continuità il teorema fondamentale non vale
2. Su un intervallo le primitive differiscono per una costante
3. Formula fondamentale del calcolo integrale
4. Funzioni con punti di discontinuità
5. Tabelle di primitive e regole ($f^\alpha f'$, $f'/f$, somma, $f(\alpha x + \beta)$)
6. Esercizi di calcolo di primitive
7. Esistenza e calcolo di integrali definiti (completamento del quadrato)
8. Formula di integrazione per parti

## Materiali su Drive (solo link)

- Cartella [ANALISI 1 PROF. LORENZO FREDDI](https://drive.google.com/drive/folders/1OgQIBe9c9f1YIxR2XMhxxLRMG_xvAXVC) – slide del prof. Freddi (calcolo integrale, tabelle delle primitive)
- Cartella [ANALISI 1](https://drive.google.com/drive/folders/1FPDiiLj8EaTNsb37LCXdhxmXUU1IMb--) – contiene la trascrizione delle videolezioni (lezione del 01/12)

---

## 1. Le ipotesi servono

Domanda da farsi sempre davanti a un teorema: le ipotesi sono davvero necessarie? Per $f = -1$ su $[-1, 0]$, $f = 1$ su $(0, 1]$ (non continua in $0$) la funzione integrale con $x_0 = 0$ è $F(x) = |x|$, **non derivabile in $0$**: senza continuità il teorema fondamentale non vale (e infatti questa $f$ non ha primitive).

---

## 2. Tutte le primitive

**Teorema.** Sia $I$ un **intervallo**, $f : I \to \mathbb{R}$ e $F$ una primitiva di $f$. Allora

$$\int f(x)\,dx = \{F + c : c \in \mathbb{R}\}$$

Aggiungendo una costante si ottiene ancora una primitiva; il teorema dice che **non ce ne sono altre**.

**Se il dominio non è un intervallo è falso.** $f(x) = x$ su $A = [-2, -1] \cup [1, 2]$. La funzione

$$G(x) = \begin{cases} \frac{x^2}{2} & x \in [-2, -1] \\ \frac{x^2}{2} + 1 & x \in [1, 2] \end{cases}$$

ha $G' = x$ su tutto $A$, ma $G - \frac{x^2}{2}$ vale $0$ su un pezzo e $1$ sull'altro: non è costante. Le primitive sono $\frac{x^2}{2}$ più una costante **su ciascun intervallo** (anche diverse tra loro).

**Dimostrazione.** L'inclusione $\{F + c\} \subseteq \int f$ è nota. Viceversa, sia $y$ una primitiva e $w = y - F$. Allora $w' = y' - F' = f - f = 0$ e, poiché $I$ è un intervallo, $w$ è costante (conseguenza del teorema di Lagrange): $w = c$, cioè $y = F + c$.

**Conseguenza.** Se $f$ è continua sull'intervallo $I$, le primitive sono esattamente $F(x) = \int_{x_0}^{x} f(t)\,dt + c$.

---

## 3. Formula fondamentale del calcolo integrale

Con $F(x) = \int_{x_0}^x f + c$ e $I = [a, b]$:

$$F(b) - F(a) = \int_{x_0}^{b} f + c - \int_{x_0}^{a} f - c = \int_{a}^{x_0} f + \int_{x_0}^{b} f = \int_a^b f$$

**Teorema.** Se $f$ è continua su $[a, b]$ e $F$ è una qualunque primitiva di $f$:

$$\int_a^b f(x)\,dx = F(b) - F(a) = \big[F(x)\big]_a^b$$

Non servono più somme inferiori, superiori, sup e inf: basta trovare una primitiva.

---

## 4. Se $f$ ha discontinuità

Applicare la formula a una funzione non continua può dare un risultato sbagliato. Se $f$ ha un salto in $c$, si spezza: $\int_a^b f = \int_a^c f + \int_c^b f$ e si applica la formula a ciascun pezzo, dove $f$ è continua. Con $r$ punti di discontinuità si sommano $r + 1$ integrali.

---

## 5. Tabelle di primitive

**Prima tabella** = tabella delle derivate letta al contrario: $k \to kx$; $x^\alpha \to \frac{x^{\alpha+1}}{\alpha+1}$ ($\alpha \ne -1$); $\frac1x \to \log|x|$; $\sin \to -\cos$; $\cos \to \sin$; …

**Seconda tabella** (funzioni composte):

$$f(x)^\alpha f'(x) \ \to \ \frac{f(x)^{\alpha+1}}{\alpha + 1} \quad (\alpha \ne -1), \qquad \frac{f'(x)}{f(x)} \ \to \ \log|f(x)|$$

Si verifica derivando: $\frac{d}{dx}\frac{f^{\alpha+1}}{\alpha+1} = \frac{(\alpha+1) f^\alpha f'}{\alpha+1} = f^\alpha f'$. Il caso $\alpha = -1$ è la seconda formula.

**Con i numeri.** $\sin^3 x \cos x$ è della forma $f^3 f'$ con $f = \sin$:

$$\int_0^{\pi/2} \sin^3 x \cos x\,dx = \left[\frac{\sin^4 x}{4}\right]_0^{\pi/2} = \frac14$$

(tra $0$ e $\pi$ verrebbe $0$).

**Regole.**

- $F + G$ è una primitiva di $f + g$; $\alpha F$ è una primitiva di $\alpha f$ (si verifica derivando).
- $\dfrac{F(\alpha x + \beta)}{\alpha}$ è una primitiva di $f(\alpha x + \beta)$, $\alpha \ne 0$: derivando, la derivata interna $\alpha$ si semplifica. Attenzione: vale solo dentro una funzione **affine** $\alpha x + \beta$, non per una composizione qualunque come $\sin(e^x)$ (quella si farà per sostituzione).

---

## 6. Calcolo di primitive: gli esempi in aula

- $f(x) = 3 + \frac{x}{2} - 2x^3$: $F(x) = 3x + \frac{x^2}{4} - \frac{x^4}{2}$. **Conviene sempre verificare derivando.** Il dominio è $\mathbb{R}$ (intervallo): tutte le primitive sono $F + c$.
- $f(x) = \frac{x + 1}{x + 2}$, dominio $(-\infty, -2) \cup (-2, +\infty)$ (non è un intervallo). Non c'è in tabella; "vorrei $x + 2$ al numeratore": lo aggiungo e lo tolgo,

$$\frac{x + 1}{x + 2} = \frac{x + 2}{x + 2} - \frac{1}{x + 2} = 1 - \frac{1}{x + 2} \qquad \Rightarrow \qquad F(x) = x - \log|x + 2|$$

- $f(x) = (3x + 2)^{-1/2} = \frac{1}{\sqrt{3x + 2}}$, dominio $x > -\frac23$. Una primitiva di $x^{-1/2}$ è $2\sqrt{x}$, quindi $F(x) = \frac{2\sqrt{3x + 2}}{3}$.
- $\tan^2 x = (1 + \tan^2 x) - 1$: $F(x) = \tan x - x$.
- $\sin 2x + 3\cos(2x + 1) + e^{3x}$: tre composizioni con funzioni affini (lasciato da fare).
- $\frac{2x}{1 + x^2}$: il numeratore è la derivata del denominatore, $F(x) = \log(1 + x^2)$ (oppure dalla prima tabella).

---

## 7. Integrali definiti: esistenza e calcolo

**Esercizio.** Discutere l'esistenza di $\int_{-1/2}^{0} \frac{dx}{x^2 + x + 1}$ e calcolarlo.

- **Esistenza.** Il discriminante di $x^2 + x + 1$ è negativo: il denominatore non si annulla, dominio $\mathbb{R}$, $f$ continua. Per il **teorema di integrabilità delle funzioni continue** l'integrale esiste. Il prof: allo scritto citate il teorema che usate (se non lo scrivete, all'orale ve lo chiede).
- **Calcolo.** In tabella c'è $\frac{1}{x^2 + k^2}$ (e vale anche con $\alpha x + \beta$ al posto di $x$). **Completo il quadrato:** $x^2 + x + 1 = \left(x + \frac12\right)^2 + \frac34$, quindi $k = \frac{\sqrt3}{2}$ e

$$F(x) = \frac{2}{\sqrt3}\arctan\frac{x + \frac12}{\frac{\sqrt3}{2}} = \frac{2}{\sqrt3}\arctan\frac{2x + 1}{\sqrt3}$$

poi $F(0) - F\!\left(-\frac12\right)$ (conti finali lasciati da fare).

**Un secondo esercizio** (testo incerto nella trascrizione): integrando con $\sqrt{x(1 - x)}$ al denominatore, su $\left[\frac14, \frac12\right]$. Dominio: $x(1 - x) > 0$ se i fattori hanno lo stesso segno; il caso "entrambi negativi" ($x < 0$ e $x > 1$) è vuoto, resta $(0, 1)$. L'intervallo di integrazione è contenuto nel dominio, $f$ è continua lì, quindi l'integrale esiste. Per calcolarlo si completa il quadrato come prima.

---

## 8. Integrazione per parti

**Il problema.** Per le somme è facile; per i prodotti no: $F\,G$ **non** è una primitiva di $f\,g$ (derivando viene $fG + Fg$).

**L'idea.** Parto dalla derivata del prodotto, $(fg)' = f'g + fg'$, e la integro su $[a, b]$ (servono $f, g$ derivabili con **derivata continua**, così tutto è integrabile). L'integrale di una derivata è la funzione calcolata agli estremi:

$$\big[f g\big]_a^b = \int_a^b f' g + \int_a^b f g' \qquad \Rightarrow \qquad \int_a^b f'(x) g(x)\,dx = \big[f(x) g(x)\big]_a^b - \int_a^b f(x) g'(x)\,dx$$

**Teorema (integrazione per parti).** Vale per $f, g$ derivabili con derivata continua; vale anche per gli integrali indefiniti: $\int f' g = f g - \int f g'$.

La derivata "passa" da $f$ a $g$: conviene quando $f g'$ è più facile da integrare di $f' g$.

**Con i numeri.** $\int_1^2 x \log x\,dx$. Di $x$ è facile sia derivare che integrare; del logaritmo è più facile la derivata. Quindi $f' = x$ ($f = \frac{x^2}{2}$) e $g = \log x$ ($g' = \frac1x$):

$$\int_1^2 x\log x\,dx = \left[\frac{x^2}{2}\log x\right]_1^2 - \int_1^2 \frac{x^2}{2}\cdot\frac1x\,dx = 2\log 2 - \int_1^2 \frac{x}{2}\,dx$$

e l'ultimo integrale è l'area di un trapezio.

---

## Esercizi proposti dal prof (da fare)

- Verificare per derivazione le primitive trovate ($x - \log|x + 2|$, $\frac23\sqrt{3x + 2}$, $\log(1 + x^2)$) e le formule della seconda tabella.
- Primitive di $\sin 2x + 3\cos(2x + 1) + e^{3x}$ e di $\sin^2 x\cos x$.
- Finire il calcolo di $\int_{-1/2}^0 \frac{dx}{x^2 + x + 1}$ e del secondo esercizio del §7.
- Nell'esempio $\int_1^2 x\log x\,dx$ provare la scelta opposta ($f' = \log x$, $g = x$) e vedere cosa succede.
