# 20 LEZ UNIVERSITA' – Numerabilità di ℚ e non numerabilità di ℝ, calcolo combinatorio, inizio della topologia: punti interni e aperti

- **Docente:** prof. Lorenzo Freddi – Analisi Matematica 1, Università di Udine, a.a. 2026/27
- **Data della lezione:** 26/10/2026, videolezione ore 8:33 (1 h 45 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Ripasso: insiemi finiti, equipotenti, numerabili
2. $\mathbb{Q}$ è numerabile (tabella delle frazioni percorsa a zig-zag)
3. $(0, 1)$ e $\mathbb{R}$ non sono numerabili: l'argomento diagonale
4. Infinite cardinalità infinite (Cantor)
5. Cardinalità del prodotto cartesiano; disposizioni con ripetizione
6. Funzioni iniettive: disposizioni senza ripetizione $D_{k,n}$
7. Funzioni biiettive: permutazioni, $n!$
8. Sottoinsiemi con $k$ elementi: combinazioni $\binom{n}{k}$; $|\mathcal{P}(B)| = 2^{|B|}$
9. Che cos'è l'analisi matematica
10. Topologia di $\mathbb{R}$: $\varepsilon$-intorni, punti interni, insiemi aperti

## Materiali su Drive (solo link)

- Cartella [ANALISI 1 PROF. LORENZO FREDDI](https://drive.google.com/drive/folders/1OgQIBe9c9f1YIxR2XMhxxLRMG_xvAXVC) – slide del prof. Freddi (cardinalità, calcolo combinatorio, topologia)
- Cartella [ANALISI 1](https://drive.google.com/drive/folders/1FPDiiLj8EaTNsb37LCXdhxmXUU1IMb--) – contiene la trascrizione delle videolezioni (lezione del 26/10)

---

## 1. Ripasso e nuovi insiemi numerabili

- $A$ **finito**: vuoto oppure in biiezione con $\{1, \dots, n\}$; $n = |A|$ è unico. **Infinito**: non finito.
- $A$, $B$ **equipotenti** ($|A| = |B|$): esiste una biiezione (e allora anche la sua inversa).
- $A$ **numerabile**: $|A| = |\mathbb{N}|$; la biiezione $\varphi : \mathbb{N} \to A$ mette gli elementi in successione $a_0, a_1, a_2, \dots$

**Fatti nuovi** (stessa idea di $\mathbb{N} \times \mathbb{N}$):

- se $X$ e $Y$ sono numerabili, anche $X \times Y$ lo è;
- **$\mathbb{Q}$ è numerabile.** Si scrivono le frazioni in una tabella infinita (numeratore che cambia lungo una direzione, denominatore lungo l'altra) e la si percorre a zig-zag: $0 \mapsto 0$, $1 \mapsto 1/1$, $2 \mapsto 1/2$, $3 \mapsto 2/1$, $4 \mapsto 3/1$, poi $2/2$ si **salta** (è già $1$), $5 \mapsto 1/3$, … Si saltano tutte le frazioni non ridotte ai minimi termini. Ci sono infiniti altri percorsi possibili;
- l'unione di una famiglia (finita o numerabile) di insiemi numerabili è numerabile (esercizio).

---

## 2. $(0, 1)$ non è numerabile

**L'idea.** Viene il sospetto che ogni insieme infinito sia numerabile. Non è così: esistono cardinalità infinite **diverse**.

**Lemma.** Non esiste una biiezione $\varphi : \mathbb{N} \to (0, 1)$.

**Dimostrazione (per assurdo, argomento diagonale).** Supponiamo che esista. Ogni numero di $(0, 1)$ è una successione di cifre decimali, quindi l'elenco è:

$$\begin{aligned} \varphi(0) &= 0{,}a_0^0\, a_1^0\, a_2^0 \dots \\ \varphi(1) &= 0{,}a_0^1\, a_1^1\, a_2^1 \dots \\ &\ \ \vdots \\ \varphi(n) &= 0{,}a_0^n\, a_1^n \dots a_n^n \dots \end{aligned}$$

(l'indice in alto dice di quale numero è la cifra, non è una potenza). Costruisco $s = 0{,}b_0 b_1 b_2 \dots$ con

$$b_n = \begin{cases} 7 & \text{se } a_n^n \in \{0, 1, 2, 3, 4\} \\ 2 & \text{se } a_n^n \in \{5, 6, 7, 8, 9\} \end{cases}$$

Così $b_n \neq a_n^n$ per ogni $n$: $s$ differisce dal primo numero nella prima cifra, dal secondo nella seconda, … dall'$n$-esimo nell'$n$-esima. Quindi $s \in (0, 1)$ ma non è nell'elenco: $\varphi$ non è suriettiva. Una biiezione non suriettiva è una contraddizione. $\square$

**Conseguenze.**

- Anche $\mathbb{R}$ non è numerabile (se lo fosse, lo sarebbe anche il suo sottoinsieme $(0, 1)$).
- $|(0, 1)| = |\mathbb{R}|$ (esercizio: costruire una biiezione).
- $\mathbb{C} = \mathbb{R} \times \mathbb{R}$ ha la stessa cardinalità di $\mathbb{R}$: non è "abbastanza grande". Invece $\mathcal{P}(\mathbb{R})$ ha cardinalità più grande, e passando alle parti delle parti… si ottengono **infinite cardinalità infinite** ($\aleph_0$ per i numerabili, $\aleph_1$, …). Teoria dovuta soprattutto a Georg Cantor; per questo corso bastano la cardinalità di $\mathbb{N}$ e quella di $\mathbb{R}$.

---

## 3. Contare negli insiemi finiti

**Osservazione.** Se $\Omega_1$, $\Omega_2$ sono finiti,

$$|\Omega_1 \times \Omega_2| = |\Omega_1| \cdot |\Omega_2|$$

Si "vede" disegnando gli elementi sui due assi: con 4 elementi da una parte e 3 dall'altra la griglia ha $4 \cdot 3$ coppie. Allo stesso modo per più fattori, e in particolare

$$|\Omega^k| = |\Omega|^k$$

Gli elementi di $\Omega^k$ sono **k-uple ordinate** (coppie, terne, …) di elementi di $\Omega$, anche ripetuti: in statistica si chiamano **disposizioni con ripetizione**.

**Esempio.** Lancio una moneta 7 volte. Un risultato è una settupla come (C, T, T, C, T, C, C): un elemento di $\{T, C\}^7$. I risultati possibili sono $2^7$. (Serve, per esempio, a calcolare probabilità.)

---

## 4. Funzioni iniettive: disposizioni senza ripetizione

**Proposizione.** Se $|A| = k \le n = |B|$, le funzioni iniettive $A \to B$ sono

$$D_{k,n} = \frac{n!}{(n - k)!} = n(n-1)\cdots(n-k+1)$$

**Il ragionamento.** Posso supporre $A = \{1, \dots, k\}$.

- $f(1)$ si sceglie in $n$ modi;
- $f(2) \neq f(1)$ (iniettività): $n - 1$ modi;
- $f(3)$: $n - 2$ modi; … $f(k)$: $n - k + 1$ modi.

Totale $n(n-1)\cdots(n-k+1)$. Per vedere che è $\frac{n!}{(n-k)!}$: $n! = (n-k)! \cdot (n-k+1)\cdots n$ e si semplifica.

Una funzione iniettiva dispone $k$ elementi di $B$ in fila, $f(1), \dots, f(k)$, **senza ripetizioni**: per questo si chiamano disposizioni senza ripetizione.

**Esempio.** Commissione di 10 membri: in quanti modi scelgo presidente e segretario (persone diverse)? Una scelta è una funzione iniettiva da $\{P, S\}$ ai membri, quindi

$$\frac{10!}{8!} = 9 \cdot 10 = 90$$

Tradurre il problema in "funzioni" fa risparmiare l'elenco di tutti i casi.

---

## 5. Funzioni biiettive: permutazioni

Se $k = n$ le funzioni iniettive sono automaticamente biiettive (tra insiemi di cardinalità diversa invece non ci sono biiezioni). Il loro numero è

$$\frac{n!}{0!} = n! \qquad (0! = 1)$$

Le biiezioni tra insiemi finiti si chiamano **permutazioni**: prendendo $A = B = \{1, \dots, n\}$, una biiezione non fa che cambiare l'ordine degli elementi (ad esempio scambia 1 e 2 e lascia il resto).

**Esempio.** 5 persone in fila per una foto: $5! = 120$ ordini diversi.

---

## 6. Sottoinsiemi con $k$ elementi: combinazioni

**Proposizione.** Se $|B| = n$ e $0 \le k \le n$, i sottoinsiemi di $B$ con $k$ elementi sono $\binom{n}{k}$.

**Il ragionamento.** Scegliere $k$ elementi = una funzione iniettiva $\{1, \dots, k\} \to B$ (iniettiva, se no il sottoinsieme avrebbe meno elementi). Però $1 \mapsto a, 2 \mapsto b, 3 \mapsto c$ e $1 \mapsto c, 2 \mapsto b, 3 \mapsto a$ danno lo **stesso** sottoinsieme $\{a, b, c\}$: differiscono per una permutazione. Quindi divido per le $k!$ permutazioni:

$$\frac{n!}{(n-k)!} \cdot \frac{1}{k!} = \binom{n}{k}$$

Si chiamano **combinazioni senza ripetizione**: l'ordine non conta. Attenzione al linguaggio comune: la "combinazione" di una cassaforte è in realtà una disposizione, perché l'ordine conta.

**Tutti i sottoinsiemi.** Sommo su $k$: $\binom n0 = 1$ (il vuoto), $\binom n1 = n$ (i singoletti), …, $\binom nn = 1$ ($B$ stesso). Per il binomio di Newton con $a = b = 1$:

$$|\mathcal{P}(B)| = \sum_{k=0}^{n} \binom{n}{k} = (1 + 1)^n = 2^{|B|}$$

Per questo $\mathcal{P}(B)$ si chiama anche **insieme potenza**.

Il prof dice che queste cose serviranno soprattutto in statistica e probabilità; per lui è un'esercitazione su funzioni iniettive e biiettive.

---

## 7. Comincia l'analisi

**L'idea.** Finora aritmetica, algebra, calcolo combinatorio, nozioni generali sulle funzioni. L'analisi nasce dalla **definizione di limite**: continuità, derivate, integrali, serie sono tutti limiti; le equazioni differenziali (importanti in fisica) vengono dalle derivate. Per definire il limite serve prima la **topologia della retta reale**, cioè lo studio delle proprietà **locali** di $\mathbb{R}$: cosa succede vicino a un punto $x_0$. In Analisi 2 si estende a $\mathbb{R}^n$.

---

## 8. $\varepsilon$-intorni

**I simboli del prof.** Dati $x_0 \in \mathbb{R}$ ed $\varepsilon > 0$, l'**$\varepsilon$-intorno** di $x_0$ è l'intervallo aperto

$$(x_0 - \varepsilon,\ x_0 + \varepsilon) = \{x \in \mathbb{R} : x_0 - \varepsilon < x < x_0 + \varepsilon\}$$

$x_0$ è il **centro**, $\varepsilon$ la **semiampiezza** o **raggio**. Piccolo $\varepsilon$ = molto vicino a $x_0$. Si chiama raggio perché in $\mathbb{R}^2$ gli intorni saranno cerchi, in $\mathbb{R}^3$ palle; anche in $\mathbb{R}$ si dice "palla di centro $x_0$ e raggio $\varepsilon$".

---

## 9. Punti interni e insiemi aperti

**Definizione.** Sia $\emptyset \neq A \subseteq \mathbb{R}$. Un punto $x_0 \in A$ è **interno** ad $A$ se esiste $\varepsilon > 0$ tale che $(x_0 - \varepsilon, x_0 + \varepsilon) \subseteq A$.

**Esempi con $A = [a, b]$.**

- Un punto strettamente tra $a$ e $b$ è interno: con $\varepsilon$ piccolo l'intorno sta tutto dentro.
- $a$ **non** è interno: ogni intorno $(a - \varepsilon, a + \varepsilon)$ contiene per esempio $a - \varepsilon/2$, che non sta in $A$. Lo stesso per $b$.

**Definizione.** $A$ è **aperto** se è vuoto oppure se ogni suo punto è interno.

| insieme | aperto? |
|---|---|
| $(a, b)$ | sì: gli estremi non gli appartengono, tutti i punti sono interni |
| $[a, b]$ | no ($a$, $b$ non interni) |
| $(a, b]$ | no ($b$ appartiene ma non è interno) |
| $(0, 1) \cup (7, 13)$ | sì, anche se **non** è un intervallo (non contiene tutti i numeri tra $0$ e $13$) |

---

## Esercizi proposti dal prof (da fare)

- Dimostrare che l'unione di una famiglia numerabile di insiemi numerabili è numerabile.
- Dimostrare che $|(0, 1)| = |\mathbb{R}|$ costruendo una biiezione.
- Esercizi di calcolo combinatorio delle slide: risultati possibili di un'estrazione al lotto/superenalotto (trascrizione incerta), modi di pescare due carte da un mazzo (numero di carte: trascrizione incerta), problemi sulle classifiche.
- Dimostrare con la definizione: $\emptyset$ ed $\mathbb{R}$ sono aperti; l'unione di una qualunque famiglia di aperti è aperta; l'intersezione di una famiglia **finita** di aperti è aperta.
- Trovare un'intersezione infinita di aperti che non è aperta.
