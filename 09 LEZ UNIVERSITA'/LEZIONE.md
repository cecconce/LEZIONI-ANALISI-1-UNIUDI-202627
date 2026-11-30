# 09 LEZ UNIVERSITA' – Funzioni elementari (1): affini, potenze, radici, esponente razionale

- **Docente:** prof. Lorenzo Freddi – Analisi Matematica 1, Università di Udine, a.a. 2026/27
- **Data della lezione:** 09/10/2026, videolezioni ore 8:29 (1 h 4 min) e ore 9:45 (33 min)
- **Studiata in chat:** 16/11/2026, 30/11/2026

## Argomenti trattati

La lezione apre la presentazione sulle funzioni elementari e arriva fino alle proprietà delle potenze ad esponente razionale (**pres_04, slide 1–17**).

1. Funzioni lineari e affini (slide 1–5)
2. Potenze ad esponente naturale (slide 6)
3. Proprietà delle potenze (slide 7) – saltato in chat, già noto
4. Monotonia e simmetria, funzioni pari e dispari (slide 8–10)
5. Polinomi, funzioni razionali, potenza ad esponente intero $x^{-n} := 1/x^n$ (slide 11)
6. Potenze e radici: invertibilità di $x^n$, radice $n$-esima (slide 12–15)
7. Potenze ad esponente razionale: proposizione e definizione di $x^{m/n}$ (slide 16)
8. Proprietà delle potenze ad esponente razionale (slide 17)

## Materiali su Drive (solo link)

- 2026_pres_04_felem.pdf – slide del prof. Freddi (questa lezione: slide 1–17) – **link da aggiungere**: il file non è nella cartella Drive «ANALISI 1 PROF. LORENZO FREDDI»
- [Libro_Freddi_pp10-63_foto.pdf](https://drive.google.com/file/d/1dPVPgRJd9O_Gcndw3GBK533ypW1UZFDF/view) – libro del prof., capitolo 6 «Potenze»

---

## 1. Funzioni lineari e affini (slide 1–5)

**L'idea.** Le mele a 2 € l'una costano $f(x) = 2x$: niente mele, niente spesa. Il taxi con 3 € di partenza e 2 € al km costa $f(x) = 2x + 3$: paghi anche se fai 0 km.

**Con i numeri.**

| km $x$ | $0$ | $1$ | $2$ | $6$ | $10$ |
|---|:-:|:-:|:-:|:-:|:-:|
| taxi $2x+3$ | $3$ | $5$ | $7$ | $15$ | $23$ |

Additività: con $f(x) = 3x + 1$ si ha $f(3) = 10$ ma $f(1) + f(2) = 4 + 7 = 11$, quindi una funzione affine con $q \neq 0$ **non** è additiva.

**I simboli del prof.** $f(x) = mx$ è lineare (retta per l'origine); $f(x) = mx + q$ è affine (retta qualunque). Se $m \neq 0$ è invertibile:
$$y = mx + q \iff x = \frac{y-q}{m}, \qquad f^{-1}(y) = \frac{y-q}{m}$$
Verifica nei due versi: $f^{-1}(f(x)) = \dfrac{mx + q - q}{m} = \dfrac{mx}{m} = x$ (con i numeri: $f(4) = 11$, $f^{-1}(11) = 4$).

**A cosa serve.** La retta tangente, che si usa nelle derivate, è una funzione affine; l'inversa di una funzione affine è il primo esempio concreto di $f^{-1}$.

---

## 2. Potenze ad esponente naturale (slide 6)

**L'idea.** Un foglio piegato a metà $n$ volte ha $2^n$ strati: ogni piega moltiplica per 2.

**Con i numeri.**

| pieghe $n$ | $0$ | $1$ | $2$ | $3$ | $6$ |
|---|:-:|:-:|:-:|:-:|:-:|
| strati $2^n$ | $1$ | $2$ | $4$ | $8$ | $64$ |

Leggendo la tabella all'indietro (si divide per 2 a ogni passo) si trova $2^0 = 1$.

**I simboli del prof.**
$$x^1 := x, \qquad x^n := x^{n-1}\cdot x, \qquad x^0 := 1 \ (x \neq 0)$$
Il simbolo $0^0$ **non è definito**.

**A cosa serve.** È la base di polinomi, radici, esponenziali e serie geometrica.

---

## 3. Proprietà delle potenze (slide 7)

Saltato in chat: le regole le conosco già.
$$x^{n_1}x^{n_2} = x^{n_1+n_2}, \qquad (x^{n_1})^{n_2} = x^{n_1 n_2}, \qquad x^n y^n = (xy)^n$$

---

## 4. Monotonia e simmetria, pari e dispari (slide 8–10)

**L'idea.** $x^2$ "dimentica" il segno; $x^3$ lo conserva.

**Con i numeri.**

| $x$ | $-2$ | $-1$ | $0$ | $1$ | $2$ |
|---|:-:|:-:|:-:|:-:|:-:|
| $x^2$ | $4$ | $1$ | $0$ | $1$ | $4$ |
| $x^3$ | $-8$ | $-1$ | $0$ | $1$ | $8$ |

**Disegno.** $x^2$ è una parabola simmetrica rispetto all'asse $y$; $x^3$ è simmetrica rispetto all'origine.

**I simboli del prof.**
$$f \text{ pari: } f(-x) = f(x), \qquad f \text{ dispari: } f(-x) = -f(x) \qquad \forall x \in \mathbb{R}$$
Le potenze pari sono funzioni pari, le dispari sono dispari: per esempio $(-x)^5 = -x^5$.

Monotonia su $[0,+\infty)$: se $0 \le a < b$, allora
$$a\cdot a \le a\cdot b < b\cdot b \quad\Rightarrow\quad a^2 < b^2$$
Per $x^3$ si allunga la catena (con $a = 2$, $b = 3$: $8 < 12 < 18 < 27$).

**A cosa serve.** La simmetria dimezza lo studio di funzione; la monotonia su $[0,+\infty)$ è proprio ciò che permette di definire la radice (punto 6).

---

## 5. Polinomi, funzioni razionali, esponente intero (slide 11)

**L'idea.** Un polinomio è una somma di pezzi del tipo *numero · potenza di x*. Una funzione razionale è un polinomio diviso un polinomio, per esempio il costo medio del taxi al km.

**Con i numeri.**

| $x$ | $0$ | $1$ | $2$ | $3$ |
|---|:-:|:-:|:-:|:-:|
| $p(x) = x^2 + 3x + 2$ | $2$ | $6$ | $12$ | $20$ |
| $f(x) = \frac{2x+3}{x}$ | non definita | $5$ | $3{,}5$ | $3$ |

Esponente negativo, con la tabella all'indietro: $2^{-1} = \frac12$, $2^{-2} = \frac14$, $3^{-2} = \frac19$.

**I simboli del prof.**
$$P_n(x) = a_0 + \sum_{k=1}^n a_k x^k, \qquad R(x) = \frac{P(x)}{Q(x)}, \qquad x^{-n} := \frac{1}{x^n} \ (x \neq 0)$$
$x^{-n}$ è un esempio di funzione razionale.

**A cosa serve.** Nelle funzioni razionali il denominatore deve essere $\neq 0$ (dominio naturale). $x^{-n}$ permette di derivare $\frac1x$ come una potenza; i limiti di funzioni razionali si fanno confrontando i gradi.

---

## 6. Potenze e radici (slide 12–15)

**L'idea.** $x^n$ è invertibile se ogni valore viene raggiunto una sola volta. Se non lo è, si **restringe** dove è monotona.

**Con i numeri.**

| $n$ | invertibile? | motivo |
|---|---|---|
| $0$ | no | $x^0 = 1$ è costante |
| $1$ | sì | identità, inversa di se stessa |
| $2$ | no | non iniettiva: $(-2)^2 = 2^2 = 4$ |
| $3$ | sì, su $\mathbb{R}$ | strettamente crescente; inversa $\sqrt[3]{x}$ |

**Disegno.**

```
 √x, n pari                ∛x, n dispari
   y                         y
   |      ____               |      ___
   |  ___/                   |   __/
   | /                       |  /
   |/________ x       _______|_/_______ x
                          __/|
   (solo x ≥ 0)       ___/   |   (tutto ℝ)
```

**I simboli del prof.**
- $x^2$ è strettamente crescente su $[0,+\infty)$, quindi la restrizione è invertibile: $\sqrt{x}:[0,+\infty)\to[0,+\infty)$. Le radici quadrate dei negativi non sono definite.
- $(\sqrt{x})^2 = x$ e $\sqrt{x^2} = x$ per ogni $x \ge 0$.
- $n$ pari: $\sqrt[n]{x}:[0,+\infty)\to[0,+\infty)$; $n$ dispari: $\sqrt[n]{x}:\mathbb{R}\to\mathbb{R}$.

**Esercizio del prof (slide 13): $\sqrt{x^2} = |x|$ per ogni $x \in \mathbb{R}$.**
- Caso $x \ge 0$: $\sqrt{x^2} = x = |x|$.
- Caso $x < 0$: $-x > 0$ e $(-x)^2 = x^2$, quindi $\sqrt{x^2} = \sqrt{(-x)^2} = -x = |x|$.

Con i numeri: $\sqrt{(-3)^2} = \sqrt 9 = 3 = -(-3)$.

**Esercizio del prof (slide 15).**
- $x^7 = 2 \iff x = \sqrt[7]{2}$: una sola soluzione, perché $7$ è dispari e $x^7$ è strettamente crescente su $\mathbb{R}$.
- $x^6 = 2 \iff x = \pm\sqrt[6]{2}$: due soluzioni, perché $(-1)^6 = 1$. Il simbolo $\sqrt[6]{2}$ indica solo la soluzione positiva.

**A cosa serve.** Lo schema "restringo dove è monotona e inverto" torna con $\sin$/$\arcsin$, $\cos$/$\arccos$ ed $\exp$/$\ln$. Nelle equazioni con esponente pari va sempre aggiunto il $\pm$.

---

## 7. Potenze ad esponente razionale (slide 16)

**L'idea.** $x^{1/2}$ e $x^{2/4}$ devono dare lo stesso numero, altrimenti il simbolo $x^{m/n}$ non avrebbe senso.

**I simboli del prof.**

**Proposizione.** Siano $x > 0$, $m,m' \in \mathbb{Z}$, $n,n' \in \mathbb{N}\setminus\{0\}$ con $\frac{m}{n} = \frac{m'}{n'}$. Allora $(\sqrt[n]{x})^m = (\sqrt[n']{x})^{m'}$.

**Definizione.** Per $x > 0$: $\quad x^{m/n} := (\sqrt[n]{x})^m$.

**Dimostrazione** (esercizio del prof). Pongo $a = \sqrt[n]{x}$ e $b = \sqrt[n']{x}$, quindi $a^n = b^{n'} = x$. Dall'ipotesi ho $mn' = m'n$.

| Passo | Cosa scrivo | Perché |
|---|---|---|
| 1 | $(a^m)^{nn'} = (a^n)^{mn'} = x^{mn'}$ | proprietà delle potenze intere |
| 2 | $(b^{m'})^{nn'} = (b^{n'})^{m'n} = x^{m'n}$ | come sopra |
| 3 | $x^{m'n} = x^{mn'}$ | $mn' = m'n$ |
| 4 | $a^m = b^{m'}$ | sono due numeri **positivi** con la stessa potenza $nn'$-esima, e $t \mapsto t^{nn'}$ è strettamente crescente, quindi iniettiva, su $(0,+\infty)$ |

**A cosa serve.** Garantisce che $x^{m/n}$ sia *ben definita*, cioè che non dipenda da come si scrive la frazione. È il passo verso $x^a$ con $a$ reale (slide 18) e verso la funzione esponenziale.

---

## 8. Proprietà delle potenze ad esponente razionale (slide 17)

**I simboli del prof.** Esercizio per casa: per $x, y > 0$ e $r_1, r_2, r \in \mathbb{Q}$,
1. $x^{r_1}\, x^{r_2} = x^{r_1+r_2}$
2. $(x^{r_1})^{r_2} = x^{r_1 r_2}$
3. $x^r y^r = (xy)^r$
4. $x^{-r} = 1/x^r$

**Dimostrazione della 1.** Scrivo $r_1 = \frac{m_1}{n}$ e $r_2 = \frac{m_2}{n}$ con lo stesso denominatore, e pongo $a = \sqrt[n]{x}$:
$$x^{r_1}x^{r_2} = a^{m_1}\, a^{m_2} = a^{m_1+m_2} = (\sqrt[n]{x})^{m_1+m_2} = x^{\frac{m_1+m_2}{n}} = x^{r_1+r_2}$$

Le proprietà 2–4 sono state impostate in chat il 30/11/2026, all'inizio della lezione 10. Gli strumenti sono sempre gli stessi:
- la definizione $x^{m/n} := (\sqrt[n]{x})^m$ della slide 16;
- le proprietà delle potenze con esponente **intero**;
- l'**unicità della radice positiva**: se $s > 0$ e $s^n = x$, allora $s = \sqrt[n]{x}$. È l'iniettività di $t \mapsto t^n$ su $(0,+\infty)$.

**Dimostrazione della 2.** Scrivo $r_1 = \frac{m_1}{n_1}$ e $r_2 = \frac{m_2}{n_2}$ e pongo $t := \sqrt[n_1 n_2]{x}$, cioè $t > 0$ e $t^{n_1 n_2} = x$. Il trucco è scrivere tutto come potenza intera di un'unica radice $t$.

| Passo | Cosa scrivo | Perché |
|---|---|---|
| 1 | $(t^{n_2})^{n_1} = t^{n_1 n_2} = x$ | potenza di potenza (esponenti interi) |
| 2 | $\sqrt[n_1]{x} = t^{n_2}$ | $t^{n_2} > 0$ e la sua potenza $n_1$-esima è $x$: unicità della radice positiva |
| 3 | $x^{r_1} = (\sqrt[n_1]{x})^{m_1} = (t^{n_2})^{m_1} = t^{n_2 m_1}$ | definizione (slide 16), passo 2, potenza di potenza |
| 4 | $(t^{m_1})^{n_2} = t^{m_1 n_2}$ | potenza di potenza |
| 5 | $\sqrt[n_2]{t^{n_2 m_1}} = t^{m_1}$ | $t^{m_1} > 0$ e la sua potenza $n_2$-esima è $t^{n_2 m_1}$: unicità della radice positiva |
| 6 | $(x^{r_1})^{r_2} = \left(\sqrt[n_2]{t^{n_2 m_1}}\right)^{m_2} = (t^{m_1})^{m_2} = t^{m_1 m_2}$ | definizione applicata alla base $x^{r_1}$, passi 3 e 5, potenza di potenza |
| 7 | $t^{m_1 m_2} = \left(\sqrt[n_1 n_2]{x}\right)^{m_1 m_2} = x^{\frac{m_1 m_2}{n_1 n_2}} = x^{r_1 r_2}$ | definizione di $t$, definizione (slide 16), $\frac{m_1}{n_1}\cdot\frac{m_2}{n_2} = \frac{m_1 m_2}{n_1 n_2}$ |

**Dimostrazione della 3.** Scrivo $r = \frac{m}{n}$ e pongo $a := \sqrt[n]{x}$ e $b := \sqrt[n]{y}$, cioè $a, b > 0$, $a^n = x$ e $b^n = y$.

| Passo | Cosa scrivo | Perché |
|---|---|---|
| 1 | $(ab)^n = a^n b^n = xy$ | prodotto di potenze con lo stesso esponente (esponente naturale) |
| 2 | $\sqrt[n]{xy} = ab$ | $ab > 0$ e la sua potenza $n$-esima è $xy$: unicità della radice positiva |
| 3 | $x^r y^r = a^m b^m = (ab)^m$ | definizione (slide 16), proprietà con esponente intero |
| 4 | $(ab)^m = (\sqrt[n]{xy})^m = (xy)^r$ | passo 2, definizione (slide 16) |

**Dimostrazione della 4.** Scrivo $r = \frac{m}{n}$, quindi $-r = \frac{-m}{n}$, e pongo $a := \sqrt[n]{x}$.
$$x^{-r} = a^{-m} \qquad \text{(definizione, slide 16)}$$
$$a^{-m} = \frac{1}{a^{m}} \qquad \text{(esponente intero: } a^{-k} = 1/a^{k} \text{ per ogni } k \in \mathbb{Z}\text{)}$$
$$\frac{1}{a^{m}} = \frac{1}{x^{r}} \qquad \text{(definizione, slide 16)}$$

In tutte e tre le dimostrazioni il passaggio chiave è lo stesso: **stessa potenza positiva ⇒ stessa base**.

**A cosa serve.** Con queste regole si calcola con le radici come con le potenze ($\sqrt{x} = x^{1/2}$), cosa che servirà per derivate e integrali di $x^{a}$.

---

## Esercizi svolti (16/11/2026 e 30/11/2026)

### Funzioni affini e potenze (16/11)

| Domanda | Mia risposta | Esito |
|---|---|---|
| Taxi $f(x) = 2x + 3$: costo per 10 km | $23$ | ✅ |
| Taxi con fisso 4 € e 2 €/km: com'è la retta? | più in alto, parallela | ✅ |
| $f(x) = 3x + 1$: $f(3)$ e $f(1) + f(2)$ | $10$ e $11$, non additiva | ✅ |
| Taxi: pagato 15 €, quanti km? | $6$ | ✅ |
| Giro $f^{-1}(f(4))$ | $11$ e $4$ | ✅ |
| Con le lettere: numeratore di $\frac{mx + q - q}{m}$ | $mx$ | ✅ |
| Foglio piegato 6 volte; 0 pieghe | $64$; $1$ | ✅ |
| $3^5$ sapendo $3^4 = 81$ | $243$ | ✅ |
| $3^2 \cdot 3^4$ come una sola potenza | $3^7 = 2187$ | ❌ gli esponenti si sommano: $3^6 = 729$ |
| $(-2)^3$ e $(-1)^3$ | $-8$ e $-1$ | ✅ |
| $x^4$ si comporta come $x^2$? | sì, pari | ✅ |
| $(-x)^5$ | $-x^5$, dispari | ✅ |
| Catena per $x^3$ con $a = 2$, $b = 3$ | prodotti con 4 fattori | ❌ giusto $8 < 12 < 18 < 27$ |
| $2^{-1}$ e $2^{-2}$ | $\frac12$ e $\frac14$ | ✅ |

### Esponente intero, polinomi, radici (30/11)

| Domanda | Mia risposta | Esito |
|---|---|---|
| $3^{-2}$ | $\frac19$ | ✅ |
| $p(3)$ con $p(x) = x^2 + 3x + 2$ (mio) | $20$ | ✅ |
| $f(6)$ con $f(x) = \frac{2x+3}{x}$ (mio) | $2{,}5$ | ✅ |
| $x^7 = 2$ (prof, slide 15) | $x = \sqrt[7]{2}$ | ✅ (unica soluzione) |
| $x^6 = 2$ (prof, slide 15) | $\sqrt[6]{2}$, due soluzioni, una positiva e una negativa | ✅ si scrive $x = \pm\sqrt[6]{2}$ |
| $\sqrt{(-3)^2}$ (verso la slide 13) | $3$ | ✅ |
| $\sqrt{x^2} = \lvert x\rvert$, caso $x<0$: $\sqrt{(-x)^2} = ?$ (prof, slide 13) | $\lvert x\rvert$ | ❌ così si dà per scontata la tesi: prima $-x$, poi $-x = \lvert x\rvert$ perché $x<0$ |
| Proposizione slide 16: perché da $(a^m)^{N} = (b^{m'})^{N}$ segue $a^m = b^{m'}$? | non lo so | ❌ $t^N$ è strettamente crescente, quindi iniettiva, su $(0,+\infty)$ |
| Proprietà 1 slide 17: $a^{m_1}\cdot a^{m_2} = a^{?}$ | $a^{m_1 m_2}$ | ❌ $a^{m_1+m_2}$ (stesso errore del $3^2\cdot 3^4$) |

---

## Dubbi aperti

- **Da verificare sul video:** la slide 18 (potenza ad esponente reale) è stata fatta il 09/10 o il 12/10, la cui prima ora non è registrata?
- **Da verificare sul video (lezione 07/08):** le dimostrazioni delle slide 13–14 di pres_02 sono del 06/10 o del 07/10?
- **Da verificare sul video (lezione 08):** la disequazione $|x+3| - |2x-1| \le x+1$ il prof l'ha svolta il 07/10 o l'ha lasciata per casa?
- **Da aggiungere:** il link di pres_04 su Drive.
- **Da rifare a mano:** le dimostrazioni delle proprietà 2–4 della slide 17 sono scritte al punto 8 (30/11/2026). Le sto rifacendo in chat, a partire dal passo 2 della proprietà 2: $\sqrt[n_1]{x} = t^{n_2}$.
- **Da ripassare (ricaduto due volte):** nel prodotto di potenze con la stessa base gli esponenti si **sommano** ($a^2 a^3 = a^5$); si moltiplicano solo nella potenza di potenza.
- **Da ripassare:** con indice pari $x^n = c$ ha due soluzioni $\pm\sqrt[n]{c}$; il simbolo $\sqrt[n]{c}$ da solo è quella positiva.
- **Da ripassare:** in una dimostrazione non si scrive la tesi come passaggio intermedio; si arriva a $|x|$ passando da $-x$.
- **Da ripassare:** iniettività di $t^N$ su $(0,+\infty)$, cioè "stessa potenza positiva ⇒ stessa base": è il passaggio chiave di tutte le proprietà con gli esponenti razionali.
