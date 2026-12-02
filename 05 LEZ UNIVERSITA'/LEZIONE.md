# 05 LEZ UNIVERSITA' – Irrazionalità di √2, rappresentazione decimale, intervalli

- **Docente:** prof. Lorenzo Freddi – Analisi Matematica 1, Università di Udine, a.a. 2026/27
- **Data della lezione:** 30/09/2026, videolezione ore 9:39 (40 min) – seconda parte (la prima è nella cartella 04)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Dimostrazione per assurdo: $\sqrt2$ non è una frazione
2. Le frazioni come allineamenti decimali periodici
3. $0{,}\overline{9} = 1$ e le somme infinite
4. I numeri irrazionali come allineamenti non periodici
5. Intervalli

## Materiali su Drive (solo link)

- [2026_pres_01_logica_e_insiemi.pdf](https://drive.google.com/file/d/1K72wRUI-xyKGGE2JaSwpFnFshwy3CFT6/view) – slide del prof. Freddi
- Cartella [ANALISI 1](https://drive.google.com/drive/folders/1FPDiiLj8EaTNsb37LCXdhxmXUU1IMb--) – contiene la trascrizione delle videolezioni (lezione del 30/09, ore 9:39)

---

## 1. $\sqrt2$ non è razionale

**L'idea (dimostrazione per assurdo).** Suppongo che la tesi sia **falsa** e arrivo a una contraddizione. Siccome una proposizione non può essere vera e falsa insieme, la tesi non può essere falsa: è vera.

**Teorema.** Non esiste nessun numero razionale $x$ con $x^2 = 2$.

**Dimostrazione.** Suppongo per assurdo che $x$ esista.

1. Posso prendere $x > 0$: se fosse negativo cambierei segno e il quadrato non cambia; $0$ non va bene perché $0^2 \neq 2$.
2. $x = \frac pq$ con $p, q$ interi positivi e **primi tra loro** (frazione ridotta ai minimi termini: si può sempre fare).
3. $\frac{p^2}{q^2} = 2 \ \Rightarrow\ p^2 = 2q^2 \ \Rightarrow\ p^2$ è pari $\ \Rightarrow\ p$ è pari (lemma della lezione 03).
4. Quindi $p = 2k$ con $k$ intero. Sostituisco: $4k^2 = 2q^2 \ \Rightarrow\ q^2 = 2k^2 \ \Rightarrow\ q^2$ è pari $\ \Rightarrow\ q$ è pari.
5. $p$ e $q$ sono entrambi pari, ma erano primi tra loro: **contraddizione**. $\blacksquare$

**Attenzione** (domanda in aula). Scegliere $p$ e $q$ primi tra loro è sempre possibile; l'assurdo è che, dopo averli scelti così, si dimostra che **non** lo sono.

---

## 2. Frazioni e cifre decimali

**L'idea.** Ogni numero razionale si può scrivere come parte intera più infinite cifre:

$$p{,}\alpha_1 \alpha_2 \alpha_3 \dots \qquad p \in \mathbb{Z}, \quad \alpha_i \in \{0, 1, \dots, 9\}$$

**Con i numeri.**

- $\frac{11}{4} = \frac84 + \frac34 = 2 + 0{,}75 = 2{,}75\overline{0}$
- $\frac19$: scrivo i decimi, poi i centesimi, e così via:

$$\frac19 = \frac{10}{9}\cdot\frac1{10} = \left(1 + \frac19\right)\frac1{10} = \frac1{10} + \frac19 \cdot \frac1{10} = \frac1{10} + \frac1{100} + \frac1{1000} + \dots = 0{,}\overline{1}$$

Le cifre si ripetono sempre: gli allineamenti **periodici** sono esattamente i numeri razionali.

---

## 3. Perché $0{,}\overline{9} = 1$

Moltiplicando $\frac19 = 0{,}\overline1$ si trova $\frac29 = 0{,}\overline2$, $\frac39 = 0{,}\overline3$, … e

$$1 = \frac99 = 0{,}\overline{9} \qquad \text{cioè} \qquad \sum_{n=1}^{\infty} \frac{9}{10^n} = 1$$

Una somma di **infiniti** numeri positivi può dare un risultato finito. Il significato preciso delle somme infinite (le **serie**) arriverà alla fine del corso.

---

## 4. Gli irrazionali

**Con i numeri.** Trovo le cifre di $\sqrt2$ per tentativi:

- $1^2 < 2 < 2^2$, quindi $1 < \sqrt2 < 2$: la parte intera è $1$.
- $1{,}4^2 = 1{,}96 < 2 < 2{,}25 = 1{,}5^2$: la prima cifra decimale è $4$.
- Continuando: $\sqrt2 = 1{,}4142\dots$, senza nessun gruppo di cifre che si ripete per sempre (altrimenti sarebbe razionale).

**I simboli del prof.** $\mathbb{R}$ è l'insieme di **tutti** gli allineamenti decimali; quelli non periodici sono gli **irrazionali** $\mathbb{R} \setminus \mathbb{Q}$. Il prof avverte che questa definizione non è ancora rigorosa, perché usa somme infinite non ancora definite.

---

## 5. Intervalli

**I simboli del prof.** Per $a, b \in \mathbb{R}$ con $a < b$:

| Scrittura | Anche | Elementi |
|:-:|:-:|---|
| $]a, b[$ | $(a, b)$ | $x \in \mathbb{R}$ con $a < x < b$ (**aperto**) |
| $[a, b]$ | | $x \in \mathbb{R}$ con $a \le x \le b$ |
| $[a, b[$ | $[a, b)$ | $x \in \mathbb{R}$ con $a \le x < b$ |
| $]a, b]$ | $(a, b]$ | $x \in \mathbb{R}$ con $a < x \le b$ |

- **Attenzione al simbolo** $(a, b)$: può indicare l'intervallo aperto o la coppia ordinata; lo si capisce dal contesto.
- Un intervallo contiene **tutti** i reali compresi tra i suoi estremi. Se tolgo un punto $c$ interno non ho più un intervallo, ma l'unione di due intervalli: quello da $a$ a $c$ ($c$ escluso) e quello da $c$ ($c$ escluso) a $b$.
