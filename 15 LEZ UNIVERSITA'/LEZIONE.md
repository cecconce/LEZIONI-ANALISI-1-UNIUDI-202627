# 15 LEZ UNIVERSITA' – Induzione: Bernoulli, somma geometrica, fattoriale, coefficienti binomiali, binomio di Newton

- **Docente:** prof. Lorenzo Freddi – Analisi Matematica 1, Università di Udine, a.a. 2026/27
- **Data della lezione:** 19/10/2026, videolezione ore 8:31 (1 h 36 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Come si usa il principio di induzione
2. Disuguaglianza di Bernoulli
3. $2^n \ge n^2$ per $n \ge 4$
4. Somma geometrica
5. Somma dei primi $n$ numeri; disuguaglianza triangolare con $n$ addendi
6. Fattoriale
7. Coefficienti binomiali e triangolo di Tartaglia
8. Formula del binomio di Newton, con dimostrazione
9. Anticipo sui numeri complessi

## Materiali su Drive (solo link)

- Cartella [ANALISI 1 PROF. LORENZO FREDDI](https://drive.google.com/drive/folders/1OgQIBe9c9f1YIxR2XMhxxLRMG_xvAXVC) – slide del prof. Freddi
- Cartella [ANALISI 1](https://drive.google.com/drive/folders/1FPDiiLj8EaTNsb37LCXdhxmXUU1IMb--) – contiene la trascrizione delle videolezioni (lezione del 19/10)

---

## 1. Lo schema

1. **Passo base:** verifico la prima proposizione.
2. **Passo induttivo:** suppongo vera $P_n$ (ipotesi) e dimostro $P_{n+1}$ (tesi), per un $n$ qualunque.

Il trucco ricorrente: far **comparire l'ipotesi** dentro la tesi.

---

## 2. Disuguaglianza di Bernoulli

$$(1 + d)^n \ge 1 + nd \qquad \text{per ogni } n \ge 1, \ \ d \ge -1$$

**Con i numeri.** Per $n = 2$: $(1 + d)^2 = 1 + 2d + d^2 \ge 1 + 2d$, perché $d^2 \ge 0$.

**Dimostrazione.**

- **Passo base** ($n = 1$): $1 + d \ge 1 + d$. Vera.
- **Passo induttivo.** Ipotesi: $(1 + d)^n \ge 1 + nd$. Allora

$$(1+d)^{n+1} = (1+d)(1+d)^n \ge (1+d)(1+nd) = 1 + (n+1)d + nd^2 \ge 1 + (n+1)d$$

Nel primo $\ge$ moltiplico una disuguaglianza per $1 + d$: il verso si mantiene solo se $1 + d \ge 0$, cioè **$d \ge -1$**. Ecco a cosa serve l'ipotesi. Nell'ultimo tolgo $nd^2 \ge 0$. $\blacksquare$

---

## 3. $2^n \ge n^2$ per $n \ge 4$

- **Passo base** ($n = 4$): $16 \ge 16$. Vera.
- **Passo induttivo:** $2^{n+1} = 2 \cdot 2^n \ge 2n^2$. Resta da vedere se $2n^2 \ge (n+1)^2$, cioè

$$n^2 - 2n - 1 \ge 0$$

Le radici sono $n = 1 \pm \sqrt2$ e la parabola è positiva fuori dalle radici; siccome $1 + \sqrt2 < 4$, per $n \ge 4$ è vera. $\blacksquare$

---

## 4. Somma geometrica

$$\sum_{k=0}^{n} a^k = \frac{1 - a^{n+1}}{1 - a} \qquad (a \neq 1)$$

**Con i numeri.** $1 + 2 + 4 + \dots + 2^{100} = \frac{1 - 2^{101}}{1 - 2} = 2^{101} - 1$.

**Perché è vera** (l'induzione la dimostra, ma non lo fa capire). Moltiplico la somma per $1 - a$:

$$(1 - a)(1 + a + a^2 + \dots + a^n) = 1 - a + a - a^2 + a^2 - \dots + a^n - a^{n+1} = 1 - a^{n+1}$$

I termini si cancellano a due a due: restano solo il primo e l'ultimo. Poi divido per $1 - a$.

**Convenzione.** In questa formula si pone $0^0 = 1$ (solo per non escludere $a = 0$).

---

## 5. Altre somme

- **Somma dei primi $n$ numeri** (l'aneddoto di Gauss a scuola): $\displaystyle\sum_{k=1}^n k = \frac{n(n+1)}{2}$. Per $n = 100$ viene $5050$. Sulle slide ci sono anche quelle per quadrati e cubi.
- **Disuguaglianza triangolare generalizzata:** $\displaystyle\Big|\sum_{k=1}^n a_k\Big| \le \sum_{k=1}^n |a_k|$. Per $n = 2$ è quella già dimostrata.

---

## 6. Fattoriale

$$0! = 1, \qquad n! = (n-1)! \cdot n \quad (n \ge 1)$$

**Con i numeri.** $1! = 1$, $\ 2! = 2$, $\ 3! = 6$, $\ 4! = 24$. In pratica $n! = 1 \cdot 2 \cdot 3 \cdots n$, ma la definizione per induzione evita i puntini, che sono ambigui.

---

## 7. Coefficienti binomiali

$$\binom nk = \frac{n!}{k!\,(n-k)!} \qquad 0 \le k \le n$$

Si legge "$n$ su $k$", ma **non** è una frazione. Serve $k \le n$ perché il fattoriale è definito solo da $0$ in poi.

**Con i numeri: triangolo di Tartaglia.**

| $n$ | coefficienti |
|:-:|:-:|
| 0 | 1 |
| 1 | 1, 1 |
| 2 | 1, 2, 1 |
| 3 | 1, 3, 3, 1 |
| 4 | 1, 4, 6, 4, 1 |
| 5 | 1, 5, 10, 10, 5, 1 |

Ai bordi c'è sempre $1$; dentro, ogni numero è la somma dei due sopra.

---

## 8. Binomio di Newton

$$(a + b)^n = \sum_{k=0}^n \binom nk a^k b^{n-k}$$

**Con i numeri.** $(a+b)^4 = a^4 + 4a^3b + 6a^2b^2 + 4ab^3 + b^4$: i coefficienti vengono dalla riga $n = 4$, e la somma degli esponenti è sempre $4$.

**Dimostrazione per induzione.**

- **Passo base** ($n = 1$): $\binom10 b + \binom11 a = a + b$.
- **Passo induttivo.**

$$(a+b)^{n+1} = (a+b)\sum_{k=0}^n \binom nk a^k b^{n-k} = \sum_{k=0}^n \binom nk a^{k+1} b^{n-k} + \sum_{k=0}^n \binom nk a^k b^{n-k+1}$$

Nella prima somma cambio indice, $h = k + 1$ (va da $1$ a $n + 1$); nella seconda chiamo $h$ l'indice (il nome dell'indice non conta):

$$= \sum_{h=1}^{n+1} \binom{n}{h-1} a^h b^{n+1-h} + \sum_{h=0}^{n} \binom nh a^h b^{n+1-h}$$

Isolo il termine $h = n+1$ della prima e $h = 0$ della seconda, e raccolgo il resto:

$$= a^{n+1} + \sum_{h=1}^n \left[\binom{n}{h-1} + \binom nh\right] a^h b^{n+1-h} + b^{n+1}$$

Basta allora che

$$\binom{n}{h-1} + \binom nh = \binom{n+1}{h}$$

(è la regola "somma dei due sopra" del triangolo). Con denominatore comune $h!\,(n-h+1)!$:

$$\frac{h \cdot n! + (n - h + 1)\, n!}{h!\,(n-h+1)!} = \frac{(n+1)\, n!}{h!\,(n+1-h)!} = \binom{n+1}{h} \qquad \blacksquare$$

---

## 9. Verso i numeri complessi

$\mathbb{R}$ riempie già la retta: per avere più numeri si passa al piano $\mathbb{R} \times \mathbb{R}$. La somma di coppie si fa termine a termine. Il prof lascia da provare il prodotto termine a termine, per vedere se rispetta le proprietà di campo (risposta nella lezione 16).

---

## Esercizi proposti dal prof (da fare)

- Verificare Bernoulli per $n = 3$ sviluppando il cubo; dimostrare per induzione la seconda disuguaglianza della slide (trascrizione incerta sul testo).
- Controllare cosa succede a $2^n \ge n^2$ per $n = 2$ e $n = 3$.
- Dimostrare per induzione la somma geometrica, $\sum k = \frac{n(n+1)}2$ e le formule per quadrati e cubi.
- Dimostrare per induzione la disuguaglianza triangolare con $n$ addendi.
- Dimostrare che $n! \ge 2^{n-1}$ e che $n^n \le 3^n \, n!$.
- Verificare che la somma di coppie rende $\mathbb{R} \times \mathbb{R}$ un gruppo commutativo e controllare quali proprietà ha il prodotto termine a termine.
- Dimostrare, dagli assiomi dell'ordine, che togliendo da una somma un addendo $\ge 0$ si ottiene qualcosa di minore o uguale.
