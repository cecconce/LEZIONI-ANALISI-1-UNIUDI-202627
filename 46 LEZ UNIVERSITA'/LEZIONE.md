# 46 LEZ UNIVERSITA' – Esercizi di integrazione per parti, problema di Cauchy, integrazione per sostituzione, area del cerchio, funzioni pari e dispari, studio di una funzione integrale

- **Docente:** prof. Lorenzo Freddi – Analisi Matematica 1, Università di Udine, a.a. 2026/27
- **Data della lezione:** 02/12/2026, videolezioni ore 8:32 (1 h 7 min) e ore 9:50 (31 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Avvisi: niente lezioni il giovedì, lezione di venerdì 18/12 annullata
2. Per parti: primitive di $\log x$, $\int_0^1 x^2 e^x\,dx$, $\int \sin^2 t\,dt$
3. Primitiva con un valore assegnato: problema di Cauchy
4. Integrazione per sostituzione (cambiamento di variabile)
5. Esempio $\int_1^2 e^{\sqrt x}\,dx$
6. L'area del cerchio
7. Integrali di funzioni pari e dispari su $[-a, a]$
8. Studio di una funzione integrale: $f(x) = \int_0^{\log(1 + 4|x|)} e^{t^2}\,dt$ (prima parte)

## Materiali su Drive (solo link)

- Cartella [ANALISI 1 PROF. LORENZO FREDDI](https://drive.google.com/drive/folders/1OgQIBe9c9f1YIxR2XMhxxLRMG_xvAXVC) – slide del prof. Freddi (integrazione per parti e per sostituzione, esercizi)
- Cartella [ANALISI 1](https://drive.google.com/drive/folders/1FPDiiLj8EaTNsb37LCXdhxmXUU1IMb--) – contiene la trascrizione delle videolezioni (lezione del 02/12)

---

## 1. Avvisi

Le lezioni del giovedì non ci sono più. A metà dicembre il prof dovrà annullare anche la lezione di venerdì 18 (manderà una comunicazione).

**Consiglio per lo scritto:** nella parte di esercizi si possono usare libri e formulari, quindi conviene arricchire la propria tabella con tutte le primitive calcolate.

---

## 2. Esercizi per parti

**Primitive di $\log x$.** Non sono in tabella. Vedo $\log x = 1 \cdot \log x$: integro $1$ ($f' = 1$, $f = x$) e derivo il logaritmo ($g = \log x$, $g' = \frac1x$):

$$\int \log x\,dx = x\log x - \int x\cdot\frac1x\,dx = x\log x - x + c$$

(il dominio $(0, +\infty)$ è un intervallo, quindi $+c$ le dà tutte; "$-c$" o "$+c$" è lo stesso). Stesso metodo per $\arctan x$.

**$\int_0^1 x^2 e^x\,dx$.** $e^x$ non cambia né derivando né integrando; $x^2$ derivando cala di grado: conviene **derivare il polinomio**. Due volte per parti:

$$\int_0^1 x^2 e^x\,dx = \big[x^2 e^x\big]_0^1 - 2\int_0^1 x e^x\,dx = e - 2\left(\big[x e^x\big]_0^1 - \int_0^1 e^x\,dx\right) = e - 2\big(e - (e - 1)\big) = e - 2$$

Con $t^3 e^t$ servono tre passaggi.

**$\int \sin^2 t\,dt$.** Vedo $\sin t \cdot \sin t$ ($f' = \sin$, $f = -\cos$):

$$\int \sin^2 t\,dt = -\cos t\sin t + \int \cos^2 t\,dt = -\cos t\sin t + \int (1 - \sin^2 t)\,dt$$

Ricompare l'integrale di partenza, ma **col segno meno**: lo porto a sinistra.

$$2\int \sin^2 t\,dt = t - \sin t\cos t + c \qquad \Rightarrow \qquad \int \sin^2 t\,dt = \frac{t - \sin t\cos t}{2} + c$$

Per $\cos^2$ la via veloce è $\cos^2 = 1 - \sin^2$.

---

## 3. Una primitiva con un valore assegnato

**Esercizio.** Trovare una primitiva di $e^x\sin x$ che valga $1$ in $0$. La funzione è continua, quindi per il teorema fondamentale $\int_0^x e^t\sin t\,dt$ è una primitiva, ma in $0$ vale $0$ ($\int_0^0 = 0$). Basta aggiungere 1:

$$F(x) = 1 + \int_0^x e^t \sin t\,dt$$

(poi si calcola l'integrale per parti). È un **problema di Cauchy**:

$$\begin{cases} y'(t) = e^t \sin t \\ y(0) = 1 \end{cases}$$

L'equazione differenziale ha infinite soluzioni; con la condizione iniziale spesso la soluzione è unica, come qui. Sarà uno dei temi principali di Analisi 2.

---

## 4. Integrazione per sostituzione

**Le due idee.** (1) Partire dalla derivata della funzione composta, come per le parti si partiva da quella del prodotto. (2) Sostituire $g(x)$ con una nuova variabile $t$; come nei limiti, il cambio di variabile deve essere **invertibile**.

**Ipotesi.** (1) $f : [a, b] \to \mathbb{R}$ continua; (2) $g : [c, d] \to [a, b]$ invertibile, derivabile con derivata continua. Sia $F$ una primitiva di $f$. Allora $\big(F(g(x))\big)' = f(g(x))\,g'(x)$. Integro tra $g^{-1}(a)$ e $g^{-1}(b)$ ($g$ continua e invertibile è strettamente monotona: se cresce sono $c$ e $d$, se decresce sono scambiati):

$$\int_{g^{-1}(a)}^{g^{-1}(b)} f(g(x))\,g'(x)\,dx = F\big(g(g^{-1}(b))\big) - F\big(g(g^{-1}(a))\big) = F(b) - F(a) = \int_a^b f(t)\,dt$$

**Formula di integrazione per sostituzione:**

$$\int_a^b f(t)\,dt = \int_{g^{-1}(a)}^{g^{-1}(b)} f(g(x))\,g'(x)\,dx$$

**Regola mnemonica** per $t = g(x)$:

- al posto di $t$ metto $g(x)$;
- al posto di $dt$ metto $g'(x)\,dx$ (da $\frac{dt}{dx} = g'(x)$);
- gli estremi $a, b$ diventano $g^{-1}(a), g^{-1}(b)$: quando $t = a$, $x = g^{-1}(a)$.

C'è una formula analoga per gli integrali indefiniti.

---

## 5. Esempio: $\int_1^2 e^{\sqrt x}\,dx$

Esiste (funzione continua su un intervallo chiuso e limitato). Pongo $t = \sqrt x$, cioè $x = t^2$ (invertibile su $[1, 2]$): $dx = 2t\,dt$. Estremi: $x = 1 \Rightarrow t = 1$, $x = 2 \Rightarrow t = \sqrt2$.

$$\int_1^2 e^{\sqrt x}\,dx = \int_1^{\sqrt2} 2t\,e^t\,dt$$

Non c'è più la composizione ma un prodotto: si finisce per parti. Esercizio: riconoscere la $g$ della formula.

---

## 6. L'area del cerchio

"L'area è $\pi r^2$": ma l'avete mai calcolata? Calcolo un quarto dell'area e moltiplico per 4. Dal cerchio $x^2 + y^2 = R^2$, la parte nel primo quadrante è $y = +\sqrt{R^2 - x^2}$ (il segno meno darebbe la metà sotto):

$$A = 4\int_0^R \sqrt{R^2 - x^2}\,dx$$

**Sostituzione** $x = R\cos t$: sotto radice $R^2(1 - \cos^2 t) = R^2\sin^2 t$, e $dx = -R\sin t\,dt$.

- **Invertibilità:** $\frac{x}{R} \in [0, 1]$; il coseno è invertibile su $[0, \pi]$ (l'arcocoseno è l'inversa del coseno *ristretto*) e i valori in $[0, 1]$ si ottengono per $t \in [0, \frac\pi2]$, dove $t = \arccos\frac{x}{R}$.
- **Estremi:** $x = 0 \Rightarrow t = \frac\pi2$; $x = R \Rightarrow t = 0$. Il segno meno di $dx$ serve a scambiarli.
- $\sqrt{R^2\sin^2 t} = |R\sin t| = R\sin t$ perché $\sin t \ge 0$ su $[0, \frac\pi2]$.

$$A = 4R^2\int_0^{\pi/2} \sin^2 t\,dt$$

**Senza primitive.** $\int_0^{\pi/2}(\sin^2 t + \cos^2 t)\,dt = \frac\pi2$, e per la simmetria tra seno e coseno i due integrali sono uguali: ciascuno vale $\frac\pi4$. Quindi $A = 4R^2\cdot\frac\pi4 = \pi R^2$.

---

## 7. Funzioni pari e dispari su $[-a, a]$

**Proposizione.** $f$ integrabile su $[-a, a]$, $a > 0$ finito:

$$f \text{ dispari} \Rightarrow \int_{-a}^{a} f = 0, \qquad f \text{ pari} \Rightarrow \int_{-a}^{a} f = 2\int_0^a f$$

**L'idea.** Per una dispari (simmetrica rispetto all'origine) l'area tra $-a$ e $0$ è quella tra $0$ e $a$ col segno cambiato.

**Dimostrazione (dispari).** $f(x) = -f(-x)$. Spezzo in $\int_{-a}^0 + \int_0^a$ e nel primo pongo $t = -x$ ($dx = -dt$, estremi $a$ e $0$):

$$\int_{-a}^{0} f(x)\,dx = -\int_{-a}^{0} f(-x)\,dx = \int_{a}^{0} f(t)\,dt = -\int_0^a f(t)\,dt$$

e la somma con $\int_0^a f$ fa $0$ (la variabile è muta: $t$ o $x$ non cambia il valore). Il caso pari si fa allo stesso modo. Molto utile anche negli studi di funzione.

---

## 8. Studio di $f(x) = \int_0^{\log(1 + 4|x|)} e^{t^2}\,dt$

È il tipo di studio di funzione che capita allo scritto. **Non conviene** cercare una primitiva di $e^{t^2}$: è più facile derivare la funzione integrale; e comunque $e^{t^2}$ una primitiva ce l'ha ($\int_0^x e^{t^2}dt$), ma **non** si può scrivere con un numero finito di somme e prodotti di funzioni elementari (servirebbero le serie).

**Attenzione:** $e^{t^2}$ vuol dire $e^{(t^2)}$, non $(e^t)^2 = e^{2t}$: l'elevamento a potenza non è associativo, come la divisione, e servono le parentesi.

- **Dominio.** $1 + 4|x| \ge 1$, quindi il logaritmo esiste per ogni $x$; $e^{t^2}$ è continua, quindi integrabile su ogni intervallo chiuso e limitato: il dominio è $\mathbb{R}$. Con la definizione attuale (funzioni limitate su intervalli limitati) un integrale che esiste è automaticamente finito.
- **Simmetria.** $|-x| = |x|$, quindi $f(-x) = f(x)$: $f$ è **pari**, basta studiarla su $[0, +\infty)$.
- $f(0) = \int_0^0 e^{t^2}dt = 0$: il punto $(0, 0)$ sta sul grafico.
- **Limite a $+\infty$.** "$\int_0^{+\infty}$" per ora non ha senso (lo avrà nella prossima lezione), ma il limite si calcola lo stesso: $e^{t^2} \ge 1$, quindi per monotonia

$$f(x) \ge \int_0^{\log(1 + 4x)} 1\,dt = \log(1 + 4x) \to +\infty$$

e quindi $f(x) \to +\infty$. (Essere crescente da sola non basterebbe: anche l'arcotangente cresce ma ha limite finito.)

Lo studio prosegue con la derivata nella lezione successiva.

---

## Esercizi proposti dal prof (da fare)

- Trovare le primitive di $\arctan x$ (come $1 \cdot \arctan x$, per parti) e metterle in tabella.
- Trovare tutte le primitive di $t^3 e^t$ (tre volte per parti).
- Trovare le primitive di $\cos^2 t$ e verificare per derivazione quella di $\sin^2 t$.
- Discutere l'esistenza dell'integrale definito dell'esercizio sulle slide e calcolarlo.
- Calcolare $\int_0^x e^t\sin t\,dt$ e scrivere esplicitamente la soluzione del problema di Cauchy.
- Finire $\int_1^{\sqrt2} 2t\,e^t\,dt$ e riconoscere la funzione $g$ usata.
- Dimostrare il caso pari della proposizione del §7.
- Esercizi proposti per casa sulle slide (tra cui un integrale con $e^{x^2}$, da fare per sostituzione).
- Calcolare la derivata di $f(x) = \int_0^{\log(1 + 4|x|)} e^{t^2}dt$ e proseguire lo studio.
