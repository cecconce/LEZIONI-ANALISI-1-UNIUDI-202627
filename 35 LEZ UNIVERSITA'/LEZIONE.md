# 35 LEZ UNIVERSITA' – Teorema di Weierstrass, funzioni coercive, continuità uniforme, teorema di Heine-Cantor

- **Docente:** prof. Lorenzo Freddi – Analisi Matematica 1, Università di Udine, a.a. 2026/27
- **Data della lezione:** 17/11/2026, videolezioni ore 8:34 (58 min) e ore 9:45 (34 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Dimostrazione del teorema di Weierstrass (con Bolzano-Weierstrass)
2. Lemma: esistenza di una successione minimizzante
3. Weierstrass è solo una condizione sufficiente
4. Esercizio: $x^2 + x\sin x + \cos x$ ha minimo su $\mathbb{R}$; funzioni coercive
5. Funzioni uniformemente continue: definizione
6. Lipschitziane $\Rightarrow$ uniformemente continue; modulo di continuità, funzioni hölderiane
7. $x^2$ è continua ma non uniformemente continua su $\mathbb{R}$
8. Teorema di Heine-Cantor

## Materiali su Drive (solo link)

- Cartella [ANALISI 1 PROF. LORENZO FREDDI](https://drive.google.com/drive/folders/1OgQIBe9c9f1YIxR2XMhxxLRMG_xvAXVC) – slide del prof. Freddi (teorema di Weierstrass, continuità uniforme)
- Cartella [ANALISI 1](https://drive.google.com/drive/folders/1FPDiiLj8EaTNsb37LCXdhxmXUU1IMb--) – contiene la trascrizione delle videolezioni (lezione del 17/11)

---

## 1. Dimostrazione del teorema di Weierstrass

**Enunciato.** $f : [a, b] \to \mathbb{R}$ continua $\Rightarrow$ $f$ ha massimo e minimo. Si dimostra il minimo (il massimo è uguale).

**Obiettivo.** Detto $m = \inf_{[a,b]} f$, trovare $\bar x \in [a, b]$ con $f(\bar x) = m$.

**I passi.**
1. Prendo una **successione minimizzante**: $x_n \in [a, b]$ con $f(x_n) \to m$ (esiste per il lemma qui sotto).
2. $(x_n)$ è limitata (sta in $[a, b]$) ma **può non convergere**: se l'inf è "raggiunto vicino" a due punti diversi, la successione può saltare dall'uno all'altro.
3. Per **Bolzano-Weierstrass** c'è una sottosuccessione $x_{n_k} \to \bar x$.
4. $\bar x \in [a, b]$: per confronto, da $a \le x_{n_k} \le b$ segue $a \le \bar x \le b$. **Qui serve l'intervallo chiuso**: su $(a, b)$ il limite potrebbe essere un estremo, fuori dal dominio.
5. $f(x_n) \to m$, quindi anche la sottosuccessione: $f(x_{n_k}) \to m$. Per la **continuità** $f(x_{n_k}) \to f(\bar x)$. Unicità del limite: $f(\bar x) = m$.

Tutte le ipotesi sono usate: limitato (Bolzano-Weierstrass), chiuso ($\bar x$ nel dominio), continuità (ultimo passo).

---

## 2. Lemma: la successione minimizzante esiste

**Enunciato.** Se $f : A \to \mathbb{R}$, $A \ne \emptyset$, esiste $(x_n)$ in $A$ con $f(x_n) \to m = \inf_A f$. ($m$ non può essere $+\infty$.)

**Caso $m = -\infty$.** Vuol dire $f$ non limitata inferiormente: non esiste $p \in \mathbb{R}$ con $p \le f(x)$ per ogni $x$. Negando: per ogni $p$ esiste $x_p$ con $f(x_p) < p$. Con $p = -n$ ottengo $x_n$ con $f(x_n) < -n \to -\infty$, quindi $f(x_n) \to -\infty$ per confronto.

**Caso $m \in \mathbb{R}$.** L'inf è il **massimo dei minoranti**, quindi $m + \frac1n$ non è un minorante: esiste $x_n$ con

$$m \le f(x_n) < m + \frac1n$$

e per i carabinieri $f(x_n) \to m$.

**Il consiglio del prof.** Questa dimostrazione usa solo definizioni (inf, minorante, negazione dei quantificatori). Se sembra difficile è perché non si ricordano le definizioni: ogni volta che si legge una parola di cui non si ricorda la definizione, andarla a rivedere ("come sul vocabolario"), anche costruendosi un proprio vocabolario delle definizioni.

---

## 3. Weierstrass è solo un'implicazione

$f$ continua su $[a, b]$ chiuso e limitato è condizione **sufficiente** per l'esistenza di massimo e minimo, non necessaria. Esempi con minimo senza le ipotesi:
- $x^2$ su $\mathbb{R}$: chiuso ma non limitato, il minimo c'è.
- $x^2$ su $(-1, 1)$: non chiuso, il minimo c'è.

Se le ipotesi non valgono, il teorema semplicemente non dice nulla.

---

## 4. Esercizio: $f(x) = x^2 + x \sin x + \cos x$ ha minimo su $\mathbb{R}$

- $f$ è continua, ma $\mathbb{R}$ non è limitato: Weierstrass non si applica direttamente.
- **Limiti all'infinito.** $x^2 + \cos x \ge x^2 - 1 \to +\infty$. Per $x \sin x$ raccolgo: $x^2 + x\sin x = x(x + \sin x)$ e $x + \sin x \ge x - 1 \to +\infty$. Quindi $f \to +\infty$ per $x \to +\infty$; allo stesso modo ($-\infty \cdot -\infty$) per $x \to -\infty$.
- **Idea grafica.** Una curva continua che parte da $+\infty$ e torna a $+\infty$ deve avere un punto più basso.
- **In formule.** $f(0) = 1$, quindi $\inf f \le 1$. Per la definizione di limite esistono $\bar x_2 < 0 < x_2$ tali che $f(x) > 2$ fuori da $[\bar x_2, x_2]$. Quindi l'inf su $\mathbb{R}$ coincide con l'inf su $[\bar x_2, x_2]$, e lì Weierstrass si applica: è un minimo.

**Generalizzazione.** Se $f : \mathbb{R} \to \mathbb{R}$ è continua e $\lim_{x \to \pm\infty} f(x) = +\infty$, allora $f$ ha minimo. Funzioni così si chiamano **coercive** (dall'inglese *coercive*, "coercitive": costringono la funzione ad avere minimo).

---

## 5. Funzioni uniformemente continue

**Ripasso.** $f$ continua in $D$ significa continua in ogni punto:

$$\forall x_0 \in D\ \forall \varepsilon > 0\ \exists \delta = \delta(\varepsilon, x_0) > 0 : \ |x - x_0| < \delta \Rightarrow |f(x) - f(x_0)| < \varepsilon$$

Il $\delta$ può dipendere **sia** da $\varepsilon$ **sia** dal punto $x_0$ (la posizione dei simboli nella scrittura non conta).

**L'idea.** In certi casi va bene lo stesso $\delta$ per tutti i punti (esempio estremo: $f$ costante, va bene qualunque $\delta$). Se il $\delta$ dipende solo da $\varepsilon$, il $\delta$ è **uniforme** rispetto al punto.

**Definizione.** $f : D \to \mathbb{R}$ è **uniformemente continua** in $D$ se

$$\forall \varepsilon > 0\ \exists \delta_\varepsilon > 0 : \ \forall x, y \in D, \ |x - y| < \delta_\varepsilon \Rightarrow |f(x) - f(y)| < \varepsilon$$

- Uniformemente continua $\Rightarrow$ continua (basta prendere $y = x_0$).
- Il viceversa **non** vale (vedi $x^2$).
- È un concetto che servirà per gli integrali (e in Analisi 2).

---

## 6. Lipschitziane, hölderiane, modulo di continuità

**Lipschitziane $\Rightarrow$ uniformemente continue.** Se $|f(x) - f(y)| \le L|x - y|$, con $|x - y| < \delta$ ottengo $|f(x) - f(y)| < L\delta$; basta $\delta = \frac{\varepsilon}{L}$, che non dipende dal punto. Esempi: $\sin x$, funzioni affini.

**L'inclusione è stretta.** $\sqrt x$ è uniformemente continua ma non lipschitziana (non lipschitziana: stessa idea usata per $x^2$).

**Modulo di continuità.** Basta che valga

$$|f(x) - f(y)| \le \omega(|x - y|) \quad \text{con} \quad \lim_{t \to 0^+} \omega(t) = 0$$

perché $f$ sia uniformemente continua. Casi particolari:
- $\omega(t) = Lt$: funzioni **lipschitziane**;
- $\omega(t) = Ht^\alpha$ con $0 < \alpha < 1$: funzioni **hölderiane**, $|f(x) - f(y)| \le H|x - y|^\alpha$ (per esempio $\alpha = \frac12$).

Il prof dice che probabilmente non lo useremo nel corso, ma è bene averlo sentito.

---

## 7. $x^2$ non è uniformemente continua su $\mathbb{R}$

**Osservazione.** Se $f$ è uniformemente continua, allora $|x_n - y_n| \to 0 \Rightarrow |f(x_n) - f(y_n)| \to 0$.

**L'idea dal grafico.** Sulla parabola sposto verso l'alto due valori $f(x)$, $f(y)$ tenendo **fissa** la loro distanza: i corrispondenti $x$, $y$ si avvicinano sempre di più (la parabola diventa sempre più ripida). Distanza nel dominio $\to 0$, distanza delle immagini costante.

**In formule.** Impongo $y^2 - x^2 = 1$: con $x_n = n$ e $y_n = \sqrt{n^2 + 1}$ ho $f(y_n) - f(x_n) = 1$ sempre, ma

$$y_n - x_n = \sqrt{n^2 + 1} - n = \frac{1}{\sqrt{n^2 + 1} + n} \to 0$$

**Criterio generale.** $f$ non è uniformemente continua $\iff$ esistono $\varepsilon > 0$ e successioni $(x_n)$, $(y_n)$ in $D$ con $|x_n - y_n| \to 0$ ma $|f(x_n) - f(y_n)| \ge \varepsilon$.

Il prof sottolinea che conta capire il disegno; il trucco dei conti è un'idea in più da aggiungere al proprio repertorio.

---

## 8. Teorema di Heine-Cantor

**Enunciato.** Se $f : [a, b] \to \mathbb{R}$ è continua su un intervallo chiuso e limitato, allora è **uniformemente continua**. (Stesse ipotesi di Weierstrass, tesi diversa.)

**Esempio.** $x^2$ su $\mathbb{R}$ non è uniformemente continua, ma ristretta a qualunque $[a, b]$ (per esempio $[-7, 13]$) lo è.

**Dimostrazione (per assurdo, veloce in aula).**
- Negando la definizione: esiste $\varepsilon > 0$ tale che per ogni $\delta$ ci sono $x_\delta, y_\delta$ con $|x_\delta - y_\delta| < \delta$ ma $|f(x_\delta) - f(y_\delta)| \ge \varepsilon$. (Per negare conviene scrivere l'implicazione come "per ogni".)
- Con $\delta = \frac1n$ ottengo $(x_n)$, $(y_n)$ sempre più vicine.
- $(x_n)$ è limitata: per Bolzano-Weierstrass $x_{n_k} \to x$, e anche $y_{n_k} \to x$.
- Per continuità $f(x_{n_k}) \to f(x)$ e $f(y_{n_k}) \to f(x)$, quindi $|f(x_{n_k}) - f(y_{n_k})| \to 0$: contraddizione con $\ge \varepsilon$.

Il teorema servirà per gli integrali. Dalla lezione successiva: calcolo differenziale (derivate).

---

## Esercizi proposti dal prof (da fare)

- Trovare un esempio di funzione non continua che ha minimo.
- Dimostrare il teorema: $f$ continua su $\mathbb{R}$ con $\lim_{x \to \pm\infty} f = +\infty$ ha minimo (funzioni coercive).
- Dimostrare che la funzione proposta sulla slide (continua su $\mathbb{R}$, con limite $+\infty$ solo per $x \to +\infty$) non ha minimo.
- Dimostrare che $\sqrt x$ non è lipschitziana ma è uniformemente continua (trovare $\delta_\varepsilon$).
- Dimostrare che se esiste un modulo di continuità $\omega$ la funzione è uniformemente continua.
- Dimostrare che uniformemente continua implica $|x_n - y_n| \to 0 \Rightarrow |f(x_n) - f(y_n)| \to 0$; (facoltativo) dimostrare il criterio con le successioni.
