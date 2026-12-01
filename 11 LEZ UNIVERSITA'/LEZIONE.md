# 11 LEZ UNIVERSITA' – Seno e coseno, arcocoseno e arcoseno, tangente e arcotangente, funzioni iperboliche

- **Docente:** prof. Lorenzo Freddi – Analisi Matematica 1, Università di Udine, a.a. 2026/27
- **Data della lezione:** 13/10/2026, videolezioni ore 8:31 (1 h 14 min) e ore 9:53 (25 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Ripasso: la funzione circolare $\rho$, coseno e seno come coordinate
2. Identità fondamentale $\cos^2 x + \sin^2 x = 1$
3. Grafici di coseno (pari) e seno (dispari), valori notevoli
4. Tangente: definizione, dominio naturale, periodo $\pi$
5. Formule di trigonometria (archi associati, duplicazione, addizione)
6. Equazione $\cos x = \alpha$ e arcocoseno; $\sin x = \alpha$ e arcoseno
7. Composizioni tra funzioni e inverse: quando $\arccos(\cos x) = x$
8. Arcotangente e cotangente
9. Funzioni iperboliche: $\cosh$, $\sinh$ e l'iperbole $x^2 - y^2 = 1$

## Materiali su Drive (solo link)

- Cartella [ANALISI 1 PROF. LORENZO FREDDI](https://drive.google.com/drive/folders/1OgQIBe9c9f1YIxR2XMhxxLRMG_xvAXVC) – slide del prof. Freddi (funzioni elementari)
- [Trascrizione delle videolezioni](https://docs.google.com/document/d/1LNFZoc-l09VbBfO_rnIkumLh3LL5q0qUzuZHZg35z1c/edit) – documento su Drive, lezione del 13/10

---

## 1. Coseno e seno dalla funzione circolare

**L'idea.** Cammino sulla circonferenza di raggio 1 partendo dal punto $(1, 0)$. Se faccio un tratto lungo $x$ (in senso antiorario se $x > 0$, orario se $x < 0$) mi fermo in un punto: le sue due coordinate sono il coseno e il seno di $x$.

**I simboli del prof.** $C = \{(x, y) \in \mathbb{R} \times \mathbb{R} : x^2 + y^2 = 1\}$ e

$$\rho : \mathbb{R} \to C, \qquad \rho(x) = (\rho_1(x), \rho_2(x)) = (\cos x, \sin x)$$

- $\rho$ ha valori nel cerchio (funzione **circolare**); $\rho_1 = \cos$ e $\rho_2 = \sin$ sono funzioni **reali** di variabile reale: dominio $\mathbb{R}$, codominio $\mathbb{R}$ (immagine $[-1, 1]$).
- $\rho(x + 2\pi) = \rho(x)$: un giro completo è lungo $2\pi$, quindi seno e coseno sono **periodiche di periodo $2\pi$**.

**Identità fondamentale.** Il punto $(\cos x, \sin x)$ sta sulla circonferenza, quindi

$$\cos^2 x + \sin^2 x = 1 \qquad \text{per ogni } x \in \mathbb{R}$$

È il teorema di Pitagora scritto con seno e coseno.

---

## 2. I grafici

| $x$ | $0$ | $\pi/6$ | $\pi/4$ | $\pi/3$ | $\pi/2$ | $\pi$ |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| $\sin x$ | $0$ | $1/2$ | $\sqrt2/2$ | $\sqrt3/2$ | $1$ | $0$ |
| $\cos x$ | $1$ | $\sqrt3/2$ | $\sqrt2/2$ | $1/2$ | $0$ | $-1$ |

- **Coseno.** Parte da $1$, scende a $0$ in $\pi/2$ e a $-1$ in $\pi$. In $\pi/4$ vale $\sqrt2/2 > 1/2$: il grafico passa **sopra** la corda tra $(0,1)$ e $(\pi/2, 0)$. Andare da $x$ a $-x$ vuol dire girare in senso opposto: la prima coordinata non cambia, quindi $\cos(-x) = \cos x$ (**pari**, grafico simmetrico rispetto all'asse $y$).
- **Seno.** Parte da $0$, sale a $1$ in $\pi/2$, torna a $0$ in $\pi$. Da $x$ a $-x$ la seconda coordinata cambia segno: $\sin(-x) = -\sin x$ (**dispari**, simmetrico rispetto all'origine).
- Il grafico del seno è quello del coseno spostato a destra di $\pi/2$.

**Perché $\sin(\pi/4) = \sqrt2/2$** (domanda in aula). In $\pi/4$ ho fatto metà del quarto di cerchio, quindi il punto sta sulla bisettrice $y = x$: seno e coseno sono uguali. Dall'identità fondamentale $2\sin^2(\pi/4) = 1$, cioè $\sin(\pi/4) = \frac{1}{\sqrt2} = \frac{\sqrt2}{2}$.

---

## 3. Tangente

$$\tan x := \frac{\sin x}{\cos x}, \qquad D = \mathbb{R} \setminus \{x : \exists k \in \mathbb{Z},\ x = \tfrac{\pi}{2} + k\pi\}$$

Si tolgono i punti dove il coseno si annulla (sul grafico: rette verticali che il grafico non tocca).

- $\tan 0 = 0$; se $x \to \pi/2$ il numeratore va verso $1$ e il denominatore verso $0$: la tangente cresce senza limite, avvicinandosi alla retta verticale.
- $\tan(-x) = -\tan x$: **dispari**.
- $\sin(x + \pi) = -\sin x$ e $\cos(x + \pi) = -\cos x$, quindi $\tan(x + \pi) = \tan x$: la tangente ha **periodo $\pi$**, più piccolo di quello di seno e coseno. Basta il grafico su $(-\pi/2, \pi/2)$.

---

## 4. Formule (da tenere nel formulario)

Dalla definizione, con triangoli simili sulla circonferenza:

$$\sin x = \cos\!\left(x - \tfrac{\pi}{2}\right), \qquad \sin\!\left(x + \tfrac{\pi}{2}\right) = \cos x, \qquad \cos(x + \pi) = -\cos x$$

**Attenzione: seno e coseno non sono lineari.** $\sin(2x) \neq 2\sin x$: se valesse $\sin(\lambda x) = \lambda \sin x$ il grafico sarebbe una retta. Le formule giuste:

$$\sin 2x = 2 \sin x \cos x, \qquad \cos 2x = \cos^2 x - \sin^2 x, \qquad \sin(x + y) = \sin x \cos y + \cos x \sin y$$

Poi bisezione, sottrazione, Werner e prostaferesi: sono su tutti i formulari. Il prof consiglia di farsi **un proprio formulario** da portare allo scritto (libri e formulari sono ammessi).

---

## 5. Risolvere $\cos x = \alpha$: l'arcocoseno

**Il problema.** Seno e coseno non sono iniettivi, quindi non sono invertibili su $\mathbb{R}$. Si fa come con $x^2$ e la radice: **restringo** a un intervallo dove la funzione è invertibile.

**Il ragionamento per casi** ($S$ = insieme delle soluzioni):

| $\alpha$ | soluzioni |
|---|---|
| $\alpha > 1$ o $\alpha < -1$ | $S = \emptyset$ |
| $\alpha = 1$ | $x = 2k\pi$, $k \in \mathbb{Z}$ |
| $\alpha = 0$ | $x = \frac{\pi}{2} + k\pi$, $k \in \mathbb{Z}$ |
| $\alpha = -1$ | $x = \pi + 2k\pi$ (multipli dispari di $\pi$) |
| $-1 \le \alpha \le 1$ (formula generale) | $x = \pm \arccos \alpha + 2k\pi$, $k \in \mathbb{Z}$ |

Basta trovare **una** soluzione $x_0 \in [0, \pi]$: l'altra è $-x_0$ (coseno pari), tutte le altre si ottengono aggiungendo multipli di $2\pi$.

**I simboli del prof.** Su $[0, \pi]$ il coseno è strettamente decrescente (quindi iniettivo) e assume tutti i valori di $[-1, 1]$ (suriettivo):

$$\cos|_{[0,\pi]} : [0, \pi] \to [-1, 1] \ \text{è biiettiva}, \qquad \arccos := \left(\cos|_{[0,\pi]}\right)^{-1} : [-1, 1] \to [0, \pi]$$

$\cos$ e $\cos|_{[0,\pi]}$ hanno la **stessa legge** ma **dominio diverso**: sono funzioni diverse.

**Seno.** Allo stesso modo si restringe a $[-\pi/2, \pi/2]$ e si ottiene $\arcsin : [-1, 1] \to [-\pi/2, \pi/2]$. Le soluzioni di $\sin x = \alpha$ sono $x_1 = \arcsin \alpha$ e $x_2 = \pi - x_1$ (per simmetria), più multipli di $2\pi$.

---

## 6. Funzione e inversa: attenzione ai domini

- $\cos(\arccos x) = x$ per ogni $x \in [-1, 1]$ (fuori, $\arccos x$ non ha senso).
- $\arccos(\cos x) = x$ **se e solo se** $x \in [0, \pi]$. L'arcocoseno è l'inversa del coseno *ristretto*, non del coseno; e i suoi valori stanno sempre in $[0, \pi]$, quindi non può dare un $x$ fuori da lì.
- Allo stesso modo $\arcsin(\sin x) = x$ se e solo se $x \in [-\pi/2, \pi/2]$.
- Altre relazioni (dalla identità fondamentale): $\arccos x + \arcsin x = \frac{\pi}{2}$ e $\cos(\arcsin x) = \sin(\arccos x) = \sqrt{1 - x^2}$ per $x \in [-1, 1]$. Il prof dice che quest'ultima servirà presto.

---

## 7. Arcotangente e cotangente

- La tangente ristretta a $(-\pi/2, \pi/2)$ è invertibile: $\arctan : \mathbb{R} \to (-\pi/2, \pi/2)$. Il grafico si ottiene riflettendo quello della tangente rispetto alla bisettrice. Il prof dice che la useremo spesso.
- $\cot x := \frac{\cos x}{\sin x}$, usata molto meno; vale $\cot x = \tan\!\left(\frac{\pi}{2} - x\right)$.

---

## 8. Funzioni iperboliche

**L'idea.** Seno e coseno vengono dal cerchio. Si può fare qualcosa di simile con altre curve; con l'**iperbole** si ottengono le funzioni iperboliche.

**I simboli del prof** ($e > 1$ è il numero di Nepero):

$$\cosh x := \frac{e^x + e^{-x}}{2}, \qquad \sinh x := \frac{e^x - e^{-x}}{2}, \qquad \tanh x := \frac{\sinh x}{\cosh x}$$

**La relazione fondamentale ha un meno:**

$$\cosh^2 x - \sinh^2 x = \tfrac14\big[(e^{2x} + 2 + e^{-2x}) - (e^{2x} - 2 + e^{-2x})\big] = \tfrac14 \cdot 4 = 1$$

(in aula il prof ha prima scritto i termini al contrario e si è corretto facendo il conto). Significa che il punto $(\cosh x, \sinh x)$ sta sull'**iperbole equilatera** $x^2 - y^2 = 1$, non sul cerchio: per questo si chiamano *iperboliche*, mentre seno e coseno sono *circolari*.

---

## Esercizi proposti dal prof (da fare)

- Dimostrare con la geometria che $\sin(\pi/6) = 1/2$ e $\sin(\pi/3) = \sqrt3/2$ (e i coseni scambiati).
- Scrivere il dominio della tangente come unione di intervalli.
- Dimostrare $\sin 2x = 2\sin x\cos x$ e la relazione $\sin(x + \pi/2) = \cos x$.
- Disegnare i grafici di arcoseno e arcocoseno riflettendo quelli di seno e coseno ristretti.
- Risolvere $\sin x = \alpha$ al variare di $\alpha$.
- Dimostrare $\arccos x + \arcsin x = \pi/2$ e $\cos(\arcsin x) = \sqrt{1 - x^2}$.
- Cotangente: dominio, grafico, inversa.
- Disegnare i grafici di $\cosh$, $\sinh$, $\tanh$ e trovarne il dominio.
