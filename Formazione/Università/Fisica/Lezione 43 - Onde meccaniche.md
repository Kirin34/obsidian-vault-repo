## Che cos'è un'onda

Un'onda meccanica è una perturbazione che si propaga attraverso un mezzo materiale grazie alle sue proprietà elastiche. Trasporta energia: le particelle del mezzo oscillano localmente intorno all'equilibrio, senza seguire l'onda lungo tutto il percorso.

Le onde elettromagnetiche, invece, possono propagarsi anche nel vuoto.

## Classificazione

| Tipo | Moto locale rispetto alla propagazione | Esempio |
| --- | --- | --- |
| Trasversale | Perpendicolare | Onda su una corda |
| Longitudinale | Parallelo | Suono nell'aria |

Le onde sulla superficie dell'acqua possono combinare movimenti verticali e orizzontali.

| Dimensioni della propagazione | Esempio |
| --- | --- |
| Una dimensione | Corda o molla |
| Due dimensioni | Superficie dell'acqua |
| Tre dimensioni | Suono nello spazio |

## Rappresentazione matematica

La funzione $y(x,t)$ indica la perturbazione nel punto $x$ all'istante $t$. Per una corda, $y$ è lo spostamento trasversale.

Un profilo che mantiene la forma e viaggia con velocità di modulo $v>0$ si scrive:

$$
y(x,t)=f(x-vt)\quad\text{propagazione verso }+x
$$

$$
y(x,t)=f(x+vt)\quad\text{propagazione verso }-x
$$

Seguendo un punto del profilo progressivo si mantiene $x-vt=\text{costante}$, da cui $dx/dt=v$.

> [!important] Due velocità diverse
> La velocità di propagazione descrive lo spostamento del profilo; la velocità locale $\partial y/\partial t$ descrive il moto di un elemento del mezzo.

## Onde periodiche e armoniche

Per un'onda armonica progressiva:

$$
y(x,t)=A\sin(kx-\omega t+\phi)
$$

| Simbolo | Significato | Unità |
| --- | --- | --- |
| $A$ | Ampiezza, massimo scostamento dall'equilibrio | m per uno spostamento |
| $\lambda$ | Lunghezza d'onda, distanza fra punti successivi in fase | m |
| $T$ | Periodo delle oscillazioni locali | s |
| $f=1/T$ | Frequenza | Hz |
| $k=2\pi/\lambda$ | Numero d'onda | rad/m |
| $\omega=2\pi f$ | Pulsazione | rad/s |
| $\phi$ | Fase iniziale | rad |

La periodicità spaziale e quella temporale sono legate da:

$$
v=\frac{\lambda}{T}=\lambda f=\frac{\omega}{k}
$$

La velocità dipende dalle caratteristiche del mezzo e dal tipo di onda.

## Equazione delle onde

In una dimensione, per un mezzo ideale con velocità costante:

$$
\frac{\partial^2y}{\partial x^2}=\frac1{v^2}\frac{\partial^2y}{\partial t^2}
$$

Le funzioni $f(x-vt)$ e $g(x+vt)$ sono soluzioni. La soluzione generale comprende anche la loro somma:

$$
y(x,t)=f(x-vt)+g(x+vt)
$$

## Fronti d'onda e raggi

Un **fronte d'onda** è l'insieme dei punti con la stessa fase. In un mezzo omogeneo e isotropo, i raggi indicano la direzione di propagazione e sono perpendicolari ai fronti.

- Onde circolari: fronti circolari su una superficie.
- Onde sferiche: fronti sferici intorno a una sorgente puntiforme.
- Onde piane: fronti piani paralleli; sono anche un'approssimazione locale di onde sferiche lontano dalla sorgente.

Le onde sismiche P sono longitudinali, le S trasversali; in uno stesso materiale le P arrivano prima delle S.

## Esercizio svolto

**Traccia.** La funzione $y(x,t)=9x^2+6xt+t^2$ descrive un'onda? Determinare verso e velocità, assumendo $x$ in metri e $t$ in secondi e coefficienti con unità coerenti.

**Soluzione.** Si riconosce un quadrato perfetto:

$$
y=(3x+t)^2=9\left(x+\frac t3\right)^2
$$

È quindi un profilo del tipo $f(x+vt)$, regressivo, con:

$$
v=\frac13\,\mathrm{m/s}
$$

La verifica mediante derivate dà $y_{xx}=18$, $y_{tt}=2$ e $v^2=y_{tt}/y_{xx}=1/9$ m²/s².

> [!note] Correzione alle slide
> $0.11$ è circa il valore numerico di $v^2$, non della velocità. La velocità è circa $0.333$ m/s. Si tratta di un profilo matematico non periodico, non di una sinusoide.

## Domande di ripasso

1. **Quando un'onda è trasversale?** Quando il moto locale è perpendicolare alla propagazione.
2. **Il suono nell'aria è longitudinale?** Sì, si propaga mediante compressioni e rarefazioni.
3. **Come si riconosce il verso?** $x-vt$ indica $+x$, $x+vt$ indica $-x$.
4. **Come sono legate frequenza e lunghezza d'onda?** $v=\lambda f$.

Fonte: `INIG17_2417a_43.pdf`.
