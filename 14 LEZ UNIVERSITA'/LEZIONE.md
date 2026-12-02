# 14 LEZ UNIVERSITA' – Gruppi, campi, campi ordinati completi, proprietà dei reali, principio di induzione

- **Docente:** prof. Lorenzo Freddi – Analisi Matematica 1, Università di Udine, a.a. 2026/27
- **Data della lezione:** 16/10/2026, videolezioni ore 8:30 (58 min) e ore 9:39 (37 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Operazioni binarie
2. Gruppo commutativo
3. Campo (corpo commutativo)
4. Campo ordinato
5. Completezza: perché $\mathbb{Q}$ non basta
6. $\mathbb{R}$ esteso: $+\infty$ e $-\infty$
7. Come si costruisce $\mathbb{R}$; unicità a meno di isomorfismi
8. Conseguenze degli assiomi (unicità dello zero, legge di annullamento, …)
9. Perché $\mathbb{C}$ non è un campo ordinato; proprietà di Archimede; densità
10. Principio di induzione (introduzione)

## Materiali su Drive (solo link)

- Cartella [ANALISI 1 PROF. LORENZO FREDDI](https://drive.google.com/drive/folders/1OgQIBe9c9f1YIxR2XMhxxLRMG_xvAXVC) – slide del prof. Freddi (campo reale)
- Cartella [ANALISI 1](https://drive.google.com/drive/folders/1FPDiiLj8EaTNsb37LCXdhxmXUU1IMb--) – contiene la trascrizione delle videolezioni (lezione del 16/10)

---

## 1. Operazioni binarie

**L'idea.** Un'operazione binaria prende **due** elementi di un insieme e restituisce un elemento **dello stesso** insieme.

**I simboli del prof.** È una funzione $T : A \times A \to A$. Al posto di $T(a, b)$ si scrive il simbolo in mezzo: $a + b$, $a \cdot b$. Il carattere "doppio" ($\mathbb{N}, \mathbb{Z}, \mathbb{Q}, \mathbb{R}$) ricorda che l'insieme è dotato di operazioni.

---

## 2. Gruppo commutativo

$(G, +)$ è un **gruppo commutativo** se per ogni $a, b, c \in G$:

1. **commutativa:** $a + b = b + a$
2. **associativa:** $(a + b) + c = a + (b + c)$
3. **zero:** esiste $0 \in G$ con $a + 0 = a$
4. **opposto:** per ogni $a$ esiste $-a \in G$ con $a + (-a) = 0$

**Con i numeri.** $(\mathbb{Z}, +)$ è un gruppo commutativo; $\mathbb{N}$ no (mancano gli opposti). Anche $\{0\}$ da solo lo è: è il **gruppo banale**.

---

## 3. Campo

$(K, +, \cdot)$ è un **campo** (o corpo commutativo) se $(K, +)$ è un gruppo commutativo e il prodotto è:

- **commutativo** e **associativo**
- con **unità:** esiste $1 \neq 0$ con $a \cdot 1 = a$
- con **reciproco:** per ogni $a \neq 0$ esiste $a^{-1}$ (anche $\frac1a$) con $a \cdot a^{-1} = 1$
- **distributivo:** $(a + b) \cdot c = a \cdot c + b \cdot c$

| Insieme | Campo? | Perché |
|---|:-:|---|
| $\mathbb{Z}$ | no | $2$ non ha reciproco in $\mathbb{Z}$ |
| $\mathbb{Q}$, $\mathbb{R}$ | sì | |
| $\{0\}$ | no | manca un $1 \neq 0$: per questo la richiesta $1 \neq 0$ è scritta |

**Attenzione.** Qui $a^{-1}$ è un numero, il reciproco: non c'entra con la funzione inversa.

---

## 4. Campo ordinato

È un campo con una relazione d'ordine $\le$ **compatibile** con le operazioni:

- $a \le b \ \Rightarrow\ a + c \le b + c$ per ogni $c$
- $a \le b$ e $c \ge 0 \ \Rightarrow\ a \cdot c \le b \cdot c$

Nella seconda serve $c \ge 0$: moltiplicando per un numero negativo, come $-1$, il verso si inverte.

$\mathbb{Q}$ e $\mathbb{R}$ sono entrambi campi ordinati: fin qui non si distinguono.

---

## 5. Completezza

**L'idea.** $\mathbb{Q}$ ha dei "buchi", $\mathbb{R}$ no. La completezza lo dice in modo preciso.

**I simboli del prof.** Un campo ordinato $K$ è **completo** se ogni sottoinsieme **non vuoto e limitato superiormente** ha estremo superiore **in $K$**. (È equivalente chiederlo con inferiormente e $\inf$.)

**Con i numeri.** $A = \{x \in \mathbb{Q} : x^2 \le 2\}$.

- Non è vuoto ($0, 1 \in A$) ed è limitato superiormente ($2$ è un maggiorante).
- Il sup dovrebbe essere $\sqrt2$, che **non** sta in $\mathbb{Q}$. Quindi $\mathbb{Q}$ **non è completo**.
- In $\mathbb{R}$ invece $\sup A = \sqrt2$, ed è anche il massimo. (Questo da solo **non** dimostra che $\mathbb{R}$ è completo: bisognerebbe farlo per ogni sottoinsieme.)

---

## 6. $\mathbb{R}$ esteso

$\mathbb{Z} \subseteq \mathbb{R}$ non ha maggioranti, quindi non ha sup in $\mathbb{R}$. Si conviene che

$$\sup A = +\infty \ \text{ se } A \text{ non è limitato superiormente}, \qquad \inf A = -\infty \ \text{ se } A \text{ non è limitato inferiormente}$$

$+\infty$ e $-\infty$ **non sono numeri reali**; aggiungendoli si ottiene $\overline{\mathbb{R}} = \mathbb{R} \cup \{-\infty, +\infty\}$. Così, in un campo completo, $\sup$ e $\inf$ (finiti o infiniti) esistono sempre.

---

## 7. Esiste un campo ordinato completo? Quanti?

**Esiste.** Per convincere si costruisce. Tre modi citati dal prof:

- **Dedekind:** gli elementi sono certi **sottoinsiemi di $\mathbb{Q}$**
- limiti di **successioni** di numeri razionali
- **allineamenti decimali** infiniti (si può usare anche un'altra base, per esempio $2$)

**È unico "a meno di isomorfismi".** Se $K_1$ e $K_2$ sono campi ordinati completi esiste una funzione biiettiva $f : K_1 \to K_2$ con

$$f(x + y) = f(x) + f(y), \qquad f(x \cdot y) = f(x) \cdot f(y), \qquad x \le y \Rightarrow f(x) \le f(y)$$

I due campi hanno elementi diversi ma i conti corrispondono: si dicono **isomorfi**. Quest'unico campo si chiama $\mathbb{R}$.

---

## 8. Cosa segue dagli assiomi

**Lo zero è unico** (dimostrato in aula). Suppongo che $0_1$ e $0_2$ siano entrambi elementi neutri:

$$0_2 \overset{(3)}{=} 0_2 + 0_1 \overset{(1)}{=} 0_1 + 0_2 \overset{(3)}{=} 0_1$$

Allo stesso modo sono unici l'opposto, l'unità e il reciproco. Altre conseguenze:

- $-x = (-1) \cdot x$
- sottrazione e divisione si **definiscono**: $a - b := a + (-b)$ e $\frac ab := a \cdot b^{-1}$
- semplificazione: $a + b = a + c \Rightarrow b = c$; se $a \neq 0$, $\ ab = ac \Rightarrow b = c$
- **legge di annullamento del prodotto:** $ab = 0 \iff a = 0$ oppure $b = 0$
- semplificazione nelle frazioni, prodotti notevoli
- in un campo **ordinato**: $x^2 \ge 0$, quindi $1 > 0$ e $x^2 + 1 > 0$

---

## 9. $\mathbb{C}$, Archimede, densità

- **$\mathbb{C}$ non è un campo ordinato.** In $\mathbb{C}$ c'è $i$ con $i^2 + 1 = 0$, ma in un campo ordinato $x^2 + 1 > 0$ sempre. Quindi nessun ordine in $\mathbb{C}$ può essere compatibile con le operazioni.
- **Proprietà di Archimede.** Per ogni $x \in \mathbb{R}$ esiste $n \in \mathbb{N}$ con $n > x$ (cioè $\mathbb{N}$ non è limitato superiormente).
- **Densità.** Dati due reali $a < b$, per quanto vicini, tra loro c'è sempre un numero **razionale** e anche uno **irrazionale**. Si dice che $\mathbb{Q}$ è denso in $\mathbb{R}$.

---

## 10. Principio di induzione

**L'idea.** L'implicazione è transitiva: se $P_0$ è vera e $P_0 \Rightarrow P_1$ e $P_1 \Rightarrow P_2$, allora sono vere tutte e tre. Con un numero **finito** di proposizioni lo verifico con le tabelle di verità; con **infinite** non posso, e serve un assioma.

**I simboli del prof.** Data una proposizione $P_n$ per ogni $n \in \mathbb{N}$: se

1. $P_0$ è vera
2. $P_n \Rightarrow P_{n+1}$ per ogni $n$

allora $P_n$ è vera **per ogni** $n$. Si può partire anche da un altro numero $n_0$.

Nel corso è un **assioma**, perché $\mathbb{N}$ è preso come concetto primitivo; se si definisse $\mathbb{N}$ (assiomi di Peano) diventerebbe un teorema. Le applicazioni sono nella lezione 15.

---

## Esercizi proposti dal prof (da fare)

- Dimostrare l'unicità dell'unità, dell'opposto e del reciproco.
- Dimostrare $-x = (-1)\cdot x$, le leggi di semplificazione e la legge di annullamento del prodotto dagli assiomi.
- Verificare con la tabella di verità che $P_0$, $P_0 \Rightarrow P_1$ e $P_1 \Rightarrow P_2$ insieme danno $P_2$.
