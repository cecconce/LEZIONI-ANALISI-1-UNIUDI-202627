# 37 LEZ UNIVERSITA' – Derivate successive, retta tangente, punti di massimo e minimo assoluti e locali

- **Docente:** prof. Lorenzo Freddi – Analisi Matematica 1, Università di Udine, a.a. 2026/27
- **Data della lezione:** 19/11/2026, videolezione ore 13:30 (circa 48 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Funzione derivata e derivate di ordine superiore
2. Significato geometrico: dalla retta secante alla retta tangente
3. Esercizi: tangente a $x^2$ in $(1, 1)$; $|x|$ non ha tangente in $0$
4. Perché i problemi di massimo e minimo sono importanti
5. Punto di massimo/minimo e valore massimo/minimo
6. Punti di massimo e minimo locali (relativi)

## Materiali su Drive (solo link)

- Cartella [ANALISI 1 PROF. LORENZO FREDDI](https://drive.google.com/drive/folders/1OgQIBe9c9f1YIxR2XMhxxLRMG_xvAXVC) – slide del prof. Freddi (calcolo differenziale, problemi di massimo e minimo)
- Cartella [ANALISI 1](https://drive.google.com/drive/folders/1FPDiiLj8EaTNsb37LCXdhxmXUU1IMb--) – contiene la trascrizione delle videolezioni (lezione del 19/11)

---

## 1. Derivate di ordine superiore

Se $f$ è derivabile in tutto il dominio, $x \mapsto f'(x)$ è a sua volta una **funzione** (la funzione derivata). Se è derivabile, la sua derivata è la **derivata seconda**, poi la terza e così via.

**I simboli del prof.**

$$f''(x_0), \quad \frac{d^2 f}{dx^2}(x_0), \quad D^2 f(x_0), \quad f^{(2)}(x_0); \qquad f''', \ f^{(4)}, \ \dots, \ f^{(n)}$$

La parentesi in $f^{(2)}$ serve a non confonderla con $f^2$ (il quadrato). Per la derivata $n$-esima generica si scrive per forza $f^{(n)}$: un $n$ generico non si scrive in numeri romani.

---

## 2. Significato geometrico: la retta tangente

**Retta secante.** Per i punti $(x_0, f(x_0))$ e $(x_0 + h, f(x_0 + h))$ passa la retta

$$y = \frac{f(x_0 + h) - f(x_0)}{h}\,(x - x_0) + f(x_0)$$

È davvero una retta (costante per $x$ più costante: $x_0$ e $h$ sono fissati) e passa per i due punti (si sostituisce $x = x_0$ e $x = x_0 + h$); per due punti distinti passa una sola retta.

**Retta tangente.** Facendo $h \to 0$ il secondo punto scivola sul primo e la secante tende a una retta limite; il rapporto incrementale tende a $f'(x_0)$. Se $f$ è derivabile in $x_0$, si chiama **retta tangente** al grafico in $(x_0, f(x_0))$ la retta

$$y = f'(x_0)\,(x - x_0) + f(x_0)$$

**Significato geometrico.** $f'(x_0)$ è la **pendenza** (coefficiente angolare $m$) della retta tangente. Conseguenza anticipata: dove la funzione decresce la tangente scende, quindi la derivata è negativa; dove cresce è positiva. Il legame tra monotonia e segno della derivata diventerà un teorema.

---

## 3. Esercizi

**Tangente a $f(x) = x^2$ in $(1, 1)$.** $f'(x) = 2x$, quindi $f'(1) = 2$ e $f(1) = 1$:

$$y = 2(x - 1) + 1 = 2x - 1$$

Controllo: in $x = 1$ dà $1$, e la pendenza $2$ è positiva come nel disegno.

**$|x|$ in $0$.** La formula richiederebbe $f'(0)$, che non esiste: **la tangente non esiste**. Ma perché l'asse $x$ (o un'altra retta per l'origine) non è "tangente"? Due risposte:
- per definizione la tangente è quella retta: se non si può scrivere, non esiste;
- la tangente è il limite delle secanti: le secanti da destra sono tutte la retta $y = x$, quelle da sinistra tutte $y = -x$. Limite destro e sinistro diversi, quindi il limite non esiste.

---

## 4. Problemi di massimo e minimo

Eulero: in sostanza, nulla accade nell'universo fisico che non si possa ricondurre a un criterio di massimo o di minimo. Esempi:
- configurazioni di equilibrio di un sistema meccanico: minimizzano un'energia (potenziale, elastica, …);
- la luce segue il percorso di tempo minimo (**principio di Fermat**);
- una bolla di sapone senza forze esterne è sferica: minimizza la tensione superficiale;
- la carica in un conduttore minimizza l'energia del campo elettrico (**principio di Kelvin**).

In Analisi 1 problemi per funzioni di una variabile; in Analisi 2 di più variabili (a volte infinite).

---

## 5. Punto di massimo e valore massimo

Sia $f : A \to \mathbb{R}$, $A \subseteq \mathbb{R}$. $x_0 \in A$ è un **punto di massimo** (assoluto) se

$$f(x_0) \ge f(x) \quad \text{per ogni } x \in A$$

**Non confondere** (nozione nuova: finora si diceva solo "massimo"):
- il **valore massimo** $\max_A f = \max f(A) = \max\{f(x) : x \in A\}$ sta nel **codominio**; se $x_0$ è di massimo, $\max_A f = f(x_0)$;
- il **punto di massimo** $x_0$ sta nel **dominio**.

| | quanti? |
|---|---|
| valore massimo | al più **uno** (se ce ne fossero due, il più grande sarebbe il massimo) |
| punti di massimo | anche **più di uno** (tutti con lo stesso valore) |

**Punto di minimo:** $f(x_0) \le f(x)$ per ogni $x \in A$. Equivalenze utili:

$$x_0 \text{ di minimo} \iff f(x_0) = \min_A f \iff f(x_0) = \inf_A f$$

(l'ultima è già stata usata nella dimostrazione del teorema di Weierstrass); analogamente per il massimo.

---

## 6. Massimi e minimi locali (relativi)

$x_0 \in A$ è un punto di **massimo locale** (o relativo) se esiste un intorno $U$ di $x_0$ con

$$f(x_0) \ge f(x) \quad \text{per ogni } x \in U \cap A$$

cioè è di massimo **guardando solo vicino** a $x_0$. Allo stesso modo il **minimo locale**.

- Un grafico con più "gobbe": ogni cima è un massimo locale, ma solo la più alta (o le più alte, se allo stesso livello) è di massimo assoluto.
- Assoluto $\Rightarrow$ locale, non viceversa.
- Siccome ogni intorno contiene un $\varepsilon$-intorno, la definizione equivale a: esiste $\varepsilon > 0$ con $f(x) \le f(x_0)$ per ogni $x \in A$, $|x - x_0| < \varepsilon$. Per i conti è spesso più comoda.

---

## Esercizi proposti dal prof (da fare)

- Determinare la retta tangente al grafico dell'esponenziale nel punto $(0, 1)$.
- Mostrare con un esempio (basta un disegno) che una funzione può non avere alcun punto di massimo o minimo relativo.
