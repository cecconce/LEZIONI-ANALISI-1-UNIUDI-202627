# 01 LEZ UNIVERSITA' – Presentazione del corso, concetti primitivi, principio del terzo escluso, proposizioni

- **Docente:** prof. Lorenzo Freddi – Analisi Matematica 1, Università di Udine, a.a. 2026/27
- **Data della lezione:** 28/09/2026, videolezione ore 8:42 (51 min) – prima parte
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Organizzazione del corso ed esame
2. Concetti primitivi: insieme, elemento, appartenenza
3. Assiomi e principio del terzo escluso
4. Quando una collezione è un insieme (esempi)
5. Valori di verità e proposizioni

## Materiali su Drive (solo link)

- [2026_pres_01_logica_e_insiemi.pdf](https://drive.google.com/file/d/1K72wRUI-xyKGGE2JaSwpFnFshwy3CFT6/view) – slide del prof. Freddi
- Cartella [ANALISI 1](https://drive.google.com/drive/folders/1FPDiiLj8EaTNsb37LCXdhxmXUU1IMb--) – contiene la trascrizione delle videolezioni (lezione del 28/09, ore 8:42)

---

## 1. Come funziona il corso

- 96 ore totali, 8 a settimana, più 2 ore di **esercitazione** in cui gli esercizi li svolgono gli studenti e l'esercitatore aiuta chi si blocca.
- Il materiale ufficiale (slide, registrazioni, temi d'esame, regolamento) è su **e-learning**, non su Teams. Ricevimento su appuntamento via email.
- La frequenza non è obbligatoria (chiarito a fine mattinata, nella seconda videolezione).
- Chi non ha ancora superato il test di matematica di base può iscriversi all'esame, ma all'orale avrà domande in più su quelle basi.

**L'esame** (così come detto in aula: fa fede il regolamento su e-learning)

| Parte | Cosa |
|---|---|
| Scritto, teoria | una definizione e un teorema da enunciare e dimostrare, preso da una lista nota (14 teoremi nella lista dell'anno scorso) |
| Scritto, esercizi | niente calcolatrice, telefono o dispositivi connessi |
| Ammissione all'orale | almeno 16/30 **in entrambe** le parti dello scritto |
| Orale | breve, soprattutto discussione dello scritto; si passa con almeno 18 |

**Il consiglio del prof sugli esercizi:** il risultato conta poco; conta riconoscere quale teorema l'esercizio ti sta facendo usare.

---

## 2. Concetti primitivi

**L'idea.** In matematica si può parlare solo di ciò che è già stato definito. Ma ogni definizione usa altre parole, quindi da qualche parte bisogna partire: alcuni concetti si accettano **senza definizione**. Si chiamano **primitivi**.

**I simboli del prof.** I primitivi da cui parte il corso:

- **insieme**, indicato con lettere latine maiuscole $A, B, X, \dots$
- **elemento** di un insieme
- **appartenenza**: $a \in A$ ($a$ appartiene ad $A$), $a \notin A$ ($a$ non appartiene ad $A$)
- **valori di verità**: vero e falso
- **proposizione** (vedi sotto)

---

## 3. Assiomi e principio del terzo escluso

**L'idea.** Come ci sono concetti che non si definiscono, ci sono frasi che non si dimostrano: si accettano come vere. Si chiamano **assiomi**.

**Principio del terzo escluso.** Dato un insieme $A$, per ogni elemento $a$ si verifica **una e una sola** di queste due possibilità:

$$a \in A \qquad \text{oppure} \qquad a \notin A$$

Non c'è una terza possibilità e non possono valere entrambe.

**A cosa serve.** È il controllo per sapere se una descrizione individua davvero un insieme: di ogni oggetto deve poter valere solo "sta dentro" o "sta fuori".

---

## 4. È un insieme o no?

| Collezione | È un insieme? | Perché |
|---|:-:|---|
| interi positivi divisibili per 2 | sì | un numero o è divisibile per 2 o non lo è |
| numeri primi | sì | vale lo stesso ragionamento |
| numeri interi "bellissimi" | no | manca una definizione di "bellissimo" |
| numeri perfetti | sì, **dopo** averli definiti | vedi sotto |
| interi che compaiono nello sviluppo decimale di $\pi$ | sì | o compare o non compare, anche se spesso non sappiamo dirlo |

**Definizione.** Un intero positivo è **perfetto** se è uguale alla somma dei suoi divisori positivi, escluso se stesso.

**Con i numeri.**

- $6$ ha divisori $1, 2, 3$ (oltre a $6$) e $1 + 2 + 3 = 6$: è perfetto.
- $3$ ha solo il divisore $1$ (oltre a $3$) e $1 \neq 3$: non è perfetto.

**Attenzione.** Non serve *saper decidere* se un elemento appartiene: basta che la risposta sia una sola. L'esempio di $\pi$ serve proprio a questo.

---

## 5. Proposizioni

**L'idea.** Nella lingua comune "proposizione" è una frase qualsiasi. In matematica è una frase a cui si può attribuire **uno e un solo valore di verità**: o vera o falsa, non entrambe.

| Frase | Proposizione? | Perché |
|---|:-:|---|
| "Questo numero (enorme, scritto sulla slide) è primo" | sì | o lo è o non lo è, anche se non so dirlo a colpo d'occhio |
| $1 < 2$ | sì, vera | |
| $\pi < 3$ | sì, **falsa** | una proposizione falsa resta una proposizione |
| "Quali $x$ soddisfano $x^2 = 2$?" | no | è una domanda: non è né vera né falsa |
| "Questa frase è falsa" | no | se fosse vera sarebbe falsa, se fosse falsa sarebbe vera |

**A cosa serve.** Nella seconda parte della lezione (cartella 02) le proposizioni si combinano con i connettivi.
