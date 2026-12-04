# 32 LEZ UNIVERSITA' – Limite inferiore e superiore di una successione, criterio della radice

- **Docente:** prof. Lorenzo Freddi – Analisi Matematica 1, Università di Udine, a.a. 2026/27
- **Data della lezione:** 12/11/2026, videolezione ore 13:31 (circa 52 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Dalle successioni senza limite alle successioni degli inf e dei sup "dalla coda"
2. Definizione di $\liminf$ e $\limsup$
3. Esempi: $(-1)^n$ e $\sin n$
4. Proprietà: esistono sempre, $\liminf \le \limsup$, scrittura come $\sup\inf$ e $\inf\sup$
5. Il limite esiste $\iff$ $\liminf = \limsup$; confronto; esercizi su somme
6. Criterio della radice
7. Limite fondamentale $\frac{n^p}{a^n} \to 0$: l'esponenziale batte ogni potenza
8. Dimostrazione del criterio della radice

## Materiali su Drive (solo link)

- Cartella [ANALISI 1 PROF. LORENZO FREDDI](https://drive.google.com/drive/folders/1OgQIBe9c9f1YIxR2XMhxxLRMG_xvAXVC) – slide del prof. Freddi (limite inferiore e superiore, criterio della radice)
- Cartella [ANALISI 1](https://drive.google.com/drive/folders/1FPDiiLj8EaTNsb37LCXdhxmXUU1IMb--) – contiene la trascrizione delle videolezioni (lezione del 12/11)

---

## 1. L'idea

Ci sono successioni limitate senza limite: $(-1)^n$, $\sin n$, $\cos n$. Da una qualunque successione **limitata** $(a_n)$ si costruiscono due nuove successioni guardando solo la "coda" da $k$ in poi:

$$b_k := \inf_{n \ge k} a_n, \qquad c_k := \sup_{n \ge k} a_n$$

Esistono e sono finiti perché $(a_n)$ è limitata.

- $b_1$ è l'inf su tutti i termini; $b_2$ è l'inf dal secondo termine in poi: un insieme **più piccolo**, quindi l'inf è **più grande**. Dunque $(b_k)$ è **crescente** (facile confondersi: togliendo elementi l'inf sale).
- Allo stesso modo $(c_k)$ è **decrescente**.

Essendo monotone (e limitate), hanno limite finito, anche quando $(a_n)$ non ce l'ha.

---

## 2. Definizione

$$\liminf_{n\to\infty} a_n := \lim_{k\to\infty} \inf_{n \ge k} a_n \qquad \text{(limite inferiore)}$$

$$\limsup_{n\to\infty} a_n := \lim_{k\to\infty} \sup_{n \ge k} a_n \qquad \text{(limite superiore)}$$

I nomi ricordano come sono fatti: limite di estremi inferiori, limite di estremi superiori. Da non confondere con estremo inferiore/superiore né con limite destro/sinistro.

---

## 3. Esempi

**$a_n = (-1)^n$.** I valori sono solo $1$ e $-1$, e da qualunque $k$ in poi compaiono entrambi. Quindi $\inf_{n\ge k} a_n = -1$ e $\sup_{n\ge k} a_n = 1$ per ogni $k$:

$$\liminf (-1)^n = -1, \qquad \limsup (-1)^n = 1$$

Sono diversi: vedremo che questo implica che il limite non esiste.

**$a_n = \sin n$.** Si può dimostrare (ma non è facile) che $\liminf \sin n = -1$ e $\limsup \sin n = 1$. La difficoltà: $\sin x = -1$ solo in $x = \frac{3\pi}{2} + 2k\pi$, mai in un numero naturale, quindi non è immediato che l'inf della coda sia proprio $-1$.

---

## 4. Proprietà

- **Esistono sempre** (a differenza del limite): sup e inf esistono, e i loro limiti pure perché sono limiti di successioni monotone.
- Per il teorema sulle successioni monotone, il limite di una crescente è il suo sup, quello di una decrescente il suo inf:

$$\liminf a_n = \sup_{k} \inf_{n \ge k} a_n, \qquad \limsup a_n = \inf_{k} \sup_{n \ge k} a_n$$

(definizione equivalente, che si trova anche nei libri).

- $\liminf a_n \le \limsup a_n$, perché $b_k \le c_k$ per ogni $k$ e la disuguaglianza passa al limite.

**Teorema.** $\lim a_n = L \iff \liminf a_n = \limsup a_n = L$. È l'analogo del teorema su limite destro e sinistro. Dimostrazione per esercizio ("assolutamente alla vostra portata").

**Confronto (esercizio).** Se $a_n \le b_n$, allora $\liminf a_n \le \liminf b_n$ e $\limsup a_n \le \limsup b_n$.

**Altri esercizi (meno importanti).**

- $\limsup a_n = -\liminf(-a_n)$: si potrebbe definire il $\limsup$ a partire dal $\liminf$.
- $\limsup (a_n + b_n) \le \limsup a_n + \limsup b_n$ e $\liminf (a_n + b_n) \ge \liminf a_n + \liminf b_n$ (come una disuguaglianza triangolare), e in generale **non** vale l'uguaglianza: trovare esempi con disuguaglianza stretta. È una differenza rispetto ai limiti usuali e ai limiti destro/sinistro.
- Se $a_n \to L$, allora $\limsup (a_n + b_n) = L + \limsup b_n$ (la difficoltà è che $b_n$ può non avere limite). Il prof dice che in questo corso probabilmente non servirà.

---

## 5. Criterio della radice

**Enunciato.** Sia $(a_n)$ una successione reale. Se

$$\limsup_{n\to\infty} \sqrt[n]{|a_n|} < 1 \quad \text{allora} \quad \lim_{n\to\infty} a_n = 0$$

Vale anche per successioni complesse (con il modulo): in Analisi 2 si userà tantissimo, soprattutto in quel caso. Non serve sapere che $\sqrt[n]{|a_n|}$ abbia limite: basta il $\limsup$.

**Se il $\limsup$ è $1$ non si può dire nulla.**

- $a_n = (-1)^n$: $\sqrt[n]{|a_n|} = 1$, ma $a_n$ non ha limite.
- $a_n = n$: $\sqrt[n]n \to 1$, ma $a_n \to +\infty$.

---

## 6. L'esponenziale batte ogni potenza

$$\lim_{n\to\infty} \frac{n^p}{a^n} = 0 \qquad (a > 1,\ p > 0)$$

(limite fondamentale, incorniciato sulle slide). Numeratore e denominatore vanno a $+\infty$ ($a^n \to +\infty$ per $a > 1$, dalla lezione 29): $\frac\infty\infty$. Cambiare la forma qui serve a poco (per esempio passando ai logaritmi si trovano sempre forme indeterminate). Si cambia invece **successione** e si guarda la radice $n$-esima:

$$\sqrt[n]{\frac{n^p}{a^n}} = \frac{\left(\sqrt[n]n\right)^p}{a} \to \frac{1^p}{a} = \frac1a < 1$$

Il limite esiste, quindi coincide con il $\limsup$; per il criterio della radice $\frac{n^p}{a^n} \to 0$.

**Lettura.** Tra i due infiniti vince il denominatore: l'esponenziale con base $a > 1$ va all'infinito **più velocemente di qualsiasi potenza** (anche con $p$ enorme). In simboli: $n^p = o(a^n)$.

(Un'idea proposta in aula, portare $\frac{1}{a^n}$ fuori dal limite, non si può fare: anche quel fattore dipende da $n$.)

---

## 7. Dimostrazione del criterio della radice

Sia $L = \limsup \sqrt[n]{|a_n|} < 1$ (è finito). Per definizione di limite della successione $c_k = \sup_{n\ge k} \sqrt[n]{|a_n|}$:

$$\forall \varepsilon > 0\ \exists k_\varepsilon : \quad L - \varepsilon < \sup_{n \ge k} \sqrt[n]{|a_n|} < L + \varepsilon \quad \forall k > k_\varepsilon$$

- Tengo solo la disuguaglianza di destra. Ogni termine della coda è $\le$ del sup; in particolare, per $n = k$: $\sqrt[k]{|a_k|} < L + \varepsilon$.
- Poiché $L < 1$, posso scegliere $\varepsilon_0 > 0$ abbastanza piccolo da avere ancora $L + \varepsilon_0 < 1$.
- Elevando alla $k$: $0 \le |a_k| < (L + \varepsilon_0)^k$ per $k > k_{\varepsilon_0}$.
- Siccome $0 < L + \varepsilon_0 < 1$, $(L + \varepsilon_0)^k \to 0$ (limite di $\alpha^n$ con $|\alpha| < 1$). Per i carabinieri $|a_k| \to 0$, quindi $a_k \to 0$ (lemma: limite zero $\iff$ valore assoluto con limite zero).

---

## Esercizi proposti dal prof (da fare)

- Dimostrare che $\lim a_n = L \iff \liminf a_n = \limsup a_n = L$.
- Dimostrare il confronto per $\liminf$ e $\limsup$.
- Dimostrare $\limsup a_n = -\liminf(-a_n)$.
- Trovare esempi in cui $\limsup(a_n + b_n) < \limsup a_n + \limsup b_n$ (e l'analogo con $\liminf$).
- Dimostrare che se $a_n \to L$ allora $\limsup(a_n + b_n) = L + \limsup b_n$.
- Trovare altri esempi con $\limsup \sqrt[n]{|a_n|} = 1$ in cui $a_n$ non tende a $0$.
