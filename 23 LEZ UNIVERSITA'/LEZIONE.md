# 23 LEZ UNIVERSITA' – Limiti che non esistono, unicità del limite, successioni, convergenti ⇒ limitate

- **Docente:** prof. Lorenzo Freddi – Analisi Matematica 1, Università di Udine, a.a. 2026/27
- **Data della lezione:** 30/10/2026, videolezioni ore 8:31 (1 h) e ore 9:42 (33 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Ripasso dei tre limiti per $x \to +\infty$; quando il limite non esiste
2. $\overline{\mathbb{R}} = \mathbb{R} \cup \{\pm\infty\}$
3. Teorema di unicità del limite (con dimostrazione, nella lista d'esame)
4. Successioni: definizione, termine generale, notazioni, grafici
5. Limite di una successione: successioni convergenti, divergenti, senza limite
6. Successioni limitate
7. Teorema: convergente ⇒ limitata (con dimostrazione, nella lista d'esame); il viceversa è falso

## Materiali su Drive (solo link)

- Cartella [ANALISI 1 PROF. LORENZO FREDDI](https://drive.google.com/drive/folders/1OgQIBe9c9f1YIxR2XMhxxLRMG_xvAXVC) – slide del prof. Freddi (limiti, successioni)
- Cartella [ANALISI 1](https://drive.google.com/drive/folders/1FPDiiLj8EaTNsb37LCXdhxmXUU1IMb--) – contiene la trascrizione delle videolezioni (lezione del 30/10)

---

## 1. Quando il limite non esiste

Per $f : A \to \mathbb{R}$, $A$ non limitato superiormente, abbiamo tre definizioni: limite $+\infty$ (es. $\sqrt x$, $x^2$), $-\infty$ (es. $-x^2$), $L \in \mathbb{R}$ (es. $\arctan x$).

**Può non succedere nessuna delle tre:** allora si dice che il limite **non esiste**. Esempi:

- $\sin x$ per $x \to +\infty$;
- $f(x) = 0$ se $x \in \mathbb{Z}$, $f(x) = 1$ se $x \in \mathbb{R} \setminus \mathbb{Z}$ (esercizio: disegnarla e verificarlo).

Verificarlo con la definizione è faticoso; più avanti ci saranno strumenti che lo rendono molto più semplice.

---

## 2. Unicità del limite

**I simboli del prof.** $\overline{\mathbb{R}} := \mathbb{R} \cup \{+\infty, -\infty\}$ ("R segnato"). Scrivere $L \in \overline{\mathbb{R}}$ vuol dire che $L$ può essere un reale oppure $\pm\infty$.

**Teorema (unicità del limite).** Se $f$ ha limite $L \in \overline{\mathbb{R}}$ per $x \to +\infty$, questo limite è unico.

È nella **lista dei teoremi con dimostrazione** richiesti all'esame.

**Strategia.** Per dimostrare un'unicità (come per l'inverso o l'elemento neutro) si può supporre che ce ne siano due e dimostrare che coincidono, oppure ragionare per assurdo. Le definizioni sono diverse a seconda che il limite sia finito o infinito, quindi si **distinguono i casi**.

**Caso 1: $L_1, L_2 \in \mathbb{R}$.** Per ipotesi, per ogni $\varepsilon > 0$:

$$\exists\, x_{\varepsilon,1} : |f(x) - L_1| < \varepsilon \ \ \forall x \in A,\ x > x_{\varepsilon,1}; \qquad \exists\, x_{\varepsilon,2} : |f(x) - L_2| < \varepsilon \ \ \forall x \in A,\ x > x_{\varepsilon,2}$$

(due nomi diversi: i due punti di partenza non sono necessariamente uguali). Voglio dimostrare che la distanza $|L_2 - L_1|$ è zero. **Trucco:** aggiungo e tolgo $f(x)$ e uso la disuguaglianza triangolare, con $x \in A$, $x \ge \max\{x_{\varepsilon,1}, x_{\varepsilon,2}\}$ (così valgono entrambe):

$$|L_2 - L_1| = |L_2 - f(x) + f(x) - L_1| \le |f(x) - L_2| + |f(x) - L_1| < 2\varepsilon$$

Quindi $\frac{|L_2 - L_1|}{2} < \varepsilon$ per ogni $\varepsilon > 0$. Un numero non negativo minore di ogni $\varepsilon > 0$ è zero (esercizio di una delle prime lezioni): $L_1 = L_2$.

**Caso 2: $L_1 = +\infty$, $L_2 \in \mathbb{R}$.** Qui non si può sperare di dimostrare che "$+\infty$ = un numero": si cerca una **contraddizione**.

- Dalla definizione di $L_2$ con $\varepsilon = 1$: $f(x) < L_2 + 1$ per $x > x_{1,2}$.
- Dalla definizione di $+\infty$ con $M = L_2 + 1$: $f(x) > L_2 + 1$ per $x > x_M$.
- Per $x \ge \max\{x_{1,2}, x_M\}$ valgono entrambe: $L_2 + 1 < f(x) < L_2 + 1$, assurdo.

**Caso 3: $L_1 = +\infty$, $L_2 = -\infty$:** esercizio, con la stessa idea.

---

## 3. Successioni

**Definizione.** Una **successione di numeri reali** è una funzione $a : \mathbb{N} \to \mathbb{R}$. "Successione" si riferisce al dominio $\mathbb{N}$, "di numeri reali" al codominio.

**Notazioni.** Invece di $a(n)$ si scrive $a_n$ ("a con n"): così i valori $a_0, a_1, a_2, \dots$ sono messi in successione. $a_n$ si chiama **termine generale** (è la legge della funzione). La successione si indica con $a$, $(a_n)_{n \in \mathbb{N}}$, $(a_n)_n$ o $(a_n)$.

**Grafici.** Sull'asse $x$ il dominio è fatto solo dai numeri naturali: il grafico è un insieme di **punti isolati**, in mezzo non c'è nulla.

| termine generale | grafico |
|---|---|
| $a_n = n$ | punti $(0,0), (1,1), (2,2), \dots$ sulla bisettrice (non una retta!) |
| $a_n = -n^{1/2} = -\sqrt n$ | punti sul grafico di $-\sqrt x$ in corrispondenza dei naturali |
| $a_n = \arctan n$ | punti sul grafico dell'arcotangente |
| $a_n = (-1)^n$ | salta tra $1$ (n pari) e $-1$ (n dispari); $(-1)^x$ non ha senso per $x$ reale, quindi si disegna direttamente |
| $a_n = \frac{(-1)^n}{n}$, $n \ge 1$ | $-1, \frac12, -\frac13, \frac14, \dots$: sempre più vicini all'asse $x$ |

---

## 4. Limite di una successione

$\mathbb{N}$ non è limitato superiormente, quindi le definizioni di limite per $x \to +\infty$ valgono già (con $A = \mathbb{N}$, $x$ diventa $n$, $x_M$ diventa $n_M$). Non sono definizioni nuove.

$$\lim_{n \to \infty} a_n = +\infty \iff \forall M\ \exists\, n_M : a_n > M\ \ \forall n > n_M$$

$$\lim_{n \to \infty} a_n = -\infty \iff \forall M\ \exists\, n_M : a_n < -M\ \ \forall n > n_M$$

(con $-M$ invece di $M$: equivale alla forma con "$a_n < M$" perché basta verificarla per gli $M$ negativi)

$$\lim_{n \to \infty} a_n = L \iff \forall \varepsilon > 0\ \exists\, n_\varepsilon : |a_n - L| < \varepsilon\ \ \forall n > n_\varepsilon$$

Il prof avverte: le definizioni di limite si trovano scritte in tantissimi modi equivalenti; conviene essere elastici e riconoscerle.

**Nomi.**

- **convergente**: limite finito. Es. $\frac{(-1)^n}{n} \to 0$, $\arctan n \to \frac\pi2$.
- **divergente**: limite $+\infty$ o $-\infty$. Es. $n \to +\infty$, $-\sqrt n \to -\infty$.
- **senza limite** (il limite non esiste): es. $(-1)^n$, che oscilla tra $1$ e $-1$: non converge e non diverge.

---

## 5. Successioni limitate

Una successione è **limitata** se la sua immagine $\{a_n : n \in \mathbb{N}\}$ è un insieme limitato, cioè ha un minorante $\alpha$ e un maggiorante $\beta$: $\alpha \le a_n \le \beta$ per ogni $n$. Come per le funzioni, equivale a

$$\exists\, M : |a_n| \le M \quad \forall n$$

(si può sempre prendere un minorante più piccolo e un maggiorante più grande, quindi della forma $-M$ e $M$).

**Attenzione al linguaggio.** "Limitata" **non** vuol dire "che ha limite".

---

## 6. Convergente ⇒ limitata

**Teorema.** Se $(a_n)$ è convergente, allora è limitata. (Nella lista dei teoremi d'esame.)

**Il viceversa è falso.** Per smentire un'implicazione basta un controesempio: $a_n = (-1)^n$ ha $|a_n| = 1$ per ogni $n$, quindi è limitata, ma non ha limite. Essere convergente è una proprietà **più forte** che essere limitata.

**L'idea.** I termini si avvicinano a $L$: da un certo punto in poi stanno in una striscia attorno a $L$. Prima di quel punto ce ne sono solo un numero finito, e di un insieme finito si prende il massimo.

**Dimostrazione.** Sia $a_n \to L \in \mathbb{R}$. Con $\varepsilon = 1$: esiste $n_1$ tale che $|a_n - L| < 1$ per ogni $n > n_1$. Aggiungendo e togliendo $L$:

$$|a_n| = |a_n - L + L| \le |a_n - L| + |L| < 1 + |L| \qquad \forall n > n_1$$

Restano i termini $a_0, \dots, a_{n_1}$, in numero finito. Prendo

$$M := \max\{1 + |L|,\ |a_0|,\ |a_1|,\ \dots,\ |a_{n_1}|\}$$

Allora $|a_n| \le M$ per **ogni** $n$. $\square$

(Va bene anche qualunque $M$ più grande.)

**Il metodo di studio secondo il prof.** Studiare matematica vuol dire studiare teoremi, e capire un teorema vuol dire farsi domande: per esempio, cosa succede se la successione è divergente?

**Una domanda in aula.** "Divergente ⇒ non limitata" non è la contronominale del teorema. La contronominale di "convergente ⇒ limitata" è "non limitata ⇒ non convergente". Divergente implica non convergente, ma "non convergente" nel teorema sta nella tesi, non nell'ipotesi: non si può usare così.

---

## Esercizi proposti dal prof (da fare)

- Disegnare $f(x) = 0$ su $\mathbb{Z}$, $1$ altrove, e verificare che non ha limite per $x \to +\infty$.
- Unicità del limite: trattare il caso $L_1 = +\infty$, $L_2 = -\infty$.
- Dimostrare che una successione divergente non è limitata.
- Indovinare il limite di $a_n = \frac{(-1)^{n+1}}{n}$ e verificarlo con la definizione.
