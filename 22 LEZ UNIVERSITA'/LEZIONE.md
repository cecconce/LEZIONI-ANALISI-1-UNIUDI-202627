# 22 LEZ UNIVERSITA' – Parte interna e frontiera, limiti per x → +∞ (infinito e finito)

- **Docente:** prof. Lorenzo Freddi – Analisi Matematica 1, Università di Udine, a.a. 2026/27
- **Data della lezione:** 28/10/2026, videolezioni ore 8:31 (1 h 10 min) e ore 9:50 (29 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Parte interna di un insieme
2. Frontiera (bordo) di un insieme
3. Verso i limiti: $\sqrt x$ e $\arctan x$ per $x$ sempre più grande
4. Definizione di $\lim_{x \to +\infty} f(x) = +\infty$ e forme equivalenti
5. Verifiche: $\sqrt x \to +\infty$; la tangente non tende a $+\infty$; $\frac{x^2}{x+1} \to +\infty$
6. Definizione di $\lim_{x \to +\infty} f(x) = -\infty$
7. Definizione di $\lim_{x \to +\infty} f(x) = L$; verifica $\arctan x \to \pi/2$
8. Altre forme equivalenti della definizione

## Materiali su Drive (solo link)

- Cartella [ANALISI 1 PROF. LORENZO FREDDI](https://drive.google.com/drive/folders/1OgQIBe9c9f1YIxR2XMhxxLRMG_xvAXVC) – slide del prof. Freddi (topologia, limiti)
- Cartella [ANALISI 1](https://drive.google.com/drive/folders/1FPDiiLj8EaTNsb37LCXdhxmXUU1IMb--) – contiene la trascrizione delle videolezioni (lezione del 28/10)

---

## 1. Parte interna

**L'idea.** Come la chiusura di $(a, b]$ è $[a, b]$ (il più piccolo chiuso che lo contiene), la **parte interna** (o apertura) è $(a, b)$: il **più grande aperto contenuto** nell'insieme.

**I simboli del prof.** La parte interna di $A$ si indica con $\mathring A$ e si può definire in tre modi equivalenti:

- il massimo aperto contenuto in $A$;
- l'unione di tutti gli aperti contenuti in $A$;
- l'insieme dei punti interni di $A$.

---

## 2. Frontiera

**Definizione.** La **frontiera** (o **bordo**) di $A$ è

$$\partial A := \bar A \setminus \mathring A$$

(il simbolo $\partial$ è una "d stirata", non una delta; in Analisi 2 servirà anche per le derivate parziali).

**Esempio.** $A = (a, b]$: $\bar A \setminus \mathring A = [a, b] \setminus (a, b) = \{a, b\}$. Gli estremi sono proprio il "confine" tra l'insieme e il suo complementare.

**Domanda in aula.** Se invece si toglie $A$ dalla chiusura, $[a, b] \setminus (a, b] = \{a\}$: è un'altra cosa, non la frontiera.

Con questo si chiude la parte di topologia. Sulle slide c'è una tabella di insiemi con chiusura, parte interna e frontiera, per esercitarsi.

---

## 3. Verso la definizione di limite

**L'idea.** Guardiamo i grafici quando $x$ diventa sempre più grande.

- $\sqrt x$ e $\arctan x$ sono entrambe strettamente crescenti.
- Però $\arctan x$ resta sempre sotto il livello $\pi/2$, mentre $\sqrt x$ prima o poi lo supera: $\sqrt x > \pi/2 \iff x > (\pi/2)^2$.
- Anzi, $\sqrt x$ supera **qualunque** livello $M$: basta $x > M^2$.

Vogliamo una definizione che distingua i due comportamenti: diremo che $\sqrt x \to +\infty$, mentre $\arctan x \to \pi/2$.

---

## 4. Limite $+\infty$ per $x \to +\infty$

**Ipotesi sul dominio.** $f : A \to \mathbb{R}$ con $A$ **non limitato superiormente** ($x$ deve poter diventare grande quanto si vuole). Non serve che $A$ sia lo stesso per tutte le funzioni: $\sqrt x$ ha dominio $[0, +\infty)$, $x^2$ ha dominio $\mathbb{R}$, e per entrambe il limite è $+\infty$.

**Definizione.**

$$\lim_{x \to +\infty} f(x) = +\infty \iff \forall M \in \mathbb{R}\ \ \exists\, x_M \in \mathbb{R} : \ f(x) > M \quad \forall x \in A,\ x > x_M$$

"Fissato un qualunque livello $M$, da un certo punto $x_M$ in poi la funzione sta sopra $M$." In generale $x_M$ dipende da $M$.

**Forma con l'implicazione.** Al posto di "$\forall x \in A, x > x_M$" si può scrivere "$x \in A,\ x > x_M \Rightarrow f(x) > M$". È la stessa cosa; per negare la proposizione può essere più comoda la forma con i quantificatori, di cui conosciamo le regole di negazione.

**Forma equivalente: basta $M$ grande.** Fissato un $M_0 \in \mathbb{R}$, la definizione equivale a

$$\forall M \ge M_0\ \ \exists\, x_M : f(x) > M \quad \forall x \in A,\ x > x_M$$

- (1) ⇒ (2) è ovvio.
- (2) ⇒ (1): se $M < M_0$, uso l'$x_{M_0}$ trovato per $M_0$: da lì in poi $f(x) > M_0 > M$.

**Osservazione utile.** Se un $x_M$ va bene, va bene anche qualunque numero più grande: se $f$ supera $M$ da $x_M$ in poi, lo supera anche da più avanti.

---

## 5. Verifiche

**$\lim_{x \to +\infty} \sqrt x = +\infty$.** Dato $M$, prendo $x_M = M^2$ (per $M \ge 0$, ed è il caso che conta per la forma equivalente): se $x > M^2$ allora $\sqrt x > M$. Va bene anche $x_M = M^2 + 27$ o qualunque cosa più grande, se facesse comodo.

**La tangente non tende a $+\infty$.** Il dominio è $\bigcup_{k \in \mathbb{Z}} \left(-\frac\pi2 + k\pi,\ \frac\pi2 + k\pi\right)$: un'unione infinita di intervalli, non limitata superiormente, quindi ha senso chiedersi il limite. Ma qualunque $x_M$ si fissi, più avanti la funzione ricomincia da valori negativi grandi e scende sotto $M$: la definizione non è soddisfatta.

**$\lim_{x \to +\infty} \frac{x^2}{x + 1} = +\infty$** (senza disegnare il grafico).

- Dominio: $A = (-\infty, -1) \cup (-1, +\infty)$, non limitato superiormente.
- Devo trovare $x_M$ tale che $x \neq -1$, $x > x_M \Rightarrow \frac{x^2}{x+1} > M$.
- **Prima scelta furba:** conta solo cosa succede per $x$ grande, quindi sceglierò $x_M > -1$. Allora $x + 1 > 0$ e moltiplicando il verso non cambia: $x^2 > M(x + 1)$, cioè $x^2 - Mx - M > 0$.
- **Seconda scelta furba:** basta $M \ge 1$. Allora $\Delta = M^2 + 4M = M(M + 4) > 0$ e la parabola $x^2 - Mx - M$ è positiva fuori dalle radici, in particolare per

$$x > x_2 = \frac{M + \sqrt{M^2 + 4M}}{2}$$

- Prendo $x_M = x_2$ (che è $> 1 > -1$, come volevo): la definizione è verificata.

Grazie alle due scelte non è servito distinguere i casi $x + 1 < 0$ e $\Delta < 0$: metà dei conti risparmiati.

**Informazioni sul grafico.** $x = -1$ è escluso (retta verticale che il grafico non attraversa); $f(0) = 0$; vicino a $-1$ da destra il numeratore è circa $1$ e il denominatore è un piccolo positivo, quindi $f$ diventa grandissima; per $x > -1$ vale $f \ge 0$; per $x \to +\infty$ va a $+\infty$. $f$ non è né pari né dispari. Il grafico preciso si vedrà con lo studio di funzione; cosa succede per $x \to -\infty$ richiede una definizione che ancora non abbiamo.

---

## 6. Limite $-\infty$ per $x \to +\infty$

**Definizione.** Stessa ipotesi sul dominio, e si inverte solo la disuguaglianza:

$$\lim_{x \to +\infty} f(x) = -\infty \iff \forall M \in \mathbb{R}\ \ \exists\, x_M : \ f(x) < M \quad \forall x \in A,\ x > x_M$$

Esempio: $-x^2$.

- Vale $\lim f = -\infty \iff \lim (-f) = +\infty$ (cambiare segno riflette il grafico rispetto all'asse $x$). Si poteva anche **definire** il limite $-\infty$ così.
- Anche qui basta verificare la definizione per gli $M \le M_0$ fissato (per esempio solo per gli $M$ negativi).

---

## 7. Limite finito $L$ per $x \to +\infty$

**L'idea.** $\arctan x$ non va né a $+\infty$ né a $-\infty$: si avvicina sempre di più al livello $\pi/2$. "Vicino a $L$" vuol dire stare in un $\varepsilon$-intorno di $L$, con $\varepsilon$ piccolo quanto si vuole.

**Definizione.**

$$\lim_{x \to +\infty} f(x) = L \iff \forall \varepsilon > 0\ \ \exists\, x_\varepsilon \in \mathbb{R} : \ L - \varepsilon < f(x) < L + \varepsilon \quad \forall x \in A,\ x > x_\varepsilon$$

Per ogni $\varepsilon$-intorno di $L$, da un certo $x_\varepsilon$ in poi i valori di $f$ cadono dentro. Se $\varepsilon$ diventa più piccolo, $x_\varepsilon$ in genere si sposta più avanti.

**Verifica: $\lim_{x \to +\infty} \arctan x = \frac\pi2$.** Devo trovare $x_\varepsilon$ con

$$x > x_\varepsilon \Rightarrow \frac\pi2 - \varepsilon < \arctan x < \frac\pi2 + \varepsilon$$

- La disuguaglianza di destra è sempre vera ($\arctan x < \pi/2$).
- Per quella di sinistra applico la **tangente**, che è crescente su $(-\frac\pi2, \frac\pi2)$, quindi il verso resta: $x > \tan\!\left(\frac\pi2 - \varepsilon\right)$.
- Problema: per $\varepsilon \ge \pi$ l'argomento esce dal dominio della tangente. Ma basta verificare la definizione per $0 < \varepsilon < \pi$: un $x_\varepsilon$ che va bene per un intorno piccolo va bene anche per tutti quelli più grandi.
- Prendo $x_\varepsilon = \tan\!\left(\frac\pi2 - \varepsilon\right)$. $\square$

(Una proposta in aula era di scrivere l'arcotangente come coseno su seno: non funziona, quella è la cotangente. Il prof ringrazia comunque per averci provato: senza provare non si trova niente.)

---

## 8. Forme equivalenti della definizione di limite $L$

Tutte equivalenti a quella del §7:

- $\forall \varepsilon$ con $0 < \varepsilon < \varepsilon_0$ (fissato $\varepsilon_0 > 0$) … : basta verificarla per gli $\varepsilon$ piccoli;
- con il valore assoluto: $|f(x) - L| < \varepsilon$ (la distanza di $f(x)$ da $L$ è minore di $\varepsilon$);
- con $x_\varepsilon > 0$ (o più grande di qualunque numero comodo) invece di $x_\varepsilon \in \mathbb{R}$;
- con $\ge$ al posto di $>$ e $\le$ al posto di $<$.

Se ne possono scrivere molte altre cambiando questi dettagli.

---

## Esercizi proposti dal prof (da fare)

- Tabella delle slide: per ciascun insieme trovare chiusura, parte interna e frontiera e confrontare.
- Verificare con la definizione che $\lim_{x \to +\infty} (-x^2) = -\infty$.
- Dimostrare che $\lim f = -\infty \iff \lim(-f) = +\infty$ e l'equivalenza tra le varie forme delle definizioni.
