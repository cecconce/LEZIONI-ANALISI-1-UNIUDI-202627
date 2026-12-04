# 31 LEZ UNIVERSITA' – Limite di $\sqrt[n]{n}$, confronto tra infiniti e o piccolo, il numero $e$ di Eulero

- **Docente:** prof. Lorenzo Freddi – Analisi Matematica 1, Università di Udine, a.a. 2026/27
- **Data della lezione:** 11/11/2026, videolezioni ore 8:31 (circa 57 min) e ore 9:40 (circa 44 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Limite fondamentale $\sqrt[n]{n} \to 1$ (con il binomio di Newton)
2. $\frac{\log n}{n} \to 0$ e la continuità del logaritmo
3. Confrontare due infiniti con il rapporto; il simbolo $o$ piccolo
4. $\sqrt[n]{n^p} \to 1$
5. $\infty^0$ e $1^\infty$ sono forme indeterminate
6. $\sqrt[n]{2^n + 3^n} \to 3$ per confronto
7. La successione $\left(1 + \frac1n\right)^n$: crescente e limitata
8. Il numero $e$ di Eulero
9. Come si valuta lo scritto: la scelta dei teoremi conta più dei calcoli

## Materiali su Drive (solo link)

- Cartella [ANALISI 1 PROF. LORENZO FREDDI](https://drive.google.com/drive/folders/1OgQIBe9c9f1YIxR2XMhxxLRMG_xvAXVC) – slide del prof. Freddi (limiti di successioni, numero $e$)
- Cartella [ANALISI 1](https://drive.google.com/drive/folders/1FPDiiLj8EaTNsb37LCXdhxmXUU1IMb--) – contiene la trascrizione delle videolezioni (lezione del 11/11)

---

## 1. $\sqrt[n]{n} \to 1$

**Primi termini.** $a_n = n^{1/n}$ (si parte da $n = 1$): $a_1 = 1$, $a_2 = \sqrt2$, $a_3 = \sqrt[3]3$. Per vedere che $\sqrt2 < \sqrt[3]3$: elevo al quadrato e poi al cubo (funzioni crescenti sui positivi, quindi disuguaglianze equivalenti): $2^3 < 3^2$, cioè $8 < 9$, vero.

**Osservazione.** $n^{1/n} > 1$ per $n > 1$ (elevando alla $n$: $n > 1$). Quindi scrivo

$$\sqrt[n]{n} = 1 + b_n, \qquad b_n > 0$$

e basta dimostrare che $b_n \to 0$.

**Il binomio.** Elevando alla $n$: $n = (1 + b_n)^n = \sum_{k=0}^n \binom nk b_n^k = 1 + n b_n + \binom n2 b_n^2 + \dots$ (tutti termini positivi).

- **Primo tentativo:** tengo solo $1 + n b_n$: $0 < b_n \le \frac{n - 1}{n} \to 1$. Non basta, servirebbe un estremo che va a $0$.
- **Secondo tentativo:** tengo il termine con $k = 2$, con $\binom n2 = \frac{n(n-1)}{2}$:

$$n \ge \frac{n(n-1)}{2}\, b_n^2 \implies 0 \le b_n^2 \le \frac{2}{n - 1} \to 0$$

Per i carabinieri $b_n^2 \to 0$, e per la continuità della radice $b_n = \sqrt{b_n^2} \to 0$. Quindi $\sqrt[n]{n} \to 1$.

**Sul metodo.** Un'idea così difficilmente viene da sola la prima volta: va vista e capita. All'esame non si chiedono idee nuove, ma idee già usate; il "bagaglio di idee" serve per il futuro.

---

## 2. $\frac{\log n}{n} \to 0$

Usando $\log x^\alpha = \alpha \log x$:

$$\frac{\log n}{n} = \frac1n \log n = \log\left(n^{1/n}\right) \to \log 1 = 0$$

perché $n^{1/n} \to 1$ e il **logaritmo è continuo** (è l'inversa dell'esponenziale, che è continua; la continuità dell'esponenziale non è stata dimostrata in aula, "si può fare ma è un po' più complicato"). Che $\log n \to +\infty$ si verifica facilmente con la definizione.

---

## 3. Confronto tra infiniti e $o$ piccolo

**L'idea.** $n$ e $\log n$ vanno entrambi a $+\infty$, ma il rapporto $\frac{\log n}{n}$ tende a $0$: $\log n$ ci va **più lentamente**. Ribaltando, $\frac{n}{\log n} \to +\infty$. Due infiniti si confrontano calcolando il **limite del rapporto**:

- se viene $0$ o $+\infty$, uno dei due è di **ordine superiore**;
- se viene un numero (es. $\frac{2n}{n} \to 2$), i due infiniti in qualche modo si equivalgono.

**I simboli del prof.**

$$a_n = o(b_n) \quad (n \to \infty) \iff \lim_{n\to\infty} \frac{a_n}{b_n} = 0$$

(si legge "$a_n$ è un $o$ piccolo di $b_n$"). Esempio: $\log n = o(n)$.

---

## 4. $\sqrt[n]{n^p}$ con $p \in \mathbb{N}$

$p = 0$: costante $1$; $p = 1$: il limite fondamentale. In generale

$$\sqrt[n]{n^p} = \left(n^{1/n}\right)^p \to 1^p = 1$$

per la continuità della potenza $x^p$.

---

## 5. Forme $\infty^0$ e $1^\infty$

Con $a = 2^{\log_2 a}$ (esponenziale e logaritmo sono inverse):

$$n^{1/n} = 2^{\frac1n \log_2 n}$$

e all'esponente c'è $0 \cdot \infty$, indeterminata. Quindi anche **$\infty^0$ è indeterminata**: ogni forma $0 \cdot \infty$ si può trasformare in una $\infty^0$ e viceversa. Conferma: $(2^n)^{1/n} = 2$ è anch'essa $\infty^0$, ma vale $2$, non $1$.

Allo stesso modo $\left(1 + \frac1n\right)^n = 2^{n \log_2(1 + 1/n)}$ dà all'esponente $\infty \cdot 0$ (perché $\log_2(1 + \frac1n) \to \log_2 1 = 0$ per continuità): anche **$1^\infty$ è indeterminata**.

---

## 6. $\sqrt[n]{2^n + 3^n}$

È $\infty^0$. Con solo $2^n$ verrebbe $2$, con solo $3^n$ verrebbe $3$. Si cerca un confronto.

- **Primo tentativo:** $2^n + 3^n \le 2 \cdot 3^n$, quindi $\sqrt[n]{2^n + 3^n} \le 2^{1/n} \cdot 3 \to 2^0 \cdot 3 = 3$ (l'esponenziale $2^x$ è continuo). Ma con $2^n + 3^n \ge 2 \cdot 2^n$ dal basso si ottiene $2$: estremi diversi, non basta.
- **Secondo tentativo:** $2^n + 3^n \ge 3^n$, quindi

$$3 = \sqrt[n]{3^n} \le \sqrt[n]{2^n + 3^n} \le 2^{1/n} \cdot 3 \to 3$$

e per i carabinieri il limite è **$3$**.

**Domanda in aula: perché la disuguaglianza si conserva con la radice?** Perché $x \mapsto x^{1/n} = \sqrt[n]x$ è crescente sui positivi (è l'inversa di $x^n$ ristretta ai positivi; il grafico si ottiene riflettendo). Il prof incoraggia a chiedersi sempre il perché di passaggi fatti velocemente.

**Generalizzazione (da fare):** con $0 \le a \le b$, $\sqrt[n]{a^n + b^n} \to b$.

---

## 7. La successione $\left(1 + \frac1n\right)^n$

È una forma $1^\infty$. Primi termini: $a_1 = 2$, $a_2 = \left(\frac32\right)^2 = \frac94 > 2$: sembra **crescente**.

**Crescente.** Con il binomio:

$$a_n = \sum_{k=0}^n \binom nk \frac{1}{n^k}, \qquad a_{n+1} = \sum_{k=0}^{n+1} \binom{n+1}k \frac{1}{(n+1)^k}$$

$a_{n+1}$ ha un addendo positivo in più; basta mostrare che ogni addendo di $a_n$ è $\le$ del corrispondente di $a_{n+1}$. Semplificando i fattoriali e distribuendo $n^k$ sui $k$ fattori del numeratore:

$$\binom nk \frac{1}{n^k} = \frac{1}{k!} \cdot \frac{n}{n} \cdot \frac{n - 1}{n} \cdots \frac{n - k + 1}{n} = \frac{1}{k!}\left(1 - \frac1n\right)\left(1 - \frac2n\right)\cdots\left(1 - \frac{k-1}{n}\right)$$

Ogni fattore $1 - \frac jn$ (con $j < k \le n$) è positivo; sostituendo $n$ con $n + 1$ al denominatore si toglie da $1$ una quantità più piccola, quindi ogni fattore **cresce**. Si ottiene esattamente l'addendo di $a_{n+1}$. (In aula il prof si è confuso con i segni e ha ricostruito il passaggio con l'aiuto degli studenti: "succede anche a me".)

**Limitata.** Ogni fattore $1 - \frac jn$ è $\le 1$, quindi

$$a_n \le \sum_{k=0}^n \frac{1}{k!} \le \sum_{k=0}^n \frac{1}{2^{k-1}} = 2\sum_{k=0}^n \left(\frac12\right)^k = 2 \cdot \frac{1 - (1/2)^{n+1}}{1 - 1/2} \le 4$$

usando $k! \ge 2^{k-1}$ (verificata per $k = 0, \dots, 3$; il passo induttivo è per esercizio) e la somma geometrica $\sum_{k=0}^n a^k = \frac{1 - a^{n+1}}{1 - a}$. Isolando il termine $k = 0$ dalla somma (trucco sulle slide) si ottiene la stima migliore $a_n < 3$.

---

## 8. Il numero $e$

Per il teorema sulle successioni monotone (va **citato** quando si usa) il limite esiste; essendo la successione crescente da $2$ e limitata, è finito:

$$e := \lim_{n\to\infty} \left(1 + \frac1n\right)^n, \qquad 2 < e \le 3$$

(con la stima fine, $e \le 3$; con quella fatta in aula, $e \le 4$). Si chiama **numero di Eulero**. Più avanti, con strumenti nuovi, si dimostrerà che è **irrazionale**: non c'è una frazione che lo rappresenti, per questo si indica con una lettera.

---

## 9. Come si valuta lo scritto

Il prof valuta la capacità di **scegliere e usare i teoremi** del corso (la "cassetta degli attrezzi": capire se serve la pinzetta o il cacciavite), non l'abilità di calcolo: il risultato numerico finale non è ciò che conta, e un errore di calcolo a volte non toglie punti. Per questo conviene **scrivere sempre quale teorema si sta usando**.

---

## Esercizi proposti dal prof (da fare)

- Calcolare $a_3$ di $\left(1 + \frac1n\right)^n$ e verificare che è maggiore di $a_2$.
- Dimostrare per induzione $k! \ge 2^{k-1}$ per ogni $k$.
- Calcolare $\lim_{n\to\infty} \sqrt[n]{a^n + b^n}$ con $0 \le a \le b$ (deve venire $b$).
- Rivedere sulle slide il trucco per ottenere $\left(1 + \frac1n\right)^n < 3$.
