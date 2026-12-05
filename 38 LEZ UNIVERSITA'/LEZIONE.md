# 38 LEZ UNIVERSITA' – Teorema dei punti critici, ricerca di massimi e minimi, teoremi di Rolle, Cauchy e Lagrange

- **Docente:** prof. Lorenzo Freddi – Analisi Matematica 1, Università di Udine, a.a. 2026/27
- **Data della lezione:** 20/11/2026, videolezioni ore 8:30 (1 h 3 min) e ore 9:45 (33 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Dove cercare massimi e minimi: tangente orizzontale
2. Teorema dei punti critici (di Fermat) e dimostrazione
3. I tre tipi di candidati: punti critici interni, punti di non derivabilità, punti di frontiera
4. Esercizi: $x^3 - 3x + 2$ su $[0, 2]$ e $1 - |x|$ su $[-1, 1]$
5. Teorema di Rolle: dimostrazione e significato geometrico
6. Teorema di Cauchy
7. Teorema di Lagrange (del valore medio) e interpretazione geometrica
8. Derivata nulla su un intervallo $\Rightarrow$ funzione costante

## Materiali su Drive (solo link)

- Cartella [ANALISI 1 PROF. LORENZO FREDDI](https://drive.google.com/drive/folders/1OgQIBe9c9f1YIxR2XMhxxLRMG_xvAXVC) – slide del prof. Freddi (problemi di massimo e minimo, teoremi sulle funzioni derivabili)
- Cartella [ANALISI 1](https://drive.google.com/drive/folders/1FPDiiLj8EaTNsb37LCXdhxmXUU1IMb--) – contiene la trascrizione delle videolezioni (lezione del 20/11)

---

## 1. Dove cercare massimi e minimi

Nelle applicazioni si conosce la legge della funzione, non il grafico. Un calcolatore può suddividere il dominio in tanti punti e confrontare i valori; a mano serve un'idea migliore.

**Dal disegno.** Nei massimi e minimi **interni** dove la tangente esiste, la tangente è **orizzontale**. Fanno eccezione: i punti angolosi (la tangente non esiste) e gli estremi del dominio (la tangente può esistere ma non essere orizzontale).

---

## 2. Teorema dei punti critici (o di Fermat)

**Enunciato.** Sia $f : A \to \mathbb{R}$ e $x_0$ un punto di massimo o minimo **locale**. Se $f$ è derivabile in $x_0$ e $x_0$ è **interno** al dominio, allora $f'(x_0) = 0$.

È una **condizione necessaria**: dove la derivata non si annulla non ci sono massimi né minimi (interni, con $f$ derivabile). I punti con $f'(x_0) = 0$ si chiamano **punti critici** o **stazionari**.

**Dimostrazione** (caso minimo; il massimo è analogo). Per ipotesi esiste

$$f'(x_0) = \lim_{x \to x_0} \frac{f(x) - f(x_0)}{x - x_0}$$

In un intorno di $x_0$ vale $f(x) \ge f(x_0)$: numeratore $\ge 0$.
- Da destra il denominatore è $> 0$: il limite è $\ge 0$.
- Da sinistra il denominatore è $< 0$: il limite è $\le 0$.

Il limite esiste (derivabilità), quindi i due coincidono con $f'(x_0)$: $0 \le f'(x_0) \le 0$.

---

## 3. Il procedimento: i candidati

Massimi e minimi locali vanno cercati tra:
1. i **punti critici interni** (dove $f' = 0$);
2. i punti dove $f$ **non è derivabile** (il teorema lì non dice nulla);
3. i **punti di frontiera** del dominio.

Poi si confrontano i valori di $f$ nei candidati.

---

## 4. Esercizi

**$f(x) = x^3 - 3x + 2$ su $[0, 2]$.** Il testo chiede massimo e minimo (valori, non punti) di $f$ ristretta a $[0, 2]$ (non sul dominio naturale $\mathbb{R}$).
- **Esistenza:** $f$ continua (polinomio) su un intervallo chiuso e limitato: per **Weierstrass** esistono.
- **Candidati:** $f'(x) = 3x^2 - 3 = 0 \iff x = \pm 1$; solo $1$ è nel dominio. Punti di non derivabilità: nessuno. Frontiera: $0$ e $2$.
- **Valori:** $f(1) = 0$, $f(0) = 2$, $f(2) = 8 - 6 + 2 = 4$.
- **Risultato:** minimo $0$ (nel punto $1$), massimo $4$ (nel punto $2$).

**$f(x) = 1 - |x|$ su $[-1, 1]$.**
- Continua su un chiuso e limitato: massimo e minimo esistono (Weierstrass).
- Per casi: $f(x) = 1 + x$ per $x \in [-1, 0)$, $f(x) = 1 - x$ per $x \in [0, 1]$. Quindi $f' = 1$ a sinistra di $0$, $f' = -1$ a destra; in $0$ non esiste (punto angoloso). In $0$ non si può derivare "pezzo per pezzo": a destra e a sinistra la legge è diversa.
- **Candidati:** nessun punto critico; $0$ (non derivabile); $\pm 1$ (frontiera).
- **Valori:** $f(0) = 1$, $f(\pm1) = 0$.
- **Risultato:** massimo $1$ (unico punto di massimo $0$), minimo $0$ (due punti di minimo, $1$ e $-1$).

---

## 5. Teorema di Rolle

**Enunciato.** Sia $f : [a, b] \to \mathbb{R}$
1. continua in $[a, b]$,
2. derivabile in $(a, b)$,
3. con $f(a) = f(b)$.

Allora esiste $c \in (a, b)$ con $f'(c) = 0$. È una condizione **sufficiente** per l'esistenza di un punto critico interno.

**Esempio in negativo.** $1 - |x|$ su $[-1, 1]$ è continua e $f(-1) = f(1)$, ma non ha punti critici: manca la derivabilità in $0$.

**Significato geometrico.** Per tornare allo stesso livello evitando una tangente orizzontale l'unico modo è un punto angoloso: il grafico di una funzione derivabile **non ha punti angolosi**.

**Dimostrazione (solo logica, nessun conto).** Per **Weierstrass** esistono un punto di minimo $x_0$ e uno di massimo $x_1$.
- Se $x_0$ è interno, per il teorema dei punti critici $f'(x_0) = 0$: fatto. Lo stesso se è interno $x_1$.
- Altrimenti stanno entrambi negli estremi, dove $f(a) = f(b)$: minimo $=$ massimo, quindi $f$ è **costante** e $f' = 0$ in tutto $(a, b)$.

(Il quadratino in fondo alle dimostrazioni significa "come volevasi dimostrare"; il prof racconta delle riviste di matematica e della biblioteca, con il catalogo online.)

---

## 6. Teorema di Cauchy

**Prima osservazione.** Se $g$ è continua in $[a, b]$, derivabile in $(a, b)$ e $g'(x) \ne 0$ per ogni $x \in (a, b)$, allora $g(a) \ne g(b)$: altrimenti Rolle darebbe un punto con $g' = 0$.

**La funzione ausiliaria.** Date $f$, $g$ continue in $[a, b]$ e derivabili in $(a, b)$ (senza chiedere valori uguali agli estremi), pongo

$$h(x) = \big(f(b) - f(a)\big)\, g(x) - \big(g(b) - g(a)\big)\, f(x)$$

Facendo i conti $h(a) = h(b) = f(b)g(a) - g(b)f(a)$, quindi $h$ soddisfa **tutte** le ipotesi di Rolle: esiste $c$ con $h'(c) = 0$, cioè

$$\big(f(b) - f(a)\big)\, g'(c) = \big(g(b) - g(a)\big)\, f'(c)$$

**Enunciato (teorema di Cauchy).** Se in più $g' \ne 0$ in $(a, b)$, allora $g(a) \ne g(b)$ ed esiste $c \in (a, b)$ con

$$\frac{f(b) - f(a)}{g(b) - g(a)} = \frac{f'(c)}{g'(c)} \qquad \text{(formula di Cauchy)}$$

---

## 7. Teorema di Lagrange (del valore medio)

Caso particolare (corollario) di Cauchy con $g(x) = x$ (continua, derivabile, $g' = 1 \ne 0$). Storicamente prima Lagrange, poi la generalizzazione di Cauchy.

**Enunciato.** Se $f$ è continua in $[a, b]$ e derivabile in $(a, b)$ (con $a < b$), esiste $c \in (a, b)$ con

$$\frac{f(b) - f(a)}{b - a} = f'(c), \qquad \text{cioè} \qquad f(b) - f(a) = f'(c)(b - a)$$

**Interpretazione geometrica.** A sinistra c'è la pendenza della **secante** tra gli estremi del grafico, a destra quella della **tangente** in $c$: esiste almeno una tangente **parallela alla secante**. Senza derivabilità è falso (un punto angoloso può evitarlo). Si chiama "del valore medio" perché il rapporto incrementale è una sorta di media.

Ha molte applicazioni allo studio di funzione (per esempio segno della derivata e crescenza).

---

## 8. Derivata nulla su un intervallo

**Teorema.** Se $f$ è derivabile sull'intervallo $(a, b)$ e $f'(x) = 0$ per ogni $x$, allora $f$ è costante.

**Dimostrazione.** Lagrange su ogni $[x, y] \subseteq (a, b)$: $f(y) - f(x) = f'(c)(y - x) = 0$.

**Serve che il dominio sia un intervallo.** Su $(a, b) \cup (c, d)$ una funzione che vale $c_1$ sul primo intervallo e $c_2$ sul secondo ha derivata nulla ovunque ma non è costante: è **costante a tratti** (in inglese *piecewise constant*, "a pezzi").

---

## Esercizi proposti dal prof (da fare)

- Verificare il conto $h(b) = f(b)g(a) - g(b)f(a)$ nella dimostrazione di Cauchy.
- Dimostrare che $\arctan x + \arctan\frac1x$ è costante a tratti: vale $\frac\pi2$ per $x > 0$ e $-\frac\pi2$ per $x < 0$ (trascrizione incerta: si sente solo «arcotangente di 1 su x»). Traccia: il dominio è $(-\infty, 0) \cup (0, +\infty)$, la derivata è nulla, la costante si trova calcolando in $x = 1$ e $x = -1$.
