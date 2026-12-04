# 27 LEZ UNIVERSITA' – Esercizi sui limiti in forma indeterminata

- **Docente:** prof. Lorenzo Freddi – Analisi Matematica 1, Università di Udine, a.a. 2026/27
- **Data della lezione:** 05/11/2026, videolezione ore 13:31 (circa 52 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Lo spirito degli esercizi: non c'è un metodo universale, serve un "bagaglio di idee"
2. Rapporto di polinomi per $n \to \infty$: raccogliere la potenza più alta
3. $\sqrt{n+1} - \sqrt n$: moltiplicare e dividere per il "coniugato"; il confronto
4. $\frac{|x|}{3x^2 + 4x}$ per $x \to 0$: limiti destro e sinistro diversi
5. $\frac1x - \frac{1}{x^2}$ per $x \to 0^+$: denominatore comune
6. Quando un limite per $x \to -\infty$ non ha senso; $\frac{\sqrt x}{\sqrt{x + \sqrt x}}$ e la continuità della radice

## Materiali su Drive (solo link)

- Cartella [ANALISI 1 PROF. LORENZO FREDDI](https://drive.google.com/drive/folders/1OgQIBe9c9f1YIxR2XMhxxLRMG_xvAXVC) – slide del prof. Freddi (esercizi sui limiti)
- Cartella [ANALISI 1](https://drive.google.com/drive/folders/1FPDiiLj8EaTNsb37LCXdhxmXUU1IMb--) – contiene la trascrizione delle videolezioni (lezione del 05/11)

---

## 1. Lo spirito

Davanti a una forma indeterminata non c'è un metodo che vada sempre bene: si ragiona caso per caso. Più idee si sono viste, più è facile che ne vengano di nuove. E non bisogna aver paura di provare: si scopre solo dopo i conti se un'idea era buona.

Quasi sempre l'idea è **cambiare la forma** della funzione senza cambiare la funzione: l'indeterminazione spesso è solo nella forma, non vuol dire che il limite non esista.

---

## 2. Rapporto di polinomi

$$\lim_{n\to\infty} \frac{3n^2 - 2n + 1}{-2n^2 + 5n - 6}$$

- Già il numeratore è $+\infty - \infty$. Raccogliendo $n$: $3n^2 - 2n = n(3n - 2) \to (+\infty)(+\infty) = +\infty$. Allo stesso modo il denominatore tende a $-\infty$. Resta $\frac{+\infty}{-\infty}$: ancora indeterminata.
- Raccogliendo $n$ sopra e sotto non basta (resta $\frac{+\infty}{-\infty}$); raccogliendo ancora $n$, cioè **$n^2$**:

$$\frac{n^2\left(3 - \frac2n + \frac{1}{n^2}\right)}{n^2\left(-2 + \frac5n - \frac{6}{n^2}\right)} \to \frac{3}{-2} = -\frac32$$

(perché $\frac{1}{+\infty} = 0$ non è indeterminata). Il metodo vale per ogni limite all'infinito di una funzione razionale; sulle slide c'è anche uno schema dei risultati, ma si possono fare i conti ogni volta.

---

## 3. Differenza di radici

$$\lim_{n\to\infty} \left(\sqrt{n+1} - \sqrt n\right)$$

- $\sqrt n \to +\infty$ (verificato con la definizione nelle prime lezioni sui limiti).
- $\sqrt{n+1} \to +\infty$ **per confronto**: $\sqrt{n+1} \ge \sqrt n$, e una funzione più grande di una che va a $+\infty$ ci va anche lei. È $+\infty - \infty$.
- **Idea:** moltiplico e divido per $\sqrt{n+1} + \sqrt n > 0$ e uso $(a - b)(a + b) = a^2 - b^2$:

$$\sqrt{n+1} - \sqrt n = \frac{(n + 1) - n}{\sqrt{n+1} + \sqrt n} = \frac{1}{\sqrt{n+1} + \sqrt n} \to \frac{1}{+\infty} = 0$$

**Lettura.** Per $n = 0$ la differenza vale $1$, per $n = 1$ vale $\sqrt2 - 1$, e poi si riduce sempre di più verso $0$. Il confronto tra funzioni che vanno all'infinito (quale ci va "più velocemente") verrà definito con precisione più avanti, sia per gli infiniti sia per gli infinitesimi.

Il prof insiste sull'idea di **confrontare**: all'inizio non viene spontanea, poi diventa naturale a forza di usarla.

---

## 4. Valore assoluto: limite destro e sinistro

$$\lim_{x\to0} \frac{|x|}{3x^2 + 4x}$$

- Numeratore: $\lim_{x\to0^+} |x| = \lim x = 0$ e $\lim_{x\to0^-} |x| = \lim (-x) = 0$, quindi $|x| \to 0$. Denominatore: polinomio, continuo, vale $0$ in $0$. Forma $\frac00$.
- Il valore assoluto è definito in un modo a destra di $0$ e in un altro a sinistra: viene naturale fare i **limiti destro e sinistro**. Raccogliendo $x$ al denominatore:

$$\lim_{x\to0^+} \frac{x}{x(3x + 4)} = \frac14, \qquad \lim_{x\to0^-} \frac{-x}{x(3x + 4)} = -\frac14$$

- Sono diversi: **il limite non esiste**. Geometricamente: $0$ non è nel dominio; avvicinandosi da destra i valori vanno verso $\frac14$, da sinistra verso $-\frac14$. (Anche $-\frac43$ annulla il denominatore, ma il limite guarda solo vicino a $0$.)

---

## 5. Denominatore comune

$$\lim_{x\to0^+} \left(\frac1x - \frac{1}{x^2}\right)$$

Entrambi i termini tendono a $+\infty$ (per $x \to 0^+$ i denominatori tendono a $0$ restando positivi): $+\infty - \infty$. Facendo la differenza delle frazioni:

$$\frac1x - \frac{1}{x^2} = \frac{x - 1}{x^2} = (x - 1) \cdot \frac{1}{x^2} \to (-1)(+\infty) = -\infty$$

Il grafico, vicino a $0$ da destra, scende lungo l'asse $y$ senza mai toccarlo. Funzionano anche altre strade (raccogliere $\frac{1}{x^2}$ o $\frac1x$).

---

## 6. Dominio e continuità della radice

**Prima versione: $x \to -\infty$.** La funzione contiene $\sqrt x$, quindi il dominio è $(0, +\infty)$, limitato inferiormente. La definizione di limite per $x \to -\infty$ richiede un dominio non limitato inferiormente: **il problema non si pone**.

**Versione corretta:**

$$\lim_{x\to+\infty} \frac{\sqrt x}{\sqrt{x + \sqrt x}}$$

- Il numeratore tende a $+\infty$. Per il denominatore non si può scrivere "$\sqrt{+\infty} = +\infty$": non è tra le operazioni definite in $\overline{\mathbb{R}}$. Si usa il **confronto**: la radice è crescente e $x + \sqrt x \ge x$, quindi $\sqrt{x + \sqrt x} \ge \sqrt x \to +\infty$. È $\frac{\infty}{\infty}$.
- Metto tutto sotto un'unica radice: $\sqrt{\dfrac{x}{x + \sqrt x}}$. Per l'argomento conviene calcolare il limite del **reciproco**, perché lì la frazione si spezza:

$$\frac{x + \sqrt x}{x} = 1 + \frac{1}{\sqrt x} \to 1 + 0 = 1, \qquad \text{quindi} \quad \frac{x}{x + \sqrt x} \to \frac11 = 1$$

- Infine la radice è **continua**: se l'argomento tende a $1$, la radice tende a $\sqrt1 = 1$. Il limite vale $1$.

**Perché la continuità serve.** Dire che $f$ è continua significa proprio: se $y \to y_0$ allora $f(y) \to f(y_0)$. Il cambio di variabile nei limiti sarà l'argomento della lezione successiva.

---

## Esercizi proposti dal prof (da fare)

- Provare le strade alternative suggerite in aula (es. raccogliere $\sqrt n$; raccogliere $\frac{1}{x^2}$ in $\frac1x - \frac{1}{x^2}$).
- Fare gli altri esercizi sulle slide.
