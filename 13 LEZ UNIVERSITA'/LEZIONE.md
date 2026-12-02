# 13 LEZ UNIVERSITA' – Proprietà caratteristiche di sup e inf, funzioni reali limitate

- **Docente:** prof. Lorenzo Freddi – Analisi Matematica 1, Università di Udine, a.a. 2026/27
- **Data della lezione:** 15/10/2026, videolezione ore 13:32 (48 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Ripasso: limitato superiormente, maggiorante, estremo superiore
2. Teorema di caratterizzazione dell'estremo superiore
3. La stessa proprietà con $\varepsilon$
4. Proprietà caratteristiche dell'estremo inferiore
5. $\sup$, $\inf$, $\max$, $\min$ di una funzione
6. Funzioni limitate: $f$ limitata $\iff$ $|f| \le M$

## Materiali su Drive (solo link)

- Cartella [ANALISI 1 PROF. LORENZO FREDDI](https://drive.google.com/drive/folders/1OgQIBe9c9f1YIxR2XMhxxLRMG_xvAXVC) – slide del prof. Freddi
- Cartella [ANALISI 1](https://drive.google.com/drive/folders/1FPDiiLj8EaTNsb37LCXdhxmXUU1IMb--) – contiene la trascrizione delle videolezioni (lezione del 15/10)

---

## 1. Ripasso

Per $A \subseteq \mathbb{R}$ non vuoto:

- $x$ è **maggiorante** di $A$ se $x \ge a$ per ogni $a \in A$
- $A$ è **limitato superiormente** se esiste almeno un maggiorante
- $\sup A$ è il **minimo dei maggioranti**

---

## 2. Teorema di caratterizzazione del sup

**L'idea.** "$M$ è il minimo dei maggioranti" vuol dire due cose insieme: $M$ è un maggiorante, **e** nessun numero più piccolo di $M$ lo è. Il teorema traduce questa frase in formule.

**I simboli del prof.** Sia $A$ non vuoto e limitato superiormente. Allora $\sup A = M \in \mathbb{R}$ se e solo se

1. $\forall a \in A: \ a \le M$
2. $\forall \alpha < M \ \ \exists a_\alpha \in A: \ a_\alpha > \alpha$

**Dimostrazione.**

- La (1) dice che $M$ **è un maggiorante**.
- Resta da vedere che la (2) dice "non esistono maggioranti più piccoli di $M$". Scrivo questa frase e la nego un pezzo alla volta:

$$\lnot\big(\exists \alpha < M : \alpha \text{ è maggiorante}\big)$$

$$\iff \lnot\big(\exists \alpha < M \ \ \forall a \in A : \alpha \ge a\big)$$

$$\iff \forall \alpha < M \ \ \lnot\big(\forall a \in A : \alpha \ge a\big)$$

$$\iff \forall \alpha < M \ \ \exists a \in A : \alpha < a$$

che è proprio la (2). L'elemento si chiama $a_\alpha$ solo per ricordare che **dipende da $\alpha$**. $\blacksquare$

**A cosa serve.** (1) e (2) si chiamano **proprietà caratteristiche** del sup: insieme equivalgono alla definizione, e negli esercizi si lavora con queste formule.

---

## 3. La (2) con $\varepsilon$

**L'idea.** Ogni $\alpha < M$ si scrive come $M - \varepsilon$ con $\varepsilon > 0$. Quindi la (2) equivale a

$$2') \quad \forall \varepsilon > 0 \ \ \exists a_\varepsilon \in A: \ a_\varepsilon > M - \varepsilon$$

Anche se scendo di pochissimo sotto $M$, trovo ancora qualcuno di $A$.

---

## 4. L'estremo inferiore

Tutto uguale, con i versi scambiati. Se $A$ è non vuoto e limitato inferiormente, $\inf A = m$ se e solo se

1. $\forall a \in A: \ a \ge m$ ($m$ è minorante)
2. $\forall \alpha > m \ \ \exists a_\alpha \in A: \ a_\alpha < \alpha$, cioè $\forall \varepsilon > 0 \ \ \exists a_\varepsilon \in A: \ a_\varepsilon < m + \varepsilon$

---

## 5. sup, inf, max, min di una funzione

**L'idea.** Una funzione $f : A \to \mathbb{R}$ ha un insieme di valori, l'**immagine** $f(A) = \{f(x) : x \in A\} \subseteq \mathbb{R}$. I concetti visti per gli insiemi si applicano a $f(A)$.

**I simboli del prof.**

$$\sup f := \sup f(A) = \sup_{x \in A} f(x) = \sup_A f$$

e allo stesso modo $\inf f$, $\max f$, $\min f$. Inoltre $f$ si dice **limitata superiormente / inferiormente / limitata** se lo è l'insieme $f(A)$.

---

## 6. Funzioni limitate con il valore assoluto

**Teorema** (esercizio svolto in aula). Per $f : A \to \mathbb{R}$:

$$f \text{ è limitata} \iff \exists M > 0 : \ |f(x)| \le M \quad \forall x \in A$$

**Dimostrazione.** Per definizione $f$ limitata significa che $f(A)$ ha un minorante **e** un maggiorante:

$$\begin{cases} \exists m \in \mathbb{R} : \ m \le f(x) & \forall x \in A \\ \exists L \in \mathbb{R} : \ f(x) \le L & \forall x \in A \end{cases}$$

(la parentesi graffa è una **congiunzione**: devono valere entrambe).

- **($\Leftarrow$)** $|f(x)| \le M$ vuol dire $-M \le f(x) \le M$: basta prendere $m = -M$ e $L = M$.
- **($\Rightarrow$)** Conosco $m$ e $L$ (non so di che segno sono). Scelgo $M = \max\{|m|, |L|\}$: allora $-M \le m \le f(x) \le L \le M$. (Se venisse $M = 0$ va bene un qualunque $M > 0$.) $\blacksquare$

**Con i numeri.** Se $-5 \le f(x) \le 2$, allora $M = \max\{5, 2\} = 5$ e $|f(x)| \le 5$.

**A cosa serve.** Il prof la userà spesso: "limitata" diventa una sola disuguaglianza.

---

## Esercizi proposti dal prof (da fare)

- Scrivere per intero la dimostrazione delle proprietà caratteristiche dell'estremo inferiore.
- Calcolare $\sup$ e $\inf$ dell'insieme assegnato sulle slide con le proprietà caratteristiche e dire se sono massimo e minimo (trascrizione incerta sull'insieme).
- Dimostrare l'equivalenza delle slide che riguarda il $\sup$ di un insieme e l'$\inf$ di un altro (trascrizione incerta sull'enunciato): servirà per gli integrali.
- Dimostrare che $\sup(f + g) \le \sup f + \sup g$ (in generale non c'è uguaglianza) e la disuguaglianza opposta per l'$\inf$.
