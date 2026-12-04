# 26 LEZ UNIVERSITA' – Funzioni continue, funzioni lipschitziane, continuità del seno

- **Docente:** prof. Lorenzo Freddi – Analisi Matematica 1, Università di Udine, a.a. 2026/27
- **Data della lezione:** 04/11/2026, videolezioni ore 8:31 (circa 1 h 4 min) e ore 9:46 (circa 30 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Dal grafico "spezzato" alla definizione di funzione continua in un punto
2. Punti isolati: lì la funzione è continua per definizione
3. Continuità con $\varepsilon$ e $\delta$ (perché non serve escludere $x_0$)
4. Somma, prodotto e quoziente di funzioni continue; funzioni elementari e loro inverse
5. Funzione continua con grafico spezzato: il ruolo degli intervalli
6. Calcolare un limite usando la continuità
7. Funzioni lipschitziane: affini sì, $x^2$ no
8. Le lipschitziane sono continue
9. $|\sin x| \le |x| \le |\tan x|$ e il seno è lipschitziano
10. $x^2$ è lipschitziana su ogni intervallo limitato

## Materiali su Drive (solo link)

- Cartella [ANALISI 1 PROF. LORENZO FREDDI](https://drive.google.com/drive/folders/1OgQIBe9c9f1YIxR2XMhxxLRMG_xvAXVC) – slide del prof. Freddi (funzioni continue)
- Cartella [ANALISI 1](https://drive.google.com/drive/folders/1FPDiiLj8EaTNsb37LCXdhxmXUU1IMb--) – contiene la trascrizione delle videolezioni (lezione del 04/11)

---

## 1. Verso la definizione di continuità

**L'idea.** Se il grafico "salta" in $x_0$ (come per una funzione monotona con limiti destro e sinistro diversi), il limite non esiste. Quindi per dire che il grafico non si spezza bisogna almeno chiedere che il **limite esista**.

Non basta però: il limite può esistere e valere $L$, mentre la funzione in $x_0$ vale un altro numero (un punto "staccato" sopra o sotto). Per disegnare quel grafico devo staccare il gesso dalla lavagna, e per convenzione **non** lo si chiama continuo. Serve anche che il limite sia **uguale al valore** in $x_0$:

$$\lim_{x\to x_0} f(x) = f(x_0)$$

**Punti isolati.** Per scrivere il limite $x_0$ deve essere di accumulazione. Se il dominio ha punti isolati (punti "sparsi" del grafico), lì il limite non ha senso: per convenzione si dice che **in un punto isolato la funzione è continua**, e questo non crea problemi.

**Definizione.** Siano $f : D \to \mathbb{R}$, $D \subseteq \mathbb{R}$, $x_0 \in D$. $f$ è **continua in $x_0$** se

- $x_0$ è un punto isolato di $D$, oppure
- $x_0$ è di accumulazione per $D$ e $\lim_{x\to x_0} f(x) = f(x_0)$.

$f$ è continua in un insieme $C \subseteq D$ se è continua in ogni punto di $C$. La stessa funzione può essere continua in alcuni punti e discontinua in altri.

---

## 2. Continuità con $\varepsilon$ e $\delta$

Qui $x_0 \in D \subseteq \mathbb{R}$ e $f(x_0) \in \mathbb{R}$: nessuno dei due può essere $\pm\infty$. Delle nove definizioni di limite si usa quella con punto e limite finiti:

$$\forall \varepsilon > 0\ \exists \delta > 0 : \quad x \in D,\ |x - x_0| < \delta \implies |f(x) - f(x_0)| < \varepsilon$$

**Perché manca "$0 < |x - x_0|$".** Nella definizione di limite il punto $x_0$ va escluso. Qui però, se $x = x_0$, la conclusione $|f(x_0) - f(x_0)| = 0 < \varepsilon$ è vera automaticamente: ammettere $x = x_0$ non cambia nulla, quindi si può non scriverlo (si risparmiano "tempo e gesso"). Con un generico $L$ al posto di $f(x_0)$ invece non sarebbe indifferente.

---

## 3. Esempi di funzioni continue

- **Somma, prodotto e quoziente** di funzioni continue sono continue: discende dall'algebra dei limiti. Non ci sono forme indeterminate perché $f(x_0)$ e $g(x_0)$ sono numeri reali.
- **Il quoziente** è il caso delicato: l'unico rischio sarebbe $\frac00$, cioè $g(x_0) = 0$. Ma allora $x_0$ non sta nel dominio di $\frac fg$, che è $D \setminus \{x : g(x) = 0\}$, e la continuità si studia solo nei punti del dominio. Quindi $\frac fg$ è continua nel suo dominio.
- **Funzioni elementari** (affini, potenze, radici, trigonometriche, esponenziale, logaritmo) sono continue **nel loro dominio**. La tangente non è "discontinua in $\pi/2$": $\pi/2$ non sta nel dominio. Da qui in poi "continua" vuol dire sempre "nei punti del dominio".
- **Inverse delle funzioni elementari**: continue anche loro. Il motivo è geometrico: il grafico dell'inversa è il riflesso rispetto alla bisettrice $y = x$, e riflettendo un grafico non lo si spezza.

**Due funzioni "a gradino".**

- $S(x) = 1$ se $x \ge 0$, $S(x) = -1$ se $x < 0$: dominio $\mathbb{R}$, **non è continua in $0$** (limite sinistro $-1$, destro $1$).
- $\operatorname{sgn} x = \frac{x}{|x|}$: dominio $\mathbb{R}\setminus\{0\}$, è **continua** (nel suo dominio), anche se il grafico si spezza.

**Morale.** "Continua = si disegna senza staccare la penna" è falso in generale: lo diventa (sarà un teorema) quando il dominio **non ha buchi**, cioè è un **intervallo** — l'insieme di *tutti* i reali compresi tra due estremi, nessuno escluso.

**Con i numeri.** $f(x) = \frac{3x - 1}{x + 1}$, dominio $\mathbb{R}\setminus\{-1\}$, è quoziente di funzioni affini, quindi continua. $0$ è nel dominio, perciò

$$\lim_{x\to0} \frac{3x - 1}{x + 1} = f(0) = \frac{-1}{1} = -1$$

Con la continuità basta calcolare il valore nel punto.

---

## 4. Funzioni lipschitziane

**I simboli del prof.** $f : A \to \mathbb{R}$ è **lipschitziana** (da Rudolf Lipschitz, matematico tedesco) se esiste una costante $M \ge 0$ tale che

$$|f(x_1) - f(x_2)| \le M\,|x_1 - x_2| \qquad \forall x_1, x_2 \in A$$

Il prof insiste: leggere la definizione non basta, per capirla servono esempi e controesempi.

**Le funzioni affini sono lipschitziane.** Con $f(x) = ax + b$:

$$|f(x_1) - f(x_2)| = |a x_1 - a x_2| = |a|\,|x_1 - x_2|$$

quindi va bene $M = |a|$.

**$x^2$ non è lipschitziana su $\mathbb{R}$.** Con il prodotto notevole

$$|x_1^2 - x_2^2| = |x_1 + x_2|\,|x_1 - x_2|$$

Se esistesse $M$, dividendo per $|x_1 - x_2| \neq 0$ avrei $|x_1 + x_2| \le M$ per ogni $x_1 \neq x_2$. Prendendo $x_2 = x_1 + 1$: $|2x_1 + 1| \le M$ per ogni $x_1 \in \mathbb{R}$, impossibile perché $|2x_1 + 1|$ diventa grande quanto voglio.

**L'idea geometrica.** La distanza tra le immagini deve essere controllata dalla distanza tra i punti. Con $x^2$, se tengo fissa la distanza tra $x_1$ e $x_2$ e sposto la coppia verso destra, la distanza tra $f(x_1)$ e $f(x_2)$ cresce senza limite; con una retta questo non succede.

---

## 5. Le lipschitziane sono continue

**Dimostrazione.** Sia $x_0 \in A$ e $\varepsilon > 0$. Per ipotesi

$$|f(x) - f(x_0)| \le M\,|x - x_0| < M\delta \quad \text{se } |x - x_0| < \delta$$

Basta che $M\delta \le \varepsilon$: per esempio $\delta = \varepsilon / M$. Allora vale la definizione di continuità in $x_0$.

**Osservazioni.**

- Anche una condizione come $|f(x_1) - f(x_2)| \le M\sqrt{|x_1 - x_2|}$ garantirebbe la continuità, ma è una condizione diversa (con esponente $\frac12$), soddisfatta da altre funzioni.
- Le lipschitziane saranno importanti in Analisi 2, nello studio delle equazioni differenziali.
- **Inclusioni:** funzioni affini $\subsetneq$ lipschitziane $\subsetneq$ continue. $x^2$ è continua ma non lipschitziana; $\sin x$ è lipschitziana ma non affine.

---

## 6. Il seno è lipschitziano (quindi continuo)

**Disuguaglianze fondamentali.**

$$|\sin x| \le |x| \le |\tan x| \qquad \forall x \in \left(-\tfrac\pi2, \tfrac\pi2\right)$$

- **Per $0 \le x < \pi/2$**, sulla circonferenza di raggio 1: il seno è il cateto verticale del triangolo rettangolo, $x$ è la lunghezza dell'arco, la tangente è il segmento sulla retta tangente in $(1, 0)$. Dal disegno: cateto $\le$ arco $\le$ tangente. Lì seno, $x$ e tangente sono positivi, quindi valgono anche con i valori assoluti.
- **Per $-\pi/2 < x < 0$**: $-x$ sta in $(0, \pi/2)$, e seno e tangente sono dispari, quindi $|\sin(-x)| = |\sin x|$, $|\tan(-x)| = |\tan x|$: si ritrova la stessa disuguaglianza.
- In realtà $|\sin x| \le |x|$ vale **per ogni $x \in \mathbb{R}$**: se $|x| > \pi/2 > 1$, basta che $|\sin x| \le 1$.

**Dimostrazione.** Con la formula di prostaferesi (si trova su ogni formulario):

$$|\sin x - \sin y| = 2\left|\sin\frac{x - y}{2}\right| \left|\cos\frac{x + y}{2}\right| \le 2\,\frac{|x - y|}{2} \cdot 1 = |x - y|$$

quindi il seno è lipschitziano con $M = 1$. Il coseno si tratta allo stesso modo con un'altra formula.

---

## 7. $x^2$ su un intervallo limitato

Su tutto $\mathbb{R}$ non è lipschitziana, ma su un **intervallo limitato** sì (anche molto grande): il problema nasceva spostando la coppia $x_1, x_2$ verso destra all'infinito. Se $|x| \le c_1$ e $|y| \le c_2$, allora

$$|x^2 - y^2| = |x + y|\,|x - y| \le (c_1 + c_2)\,|x - y|$$

e $M = c_1 + c_2$ va bene.

---

## Esercizi proposti dal prof (da fare)

- Dimostrare che il coseno è lipschitziano (con un'opportuna formula di trigonometria).
- Dimostrare che $x^2$ ristretta a un intervallo limitato è lipschitziana (parte 2 dell'esercizio, poi vista in aula).
