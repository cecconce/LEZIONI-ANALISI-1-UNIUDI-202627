# 29 LEZ UNIVERSITA' – Limiti di funzioni mediante successioni, sottosuccessioni, limite di $\alpha^n$

- **Docente:** prof. Lorenzo Freddi – Analisi Matematica 1, Università di Udine, a.a. 2026/27
- **Data della lezione:** 09/11/2026, videolezioni ore 8:31 (circa 1 h 2 min) e ore 9:43 (circa 36 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Teorema sul limite di funzioni mediante successioni (enunciato)
2. Dimostrazione dell'implicazione "limite $\Rightarrow$ successioni"
3. Dimostrazione del viceversa per assurdo (negare la definizione di limite)
4. Caratterizzazione sequenziale della continuità
5. Come dimostrare che un limite non esiste: $\sin x$ per $x \to +\infty$, $\sin\frac1x$ per $x \to 0^+$
6. Sottosuccessioni: definizione con una successione di indici strettamente crescente
7. Una successione ha limite $L$ $\iff$ ogni sottosuccessione ha limite $L$
8. Esercizio: $\lim_{n\to\infty} \alpha^n$ al variare di $\alpha \in \mathbb{R}$

## Materiali su Drive (solo link)

- Cartella [ANALISI 1 PROF. LORENZO FREDDI](https://drive.google.com/drive/folders/1OgQIBe9c9f1YIxR2XMhxxLRMG_xvAXVC) – slide del prof. Freddi (limiti e successioni); il prof rimanda anche ai temi d'esame per esercizi del tipo "dimostrare che il limite non esiste"
- Cartella [ANALISI 1](https://drive.google.com/drive/folders/1FPDiiLj8EaTNsb37LCXdhxmXUU1IMb--) – contiene la trascrizione delle videolezioni (lezione del 09/11)

---

## 1. Il teorema

**Enunciato.** Siano $f : A \to \mathbb{R}$, $x_0 \in \overline{\mathbb{R}}$ di accumulazione per $A$ (quindi anche $\pm\infty$), $L \in \overline{\mathbb{R}}$. Allora

$$\lim_{x\to x_0} f(x) = L \iff \text{per ogni successione } (x_n) \subseteq A,\ x_n \neq x_0,\ x_n \to x_0 \text{ si ha } f(x_n) \to L$$

**L'idea.** Invece di guardare tutti gli $x$ che si avvicinano a $x_0$, guardo una successione concreta di punti: i valori corrispondenti devono avvicinarsi a $L$. Si richiede $x_n \neq x_0$ perché nella definizione di limite il punto $x_0$ è escluso. È una **definizione equivalente** di limite, fatta con le successioni.

---

## 2. Dimostrazione di "$\Rightarrow$" (caso $x_0, L \in \mathbb{R}$)

Si scrivono ipotesi e tesi con le definizioni:

1. (ipotesi) $\forall \varepsilon > 0\ \exists \delta_\varepsilon > 0 : 0 < |x - x_0| < \delta_\varepsilon \implies |f(x) - L| < \varepsilon$;
2. (ipotesi) $\forall \sigma > 0\ \exists n_\sigma : n > n_\sigma \implies |x_n - x_0| < \sigma$ (si usa $\sigma$ e non $\varepsilon$ per non confondersi);
3. (tesi) $\forall \varepsilon > 0\ \exists n_\varepsilon : n > n_\varepsilon \implies |f(x_n) - L| < \varepsilon$.

**Il trucco.** Fissato $\varepsilon$, la 1 dà un $\delta_\varepsilon$. La 2 vale per ogni $\sigma$: la uso con $\sigma = \delta_\varepsilon$. Allora esiste $n_{\delta_\varepsilon}$ tale che per $n > n_{\delta_\varepsilon}$ si ha $|x_n - x_0| < \delta_\varepsilon$ (e $x_n \neq x_0$), quindi per la 1 $|f(x_n) - L| < \varepsilon$. È la tesi con $n_\varepsilon = n_{\delta_\varepsilon}$.

Il prof l'ha ripetuta due volte alla lavagna ("è più complicato da dire che da fare"). Gli altri casi ($x_0$ o $L$ infiniti) restano per esercizio.

---

## 3. Dimostrazione di "$\Leftarrow$" (per assurdo)

Suppongo vera l'ipotesi sulle successioni e **falsa** la tesi. Per negare la definizione conviene scriverla con il quantificatore invece che con l'implicazione: $\forall \varepsilon\ \exists \delta : |f(x) - L| < \varepsilon$ per ogni $x$ con $0 < |x - x_0| < \delta$. Negando passo per passo:

$$\exists \varepsilon > 0\ \forall \delta > 0\ \exists x_\delta \in A : \quad 0 < |x_\delta - x_0| < \delta \quad \text{e} \quad |f(x_\delta) - L| \ge \varepsilon$$

($x_\delta$ dipende da $\delta$, conviene scriverlo.) Prendo $\delta = \frac1n$ e chiamo $x_n := x_{1/n}$: allora $x_n \to x_0$, $x_n \neq x_0$, ma $f(x_n)$ resta sempre a distanza almeno $\varepsilon$ da $L$, quindi non tende a $L$. Questo contraddice l'ipotesi. Al posto di $\frac1n$ va bene qualunque successione che tende a $0$ (es. $\frac{1}{2^n}$, $\frac{1}{n^2}$).

---

## 4. Caratterizzazione sequenziale della continuità

**Esercizio (fatto in aula).** Se $x_0 \in A$:

$$f \text{ continua in } x_0 \iff \text{per ogni } x_n \to x_0 \ (x_n \in A),\ f(x_n) \to f(x_0)$$

- Se $x_0$ è di accumulazione: è il teorema con $L = f(x_0)$ (qui non serve $x_n \neq x_0$, perché se $x_n = x_0$ si ha comunque $f(x_n) = f(x_0)$).
- Se $x_0$ è isolato: una successione che tende a $x_0$ deve essere uguale a $x_0$ da un certo indice in poi, quindi $f(x_n) = f(x_0)$ da lì in poi; la condizione vale sempre, come la continuità.

**L'idea.** Continua vuol dire: ogni volta che nel dominio $x_n \to x_0$, nel codominio $f(x_n) \to f(x_0)$. La useremo spesso.

---

## 5. Dimostrare che un limite non esiste

**Il problema.** Negare la definizione per ogni possibile $L$ è molto laborioso. Con il teorema basta trovare **due successioni** che tendono a $x_0$ su cui $f$ ha **limiti diversi**: se il limite esistesse, dovrebbe venire sempre lo stesso.

**$\lim_{x\to+\infty} \sin x$ non esiste.**

- $x_n = n\pi \to +\infty$: $\sin(n\pi) = 0 \to 0$;
- $y_n = \frac\pi2 + 2n\pi \to +\infty$: $\sin y_n = 1 \to 1$.

**$\lim_{x\to0^+} \sin\frac1x$ non esiste.** Il grafico, avvicinandosi a $0$, fa infinite oscillazioni tra $-1$ e $1$. Con successioni di numeri **positivi** che tendono a $0$:

- $x_n = \frac{1}{n\pi}$: $\sin\frac{1}{x_n} = \sin(n\pi) = 0$;
- $x_n = \frac{1}{\frac\pi2 + 2n\pi}$: $\sin\frac{1}{x_n} = 1$.

Esercizi così compaiono spesso nei temi d'esame ("calcolare il limite se esiste, altrimenti dimostrare che non esiste").

---

## 6. Sottosuccessioni

**L'idea.** Dalla successione $a_1, a_2, a_3, \dots$ decido quali termini **tenere** e quali **buttare**, andando sempre avanti senza mai tornare indietro a ripescare termini scartati. Per esempio tenendo solo gli indici pari ottengo $b_k = a_{2k}$; solo i dispari, $b_k = a_{2k+1}$.

**I simboli del prof.** Sia $(a_n)$ una successione e $(n_k)$ una successione di numeri naturali **strettamente crescente** (dice quali indici tengo; "strettamente" = non torno indietro). La sottosuccessione è la composizione

$$a_{n_k} = (a \circ n)(k)$$

Esempi: $n_k = 2k$, $n_k = 2k + 1$. Con $n_k = k$ (l'identità) si ritrova la successione stessa.

**Teorema.** Sono equivalenti:

1. $a_n \to L$;
2. ogni sottosuccessione $a_{n_k} \to L$.

- $2 \Rightarrow 1$ è ovvio: anche $(a_n)$ è una sua sottosuccessione ($n_k = k$).
- $1 \Rightarrow 2$: se i termini si avvicinano a $L$, anche quelli che tengo lo fanno. Dimostrazione lasciata per esercizio.

**A cosa serve.** Se due sottosuccessioni hanno limiti diversi, la successione non ha limite.

---

## 7. Esercizio: $\lim_{n\to\infty} \alpha^n$

Per ogni $\alpha \in \mathbb{R}$ c'è una successione diversa: bisogna studiarle tutte.

- **$\alpha = 0$:** successione nulla, limite $0$. **$\alpha = 1$:** costante $1$, limite $1$.
- **$\alpha > 1$:** scrivo $\alpha = 1 + \beta$ con $\beta > 0$. Col binomio di Newton

$$(1 + \beta)^n = \sum_{k=0}^n \binom nk \beta^k = 1 + n\beta + \underbrace{\sum_{k=2}^n \binom nk \beta^k}_{\ge 0} \ge 1 + n\beta \to +\infty$$

quindi per confronto $\alpha^n \to +\infty$. (È la disuguaglianza di Bernoulli, dimostrata per induzione nella lezione 15.)

- **$0 < \alpha < 1$:** $\frac1\alpha > 1$, quindi $\alpha^n = \dfrac{1}{(1/\alpha)^n} \to \dfrac{1}{+\infty} = 0$ (es. $\left(\frac12\right)^n = \frac{1}{2^n} \to 0$).
- **$\alpha = -1$:** $(-1)^n$ vale $1$ per $n$ pari e $-1$ per $n$ dispari. La sottosuccessione $a_{2k} = 1 \to 1$, la sottosuccessione $a_{2k+1} = -1 \to -1$: **il limite non esiste**.

**Riassunto:**

$$\lim_{n\to\infty} \alpha^n = \begin{cases} +\infty & \alpha > 1 \\ 1 & \alpha = 1 \\ 0 & |\alpha| < 1 \\ \text{non esiste} & \alpha \le -1 \end{cases}$$

---

## Esercizi proposti dal prof (da fare)

- Completare la dimostrazione di "$\Rightarrow$" nei casi con $x_0$ o $L$ infiniti.
- Dimostrare che se $a_n \to L$ allora ogni sottosuccessione tende a $L$.
- Dimostrare che $\alpha^n$ non ha limite per $\alpha < -1$ e che tende a $0$ per $-1 < \alpha < 0$.
- Cercare nei temi d'esame esercizi del tipo "dimostrare che il limite non esiste".
