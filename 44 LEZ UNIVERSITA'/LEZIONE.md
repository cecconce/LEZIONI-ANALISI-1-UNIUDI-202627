# 44 LEZ UNIVERSITA' – Integrabilità delle funzioni continue, proprietà dell'integrale, media integrale, primitive, teorema fondamentale del calcolo integrale

- **Docente:** prof. Lorenzo Freddi – Analisi Matematica 1, Università di Udine, a.a. 2026/27
- **Data della lezione:** 30/11/2026, videolezioni ore 8:32 (1 h) e ore 9:44 (34 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Avvisi: ponte del 7 dicembre, niente più lezioni il giovedì
2. Le funzioni continue sono integrabili (dimostrazione)
3. Convenzioni su $\int_b^a$ e $\int_a^a$
4. Proprietà: linearità, additività, monotonia
5. $\left|\int f\right| \le \int |f|$
6. Media integrale e teorema della media integrale
7. Primitive e integrale indefinito
8. Una funzione senza primitive
9. Teorema fondamentale del calcolo integrale

## Materiali su Drive (solo link)

- Cartella [ANALISI 1 PROF. LORENZO FREDDI](https://drive.google.com/drive/folders/1OgQIBe9c9f1YIxR2XMhxxLRMG_xvAXVC) – slide del prof. Freddi (proprietà dell'integrale, primitive, teorema fondamentale)
- Cartella [ANALISI 1](https://drive.google.com/drive/folders/1FPDiiLj8EaTNsb37LCXdhxmXUU1IMb--) – contiene la trascrizione delle videolezioni (lezione del 30/11)

---

## 1. Avvisi

Lunedì 7 dicembre si fa il ponte (martedì 8 è festa). Il corso è in anticipo: non ci saranno più lezioni il giovedì, e si finirà comunque prima di Natale.

---

## 2. Le funzioni continue sono integrabili

**Teorema.** $f : [a, b] \to \mathbb{R}$ continua $\Rightarrow$ $f$ integrabile.

**Gli ingredienti.** Le ipotesi sono quelle di Weierstrass: $f$ è limitata e su ogni intervallo chiuso ha massimo e minimo. Per **Heine-Cantor** $f$ è anche **uniformemente continua**: per ogni $\varepsilon > 0$ esiste $\delta > 0$ tale che $|x - y| < \delta \Rightarrow |f(x) - f(y)| < \varepsilon$, con lo stesso $\delta$ per tutti i punti.

**Dimostrazione.** Fisso $\varepsilon$, prendo il $\delta$ di Heine-Cantor e una partizione con punti a distanza minore di $\delta$. Su $[x_{i-1}, x_i]$ il sup è un massimo $f(\xi_i)$ e l'inf un minimo $f(\eta_i)$, con $|\xi_i - \eta_i| < \delta$, quindi $f(\xi_i) - f(\eta_i) < \varepsilon$ (positivo: niente valore assoluto). Allora

$$S(P) - s(P) = \sum_{i=1}^{n} (x_i - x_{i-1})\big(f(\xi_i) - f(\eta_i)\big) < \varepsilon \sum_{i=1}^{n} (x_i - x_{i-1}) = \varepsilon\,(b - a)$$

(la somma delle lunghezze è $b - a$). Anche $\varepsilon(b - a)$ è piccolo a piacere: si conclude con la condizione di Riemann (il passaggio da $\varepsilon(b-a)$ a $\varepsilon$ è lasciato per esercizio).

---

## 3. Convenzioni

$$\int_b^a f := -\int_a^b f \quad (a < b), \qquad \int_a^a f := 0$$

---

## 4. Le tre proprietà fondamentali

Per $f, g$ integrabili su $[a, b]$ e $\alpha, \beta \in \mathbb{R}$:

1. **Linearità:** $\int_a^b (\alpha f + \beta g) = \alpha\int_a^b f + \beta\int_a^b g$. (Con $\alpha = \beta = 1$: integrale della somma = somma degli integrali; con $g = 0$: le costanti escono.) L'integrale non è una funzione reale di variabile reale: "lineare" non vuol dire che ha per grafico una retta.
2. **Additività:** $\int_a^b f = \int_a^c f + \int_c^b f$. Vale anche se $f$ cambia segno e, grazie alle convenzioni, anche se $c$ è **fuori** da $[a, b]$ (purché $f$ sia definita lì): utile nei conti.
3. **Monotonia:** $f(x) \le g(x)$ per ogni $x \in [a, b]$ $\Rightarrow$ $\int_a^b f \le \int_a^b g$.

Seguono tutte dalla definizione (esercizio).

**Il viceversa della monotonia è falso** (da una domanda in aula). Su $[0, 1]$:

$$f(x) = \begin{cases} 4 & x \in [0, \tfrac14] \\ 0 & x \in (\tfrac14, 1] \end{cases} \qquad g(x) = \begin{cases} 0 & x \in [0, \tfrac14] \\ 4 & x \in (\tfrac14, 1] \end{cases}$$

$\int_0^1 f = 1 < 3 = \int_0^1 g$, ma $f > g$ su $[0, \frac14]$. Il prof: anche le cose semplici vanno scritte per bene, e scriverle richiede tempo; è così che si acquisisce abilità.

---

## 5. Valore assoluto

Da $-|f| \le f \le |f|$ e dalla monotonia (con linearità per il segno):

$$-\int_a^b |f| \le \int_a^b f \le \int_a^b |f|, \qquad \text{cioè} \qquad \left|\int_a^b f\right| \le \left|\int_a^b |f|\right|$$

- È l'analogo della **disuguaglianza triangolare** (l'integrale estende la somma).
- Se $f \ge 0$ vale l'uguaglianza; se $f$ cambia segno in generale no.
- Il valore assoluto esterno a destra serve solo se $a > b$ (allora l'integrale di $|f|$ è negativo).

---

## 6. Media integrale

**L'idea (il bicchiere di neve).** Riempio di neve un bicchiere con fondo $[a, b]$; il profilo della neve è il grafico di $f$. Quando si scioglie (supponendo che il volume non cambi) il livello diventa costante: è il **livello medio**. Non è una media tra un numero finito di valori, ma tra infiniti.

**I simboli del prof.** Il livello $\xi$ è l'altezza del rettangolo di base $b - a$ con la stessa area del sottografico:

$$\xi\,(b - a) = \int_a^b f \qquad \Rightarrow \qquad \xi = \frac{1}{b - a}\int_a^b f \quad \text{(media integrale)}$$

"Somma" dei valori divisa per l'ampiezza dell'intervallo, che fa la parte del "numero di valori".

**Teorema della media integrale.** Se $f$ è **continua** su $[a, b]$, esiste $c \in [a, b]$ con

$$\frac{1}{b - a}\int_a^b f = f(c)$$

Senza continuità è falso: il grafico può "saltare" il livello medio. Per la dimostrazione si usa il teorema degli zeri, spostando il livello $0$ al livello $\xi$ (cioè il teorema dei valori intermedi).

---

## 7. Primitive e integrale indefinito

**Definizione.** Sia $f : I \to \mathbb{R}$, $I$ intervallo. $F : I \to \mathbb{R}$ è una **primitiva** di $f$ se $F$ è derivabile e $F' = f$ in $I$.

È il problema inverso della derivazione: trovare le primitive vuol dire risolvere l'**equazione differenziale** $y' = f$. (Già visto: $y' = y$ ha come soluzioni $c\,e^x$, $c \in \mathbb{R}$.)

**Integrale indefinito.** L'insieme di tutte le primitive si indica

$$\int f(x)\,dx = \{F : I \to \mathbb{R} \text{ derivabile} : F' = f\}$$

Attenzione: somiglia all'integrale definito, ma è tutt'altro. $\int_a^b f$ è un **numero** (un'area, se esiste); $\int f(x)\,dx$ è un **insieme di funzioni**.

**Con i numeri.**

- $f(x) = 1$: $F(x) = x$, e anche $x + c$.
- $f(x) = x$: $\frac{x^2}{2} + c$ ($x^2$ ha derivata $2x$: divido per 2).
- $f(x) = e^x$: $e^x + c$. La costante va **sommata**: $c\,e^x$ è soluzione di $y' = y$, non primitiva di $e^x$ (salvo $c = 1$).

Una tabella di derivate letta al contrario è una tabella di primitive.

---

## 8. Una funzione senza primitive

$$f(x) = \begin{cases} -1 & x \le 0 \\ 1 & x > 0 \end{cases}$$

Il candidato naturale ($x$ dove $f = 1$, $-x$ dove $f = -1$) è $|x|$, non derivabile in $0$; con costanti diverse sui due pezzi va sempre male. **In un colpo solo:** se $F$ fosse una primitiva, il rapporto incrementale in $0$ è una forma $0/0$ e $F$ è derivabile, quindi si può usare de l'Hôpital da destra e da sinistra:

$$\lim_{x \to 0^+} \frac{F(x) - F(0)}{x} = \lim_{x \to 0^+} f(x) = 1, \qquad \lim_{x \to 0^-} \frac{F(x) - F(0)}{x} = -1$$

I limiti destro e sinistro sono diversi: $F$ non è derivabile in $0$, assurdo. Quindi $\int f(x)\,dx = \emptyset$. (In aula il prof aveva prima applicato de l'Hôpital al limite intero; uno studente ha osservato che serve il limite da destra e da sinistra.) Succede ogni volta che $f$ ha un salto.

---

## 9. Teorema fondamentale del calcolo integrale

**La domanda.** Qual è una primitiva di una funzione continua complicatissima, per esempio un quoziente con logaritmi, arcotangenti, seni…? Risposta: la sua **funzione integrale**.

**Teorema.** Sia $f$ **continua** sull'intervallo $I$ e $x_0 \in I$. Allora

$$F(x) = \int_{x_0}^{x} f(t)\,dt$$

è una primitiva di $f$: $F$ è derivabile in ogni $x \in I$ e $F'(x) = f(x)$.

- $F$ è definita su tutto $I$: per ogni $x$, $f$ è continua sull'intervallo chiuso tra $x_0$ e $x$, quindi integrabile (se $x < x_0$ si usa la convenzione col segno meno).
- Cambiando $x_0$ si ottengono altre funzioni integrali: sono **tutte** primitive.
- Un integrale è una funzione come un'altra: non è obbligatorio "calcolarlo".

**Dimostrazione.** Rapporto incrementale (de l'Hôpital non serve: richiederebbe proprio $F'$). Per additività

$$\frac{F(x + h) - F(x)}{h} = \frac1h\left(\int_{x_0}^{x+h} f - \int_{x_0}^{x} f\right) = \frac1h\int_{x}^{x+h} f(t)\,dt$$

(anche se $x_0$ non sta tra $x$ e $x + h$). Questa è una **media integrale**: per il teorema della media esiste $c_h$ tra $x$ e $x + h$ con media $= f(c_h)$. Se $h \to 0$, $c_h \to x$ e, per la **continuità** di $f$, $f(c_h) \to f(x)$. Il limite esiste, è finito e vale $f(x)$.

---

## Esercizi proposti dal prof (da fare)

- Nella dimostrazione per le funzioni continue, passare da "$S - s < \varepsilon(b - a)$" a "$S - s < \varepsilon$".
- Dimostrare dalla definizione linearità, additività e monotonia dell'integrale.
- Trovare una $f$ per cui $\left|\int_a^b f\right| < \int_a^b |f|$.
- Dimostrare il teorema della media integrale con il teorema degli zeri.
