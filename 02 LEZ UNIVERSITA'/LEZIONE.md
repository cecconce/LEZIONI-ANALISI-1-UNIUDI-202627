# 02 LEZ UNIVERSITA' – Connettivi, tabelle di verità, implicazione, circuiti, contronominale

- **Docente:** prof. Lorenzo Freddi – Analisi Matematica 1, Università di Udine, a.a. 2026/27
- **Data della lezione:** 28/09/2026, videolezione ore 9:39 (43 min) – seconda parte
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Tipi di proposizioni: definizioni, assiomi, teoremi, lemmi, corollari
2. Connettivi "non", "e", "o" e tabelle di verità
3. Implicazione: definizione e sinonimi
4. Variabili e quantificatori (risposta a una domanda)
5. Doppia implicazione ed equivalenza
6. Circuiti con interruttori
7. Proposizioni equivalenti; enunciato della contronominale

## Materiali su Drive (solo link)

- [2026_pres_01_logica_e_insiemi.pdf](https://drive.google.com/file/d/1K72wRUI-xyKGGE2JaSwpFnFshwy3CFT6/view) – slide del prof. Freddi
- Cartella [ANALISI 1](https://drive.google.com/drive/folders/1FPDiiLj8EaTNsb37LCXdhxmXUU1IMb--) – contiene la trascrizione delle videolezioni (lezione del 28/09, ore 9:39)

---

## 1. Tipi di proposizioni

| Nome | Cosa fa |
|---|---|
| Definizione | introduce un concetto nuovo |
| Assioma (postulato, principio) | si assume vero senza dimostrarlo |
| Teorema | è vero, ma va dimostrato |
| Lemma | teorema che serve a dimostrarne un altro |
| Corollario | conseguenza quasi immediata di un teorema |
| Osservazione, esempio | chiariscono o illustrano |

---

## 2. "Non", "e", "o"

**L'idea.** Un connettivo si definisce dicendo che valore di verità produce **in ogni caso possibile**. La tabella di verità *è* la definizione.

**Con un esempio.** $P$ = "andiamo al mare", $Q$ = "andiamo in montagna".

| $P$ | $Q$ | $\lnot P$ | $P \land Q$ | $P \lor Q$ | $P \Rightarrow Q$ |
|:-:|:-:|:-:|:-:|:-:|:-:|
| V | V | F | V | V | V |
| V | F | F | F | V | F |
| F | V | V | F | V | V |
| F | F | V | F | F | V |

**I simboli del prof.**

- **Negazione** $\lnot P$: scambia vero e falso.
- **Congiunzione** $P \land Q$ (AND): si scrive anche con la **virgola** o con la **parentesi graffa** di un sistema.
- **Disgiunzione debole** $P \lor Q$ (OR): è **inclusiva**, cioè vera anche quando sono vere entrambe. L'"o" esclusivo è un'altra cosa.

---

## 3. Implicazione

**L'idea.** L'unica cosa da vietare è partire da un'ipotesi **vera** e arrivare a una conclusione **falsa**. Perciò $P \Rightarrow Q$ è falsa solo nel caso V, F. Se l'ipotesi è falsa, l'implicazione è vera comunque: non sto promettendo niente.

**Con i numeri.** "Se $n$ è divisibile per $4$, allora $n$ è divisibile per $2$" è vera.

**Modi diversi di dire $P \Rightarrow Q$:**

- se $P$ allora $Q$
- $P$ è condizione **sufficiente** per $Q$
- $Q$ è condizione **necessaria** per $P$
- $Q$ se $P$
- $P$ **solo se** $Q$

Le meno intuitive sono "necessaria" e "solo se": conviene ricordarle leggendo la tabella.

---

## 4. Se c'è una variabile

**L'idea** (nata da una domanda in aula). "Se $n$ è divisibile per $4$ allora è divisibile per $3$" non è una proposizione sola: ce n'è una per ogni $n$, alcune vere e altre false. Per averne **una sola** serve un quantificatore:

- $\forall n$: "per **ogni** $n$, se $4$ divide $n$ allora $3$ divide $n$" → **falsa**
- $\exists n$: "**esiste** un $n$ divisibile per $4$ e anche per $3$" → **vera** (per esempio $n = 4 \cdot 3 = 12$)

---

## 5. Doppia implicazione

**I simboli del prof.**

$$(P \Leftrightarrow Q) \ :\ (P \Rightarrow Q) \land (Q \Rightarrow P)$$

| $P$ | $Q$ | $P \Rightarrow Q$ | $Q \Rightarrow P$ | $P \Leftrightarrow Q$ |
|:-:|:-:|:-:|:-:|:-:|
| V | V | V | V | V |
| V | F | F | V | F |
| F | V | V | F | F |
| F | F | V | V | V |

È vera quando $P$ e $Q$ hanno lo **stesso valore di verità**: per questo si dice "$P$ **equivale** a $Q$". Altri modi: "$P$ se e solo se $Q$", "$P$ è condizione necessaria e sufficiente per $Q$".

---

## 6. Circuiti

**L'idea.** Interruttore chiuso e lampadina accesa = $1$ (vero); interruttore aperto e lampadina spenta = $0$ (falso).

- Due interruttori in **parallelo**: basta che uno sia chiuso → $A \lor B$.
- Due interruttori in **serie**: devono essere chiusi entrambi → $A \land B$.

**Due circuiti diversi ma equivalenti** (tre interruttori, $8$ combinazioni):

$$(A \lor B) \land C \qquad \text{e} \qquad (A \land C) \lor (B \land C)$$

Hanno la stessa tabella di verità: posso usare l'uno o l'altro, ma non sono lo stesso circuito.

**A cosa serve.** Anche tra proposizioni: **equivalenti non vuol dire identiche**. Se una frase è oscura, posso sostituirla con una equivalente più chiara.

---

## 7. Equivalenze importanti

1. $(P \Rightarrow Q) \Leftrightarrow (\lnot P \lor Q)$. Esempio: "se $n$ è divisibile per $4$ allora lo è per $2$" equivale a "$n$ non è divisibile per $4$ oppure è divisibile per $2$". La seconda dice la stessa cosa, ma si capisce molto peggio.
2. $(P \land Q) \Leftrightarrow \lnot(\lnot P \lor \lnot Q)$ e $(P \lor Q) \Leftrightarrow \lnot(\lnot P \land \lnot Q)$: si potrebbe definire un connettivo tramite gli altri due.
3. **Teorema (contronominale):**

$$(P \Rightarrow Q) \Leftrightarrow (\lnot Q \Rightarrow \lnot P)$$

Si scambiano ipotesi e tesi **negandole** entrambe. Il prof lo usa subito nella lezione successiva (cartella 03).

---

## Esercizi proposti dal prof (da fare)

- Compilare le tabelle di verità dei due circuiti con $A, B, C$ e verificare che sono uguali.
- Verificare con le tabelle $(P \Rightarrow Q) \Leftrightarrow (\lnot P \lor Q)$.
- Verificare le due equivalenze che scrivono $\land$ e $\lor$ tramite gli altri connettivi.
- Dimostrare il teorema della contronominale con la tabella di verità.
