# 40 LEZ UNIVERSITA' – Parabola osculatrice, polinomio e formula di Taylor, resto di Lagrange, o piccolo e O grande

- **Docente:** prof. Lorenzo Freddi – Analisi Matematica 1, Università di Udine, a.a. 2026/27
- **Data della lezione:** 24/11/2026, videolezione ore 8:32 (1 h 6 min); la seconda videolezione (ore 9:48) risulta con trascrizione vuota, quindi qui manca la seconda parte (secondo il registro: esercizi sulla formula di Taylor, irrazionalità di $e$, calcolo approssimato)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Ripasso: la tangente approssima meglio di ogni altra retta
2. Tra le parabole: la parabola osculatrice
3. Polinomi di grado $n$ e il resto
4. Polinomio di Taylor e di Mac Laurin, formula di Taylor
5. Teorema di Taylor: resto in forma di Peano e di Lagrange
6. Casi $n = 0$ (Lagrange) e $n = 1$ (retta tangente)
7. Infinitesimi di ordine superiore: o piccolo e O grande

## Materiali su Drive (solo link)

- Cartella [ANALISI 1 PROF. LORENZO FREDDI](https://drive.google.com/drive/folders/1OgQIBe9c9f1YIxR2XMhxxLRMG_xvAXVC) – slide del prof. Freddi (approssimazione del grafico, formula di Taylor)
- Cartella [ANALISI 1](https://drive.google.com/drive/folders/1FPDiiLj8EaTNsb37LCXdhxmXUU1IMb--) – contiene la trascrizione delle videolezioni (lezione del 24/11)

---

## 1. Ripasso: la retta tangente

Confronto l'errore con la tangente e quello con un'altra retta per lo stesso punto (pendenza $m \ne f'(x_0)$):

$$\frac{f(x) - f(x_0) - f'(x_0)(x - x_0)}{f(x) - f(x_0) - m(x - x_0)}$$

Divido sopra e sotto per $x - x_0$: il numeratore tende a $f'(x_0) - f'(x_0) = 0$, il denominatore a $f'(x_0) - m \ne 0$. Il limite è $0$: l'errore della tangente tende a zero più velocemente.

---

## 2. La parabola osculatrice

**Le parabole per il punto:**

$$y(x) = f(x_0) + a(x - x_0) + b(x - x_0)^2$$

- L'errore $f(x) - y(x) \to 0$ per tutte.
- $\frac{f(x) - y(x)}{x - x_0} \to f'(x_0) - a$: vale $0$ se e solo se $a = f'(x_0)$. Restano infinite parabole (una per ogni $b$).
- **Chiedo di più:** divido per $(x - x_0)^2$, che tende a $0$ **più velocemente** di $x - x_0$ (il loro rapporto tende a $0$). Con de l'Hôpital (abbassa il grado del denominatore), se $f$ è derivabile due volte:

$$\lim_{x \to x_0} \frac{f(x) - f(x_0) - f'(x_0)(x - x_0) - b(x - x_0)^2}{(x - x_0)^2} = \lim_{x \to x_0} \frac12 \cdot \frac{f'(x) - f'(x_0)}{x - x_0} - b = \frac{f''(x_0)}{2} - b$$

Vale $0$ se e solo se $b = \frac{f''(x_0)}{2}$. **Una sola** parabola:

$$y(x) = f(x_0) + f'(x_0)(x - x_0) + \frac{f''(x_0)}{2}(x - x_0)^2$$

Si chiama **parabola osculatrice** ("parabola tangente" si capisce, ma non è il nome usato). I primi due termini sono la retta tangente.

---

## 3. Andando avanti: grado $n$

(Da una domanda in aula.) Per avere un errore che tende a zero più velocemente di $(x - x_0)^3$ le parabole non bastano: aggiungo $c(x - x_0)^3$, e l'unico $c$ che funziona è $\frac{f'''(x_0)}{3!}$. Notando che $2 = 2!$ e $1 = 1!$, lo schema è: la derivata $k$-esima va divisa per $k!$.

---

## 4. Polinomio e formula di Taylor

**Definizione.** Sia $f$ derivabile $n$ volte in $x_0$ (serve la derivabilità anche geometricamente: un polinomio non ha punti angolosi, quindi non può approssimare bene un punto angoloso). Il **polinomio di Taylor** di grado $n$ e centro $x_0$ è

$$P_{n, x_0}(x) = \sum_{k=0}^{n} \frac{f^{(k)}(x_0)}{k!}\,(x - x_0)^k = f(x_0) + f'(x_0)(x - x_0) + \dots + \frac{f^{(n)}(x_0)}{n!}(x - x_0)^n$$

- "Centro $x_0$": $P_{n, x_0}(x_0) = f(x_0)$, il grafico passa per il punto. Cambiando punto cambia il polinomio.
- Con $x_0 = 0$ si chiama **polinomio di Mac Laurin** e si scrive solo $P_n$.
- Il **resto** di ordine $n$ è l'errore $R_{n, x_0}(x) = f(x) - P_{n, x_0}(x)$ (R come "resto"). Si dice "ordine" e non "grado" perché in generale non è un polinomio (per esempio se $f$ è $\sin$ o l'esponenziale); se $f$ è già un polinomio di grado $n$, il resto è $0$.
- La **formula di Taylor** è $f(x) = P_{n, x_0}(x) + R_{n, x_0}(x)$: vera per definizione del resto.

---

## 5. Teorema di Taylor

Sia $f$ definita su $[a, b]$, $x_0 \in [a, b]$, derivabile un numero sufficiente di volte.

1. **(Resto di Peano)** Il resto tende a zero più velocemente di $(x - x_0)^n$:

$$\lim_{x \to x_0} \frac{R_{n, x_0}(x)}{(x - x_0)^n} = 0, \qquad \text{cioè} \qquad f(x) = P_{n, x_0}(x) + o\big((x - x_0)^n\big) \ \ (x \to x_0)$$

e $P_{n, x_0}$ è l'unico polinomio di grado $n$ con questa proprietà.

2. **(Resto di Lagrange)** Se $f$ è derivabile $n + 1$ volte, esiste un punto $\xi_x$ strettamente compreso tra $x_0$ e $x$ con

$$R_{n, x_0}(x) = \frac{f^{(n+1)}(\xi_x)}{(n + 1)!}\,(x - x_0)^{n+1}$$

**Perché $\xi_x$ e non $x_0$.** Se al polinomio aggiungessi il termine successivo con $f^{(n+1)}(x_0)$ resterebbe ancora un resto $o\big((x - x_0)^{n+1}\big)$, che in generale non è zero (lo sarebbe solo se $f$ fosse un polinomio di grado $n + 1$). Quindi il resto **non** è quel termine calcolato in $x_0$: lo è calcolato in un punto opportuno, che dipende da $x$, come nella formula del valore medio.

**Dimostrazione.** Per **induzione** su $n$ (le tesi dipendono da $n$): il passo base è Lagrange, i passi successivi riordinano i conti fatti per passare da retta a parabola a grado $n$ (de l'Hôpital per la 1, Lagrange per la 2). È sulle slide; saltata in aula: conta capire il procedimento e cosa dice il teorema.

---

## 6. Casi particolari

- **$n = 0$:** $f(x) = f(x_0) + f'(\xi_x)(x - x_0)$, cioè $f(x) - f(x_0) = f'(\xi_x)(x - x_0)$: è il **teorema di Lagrange** (la derivata "zeresima" è $f$ stessa, $0! = 1$, $(x - x_0)^0 = 1$).
- **$n = 1$:** $P_{1, x_0}(x) = f(x_0) + f'(x_0)(x - x_0)$ è la **retta tangente**; $P_{2, x_0}$ è la parabola osculatrice.

---

## 7. o piccolo e O grande

- $g(x) = o\big((x - x_0)^n\big)$ per $x \to x_0$: $\frac{g(x)}{(x - x_0)^n} \to 0$. Si dice che $g$ è un **infinitesimo di ordine superiore** rispetto a $(x - x_0)^n$ (tende a zero più velocemente).
- $g(x) = O\big((x - x_0)^n\big)$ per $x \to x_0$ (O maiuscola, usata in alcuni testi e nei corsi di calcolo numerico): $\frac{g(x)}{(x - x_0)^n}$ è **limitata** in un intorno di $x_0$. Si dice ordine **maggiore o uguale**.
- o piccolo $\Rightarrow$ O grande (una funzione che tende a $0$ è limitata vicino al punto), non viceversa. Importante: le due definizioni sono diverse, non confonderle.

---

## Esercizi proposti dal prof (da fare)

- Dimostrare che la parabola osculatrice approssima meglio di ogni altra parabola (limite del rapporto tra i due errori $= 0$, come per le rette).
- Dimostrare che se $f$ è derivabile due volte in $(a, b)$ e tre volte in $x_0$, il polinomio di Taylor di grado 3 soddisfa $\lim_{x \to x_0} \frac{f(x) - P_3(x)}{(x - x_0)^3} = 0$ (e trovare il coefficiente $c = \frac{f'''(x_0)}{3!}$).
- Verificare che espandendo la sommatoria si ottiene il polinomio di Taylor scritto per esteso.
- Determinare la parabola osculatrice al grafico di $e^x$ nel punto $(0, 1)$.
- (Facoltativo) Seguire sulle slide la dimostrazione per induzione del teorema di Taylor.
