# 17 LEZ UNIVERSITA' – Forma esponenziale e prodotto, formule di De Moivre, coniugato, radici n-esime complesse

- **Docente:** prof. Lorenzo Freddi – Analisi Matematica 1, Università di Udine, a.a. 2026/27
- **Data della lezione:** 21/10/2026, videolezioni ore 8:31 (59 min) e ore 9:41 (40 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Ripasso: coordinate cartesiane e polari, notazione $\rho e^{i\theta}$
2. Prodotto, potenza, quoziente e inverso in forma esponenziale
3. Formule di De Moivre
4. Proprietà del coniugato
5. Coseno e seno scritti con $e^{i\theta}$
6. Radice n-esima complessa: definizione come insieme di soluzioni
7. Formula risolutiva di $z^n = w$ e significato geometrico (poligono regolare)
8. Radici n-esime dell'unità; esempio: radici cubiche di $1 + i\sqrt3$
9. Radici quadrate complesse di $\Delta$ ed equazioni di secondo grado in $\mathbb{C}$

## Materiali su Drive (solo link)

- Cartella [ANALISI 1 PROF. LORENZO FREDDI](https://drive.google.com/drive/folders/1OgQIBe9c9f1YIxR2XMhxxLRMG_xvAXVC) – slide del prof. Freddi (numeri complessi)
- Cartella [ANALISI 1](https://drive.google.com/drive/folders/1FPDiiLj8EaTNsb37LCXdhxmXUU1IMb--) – contiene la trascrizione delle videolezioni (lezione del 21/10)

---

## 1. Due modi di scrivere lo stesso punto

**L'idea.** Un numero complesso $z$ è un punto del piano. Lo posso individuare con le coordinate cartesiane $(x, y)$ oppure con quelle polari: la distanza dall'origine $\rho$ e l'angolo $\theta$ con il semiasse positivo delle $x$.

**I simboli del prof.**

$$z = x + iy = \rho e^{i\theta}, \qquad e^{i\theta} := \cos\theta + i\sin\theta, \qquad x = \rho\cos\theta,\ \ y = \rho\sin\theta$$

- La forma algebrica $x + iy$ serve a ricordare il prodotto in coordinate cartesiane.
- La notazione esponenziale serve a ricordare il prodotto in coordinate polari.

---

## 2. Il prodotto in forma esponenziale

**Con i numeri.** Se $z_1 = \rho_1 e^{i\theta_1}$ e $z_2 = \rho_2 e^{i\theta_2}$, "procedendo formalmente":

$$z_1 z_2 = \rho_1\rho_2\, e^{i\theta_1} e^{i\theta_2} = \rho_1\rho_2\, e^{i(\theta_1 + \theta_2)}$$

**I moduli si moltiplicano, gli angoli si sommano.**

**Il punto delicato.** $e^{i\theta}$ *non* è un esponenziale: è solo un nome per $\cos\theta + i\sin\theta$. Però gode delle stesse proprietà:

$$e^{i\alpha} e^{i\beta} = e^{i(\alpha + \beta)}, \qquad \left(e^{i\beta}\right)^n = e^{in\beta}$$

Ed è proprio per questo che lo si scrive così. La verifica: si sostituisce la definizione, si fa il prodotto e si usano le formule di addizione di seno e coseno.

**A cosa serve.** Calcolare $z^n$ in coordinate cartesiane richiederebbe il binomio di Newton su $(x + iy)^n$. In polari è immediato:

$$z^n = \rho^n e^{in\theta}, \qquad \frac{z_1}{z_2} = \frac{\rho_1}{\rho_2}\, e^{i(\theta_1 - \theta_2)}, \qquad \frac1z = \frac1\rho\, e^{-i\theta}$$

L'inverso ha modulo $1/\rho$ e angolo opposto. Il coniugato $\bar z = \rho e^{-i\theta}$ "assomiglia" all'inverso: stesso angolo cambiato di segno, ma modulo $\rho$.

---

## 3. Formule di De Moivre

Con $\rho = 1$:

$$(\cos\theta + i\sin\theta)^n = \left(e^{i\theta}\right)^n = e^{in\theta} = \cos(n\theta) + i\sin(n\theta)$$

Si ottengono in una riga dalla definizione di $e^{i\theta}$.

---

## 4. Proprietà del coniugato

Per $z_1, z_2, z \in \mathbb{C}$, $a \in \mathbb{R}$, $n \in \mathbb{N}$:

1. $\overline{z_1 + z_2} = \bar z_1 + \bar z_2$ e $\overline{z_1 z_2} = \bar z_1\, \bar z_2$
2. $\overline{a z} = a\, \bar z$
3. $\overline{z^n} = \bar z^{\,n}$

- **Somma:** comoda in forma algebrica: $\overline{(x_1 + x_2) + i(y_1 + y_2)} = (x_1 - iy_1) + (x_2 - iy_2)$.
- **Prodotto:** più comoda in polari: il coniugato cambia solo il segno dell'angolo, $\overline{\rho_1\rho_2 e^{i(\theta_1 + \theta_2)}} = \rho_1 e^{-i\theta_1} \cdot \rho_2 e^{-i\theta_2}$.
- **Reale per complesso:** se $a$ è reale, $a = a + i0$ e quindi $\bar a = a$; basta poi la proprietà del prodotto.
- **Potenza:** per induzione dalla 1, oppure direttamente in polari.

Il prof dice che queste proprietà serviranno a breve.

---

## 5. Coseno e seno con $e^{i\theta}$

$$\cos\theta = \frac{e^{i\theta} + e^{-i\theta}}{2}, \qquad \sin\theta = \frac{e^{i\theta} - e^{-i\theta}}{2i}$$

**Verifica della prima.** $e^{-i\theta} = \cos(-\theta) + i\sin(-\theta) = \cos\theta - i\sin\theta$ (coseno pari, seno dispari). Sommando a $e^{i\theta}$ le parti con il seno si cancellano e resta $2\cos\theta$. La seconda si verifica allo stesso modo.

---

## 6. La radice n-esima in campo complesso

**L'idea.** In $\mathbb{R}$ la radice è una **funzione** (un solo valore, quello aritmetico). In $\mathbb{C}$ ha un senso **algebrico**: è l'**insieme delle soluzioni** di un'equazione.

**I simboli del prof.**

$$\sqrt{-1} := \{z \in \mathbb{C} : z^2 = -1\}, \qquad \sqrt[n]{w} := \{z \in \mathbb{C} : z^n = w\}$$

Lo stesso simbolo si usa in $\mathbb{R}$ e in $\mathbb{C}$: va capito dal contesto (un reale è anche un complesso con parte immaginaria nulla, quindi l'ambiguità non si scioglie da sola).

---

## 7. Formula risolutiva di $z^n = w$

**Il ragionamento.** In cartesiane servirebbe di nuovo il binomio di Newton; si usano le polari. Scrivo $z = \rho e^{i\theta}$ e $w = \mu e^{i\sigma}$ ($w$ è dato, quindi $\mu$ e $\sigma$ sono noti):

$$\rho^n e^{in\theta} = \mu e^{i\sigma}$$

Due complessi sono uguali quando hanno lo stesso modulo e angoli che differiscono per un multiplo di $2\pi$ (girando di $2\pi$, in un verso o nell'altro, torno nello stesso punto). Quindi:

- $\rho^n = \mu$: sono reali $\ge 0$, quindi $\rho = \sqrt[n]{\mu}$ (radice aritmetica, una sola);
- $n\theta = \sigma + 2k\pi$ con $k \in \mathbb{Z}$, cioè $\theta = \dfrac{\sigma}{n} + \dfrac{2k\pi}{n}$.

**Quante sono?** Ogni volta che $k$ aumenta di 1 ruoto di $2\pi/n$. Per $k = n$ ottengo l'angolo $\sigma/n + 2\pi$: lo stesso punto di $k = 0$. Da lì in poi i numeri si ripetono. Quindi bastano $k = 0, 1, \dots, n-1$:

$$\sqrt[n]{w} = \left\{ \sqrt[n]{|w|}\; e^{i\theta_k} : \ \theta_k = \frac{\arg w + 2k\pi}{n},\ k = 0, 1, \dots, n-1 \right\}$$

**Geometria.** Se $w \neq 0$ le radici n-esime sono esattamente $n$, tutte sulla circonferenza di raggio $\sqrt[n]{|w|}$, ai **vertici di un n-agono regolare** inscritto; il primo vertice $z_0$ ha angolo $\arg w / n$. Con $n = 4$ un quadrato, con $n = 5$ un pentagono. Se $w = 0$ c'è solo $z = 0$.

Come per l'equazione di secondo grado in $\mathbb{R}$, non si rifanno i conti ogni volta: si applica la formula (è sui formulari).

---

## 8. Esempi

**Radici n-esime dell'unità.** $w = 1$ ha modulo 1 e angolo 0, quindi

$$\sqrt[n]{1} = \left\{ e^{i\,2k\pi/n} : k = 0, \dots, n-1 \right\}$$

Stanno sulla circonferenza unitaria e una di loro è $1$ stesso. Due radici quadrate ($\pm 1$), tre ai vertici di un triangolo equilatero, quattro di un quadrato, otto di un ottagono (esercizio delle radici ottave: fatto disegnandole).

**Radici cubiche di $w = 1 + i\sqrt3$.**

- Modulo: $|w| = \sqrt{1 + 3} = 2$.
- Angolo: dalle relazioni $x = \rho\cos\theta$, $y = \rho\sin\theta$ si può usare l'arcoseno, l'arcocoseno ($\cos\theta = 1/2$) oppure, dividendo, $\tan\theta = y/x$, che non richiede il modulo: $\theta = \arctan\sqrt3 = \pi/3$.
- Formula: $\sqrt[3]{w} = \left\{ \sqrt[3]{2}\, e^{i\theta_k} : \theta_k = \frac{\pi}{9} + \frac{2k\pi}{3},\ k = 0, 1, 2 \right\}$.

**Consiglio del prof.** Per trovare l'angolo basta ricordare $x = \rho\cos\theta$, $y = \rho\sin\theta$: lì dentro ci sono tutti i teoremi sui triangoli rettangoli. Lui stesso le tabelle dei valori notevoli non le ricorda a memoria.

---

## 9. Radici quadrate complesse di $\Delta$ ed equazione di secondo grado

**Caso generale** ($n = 2$, quindi $k = 0, 1$ e l'angolo aumenta di $\pi$):

$$\sqrt{\Delta} = \left\{ \sqrt{|\Delta|}\, e^{i\frac{\arg\Delta}{2}},\ \ \sqrt{|\Delta|}\, e^{i\left(\frac{\arg\Delta}{2} + \pi\right)} \right\}$$

Due punti simmetrici rispetto all'origine.

**Caso $\Delta$ reale.** L'angolo è $0$ se $\Delta > 0$ e $\pi$ se $\Delta < 0$. Usando $e^{i\pi} = -1$ (identità di Eulero) e $e^{i\pi/2} = i$:

| $\Delta$ | radici quadrate complesse |
|---|---|
| $\Delta > 0$ | $\pm\sqrt{\lvert\Delta\rvert}$ |
| $\Delta = 0$ | solo $0$ |
| $\Delta < 0$ | $\pm i\sqrt{\lvert\Delta\rvert}$ (numeri immaginari puri) |

**Equazione di secondo grado in $\mathbb{C}$.** Con $a, b, c$ complessi e incognita $z$, rifacendo gli stessi passaggi del caso reale si ottiene

$$z = \frac{-b + \sqrt{\Delta}}{2a}, \qquad \Delta = b^2 - 4ac$$

dove $\sqrt{\Delta}$ è la radice complessa, cioè un insieme di due valori: il "$\pm$" della formula reale è già dentro. Se $\Delta > 0$ ritrovo la formula nota; se $\Delta < 0$, invece di dire "nessuna soluzione", basta mettere una $i$ davanti a $\sqrt{|\Delta|}$.

---

## Esercizi proposti dal prof (da fare)

- Verificare $e^{i\alpha}e^{i\beta} = e^{i(\alpha+\beta)}$ e $(e^{i\beta})^n = e^{in\beta}$ con la definizione e le formule di addizione.
- Dimostrare $\overline{z_1 z_2} = \bar z_1 \bar z_2$ anche in coordinate cartesiane (più conti) e $\overline{z^n} = \bar z^{\,n}$.
- Risolvere $z^2 = w$ con $w$ complesso qualsiasi usando le coordinate cartesiane.
- Elencare e disegnare le tre radici cubiche di $1 + i\sqrt3$.
- Disegnare le radici quadrate complesse di $\Delta$.
