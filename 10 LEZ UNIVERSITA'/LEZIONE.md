# 10 LEZ UNIVERSITA' – Funzioni elementari (2): esponenziale, logaritmo, funzioni periodiche, seno e coseno

- **Docente:** prof. Lorenzo Freddi – Analisi Matematica 1, Università di Udine, a.a. 2026/27
- **Data della lezione:** 12/10/2026, videolezione delle ore 8:30 (non registrata) e videolezione delle ore 9:54 (26 min, codice v126d626d92d5x1uxgm6)
- **Studiata in chat:** 30/11/2026 (in corso)

## Argomenti trattati

La lezione va dalla potenza ad esponente reale fino a seno e coseno (**pres_04, slide 18–29**). Dalla slide 30 in poi (valori notevoli, grafici, formule) si passa alla lezione 11 del 13/10.

1. Potenza ad esponente reale (slide 18)
2. Funzione esponenziale e sue proprietà (slide 19–20)
3. Grafico e invertibilità dell'esponenziale (slide 21)
4. Logaritmo (slide 22)
5. Proprietà dei logaritmi (slide 23)
6. Esercizio: $x^{\sqrt{x}} = (\sqrt{x})^{x}$ (slide 24)
7. Grafico del logaritmo (slide 25)
8. Esercizio: $\log_2(1+x) \le \log_4(1-x)$ (slide 26)
9. Funzioni periodiche (slide 27)
10. Seno e coseno (slide 28–29)

Quasi certamente la prima ora (slide 18–25, non registrata) riguarda esponenziale e logaritmo; la seconda (registrata) tratta la disequazione con i logaritmi, le funzioni periodiche, seno e coseno.

## Materiali su Drive (solo link)

- 2026_pres_04_felem.pdf – slide del prof. Freddi (questa lezione: slide 18–29) – **link da aggiungere**: il file non è nella cartella Drive «ANALISI 1 PROF. LORENZO FREDDI»
- Libro del prof., capitolo 8 «Funzioni elementari», pp. 71–75 (esponenziale e logaritmo pp. 72–74; la disequazione della slide 26 è l'Esercizio 8.5 a p. 74) – foto nella cartella Drive «libro fredi 63 a 219», dentro «ANALISI 1 PROF. LORENZO FREDDI»

---

## 1. Potenza ad esponente reale (slide 18)

**I simboli del prof.** Usando la completezza di $\mathbb{R}$ si estende la definizione di $x^a$, per ogni $x > 0$, al caso in cui $a$ è un numero reale qualunque. Il prof dice che «lo faremo più avanti».
- Il simbolo $0^0$ continua a non essere definito.
- Si potrebbe dimostrare che valgono le solite proprietà:
$$x^a\, x^b = x^{a+b}, \qquad x^a\, y^a = (xy)^a, \qquad (x^a)^b = x^{ab}$$

**Dimostrazione.** Non c'è: il prof la rimanda. Per gli esponenti razionali queste proprietà sono dimostrate nella lezione 09 (slide 17, punto 8).

**A cosa serve.** Senza esponente reale non esisterebbe $a^x$ per ogni $x \in \mathbb{R}$, e quindi nemmeno la funzione esponenziale.

---

## 2. Funzione esponenziale (slide 19–20)

**Definizione.** Sia $a > 0$. L'esponenziale di base $a$ è
$$\exp_a x := a^x, \qquad x \in \mathbb{R}.$$
«Esponenziale» senza base indica la base $e$ (numero di Eulero o di Nepero), che verrà introdotta più avanti.

**Proprietà.** Per $x, y \in \mathbb{R}$ e $a > 0$:
$$\text{prodotto: } a^x a^y = a^{x+y}, \qquad \text{composizione: } (a^x)^y = a^{xy}, \qquad \text{reciproco: } a^{-x} = \left(\frac1a\right)^{x} = \frac{1}{a^x}.$$

**Da dove vengono.** Prodotto e composizione sono le proprietà della slide 18 con $x \to a$. Il reciproco si ottiene così:
$$a^x \cdot a^{-x} = a^{x + (-x)} = a^0 = 1 \qquad \text{(prodotto)} \quad\Rightarrow\quad a^{-x} = \frac{1}{a^x}$$
$$\left(\frac1a\right)^{x} = (a^{-1})^{x} = a^{(-1)\cdot x} = a^{-x} \qquad \text{(composizione)}$$

**Esercizio del prof (slide 20).** Dimostrare con le proprietà di potenze ed esponenziale le identità:
1. $\sqrt{2^3} = 2\sqrt{2}$
2. $\sqrt[3]{2^2} = 2/\sqrt[3]{2}$
3. $\sqrt{12} = 2\sqrt{3}$
4. $\sqrt[3]{5400} = 6\sqrt[3]{25}$
5. $\sqrt[5]{352} = 2\sqrt[5]{11}$

Da svolgere in chat.

**A cosa serve.** $\exp_a$ è il modello di tutto ciò che cresce o decresce in proporzione a sé stesso. Con base $e$ è la funzione che si ritrova in derivate, Taylor ed equazioni differenziali.

---

## 3. Grafico e invertibilità dell'esponenziale (slide 21)

**I simboli del prof.**
- se $a = 1$, $\exp_a$ è la costante $1$, quindi non è invertibile;
- se $a \neq 1$ si potrebbe dimostrare che è **strettamente monotona**: crescente se $a > 1$, decrescente se $0 < a < 1$;
- risulta **biiettiva**, e quindi invertibile, da $\mathbb{R}$ in $(0, +\infty)$.

**Conseguenza da ricordare.** Strettamente monotona ⇒ iniettiva:
$$a^u = a^v \ \Rightarrow\ u = v \qquad (a > 0,\ a \neq 1).$$
È lo stesso passaggio di «stessa potenza positiva ⇒ stessa base» della lezione 09, ma con l'esponente che cambia.

**A cosa serve.** Biiettiva da $\mathbb{R}$ in $(0,+\infty)$ vuol dire che ha un'inversa definita su $(0,+\infty)$: è il logaritmo. L'iniettività si usa per risolvere le equazioni esponenziali.

---

## 4. Logaritmo (slide 22)

**Definizione.** Sia $a > 0$, $a \neq 1$. Il logaritmo in base $a$ è l'inversa di $\exp_a : \mathbb{R} \to (0,+\infty)$:
$$\log_a := (\exp_a)^{-1} : (0, +\infty) \to \mathbb{R}.$$
$\log$ oppure $\ln$ indicano il logaritmo in base $e$ (logaritmo naturale).

**Per definizione di funzione inversa** (lezione 07: $f^{-1}(f(x)) = x$ e $f(f^{-1}(y)) = y$):
$$\log_a a^x = x \quad \forall x \in \mathbb{R}, \qquad a^{\log_a x} = x \quad \forall x > 0, \tag{1}$$
da cui
$$\log_a x = y \iff x = a^y.$$

**A cosa serve.** Fa l'operazione inversa dell'esponenziale: «tira giù» l'esponente. Il dominio è $(0,+\infty)$: nelle equazioni e disequazioni gli argomenti dei logaritmi devono essere $> 0$.

---

## 5. Proprietà dei logaritmi (slide 23)

**Enunciato del prof.** Le basi sono $> 0$ e $\neq 1$ e le variabili stanno nei domini delle funzioni in cui compaiono:
$$\log_a(xy) = \log_a x + \log_a y, \qquad \log_a \frac1y = -\log_a y, \qquad \log_a x^y = y\log_a x, \qquad \log_x y = \frac{\log_a y}{\log_a x}.$$
L'ultima è la formula del **cambiamento di base**.

**Dimostrazione.** Pongo $u := \log_a x$ e $v := \log_a y$, cioè $x = a^u$ e $y = a^v$ per la (1).

*Prodotto.*
$$xy = a^u a^v = a^{u+v} \qquad \text{(prodotto di esponenziali)}$$
$$\log_a(xy) = \log_a a^{u+v} = u + v = \log_a x + \log_a y \qquad \text{(prima delle (1))}$$

*Reciproco.*
$$\frac1y = \frac{1}{a^v} = a^{-v} \qquad \text{(reciproco)}$$
$$\log_a \frac1y = \log_a a^{-v} = -v = -\log_a y \qquad \text{(prima delle (1))}$$

*Potenza* (qui $x > 0$ e $y \in \mathbb{R}$).
$$x^y = (a^u)^y = a^{uy} \qquad \text{(composizione)}$$
$$\log_a x^y = \log_a a^{uy} = uy = y\log_a x \qquad \text{(prima delle (1))}$$

*Cambiamento di base* (qui $x > 0$, $x \neq 1$ e $y > 0$).
$$y = x^{\log_x y} \qquad \text{(seconda delle (1) in base } x\text{)}$$
$$\log_a y = \log_a x^{\log_x y} = \log_x y \cdot \log_a x \qquad \text{(proprietà della potenza appena dimostrata)}$$
Siccome $x \neq 1$, si ha $\log_a x \neq 0$ (perché $\log_a 1 = \log_a a^0 = 0$ e $\log_a$ è iniettiva), quindi posso dividere:
$$\log_x y = \frac{\log_a y}{\log_a x}.$$

**A cosa serve.** Trasforma prodotti in somme e potenze in prodotti: è così che si risolvono le equazioni con l'incognita all'esponente (slide 24). Il cambiamento di base serve a portare logaritmi con basi diverse alla stessa base (slide 26).

---

## 6. Esercizio del prof (slide 24)

Risolvere l'equazione
$$x^{\sqrt{x}} = (\sqrt{x})^{x}.$$

Da provare in chat **prima** di guardare la soluzione sulla slide, poi si confronta.

---

## 7. Grafico del logaritmo (slide 25)

**I simboli del prof.** Il grafico di $\log_a$ è il simmetrico di quello di $a^x$ rispetto alla retta $y = x$ (lezione 08: grafico dell'inversa). In quanto inversa dell'esponenziale, $\log_a$ è biiettiva e strettamente monotona: **crescente se $a > 1$, decrescente se $0 < a < 1$**.

**Perché la monotonia passa all'inversa** (caso $a > 1$). Siano $0 < x_1 < x_2$. Se fosse $\log_a x_1 \ge \log_a x_2$, siccome $\exp_a$ è crescente si avrebbe
$$x_1 = a^{\log_a x_1} \ge a^{\log_a x_2} = x_2,$$
contro l'ipotesi. Quindi $\log_a x_1 < \log_a x_2$. Il caso $0 < a < 1$ è identico, con i versi girati.

**A cosa serve.** Nelle disequazioni:
- $a > 1$: $\log_a f \le \log_a g \iff f \le g$, il verso **resta**;
- $0 < a < 1$: il verso **si gira**.

Prima va sempre intersecato con il dominio (argomenti $> 0$).

---

## 8. Esercizio del prof (slide 26)

Risolvere la disequazione
$$\log_2(1 + x) \le \log_4(1 - x).$$

È l'Esercizio 8.5 a p. 74 del libro del prof. Il prof lo svolge nella videolezione delle 9:54. Da svolgere in chat.

---

## 9. Funzioni periodiche (slide 27)

**Definizione.** Siano $T > 0$ e $A \subseteq \mathbb{R}$ tale che $x \in A \Rightarrow x + T \in A$. Una funzione $f : A \to B$ si dice **periodica di periodo $T$** se
$$f(x + T) = f(x) \qquad \forall x \in A.$$

**Osservazioni del prof**, con la dimostrazione:
- $x + 2T = (x + T) + T \in A$ e
$$f(x + 2T) = f\big((x+T) + T\big) = f(x + T) = f(x) \qquad \text{(periodicità applicata a } x + T \text{, poi a } x\text{)}$$
- allo stesso modo, un passo alla volta, $x + kT \in A$ e $f(x + kT) = f(x)$ per ogni $x \in A$ e ogni $k \in \mathbb{N}\setminus\{0\}$:
$$f(x + kT) = f\big((x + (k-1)T) + T\big) = f(x + (k-1)T) = \dots = f(x);$$
- quindi $f$ è periodica anche di periodo $kT$, per ogni $k \in \mathbb{N}\setminus\{0\}$;
- basta conoscere il grafico su un intervallo di ampiezza $T$ (per esempio $[0, T]$) per disegnarlo su tutto $A$.

**A cosa serve.** Seno e coseno si studiano su $[0, 2\pi]$ e poi si ripetono. Nelle equazioni trigonometriche le soluzioni si scrivono «$+\,2k\pi$».

---

## 10. Seno e coseno (slide 28–29)

**Costruzione del prof.** Nel piano si prende la circonferenza di centro l'origine e raggio 1:
$$C = \{(x, y) \in \mathbb{R}^2 : x^2 + y^2 = 1\}.$$
Si costruisce $\rho : \mathbb{R} \to C$ così:
- $\rho(0) = (1, 0)$;
- se $x \neq 0$, $\rho(x)$ è il punto che si raggiunge partendo da $(1, 0)$ e percorrendo su $C$ un arco di lunghezza $|x|$, in verso **antiorario se $x > 0$** e **orario se $x < 0$**.

**Periodicità.** $C$ è lunga $2\pi$, quindi $\rho(x + 2\pi) = \rho(x)$ per ogni $x \in \mathbb{R}$: $\rho$ è periodica di periodo $2\pi$.

**Definizione.** Scrivo $\rho(x) = \big(\rho_1(x), \rho_2(x)\big)$, con $\rho_1, \rho_2 : \mathbb{R} \to \mathbb{R}$:
$$\cos x := \rho_1(x) \ \text{(coseno)}, \qquad \operatorname{sen} x := \rho_2(x) \ \text{(seno)}.$$

**Identità fondamentale.**
$$\cos^2 x + \operatorname{sen}^2 x = 1 \qquad \forall x \in \mathbb{R}.$$
*Dimostrazione.* $\rho(x) = (\cos x, \operatorname{sen} x) \in C$, quindi le sue coordinate soddisfano l'equazione di $C$, cioè $x^2 + y^2 = 1$ con il punto $(\cos x, \operatorname{sen} x)$ al posto di $(x, y)$.

Seno e coseno sono periodiche di periodo $2\pi$ perché lo è $\rho$.

**A cosa serve.** È la definizione «geometrica» di seno e coseno: dall'identità fondamentale si ricava subito $|\operatorname{sen} x| \le 1$ e $|\cos x| \le 1$. Torna nella lezione 11 (valori notevoli, grafici, formule) e poi in limiti, derivate e integrali.

---

## Esercizi svolti

Ancora nessuno: la lezione è in corso (30/11/2026).

---

## Dubbi aperti

- **Da verificare sul video:** la videolezione del 12/10 alle 8:30 non è registrata. Va controllato che lì il prof abbia spiegato esponenziale e logaritmo (slide 18–25).
- **Da verificare sul video:** la slide 18 è stata fatta il 09/10 o il 12/10?
- **Da aggiungere:** il link di pres_04 su Drive.
- **Da fare in chat:** gli esercizi delle slide 20, 24 e 26.
