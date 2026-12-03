# 19 LEZ UNIVERSITA' – Disuguaglianze, problema isoperimetrico per i rettangoli, medie, cardinalità e insiemi numerabili

- **Docente:** prof. Lorenzo Freddi – Analisi Matematica 1, Università di Udine, a.a. 2026/27
- **Data della lezione:** 23/10/2026, videolezioni ore 8:33 (54 min) e ore 9:38 (40 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Uguaglianza/equazione, disuguaglianza/disequazione
2. $(a - b)^2 \ge 0$ e $2ab \le a^2 + b^2$, con il caso di uguaglianza
3. Tra i rettangoli di perimetro fissato, quello di area massima (e il problema duale)
4. Media aritmetica, geometrica, armonica: da dove vengono i nomi
5. La media armonica e le note musicali
6. Disuguaglianze tra le medie e come dimostrarle
7. Cardinalità: insiemi finiti, equipotenza
8. Insiemi numerabili: $\mathbb{N}$, i numeri pari, $\mathbb{N} \times \mathbb{N}$; successioni

## Materiali su Drive (solo link)

- Cartella [ANALISI 1 PROF. LORENZO FREDDI](https://drive.google.com/drive/folders/1OgQIBe9c9f1YIxR2XMhxxLRMG_xvAXVC) – slide del prof. Freddi (disuguaglianze, cardinalità)
- Cartella [ANALISI 1](https://drive.google.com/drive/folders/1FPDiiLj8EaTNsb37LCXdhxmXUU1IMb--) – contiene la trascrizione delle videolezioni (lezione del 23/10)

---

## 1. Disuguaglianza non è disequazione

- Un'**uguaglianza** (o **disuguaglianza**) è una **proposizione**: è vera o falsa.
- Un'**equazione** (o **disequazione**) è un **problema**: ci sono $x$ per cui è vera e $x$ per cui è falsa, e bisogna trovare i primi.

Oggi si parla di disuguaglianze.

---

## 2. Una disuguaglianza semplice e utile

$$(a - b)^2 \ge 0 \quad \forall a, b \in \mathbb{R}, \qquad \text{con uguaglianza} \iff a = b$$

- Se $a = b$ viene $0 \ge 0$: vale l'uguaglianza.
- Se vale l'uguaglianza, il prodotto $(a - b)(a - b)$ è nullo, quindi $a - b = 0$.

Sviluppando il quadrato si ottiene la forma equivalente

$$2ab \le a^2 + b^2 \quad \forall a, b \in \mathbb{R}, \qquad \text{uguaglianza} \iff a = b$$

---

## 3. Il rettangolo di area massima

**Il problema.** Fissato il perimetro $P$ (uno spago di lunghezza data), con rettangoli diversi si racchiudono aree diverse. Quale ha l'area massima? Con lati $a, b > 0$: $P = 2(a + b)$, area $A = ab$.

**Un po' di storia.** Il prof racconta il problema di Didone (dall'*Eneide*): con una pelle di bue tagliata a strisce sottilissime recintare la terra più grande possibile, con uno sbocco sul mare. Senza il vincolo del rettangolo la soluzione è un semicerchio (un cerchio intero se non c'è il mare), ma è molto più difficile da dimostrare.

**L'idea.** Perimetro e area non compaiono nella stessa formula; ma nel **quadrato del perimetro** compare l'area.

**Con i numeri.**

$$P^2 = 4(a + b)^2 = 4(a^2 + b^2) + 8ab \ \ge\ 4 \cdot 2ab + 8ab = 16A$$

L'unico passaggio con "$\ge$" usa $a^2 + b^2 \ge 2ab$, che è un'uguaglianza solo se $a = b$. Quindi

$$A \le \frac{P^2}{16}, \qquad A = \frac{P^2}{16} \iff a = b$$

Ogni rettangolo di perimetro $P$ ha area al massimo $P^2/16$, e la raggiunge solo il **quadrato**.

**Problema duale.** Fissata l'area, quale rettangolo ha perimetro minimo? La stessa disuguaglianza $P^2 \ge 16A$ dice che il perimetro è minimo (uguale a $4\sqrt A$) solo per il quadrato.

---

## 4. Tre medie e i loro nomi

Per $a, b > 0$:

| media | formula | problema che risolve |
|---|---|---|
| aritmetica | $\dfrac{a + b}{2}$ | trovare il punto $x$ della retta equidistante da $a$ e $b$: $x - a = b - x$ |
| geometrica | $\sqrt{ab}$ | trovare il lato $x > 0$ del quadrato con la stessa area del rettangolo di lati $a, b$: $x^2 = ab$ |
| armonica | $\left(\dfrac{a^{-1} + b^{-1}}{2}\right)^{-1} = \dfrac{2ab}{a + b}$ | "media tra le note" (sotto) |

L'aritmetica si chiama così perché il problema è tutto sulla retta, tra numeri; la geometrica perché viene da un problema di aree.

---

## 5. La media armonica e la musica

**L'idea.** La frequenza di una corda vibrante è inversamente proporzionale alla sua lunghezza: $\nu = \alpha / L$. Dimezzando la corda la frequenza raddoppia: da un Do si ottiene il Do dell'ottava sopra.

**Con i numeri.**

- Media armonica tra $L$ e $L/2$: $\dfrac{2 \cdot L \cdot L/2}{L + L/2} = \dfrac{2}{3}L$. La corda lunga $\frac23 L$ ha frequenza $\frac32$ di quella del Do: è il **Sol**, a metà tra i due Do.
- Media armonica tra $L$ e $\frac23 L$: $\dfrac45 L$, che dà il **Mi**, a metà tra Do e Sol.

La media armonica delle lunghezze è una media tra le note.

---

## 6. Disuguaglianze tra le medie

Per $a, b > 0$, con $a \le b$:

$$a \ \le\ \frac{2ab}{a + b} \ \le\ \sqrt{ab} \ \le\ \frac{a + b}{2} \ \le\ b$$

e le disuguaglianze diventano uguaglianze se e solo se $a = b$. Tutte le medie stanno tra il minimo e il massimo (per questo si chiamano medie); l'aritmetica è la più grande. Quindi la media aritmetica dei voti conviene allo studente.

**Come si dimostra $\sqrt{ab} \le \frac{a + b}{2}$.** Si scrivono disuguaglianze equivalenti (elevare al quadrato va bene perché i due membri sono positivi):

$$ab \le \frac{(a + b)^2}{4} \iff 4ab \le a^2 + 2ab + b^2 \iff 0 \le (a - b)^2$$

L'ultima è vera per ogni $a, b$, quindi lo è anche la prima.

**E se si sospetta che una disuguaglianza sia falsa?** Per smentire un "per ogni" basta **un controesempio**. Ad esempio $\sqrt{ab} > \frac{a+b}{2}$ per ogni $a, b > 0$ è equivalente a $0 > (a - b)^2$: con $a = 2$, $b = 1$ viene $0 > 1$, falso.

---

## 7. Cardinalità: contare è costruire una biiezione

**L'idea.** I numeri naturali misurano la numerosità degli insiemi (**numeri cardinali**). Contare gli studenti in aula vuol dire associare a ciascuno un numero: $1 \mapsto S_1$, $2 \mapsto S_2$, … Se il dominio fosse tutto $\mathbb{N}$, a un certo punto gli studenti finirebbero e dovrei riusarli: la funzione non sarebbe iniettiva. Il dominio giusto sono i **primi $n$ naturali** $N_n = \{1, \dots, n\}$.

**I simboli del prof.**

- $A$ è **finito** se $A = \emptyset$ oppure esiste una **biiezione** (funzione biiettiva) tra $A$ e $N_n$ per qualche $n$; in tal caso $|A| = n$ (o $\operatorname{card} A = n$).
- $A$ è **infinito** se non è finito.
- $A$ e $B$ sono **equipotenti** (hanno la stessa cardinalità, $|A| = |B|$) se esiste una biiezione tra loro.

**Esempi.** Se in aula ci sono 96 studenti, c'è una biiezione con $N_{96}$, e non con $N_{103}$ (sarebbe impossibile l'iniettività). $\{1, 2, 3, 4, 5\}$ e $\{a, b, c, d, e\}$ sono equipotenti; $\{a\}$ e $\{b, c\}$ no.

---

## 8. Insiemi numerabili

**Definizione.** $A$ è **numerabile** se $|A| = |\mathbb{N}|$, cioè se esiste una biiezione tra $\mathbb{N}$ e $A$.

**Esempi.**

- $\mathbb{N}$ stesso (con l'identità).
- **I numeri pari** $P = \{n \in \mathbb{N} : \exists k \in \mathbb{N},\ n = 2k\}$. Sono un sottoinsieme proprio di $\mathbb{N}$, eppure $k \mapsto 2k$ è iniettiva ($k_1 \neq k_2 \Rightarrow 2k_1 \neq 2k_2$) e suriettiva (ogni pari viene da qualcuno). Quindi $P$ è numerabile; lo stesso per i dispari.
- **$\mathbb{N} \times \mathbb{N}$.** Le coppie $(m, n)$ formano una griglia infinita, "molto più grande" di $\mathbb{N}$ (una dimensione in più). Però le posso percorrere una dopo l'altra con un cammino a zig-zag lungo le diagonali: $0 \mapsto (0,0)$, poi le coppie della diagonale successiva, e così via. Ogni coppia prima o poi viene raggiunta (suriettiva) e non si passa mai due volte dallo stesso punto (iniettiva). Quindi $\mathbb{N} \times \mathbb{N}$ è numerabile.

**Numerare = mettere in successione.** Una biiezione $a : \mathbb{N} \to A$ dà un elenco $a_0, a_1, a_2, \dots$ (si scrive $a_n$ invece di $a(n)$): c'è un primo elemento, un secondo, un terzo… Le funzioni con dominio $\mathbb{N}$ si chiamano **successioni**. Con dominio $\mathbb{R}$ non avrebbe senso: in $\mathbb{R}$ non esiste "il successivo".

**Anticipazione.** $\mathbb{R}$ invece **non** è numerabile: non esiste una biiezione con $\mathbb{N}$, cioè non si può numerare (si vedrà la prossima volta).

---

## Esercizi proposti dal prof (da fare)

- Trovare rettangoli con lo stesso perimetro e aree diverse.
- Dimostrare tutte le disuguaglianze tra le medie (armonica ≤ geometrica, medie comprese tra $a$ e $b$, uguaglianza solo se $a = b$).
- Verificare il conto della media armonica tra $L$ e $\frac23 L$.
- Usare l'idea del cammino a zig-zag per numerare altri insiemi.
