# 34 LEZ UNIVERSITA' – Teorema degli zeri e metodo di bisezione, valori intermedi, Bolzano-Weierstrass, verso il teorema di Weierstrass

- **Docente:** prof. Lorenzo Freddi – Analisi Matematica 1, Università di Udine, a.a. 2026/27
- **Data della lezione:** 16/11/2026, videolezioni ore 8:31 (1 h 4 min) e ore 9:47 (32 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Teorema degli zeri: enunciato e osservazioni
2. Dimostrazione con il metodo di bisezione
3. Il teorema per intervalli non chiusi o illimitati
4. Bisezione come metodo di approssimazione: stima dell'errore
5. Esercizio: $2x^3 + 3x - 3 = 0$, quante soluzioni e come approssimarle
6. Teorema dei valori intermedi
7. Teorema di Bolzano-Weierstrass, massimo e minimo limite
8. Teorema di Weierstrass: enunciato, perché serve la continuità, idea della dimostrazione (successione minimizzante)

## Materiali su Drive (solo link)

- Cartella [ANALISI 1 PROF. LORENZO FREDDI](https://drive.google.com/drive/folders/1OgQIBe9c9f1YIxR2XMhxxLRMG_xvAXVC) – slide del prof. Freddi (teoremi sulle funzioni continue)
- Cartella [ANALISI 1](https://drive.google.com/drive/folders/1FPDiiLj8EaTNsb37LCXdhxmXUU1IMb--) – contiene la trascrizione delle videolezioni (lezione del 16/11)

---

## 1. Teorema degli zeri

**Enunciato.** Sia $f : [a, b] \to \mathbb{R}$ continua (cioè continua in **ogni** punto del dominio) con $f(a) \cdot f(b) < 0$. Allora esiste $x_0 \in (a, b)$ con $f(x_0) = 0$.

**Osservazioni.**
- $f(a) f(b) < 0$ dice due cose: i segni agli estremi sono opposti **e** $f$ non si annulla negli estremi. Quindi lo zero sta per forza all'interno.
- Il teorema **non** dice che lo zero è unico: il grafico può attraversare l'asse più volte.

---

## 2. Dimostrazione: il metodo di bisezione

**L'idea.** Divido l'intervallo a metà, tengo la metà dove i segni agli estremi sono ancora opposti, e ripeto. Gli intervalli si stringono attorno a uno zero.

**I passi** (nel disegno: $f(a) < 0 < f(b)$).
1. Prendo il punto medio $c = \frac{a + b}{2}$. Se $f(c) = 0$ ho finito.
2. Altrimenti, in una delle due metà $[a, c]$ o $[c, b]$ i segni agli estremi sono discordi: la chiamo $[a_1, b_1]$. Vale $b_1 - a_1 = \frac{b - a}{2}$.
3. Ripeto su $[a_1, b_1]$, e così via.

**Il procedimento può non finire mai.** Esempio: $f(x) = x^2 - 2$ su $[0, 2]$, zero in $\sqrt2$. I punti medi sono sempre medie di razionali, quindi razionali: non cadrò mai esattamente su $\sqrt2$. Non è un problema: abbiamo i limiti.

**Se non si ferma** ottengo due successioni con

$$b_n - a_n = \frac{b - a}{2^n}, \qquad f(a_n) < 0 < f(b_n)$$

- $(a_n)$ è debolmente **crescente** (gli estremi sinistri non tornano mai indietro) e limitata ($a \le a_n \le b$). Per il **teorema sulle successioni monotone** ha limite: lo chiamo $x_0 \in [a, b]$.
- $(b_n)$ (decrescente) ha lo stesso limite: $b_n = a_n + (b_n - a_n) \to x_0 + 0$.
- **Continuità** (ipotesi): $f(a_n) \to f(x_0)$ e $f(b_n) \to f(x_0)$.
- Limite di numeri negativi: $f(x_0) \le 0$. Limite di numeri positivi: $f(x_0) \ge 0$. Quindi $f(x_0) = 0$.

---

## 3. Intervalli non chiusi o illimitati

L'intervallo chiuso serve perché $f(a)$ e $f(b)$ abbiano senso. Ma il teorema vale anche su un intervallo qualunque, anche illimitato, sostituendo i valori con i limiti:

$$\lim_{x \to a^+} f(x) \cdot \lim_{x \to b^-} f(x) < 0 \qquad (a, b \text{ anche } \pm\infty)$$

---

## 4. Bisezione per approssimare gli zeri

Lo zero $x_0$ sta sempre in $[a_n, b_n]$, quindi gli errori che commetto prendendo un estremo al posto di $x_0$ sono

$$|a_n - x_0| \le b_n - a_n = \frac{b - a}{2^n}, \qquad |b_n - x_0| \le \frac{b - a}{2^n}$$

e tendono a $0$ (carabinieri). Ancora meglio il **punto medio** $c_n$: l'errore è al più metà intervallo,

$$|c_n - x_0| \le \frac{b_n - a_n}{2} = \frac{b - a}{2^{n+1}}$$

---

## 5. Esercizio: $2x^3 + 3x - 3 = 0$

Quante soluzioni reali? Approssimarle con errore $< 2^{-4} = \frac1{16}$, senza calcolatore. (Per il grado 3 una formula risolutiva esiste ma non è nel corso; dal grado 5 in poi non c'è.)

- $f(x) = 2x^3 + 3x - 3$, dominio $(-\infty, +\infty)$, continua (polinomio).
- $\lim_{x \to -\infty} f = -\infty$, $\lim_{x \to +\infty} f = +\infty$: il prodotto dei limiti è negativo, quindi per il teorema degli zeri c'è **almeno** una soluzione.
- **Unicità:** $f$ è somma di funzioni strettamente crescenti ($2x^3$, $3x$) e di una costante, quindi strettamente crescente, quindi iniettiva: lo zero è **unico**.
- **Bisezione:** non posso fare la media tra $-\infty$ e $+\infty$, ma prendo punti comodi. $f(0) = -3 < 0$ e $f(1) = 2 > 0$, quindi $x_0 \in (0, 1)$. Con $\frac12$ l'errore è $< \frac12$: troppo.
- $f\!\left(\frac12\right) = \frac14 + \frac32 - 3 = -\frac54 < 0$, quindi $x_0 \in \left(\frac12, 1\right)$; con $\frac34$ l'errore è $< \frac14$.
- Ogni passo dimezza l'errore: servono altri due passi (lasciati da fare, da confrontare con la slide).

---

## 6. Teorema dei valori intermedi

**Enunciato.** Se $I$ è un intervallo e $f : I \to \mathbb{R}$ è continua, allora $f(I)$ è un intervallo.

**L'idea.** Le funzioni continue trasformano intervalli in intervalli: se il dominio non ha buchi e $f$ è continua, anche l'immagine non ha buchi. È una conseguenza del teorema degli zeri.

---

## 7. Teorema di Bolzano-Weierstrass

**Ripasso.** Convergente $\Rightarrow$ limitata (dimostrazione richiesta all'esame), ma non viceversa: $(-1)^n$, $\sin n$, $\cos n$ sono limitate e non convergenti.

**Però hanno sottosuccessioni convergenti.** Per $a_n = (-1)^n$: $a_{2n} = 1$ (indici pari) e $a_{2n+1} = -1$ (indici dispari) sono costanti, quindi convergenti. Per $\sin n$ trovarne una è molto più difficile, ma esiste:

> **Teorema di Bolzano-Weierstrass.** Ogni successione limitata ha almeno una sottosuccessione convergente.

(Dimostrazione sulle slide, si può fare con la bisezione; non fatta in aula.)

**Massimo e minimo limite.** Per $(a_n)$ limitata considero l'insieme dei limiti delle sottosuccessioni convergenti

$$\Lambda(a_n) = \{\lambda \in \mathbb{R} : \text{esiste una sottosuccessione } a_{n_k} \to \lambda\}$$

(sulle slide c'è $\overline{\mathbb{R}}$, ma essendo $(a_n)$ limitata i limiti sono finiti). Per Bolzano-Weierstrass non è vuoto; si dimostra che ha massimo e minimo, e

$$\min \Lambda(a_n) = \liminf a_n, \qquad \max \Lambda(a_n) = \limsup a_n$$

Per questo liminf e limsup si chiamano anche **minimo limite** e **massimo limite**.

---

## 8. Teorema di Weierstrass

**Enunciato.** Se $f : [a, b] \to \mathbb{R}$ è continua su un intervallo **chiuso e limitato**, allora $f$ ha massimo e minimo.

**Perché serve la continuità.** Se tolgo la continuità posso far sparire il minimo: prendo il punto dove $f$ ha il minimo e ne sposto il valore più in alto. L'inf resta lo stesso ma non è più assunto, quindi non è più minimo. Con una funzione continua da $a$ a $b$ non ci si riesce.

**Idea della dimostrazione** (per il minimo; il massimo è analogo).
- Il minimo potrebbe non esistere, l'**estremo inferiore** sì: $m = \inf\{f(x) : x \in [a, b]\}$.
- Basta dimostrare che $m$ è un valore assunto: esiste $\bar x \in [a, b]$ con $f(\bar x) = m$.
- **Lemma (successione minimizzante).** Per ogni $f : A \to \mathbb{R}$ con $A \ne \emptyset$ esiste una successione $(x_n)$ in $A$ con $f(x_n) \to \inf_A f$.

Il lemma e il resto della dimostrazione sono rinviati alla lezione successiva.

---

## Esercizi proposti dal prof (da fare)

- Completare la bisezione per $2x^3 + 3x - 3 = 0$ fino a un errore $< \frac1{16}$ e confrontare con la slide.
- Esercizio sulla slide: un'equazione di grado 6 non algebrica (compare $\sqrt{|x|}$), da trattare allo stesso modo.
- Dimostrare il teorema dei valori intermedi a partire dal teorema degli zeri.
- Disegnare il grafico di una funzione (non continua) su $[a, b]$ senza massimo o senza minimo.
