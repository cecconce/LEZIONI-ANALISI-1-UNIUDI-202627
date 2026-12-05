# 33 LEZ UNIVERSITA' – Teorema di Cesàro, criterio del rapporto, limiti fondamentali, verso il teorema degli zeri

- **Docente:** prof. Lorenzo Freddi – Analisi Matematica 1, Università di Udine, a.a. 2026/27
- **Data della lezione:** 13/11/2026, videolezioni ore 8:30 (1 h 11 min) e ore 9:53 (27 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Successioni delle medie (aritmetiche, geometriche, armoniche) e teorema di Cesàro
2. Esempio: $\frac{\log n!}{n} \to +\infty$
3. Criterio del rapporto (e sua dimostrazione con le medie geometriche)
4. Confronto tra $n^p$, $a^n$, $n!$, $n^n$
5. Dal limite di una successione al limite di una funzione: $\left(1 + \frac1x\right)^x \to e$ e la parte intera
6. Tabella dei limiti fondamentali e il loro significato geometrico
7. Esercizio: $\lim_{x \to 0^+} \left(1 + \frac1x\right)^{\sin x}$
8. Zeri di una funzione ed enunciato del teorema degli zeri

## Materiali su Drive (solo link)

- Cartella [ANALISI 1 PROF. LORENZO FREDDI](https://drive.google.com/drive/folders/1OgQIBe9c9f1YIxR2XMhxxLRMG_xvAXVC) – slide del prof. Freddi (limiti fondamentali, criteri per le successioni)
- Cartella [ANALISI 1](https://drive.google.com/drive/folders/1FPDiiLj8EaTNsb37LCXdhxmXUU1IMb--) – contiene la trascrizione delle videolezioni (lezione del 13/11)

---

## 1. Successioni delle medie e teorema di Cesàro

**L'idea.** Da una successione $(a_n)$ se ne costruiscono altre facendo la media dei primi $n$ termini. Se gli $a_n$ si avvicinano sempre più a $L$, anche la loro media dovrebbe avvicinarsi a $L$ (caso limite: tutti uguali a $L$, la media è sempre $L$).

**I simboli del prof.**

$$\alpha_n = \frac{a_1 + \dots + a_n}{n} \ \text{(aritmetica)}, \qquad \gamma_n = \sqrt[n]{a_1 \cdots a_n} \ \text{(geometrica)}, \qquad \frac{n}{\frac1{a_1} + \dots + \frac1{a_n}} \ \text{(armonica)}$$

**Teorema di Cesàro.** Se $a_n \to L \in \overline{\mathbb{R}}$ (anche $\pm\infty$), allora anche le successioni delle medie tendono a $L$. Si dimostra con la definizione di limite (non fatto in aula).

**Esempio.** $\lim \frac{\log n!}{n}$ è una forma $\frac{\infty}{\infty}$ ($\log n! \ge \log n \to +\infty$). Ma il logaritmo di un prodotto è la somma dei logaritmi:

$$\frac{\log n!}{n} = \frac{\log 1 + \log 2 + \dots + \log n}{n}$$

è la media aritmetica della successione $\log n$, che tende a $+\infty$. Per Cesàro anche la media tende a $+\infty$.

---

## 2. Criterio del rapporto

**Ripasso: criterio della radice.** Se $\limsup \sqrt[n]{|a_n|} < 1$ (in particolare se il limite esiste ed è $< 1$), allora $a_n \to 0$.

**Il criterio.** Se $a_n > 0$ (strettamente, perché va al denominatore) e

$$\lim_{n} \frac{a_{n+1}}{a_n} = L \quad \Longrightarrow \quad \lim_n \sqrt[n]{a_n} = L$$

**A cosa serve.** Se la radice $n$-esima è difficile da calcolare, si calcola il limite del rapporto, dove la radice sparisce. Messo "a cascata" con il criterio della radice:

$$\lim_n \frac{a_{n+1}}{a_n} < 1 \quad \Longrightarrow \quad a_n \to 0$$

**Dimostrazione (mezza riga).** Posto $a_0 = 1$, divido e moltiplico per tutti i termini precedenti:

$$\sqrt[n]{a_n} = \sqrt[n]{\frac{a_n}{a_{n-1}} \cdot \frac{a_{n-1}}{a_{n-2}} \cdots \frac{a_1}{a_0}}$$

È la media geometrica della successione $\frac{a_n}{a_{n-1}}$, che differisce da $\frac{a_{n+1}}{a_n}$ solo per il primo termine. Per Cesàro ha lo stesso limite $L$.

---

## 3. Confrontare il comportamento al limite

**Il problema.** Con $p > 0$ e $a > 1$ le successioni $n^p$, $a^n$, $n!$, $n^n$ tendono tutte a $+\infty$, ma con velocità diverse. Confrontarle vuol dire calcolare il limite del loro rapporto.

- Già visto: $\frac{n^p}{a^n} \to 0$ (criterio della radice), cioè $n^p = o(a^n)$.
- **Con il rapporto:** per $\frac{n^p}{n!}$ la radice $n$-esima non semplifica nulla; il rapporto invece sì, perché $(n+1)! = (n+1)\, n!$:

$$\frac{a_{n+1}}{a_n} = \frac{(n+1)^p}{(n+1)!} \cdot \frac{n!}{n^p} = \left(\frac{n+1}{n}\right)^{p-1} \cdot \frac1n \to 1 \cdot 0 = 0 < 1$$

Quindi $\frac{n^p}{n!} \to 0$, cioè $n^p = o(n!)$: il fattoriale va all'infinito più in fretta di ogni potenza.

---

## 4. Dalla successione alla funzione: $\left(1 + \frac1x\right)^x$

**Il problema.** Sappiamo che $\left(1 + \frac1n\right)^n \to e$. La funzione $f(x) = \left(1 + \frac1x\right)^x$ su $(0, +\infty)$ ha la stessa legge ma **dominio più grande**: è un'altra funzione, e non è detto che abbia lo stesso limite.

**Il teorema sui limiti mediante successioni** (modo per ricordarlo: "se $x$ tende a $x_0$ lungo una successione, $f$ tende a $L$ lungo quella successione"):

$$\lim_{x \to x_0} f(x) = L \iff \text{per ogni } x_n \to x_0,\ x_n \neq x_0: \ f(x_n) \to L$$

- Verso $\Rightarrow$: se sapessimo il limite della funzione, avremmo quello della successione (basta $x_n = n$).
- Verso $\Leftarrow$: servirebbe il limite lungo **tutte** le successioni che tendono a $+\infty$ ($n^3$, $\sqrt n$, …), non solo lungo $x_n = n$. Quindi il teorema **non basta**.

**La tecnica giusta: la parte intera.**

$$[x] := \max\{p \in \mathbb{Z} : p \le x\} \quad \text{(il più grande intero} \le x\text{)}$$

Esempi: $[0{,}5] = 0$, ma $[-0{,}5] = -1$ (per i negativi non è "quello prima della virgola"). Confrontando $x$ con $[x]$ (che è un naturale) ci si riconduce alla successione. Il prof non entra nei dettagli (il programma è indietro): sono svolti sulle slide. Allo stesso modo si ottiene $\frac{x^p}{a^x} \to 0$ per $x \to +\infty$.

---

## 5. Tabella dei limiti fondamentali

| limite | valore |
|---|---|
| $\displaystyle\lim_{x \to 0} \frac{\sin x}{x}$ | $1$ |
| $\displaystyle\lim_{x \to 0} \frac{1 - \cos x}{x^2}$ | $\frac12$ |
| $\displaystyle\lim_{x \to +\infty} \left(1 + \frac1x\right)^x$ | $e$ |
| $\displaystyle\lim_{x \to +\infty} \frac{x^p}{a^x}$ ($a > 1$, $p > 0$) | $0$ |
| $\displaystyle\lim_{x \to 0} \frac{\log_a(1 + x)}{x}$ ($a > 0$, $a \ne 1$) | $\log_a e$ |
| $\displaystyle\lim_{x \to 0} \frac{a^x - 1}{x}$ | $\log a$ |
| $\displaystyle\lim_{x \to 0^+} x^\alpha (\log x)^p$ ($\alpha > 0$, $p \in \mathbb{N}$) | $0$ |
| $\displaystyle\lim_{x \to +\infty} \frac{(\log x)^p}{x^\alpha}$ | $0$ |

**Base $e$.** Il logaritmo in base $e$ si scrive senza base, $\log x$ (gli informatici scrivono $\ln x$, logaritmo naturale). Con $a = e$: $\frac{\log(1+x)}{x} \to 1$ e $\frac{e^x - 1}{x} \to 1$, perché $\log_a a = 1$ sempre (è $f^{-1}(f(1)) = 1$).

**L'idea geometrica.** $\sin x$, $\log(1 + x)$, $e^x - 1$ e $x$ tendono tutti a $0$ e i loro grafici, vicino all'origine, "si confondono" con la retta $y = x$: per questo il rapporto tende a $1$. Con $2x$ al denominatore verrebbe $\frac12$, con $mx$ verrebbe $\frac1m$.

**Errori tipici.** $\frac{\log x}{x}$ per $x \to 0$ **non** tende a 1: il limite da destra è $-\infty$, quindi non vale il limite fondamentale (il logaritmo di $x$ non tende a $0$). Allo stesso modo $\frac{e^x}{x}$ non tende a 1.

**Ultime due righe.** Danno la stessa informazione: il logaritmo tende all'infinito **più lentamente di qualunque potenza**, anche con esponente $\alpha$ vicinissimo a $0$. Si ottengono con un cambiamento di variabile.

---

## 6. Esercizio: $\lim_{x \to 0^+} \left(1 + \frac1x\right)^{\sin x}$

- Dominio $(0, +\infty)$, $0$ è di accumulazione. Forma $\infty^0$, indeterminata (come $\sqrt[n]{n}$).
- Scrivo $e^{\sin x \cdot \log(1 + 1/x)}$: all'esponente c'è $0 \cdot \infty$.
- Faccio comparire $\frac{\sin x}{x} \to 1$: resta $x \log\!\left(1 + \frac1x\right) = x \log(x + 1) - x \log x$.
- $x \log x \to 0$ (tabella, $\alpha = p = 1$); $x \log(x + 1) \to 0 \cdot 0 = 0$, non è una forma indeterminata (in aula il prof prima si è complicato la vita, poi se n'è accorto).
- L'esponente tende a $0$, quindi il limite è $e^0 = 1$.

Il prof sottolinea che un limite si può calcolare in modi diversi (le slide usano un cambiamento di variabile): se le idee sono corrette il risultato è lo stesso.

---

## 7. Verso il teorema degli zeri

**Zeri di una funzione.** Data $f : A \to \mathbb{R}$, gli $a \in A$ con $f(a) = 0$ si chiamano **zeri** di $f$ (soluzioni o radici dell'equazione $f(x) = 0$). Esempi: $x^2 - 1$ ha zeri $\pm 1$ ($0$ non è uno zero: $f(0) = -1$); $x^2 - 2$ ha zeri $\pm\sqrt2$.

**Teorema degli zeri (enunciato, dimostrazione la prossima volta).** Se $f : [a, b] \to \mathbb{R}$ è continua e $f(a) \cdot f(b) < 0$ (segni opposti agli estremi), allora esiste $x_0$ interno al dominio con $f(x_0) = 0$.

**L'idea.** Per passare da sopra a sotto l'asse $x$ il grafico deve attraversarlo: non può "saltare". È il senso preciso di "si disegna senza staccare la penna", che vale quando il dominio è un **intervallo**. Ovvio pensando alla continuità fisica, meno ovvio partendo dalla definizione $\lim_{x \to x_0} f(x) = f(x_0)$.

---

## Esercizi proposti dal prof (da fare)

- Confrontare a due a due $n^p$, $a^n$, $n!$, $n^n$ con i criteri della radice o del rapporto; scrivere i risultati con la notazione o piccolo e ordinare le quattro successioni per velocità con cui tendono all'infinito.
- Disegnare il grafico della funzione parte intera su $\mathbb{R}$.
- (Facoltativo) Dimostrare con la parte intera che $\left(1 + \frac1x\right)^x \to e$ e $\frac{x^p}{a^x} \to 0$ per $x \to +\infty$.
- Ricavare con un opportuno cambiamento di variabile i limiti della tabella, in particolare $x^\alpha (\log x)^p \to 0$ per $x \to 0^+$.
