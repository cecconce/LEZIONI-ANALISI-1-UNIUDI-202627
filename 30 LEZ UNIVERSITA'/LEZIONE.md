# 30 LEZ UNIVERSITA' – $\sin n$ non ha limite, successioni definite per induzione

- **Docente:** prof. Lorenzo Freddi – Analisi Matematica 1, Università di Udine, a.a. 2026/27
- **Data della lezione:** 10/11/2026, videolezione ore 8:31 (circa 1 h 35 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Esercizio: le successioni $\sin n$ e $\cos n$ non hanno limite
2. Successioni definite per induzione: $a_1 = \alpha$, $a_{n+1} = f(a_n)$
3. Esempi già visti: potenze $\alpha^n$ e fattoriale
4. Quando la definizione "non è buona": il dominio di $f$
5. Esercizio guidato: $a_1 = 0$, $a_{n+1} = \sqrt{2 + a_n}$ (limite $2$)
6. Schema di risoluzione per le successioni per induzione
7. Monotonia "per via diretta": $a_{n+1} = \frac{a_n(2 + 3a_n)}{4(a_n + 1)}$
8. Trovare la formula esplicita: $a_n = (\alpha + 1)^{n!} + \frac1n$

## Materiali su Drive (solo link)

- Cartella [ANALISI 1 PROF. LORENZO FREDDI](https://drive.google.com/drive/folders/1OgQIBe9c9f1YIxR2XMhxxLRMG_xvAXVC) – slide del prof. Freddi (successioni definite per induzione, con altri esercizi)
- Cartella [ANALISI 1](https://drive.google.com/drive/folders/1FPDiiLj8EaTNsb37LCXdhxmXUU1IMb--) – contiene la trascrizione delle videolezioni (lezione del 10/11)

---

## 1. $\sin n$ non ha limite

**Il problema.** Il grafico di $\sin n$ è fatto di punti sul grafico del seno in corrispondenza dei naturali: non sono disposti in modo periodico (il periodo è $2\pi$, irrazionale), quindi non si trovano facilmente due sottosuccessioni con limiti diversi.

**Le identità** (da dimostrare per esercizio con le formule di trigonometria):

$$\sin(n+1) - \sin(n-1) = 2\cos n \sin 1, \qquad \cos(n+1) - \cos(n-1) = -2\sin n \sin 1$$

**Dimostrazione per assurdo.** Suppongo $\sin n \to L$; poiché $-1 \le \sin n \le 1$, $L \in \mathbb{R}$.

- $\sin(n+1)$ e $\sin(n-1)$ tendono anche loro a $L$: la prima è una sottosuccessione (salto il primo termine), la seconda differisce solo nei primi due termini. Attenzione: non basta dire "$n + 1 \to \infty$" (anche $n\pi \to \infty$, ma $\sin(n\pi) = 0$).
- Dalla prima identità: $2\cos n \sin 1 \to L - L = 0$, e siccome $2\sin 1 \neq 0$, $\cos n \to 0$.
- Allo stesso modo dalla seconda identità: $\sin n \to 0$, cioè $L = 0$.
- Ma allora $\sin^2 n + \cos^2 n \to 0$, mentre vale sempre $1$: si otterrebbe $0 = 1$, vietato dagli assiomi.

Allo stesso modo $\cos n$ non ha limite.

---

## 2. Successioni definite per induzione

**I simboli del prof.**

$$a_1 = \alpha, \qquad a_{n+1} = f(a_n)$$

(si può partire da $a_0$ o da qualunque indice). Noto un termine, la regola dà il successivo: $a_2 = f(\alpha)$, $a_3 = f(f(\alpha))$, …

**Esempi già visti.**

- **Potenze:** $a_0 = 1$, $a_{n+1} = a_n \cdot \alpha$ dà $a_n = \alpha^n$; qui $f(x) = \alpha x$, con dominio $\mathbb{R}$.
- **Fattoriale:** $0! = 1$, $(n+1)! = n! \cdot (n+1)$. Qui $f$ dipende anche da $n$: $f(n, x) = (n+1)x$, definita su $\mathbb{N} \times \mathbb{R}$.

**Attenzione al dominio.** Con $a_1 = 0$ e $a_{n+1} = \sqrt{1 - 2a_n}$: $a_2 = 1$, $a_3 = \sqrt{-1}$, che non è un numero reale. Il dominio di $f(x) = \sqrt{1 - 2x}$ è $(-\infty, \frac12]$ e $a_2 = 1$ ne esce: ci si ferma. Con il logaritmo o con una divisione per $0$ andrebbe ancora peggio. Si dice che la definizione **non è buona**.

**Prima cosa da fare:** verificare che la successione sia **ben definita**, cioè $a_n \in \operatorname{dom} f$ per ogni $n$.

---

## 3. Esercizio guidato: $a_1 = 0$, $a_{n+1} = \sqrt{2 + a_n}$

**Ben definita.** $f(x) = \sqrt{2 + x}$ ha dominio $[-2, +\infty)$. Per induzione $a_n \ge -2$ per ogni $n$: $a_1 = 0 \ge -2$; se $a_n \ge -2$, allora $a_{n+1} = \sqrt{2 + a_n} \ge \sqrt{0} = 0 \ge -2$ (la radice è crescente).

**Primi termini.** $a_1 = 0$, $a_2 = \sqrt2$, $a_3 = \sqrt{2 + \sqrt2}$, $a_4 = \sqrt{2 + \sqrt{2 + \sqrt2}}$: sembra **crescente** ("sembra": ho guardato solo i primi termini).

**Monotonia (per induzione).** Tesi: $a_n \le a_{n+1}$ per ogni $n$.

- Passo base: $a_1 = 0 < \sqrt2 = a_2$.
- Passo induttivo: se $a_n \le a_{n+1}$, allora $a_{n+1} = \sqrt{2 + a_n} \le \sqrt{2 + a_{n+1}} = a_{n+2}$ (radice crescente).

Funziona anche con la disuguaglianza stretta. Il consiglio: non cancellare le proprietà già dimostrate, possono servire dopo.

**Esistenza del limite.** È monotona, quindi per il teorema sulle successioni monotone esiste $L = \sup_n a_n \in \overline{\mathbb{R}}$. Si può restringere: $a_n \ge -2$ dà $L \ge -2$; partendo da $a_1 = 0$ e crescendo, $L \ge 0$.

**Passare al limite nella regola.** Se $a_n \to L$, anche $a_{n+1} \to L$ (sottosuccessione), mentre $\sqrt{2 + a_n} \to \sqrt{2 + L}$ per la **continuità** di $f$ (con la convenzione $\sqrt{2 + \infty} = +\infty$ se $L = +\infty$). Per l'unicità del limite:

$$L = \sqrt{2 + L}, \qquad L \in [0, +\infty]$$

Per $L \ge 0$ equivale a $L^2 - L - 2 = 0$: $\Delta = 9$, soluzioni $L = -1$ (scartata) e $L = 2$. In più $L = +\infty$ soddisfa l'equazione. Quindi **$L = 2$ oppure $L = +\infty$**.

**Escludere $+\infty$.** Se $a_n \le 2$ per ogni $n$, il limite non può essere $+\infty$. Per induzione: $a_1 = 0 \le 2$; se $a_n \le 2$, $a_{n+1} \le \sqrt{2 + 2} = 2$. Quindi

$$\lim_{n\to\infty} a_n = 2$$

(nella trascrizione a un certo punto il prof dice "più infinito", ma dal ragionamento il limite è $2$).

---

## 4. Schema di risoluzione

1. Calcolare alcuni termini per farsi un'idea.
2. Dimostrare che la successione è **ben definita**.
3. **Congetturare** l'andamento (crescente, decrescente, non monotona).
4. Dimostrare la monotonia **per induzione** o **per via diretta**.
5. Applicare il teorema sulle successioni monotone: il limite $L$ esiste.
6. **Passare al limite** nella regola: $L$ deve soddisfare un'equazione; trovare tutti i valori possibili (finiti e infiniti).
7. Con altre proprietà della successione **escludere** i valori sbagliati finché ne resta uno.

**Consiglio d'esame.** Gli esercizi dello scritto sono sempre di 6-7 tipi: conviene prepararsi uno schema per ciascuno (come per lo studio di funzione). Secondo il prof chi non passa lo scritto spesso non ha fatto nemmeno questo.

---

## 5. Monotonia per via diretta

$$a_1 = 1, \qquad a_{n+1} = \frac{a_n(2 + 3a_n)}{4(a_n + 1)}$$

(la formula è ricostruita dai calcoli fatti in aula: $a_2 = \frac58$ e il dominio $\mathbb{R}\setminus\{-1\}$.)

- **Ben definita:** serve $a_n \neq -1$. Per induzione (il prof la fa "a mente") $a_n > 0$ per ogni $n$: partendo da un numero positivo, la regola dà ancora un numero positivo.
- **Primi termini:** $a_1 = 1$, $a_2 = \frac58 < a_1$: sembra **decrescente**.
- **Via diretta.** Scrivo la tesi sostituendo la regola e semplifico con passaggi equivalenti (posso dividere per $a_n > 0$ e moltiplicare per $4(a_n + 1) > 0$):

$$a_n \ge a_{n+1} \iff 1 \ge \frac{2 + 3a_n}{4(a_n + 1)} \iff 4a_n + 4 \ge 2 + 3a_n \iff a_n \ge -2$$

L'ultima è vera perché $a_n > 0$. L'induzione è "nascosta" nella dimostrazione di $a_n > 0$, già fatta.

Il resto (limite $L$, equazione, esclusione) è lasciato agli studenti.

---

## 6. Trovare la formula esplicita

$$a_1 = \alpha + 2, \quad \alpha \ge 0, \qquad a_{n+1} = \left(a_n - \tfrac1n\right)^{n+1} + \tfrac{1}{n+1}$$

(regola ricostruita dai termini calcolati in aula.)

- $a_2 = (\alpha + 1)^2 + \frac12$, $a_3 = (\alpha + 1)^6 + \frac13$, $a_4 = (\alpha + 1)^{24} + \frac14$: gli esponenti sono $2!, 3!, 4!$.
- **Congettura:** $a_n = (\alpha + 1)^{n!} + \frac1n$, da dimostrare per induzione (passo base già fatto).
- Allora il limite si calcola direttamente:

$$\lim_{n\to\infty} a_n = \begin{cases} +\infty & \alpha > 0 \ \ (\text{base} > 1,\ n! \to +\infty) \\ 1 & \alpha = 0 \end{cases}$$

**L'idea.** A volte conviene trasformare una successione definita per induzione in una definita esplicitamente.

---

## Esercizi proposti dal prof (da fare)

- Dimostrare le due identità trigonometriche dell'esercizio 1.
- Dimostrare che $\cos n$ non ha limite.
- Verificare che $a_3 < a_2$ nell'esercizio del paragrafo 5 e completarlo (limite, equazione, esclusione dei valori).
- Nel paragrafo 6: verificare $a_3$, $a_4$, $a_5$ e dimostrare per induzione la formula esplicita.
- Fare gli altri esercizi sulle slide.
