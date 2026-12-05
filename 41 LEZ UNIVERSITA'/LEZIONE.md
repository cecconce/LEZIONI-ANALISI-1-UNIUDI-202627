# 41 LEZ UNIVERSITA' – Uso della tabella di Taylor (somma, prodotto, composizione, quoziente), limiti con Taylor, confronto tra infinitesimi

- **Docente:** prof. Lorenzo Freddi – Analisi Matematica 1, Università di Udine, a.a. 2026/27
- **Data della lezione:** 25/11/2026, videolezioni ore 8:31 (1 h 3 min) e ore 9:46 (35 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Ripasso: formula di Taylor con resto di Peano
2. Se $f$ è un polinomio: il polinomio di Taylor è un "troncamento"
3. Regole per usare la tabella: somma e prodotto
4. Composizione e quoziente (divisione secondo le potenze crescenti)
5. Calcolare un limite con i polinomi di Taylor
6. Quando la regola del quoziente non vale: $\frac{x}{\sin x}$
7. Confronto tra infinitesimi: stesso ordine, parte principale, equivalenza, ordine superiore
8. Infinitesimo campione, infinitesimi non confrontabili, infiniti

## Materiali su Drive (solo link)

- Cartella [ANALISI 1 PROF. LORENZO FREDDI](https://drive.google.com/drive/folders/1OgQIBe9c9f1YIxR2XMhxxLRMG_xvAXVC) – slide del prof. Freddi (tabella delle formule di Mac Laurin, confronto tra infinitesimi)
- Cartella [ANALISI 1](https://drive.google.com/drive/folders/1FPDiiLj8EaTNsb37LCXdhxmXUU1IMb--) – contiene la trascrizione delle videolezioni (lezione del 25/11)

---

## 1. Ripasso

$$f(x) = \underbrace{\sum_{k=0}^{n} \frac{f^{(k)}(x_0)}{k!}(x - x_0)^k}_{P_{n,x_0}(x)} + R_{n,x_0}(x), \qquad R_{n,x_0}(x) = o\big((x - x_0)^n\big) \ \ (x \to x_0)$$

L'uguaglianza tra $f$ e il polinomio vale solo se $f$ è un polinomio; in generale resta un errore, e Taylor dice che vicino a $x_0$ è piccolo: va a zero più velocemente di $(x - x_0)^n$. In tabella ci sono le formule di Mac Laurin ($x_0 = 0$) di $e^x$, $\sin$, $\cos$, $\log(1+x)$, $(1+x)^\alpha$… Nessuna di queste funzioni è un polinomio ($(1+x)^\alpha$ lo è solo se $\alpha$ è un intero positivo).

---

## 2. Se la funzione è già un polinomio

**Con i numeri.** $f(x) = 1 - 2x + 4x^2 - x^3 - x^4 + 3x^5$. Calcolando $f(0) = 1$, $f'(0) = -2$, $f''(0) = 8$, $f'''(0) = -6$:

$$P_3(x) = 1 - 2x + \frac{8}{2}x^2 - \frac{6}{6}x^3 = 1 - 2x + 4x^2 - x^3$$

cioè **i termini di $f$ fino al grado 3**. Il resto è $-x^4 + 3x^5$, ed è davvero $o(x^3)$: diviso per $x^3$ dà $-x + 3x^2 \to 0$. Questa osservazione serve per le regole che seguono: "prendere il polinomio di Taylor di grado $n$ di un polinomio" vuol dire buttare via i termini di grado maggiore di $n$.

---

## 3. Somma e prodotto

**Somma.** Se $f = P_n + o(x^n)$ e $g = Q_n + o(x^n)$, allora $f + g = P_n + Q_n + o(x^n)$, perché $o(x^n) + o(x^n) = o(x^n)$ (e anche $2\,o(x^n) = o(x^n)$: si verifica col limite). Quindi

$$P_n(f + g) = P_n(f) + P_n(g)$$

**Prodotto.** $(P_n + o(x^n))(Q_n + o(x^n)) = P_nQ_n + P_n\,o(x^n) + Q_n\,o(x^n) + o(x^n)\,o(x^n)$. Gli ultimi tre termini sono $o(x^n)$. Ma $P_nQ_n$ ha grado $2n$: si tengono i suoi termini **fino al grado $n$** e gli altri finiscono nell'o piccolo.

$$P_n(f g) = P_n\big(P_n(f) \cdot P_n(g)\big) \quad \text{(prodotto dei polinomi, troncato al grado } n)$$

---

## 4. Composizione e quoziente

- **Composizione:** si compongono i polinomi di ordine $n$ e si buttano i termini di grado maggiore di $n$.
- **Quoziente:** se $g(x_0) \ne 0$ (quindi $g \ne 0$ vicino a $x_0$), si divide il polinomio del numeratore per quello del denominatore **secondo le potenze crescenti** e ci si ferma al grado $n$.

**Con i numeri.** Polinomio di ordine 2 di $\dfrac{1}{1 - 2x + 3x^2 + x^4}$. Divisione in colonna partendo dalle potenze più basse:

- $1 : 1 = 1$, resto $2x - 3x^2 - x^4$;
- $2x : 1 = 2x$, nuovo resto $x^2 - 6x^3 - x^4 - 2x^5$;
- $x^2 : 1 = x^2$, nuovo resto $-4x^3 - 4x^4 - 2x^5 - x^6$.

Ogni passo è un'uguaglianza esatta: $\frac{1}{1 - 2x + 3x^2 + x^4} = 1 + 2x + x^2 + \frac{-4x^3 - \dots}{1 - 2x + 3x^2 + x^4}$, e l'ultima frazione è $o(x^2)$. Quindi $P_2 = 1 + 2x + x^2$.

---

## 5. Un limite con Taylor

**Perché funziona.** I polinomi di Taylor sono nati da de l'Hôpital: sostituire nel limite il polinomio di grado $n$ è come applicare de l'Hôpital $n$ volte in un colpo solo. Se al denominatore c'è $x^4$, sostituisco al numeratore il suo polinomio di ordine 4:

$$\lim_{x \to 0} \frac{P_4(x) + o(x^4)}{x^4} = \lim_{x \to 0} \frac{P_4(x)}{x^4} \qquad \text{perché } \frac{o(x^4)}{x^4} \to 0$$

Con de l'Hôpital invece servirebbero quattro derivate di un prodotto di tre funzioni ("saremmo masochisti"). E anche calcolare le derivate per scrivere $P_4$ non conviene: si usa la tabella.

**L'esercizio.** Calcolare (forma $0/0$) $\displaystyle\lim_{x \to 0} \frac{\cos(\sin x) + \frac{x}{2}\cos x \sin x - 1}{x^4}$ (testo ricostruito dalla trascrizione).

**La parte difficile: $\cos(\sin x)$ all'ordine 4.** Scrivo $\cos y = 1 - \frac{y^2}{2} + \frac{y^4}{4!} + o(y^4)$ e metto $y = \sin x$; poi $\sin x = x - \frac{x^3}{3!} + o(x^4)$ e $\sin^4 x = x^4 + o(x^4)$ (perché $\frac{\sin x}{x} \to 1$). Nel quadrato $\left(x - \frac{x^3}{6}\right)^2$ tengo solo $x^2$ e il doppio prodotto $-\frac{2x^4}{6}$; tutto il resto ($x^6$, $x^7$, $o(x^8)$…) va nell'o piccolo:

$$\cos(\sin x) = 1 - \frac{x^2}{2} + \left(\frac{1}{3!} + \frac{1}{4!}\right)x^4 + o(x^4)$$

Il prodotto $\cos x \sin x$ è più semplice ed è lasciato da fare, poi si sommano i polinomi.

---

## 6. Attenzione alle ipotesi: $\frac{x}{\sin x}$

Applicando alla cieca la regola del quoziente all'ordine 2 si ottiene $\frac{x}{x} = 1$, cioè $\frac{x}{\sin x} = 1 + o(x^2)$: **falso** (dividendo per $x^2$ il limite non è $0$). Il motivo: il denominatore $\sin x$ si annulla in $0$, l'ipotesi della regola non vale.

**Il trucco.** Sviluppo il seno a un ordine più alto, raccolgo $x$ e semplifico:

$$\frac{x}{\sin x} = \frac{x}{x - \frac{x^3}{3!} + o(x^4)} = \frac{1}{1 - \frac{x^2}{6} + o(x^3)}$$

Ora il denominatore vale $1$ in $0$ e la divisione per potenze crescenti si può fare. Stesso trucco per $\frac{x}{\tan x}$.

---

## 7. Confronto tra infinitesimi

**L'idea.** Due funzioni che tendono a $0$ si confrontano col limite del rapporto. Se $\frac{f}{g} \to 0$ può darsi che $\frac{f}{g^\alpha}$ dia invece un numero non nullo: per questo nella definizione c'è un esponente $\alpha > 0$ ($g \to 0$ implica $g^\alpha \to 0$).

**I simboli del prof.** $f(x) \to 0$, $g(x) \to 0$ per $x \to x_0$ e

$$\lim_{x \to x_0} \frac{f(x)}{g(x)^\alpha} = k \in \mathbb{R} \setminus \{0\}$$

($k$ reale non nullo: niente $0$, niente $\pm\infty$). Allora:

- $f$ e $g^\alpha$ sono **dello stesso ordine**; $f$ è **di ordine $\alpha$ rispetto a $g$**.
- $k\,g^\alpha$ è la **parte principale** di $f$ rispetto a $g$: dal limite, $f(x) \approx k\,g(x)^\alpha$, più precisamente $f(x) = k\,g(x)^\alpha + o\big(g(x)^\alpha\big)$.
- Se $k = 1$: $f$ e $g^\alpha$ sono **equivalenti**, $f \sim g^\alpha$.
- Se il limite è $0$: $f = o(g^\alpha)$, $f$ è **di ordine superiore** (e $g^\alpha$ di ordine inferiore rispetto a $f$).

**Con i numeri.**

- $\frac{x^3}{\sin x} \to 0$, ma $\frac{x^3}{\sin^3 x} \to 1$: $x^3$ e $\sin^3 x$ hanno lo stesso ordine, $x^3$ è di ordine 3 rispetto a $\sin x$, e sono equivalenti.
- $\frac{2x^3}{\sin^3 x} \to 2$: moltiplicare per una costante non cambia l'ordine; la parte principale di $2x^3$ è $2\sin^3 x$. Col reciproco ($\to \frac12$): $\sin^3 x = x^3 + o(x^3)$.

---

## 8. Infinitesimo campione e casi particolari

- $g$ è l'**infinitesimo campione**. Se non si dice rispetto a cosa, "di ordine $\alpha$" vuol dire rispetto a $x - x_0$, il più semplice. Se $x_0 = +\infty$, $x - x_0$ non ha senso: si usa per esempio $\frac{1}{x}$.
- **Non confrontabili.** $f(x) = |x|$, $g(x) = x$ per $x \to 0$: $\frac{|x|}{x^\alpha}$ non tende mai a un $k \ne 0$ (per $\alpha = 1$ il limite non esiste, per $\alpha < 1$ viene $0$…). Si dice che i due infinitesimi non sono confrontabili.
- Lo stesso linguaggio vale per gli **infiniti** (funzioni che tendono a $\pm\infty$): ordine superiore, ordine $\alpha$, non confrontabili.

---

## Esercizi proposti dal prof (da fare)

- Scrivere i polinomi di Mac Laurin di seno e coseno calcolando le derivate.
- Verificare che $1 + 2x + x^2 + \frac{-4x^3 - 4x^4 - 2x^5 - x^6}{1 - 2x + 3x^2 + x^4}$ è uguale alla funzione di partenza e che l'ultima frazione è $o(x^2)$.
- Trovare il polinomio di ordine 4 di $\cos x \sin x$ (e di $\frac{x}{2}\cos x\sin x$), sommarlo a quello di $\cos(\sin x)$ e calcolare il limite del §5.
- Polinomio di ordine 2 di $\frac{x}{\sin x}$ e di $\frac{x}{\tan x}$ col trucco del §6; verificare che $\frac{x}{\sin x} - 1$ non è $o(x^2)$.
- Esercizi di calcolo di limiti sulle slide (in parte svolti).
- Riscrivere la definizione di confronto prendendo come infinitesimo campione $x - x_0$, e poi $\frac1x$ per $x \to +\infty$.
- Riscrivere le definizioni per gli infiniti.
- Verificare che $\sin^3 x - x^3 = o(x^3)$.
