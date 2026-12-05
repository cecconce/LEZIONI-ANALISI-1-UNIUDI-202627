# 43 LEZ UNIVERSITA' – Schema dello studio di funzione, integrale di Riemann, funzione di Dirichlet, integrabilità delle funzioni monotone

- **Docente:** prof. Lorenzo Freddi – Analisi Matematica 1, Università di Udine, a.a. 2026/27
- **Data della lezione:** 27/11/2026, videolezioni ore 8:34 (1 h 2 min) e ore 9:46 (33 min)
- **Studiata in chat:** non ancora — appunti ricavati dalla videolezione (trascrizione automatica)

## Argomenti trattati

1. Schema per lo studio del grafico di una funzione
2. Da dove nasce il calcolo integrale
3. Sottografico (trapezoide, rettangoloide)
4. Partizioni, somme inferiori e superiori
5. Integrale inferiore e superiore, integrale di Riemann
6. La funzione di Dirichlet non è integrabile
7. Notazione: $dx$ e variabile muta
8. Significato geometrico se $f$ cambia segno
9. Condizione di integrabilità di Riemann
10. Le funzioni monotone (e le continue) sono integrabili

## Materiali su Drive (solo link)

- Cartella [ANALISI 1 PROF. LORENZO FREDDI](https://drive.google.com/drive/folders/1OgQIBe9c9f1YIxR2XMhxxLRMG_xvAXVC) – slide del prof. Freddi (studio del grafico, integrale di Riemann)
- Cartella [ANALISI 1](https://drive.google.com/drive/folders/1FPDiiLj8EaTNsb37LCXdhxmXUU1IMb--) – contiene la trascrizione delle videolezioni (lezione del 27/11)

---

## 1. Studio del grafico: lo schema

1. **Dominio** dalla legge.
2. **Simmetrie e periodicità:** se è pari o dispari basta studiarla per $x \ge 0$; se è periodica basta un intervallo lungo un periodo.
3. **Continuità e derivabilità.**
4. **Limiti** agli estremi di ciascun intervallo del dominio (anche da destra e da sinistra nei punti esclusi).
5. **Derivata prima:** crescenza e decrescenza.
6. **Derivata seconda:** convessità e concavità.
7. Mettere tutto nello schema e disegnare il grafico.

Esempio dalle slide: una $g$ con dominio $\mathbb{R} \setminus \{-1\}$, derivata sempre positiva. Attenzione: è crescente **su ciascuno dei due intervalli**, non su tutto il dominio (che è spezzato). Altri studi di funzione il prof li farà dopo gli integrali, con funzioni la cui legge contiene un integrale.

---

## 2. Da dove nasce

Dal calcolo di aree e volumi (1500-1600). Pascal (1653, *Sur l'équilibre des liqueurs*) voleva calcolare il volume delle botti. Poi Cauchy, Riemann; Lebesgue (1900) diede la definizione più moderna e generale. Nel corso si usa quella di **Riemann**, più semplice, che nella quasi totalità dei casi coincide con quella di Lebesgue (che si incontra solo in percorsi molto teorici, dal secondo-terzo anno). Gli integrali servono anche per le equazioni differenziali e per problemi di ottimizzazione e controllo.

---

## 3. Sottografico

Sia $f : [a, b] \to \mathbb{R}$ con $f \ge 0$. Il **sottografico** (o **trapezoide**, o **rettangoloide**) è

$$T = \{(x, y) \in \mathbb{R}^2 : a \le x \le b,\ 0 \le y \le f(x)\}$$

Attenzione: alcuni libri chiamano "sottografico" anche tutto ciò che sta sotto il grafico, fino a $-\infty$; per questo si usano gli altri nomi. Se $f(x) = x$ il trapezoide è un vero trapezio; se $f$ è costante è un rettangolo; per $x^2 + 1$ l'area non si calcola con la geometria elementare.

---

## 4. Partizioni e somme

**L'idea.** Divido $[a, b]$ in pezzi e su ciascuno costruisco il rettangolo più alto che sta dentro il sottografico: la somma delle aree approssima l'area **per difetto**. Con i rettangoli che contengono il grafico la approssimo **per eccesso**. L'altezza giusta non è $f(x_{i-1})$ (vale solo se $f$ cresce) e nemmeno il minimo (può non esistere): si usa l'**inf** (e il **sup**), che esistono sempre.

**I simboli del prof.**

- Una **partizione** di $[a, b]$ è un insieme **finito** di punti $P = \{x_0, x_1, \dots, x_n\}$ con $a = x_0 < x_1 < \dots < x_n = b$. Allora $[a, b] = \bigcup_{i=1}^{n} [x_{i-1}, x_i]$.
- $\Pi([a, b])$ = insieme di tutte le partizioni di $[a, b]$ (sono infinite).
- Sia $f$ **limitata** su $[a, b]$ chiuso e limitato (altrimenti il sottografico sarebbe illimitato: casi rimandati a dopo).

$$s(P) = \sum_{i=1}^{n} (x_i - x_{i-1}) \inf_{[x_{i-1}, x_i]} f \quad \text{(somme inferiori)}, \qquad S(P) = \sum_{i=1}^{n} (x_i - x_{i-1}) \sup_{[x_{i-1}, x_i]} f \quad \text{(somme superiori)}$$

Plurale perché ce n'è una per ogni partizione. Aggiungendo punti, le somme inferiori crescono e le superiori calano.

---

## 5. Integrale di Riemann

La migliore approssimazione per difetto è la più grande; il massimo può non esistere, quindi si prende il sup:

$$\underline{\int_a^b} f = \sup_{P \in \Pi([a,b])} s(P) \quad \text{(integrale inferiore)}, \qquad \overline{\int_a^b} f = \inf_{P \in \Pi([a,b])} S(P) \quad \text{(integrale superiore)}$$

**Sempre:** $\underline{\int} f \le \overline{\int} f$.

*Perché.* Per ogni coppia di partizioni $P, Q$: $s(P) \le S(Q)$ (dentro contro fuori). Fisso $Q$: $S(Q)$ è un maggiorante delle $s(P)$, e il sup è il più piccolo dei maggioranti, quindi $\sup_P s(P) \le S(Q)$ per ogni $Q$. Allora $\sup_P s(P)$ è un minorante delle $S(Q)$, e l'inf è il più grande dei minoranti: $\sup_P s(P) \le \inf_Q S(Q)$.

**Definizione.** $f$ limitata su $[a, b]$ è **integrabile secondo Riemann** se $\underline{\int_a^b} f = \overline{\int_a^b} f$; il valore comune è l'**integrale** $\int_a^b f(x)\,dx$. Se invece l'inferiore è strettamente minore, l'area non è definita (non c'è una risposta univoca: non si fa "la media").

---

## 6. La funzione di Dirichlet

Per avere integrale inferiore e superiore diversi la funzione deve essere molto "brutta":

$$D(x) = \begin{cases} 0 & x \in [0, 1] \cap \mathbb{Q} \\ 1 & x \in [0, 1] \setminus \mathbb{Q} \end{cases}$$

È limitata, ma salta di continuo tra $0$ e $1$: non è continua in nessun punto. Ogni intervallo $[x_{i-1}, x_i]$ contiene razionali e irrazionali (sono densi), quindi l'inf è $0$ e il sup è $1$:

$$s(P) = 0, \qquad S(P) = \sum (x_i - x_{i-1}) \cdot 1 = 1 \qquad \Rightarrow \qquad \underline{\int_0^1} D = 0 < 1 = \overline{\int_0^1} D$$

Non è integrabile secondo Riemann. Con l'integrale di Lebesgue lo sarebbe (con valore 1, perché i razionali sono un insieme numerabile, gli irrazionali no). Sulle slide la funzione ha $0$ e $1$ scambiati: il risultato non cambia.

---

## 7. Notazione

- Il simbolo $\int$ è una "S" allungata: ricorda una somma, ma non è una vera somma (è sup e inf di somme).
- $dx$ chiude il simbolo e dice dove finisce l'integrazione: $\int_a^b (x^2 + e^x)\,dx$ è diverso da $\int_a^b x^2\,dx + e^x$. Se non c'è ambiguità si può omettere ($\int_a^b f$).
- La variabile è **muta**: $\int_a^b f(x)\,dx = \int_a^b f(t)\,dt$. Ma $\int_a^b f(x)\,dt$ è un'altra cosa (integrando una costante in $t$).

---

## 8. Se $f$ cambia segno

La definizione richiede solo che $f$ sia limitata, quindi può assumere valori negativi. In quel caso l'integrale è la **differenza** tra l'area sopra l'asse $x$ e quella sotto (si vede subito con una funzione costante a tratti). Per avere la **somma** delle due aree si integra $|f|$.

---

## 9. Condizione di integrabilità di Riemann

**Teorema.** $f$ limitata su $[a, b]$ è integrabile se e solo se

$$\forall \varepsilon > 0 \ \exists P_\varepsilon \in \Pi([a, b]) : \ S(P_\varepsilon) - s(P_\varepsilon) < \varepsilon$$

**L'idea.** La differenza tra approssimazione per eccesso e per difetto (l'area "in mezzo") si può rendere piccola a piacere scegliendo bene la partizione. È sempre $\ge 0$. Per Dirichlet invece vale sempre $1$. La dimostrazione (esercizio sulle proprietà di sup e inf) quest'anno non viene fatta.

---

## 10. Monotone e continue sono integrabili

**Teoremi** (condizioni solo **sufficienti**): se $f : [a, b] \to \mathbb{R}$ è **monotona**, è integrabile; se è **continua**, è integrabile (dimostrazione nella lezione successiva).

- Il viceversa è falso: una funzione costante a tratti (tre gradini) non è monotona ma è integrabile (somme inferiori e superiori coincidono con la somma di tre rettangoli).
- Una funzione monotona può avere anche infiniti punti di discontinuità ed essere comunque integrabile: la monotonia "dribbla" l'esempio di Dirichlet.

**Dimostrazione per $f$ crescente** (crescente = debolmente). Per ogni $x$: $f(a) \le f(x) \le f(b)$, quindi $f$ è limitata. Su $[x_{i-1}, x_i]$ l'inf è $f(x_{i-1})$ e il sup è $f(x_i)$:

$$S(P) - s(P) = \sum_{i=1}^{n} (x_i - x_{i-1})\big(f(x_i) - f(x_{i-1})\big)$$

Scelgo la partizione $P_n$ con $n$ intervalli uguali, di ampiezza $\frac{b - a}{n}$. La somma diventa **telescopica** (si cancellano i termini intermedi):

$$S(P_n) - s(P_n) = \frac{b - a}{n}\sum_{i=1}^{n}\big(f(x_i) - f(x_{i-1})\big) = \frac{b - a}{n}\big(f(b) - f(a)\big) \xrightarrow[n \to \infty]{} 0$$

Scrivendo la definizione di limite si ottiene esattamente la condizione di Riemann.

---

## Esercizi proposti dal prof (da fare)

- Studiare le funzioni degli esercizi proposti sulle slide (la $g$ con dominio $\mathbb{R} \setminus \{-1\}$, una funzione con dominio $x > 0$) e confrontare con le soluzioni.
- Dimostrare che $s(P) \le S(Q)$ per ogni coppia di partizioni (è sulle slide).
- Calcolare l'integrale di una funzione costante a tratti che assume valori negativi e verificare che dà la differenza delle aree.
- (Facoltativo) Provare a dimostrare la condizione di integrabilità di Riemann e confrontare con le slide.
