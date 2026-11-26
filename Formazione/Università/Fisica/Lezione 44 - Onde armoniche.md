## Forma generale e parametri

Un'onda armonica è sinusoidale nello spazio e nel tempo:

$$
y(x,t)=A\sin(kx-\omega t+\phi)
$$

Il segno $-$ davanti a $\omega t$ indica propagazione verso $+x$; il segno $+$ indica propagazione verso $-x$.

| Grandezza | Relazione | Significato |
| --- | --- | --- |
| Ampiezza $A$ | $|y|_{\max}=A$ | Massimo spostamento dall'equilibrio |
| Periodo $T$ | $T=1/f$ | Tempo per un'oscillazione |
| Lunghezza d'onda $\lambda$ | $\lambda=vT$ | Distanza fra punti successivi in fase |
| Numero d'onda $k$ | $k=2\pi/\lambda$ | Periodicità spaziale |
| Pulsazione $\omega$ | $\omega=2\pi f$ | Periodicità temporale |
| Velocità $v$ | $v=\lambda f=\omega/k$ | Velocità del profilo |

La fase iniziale $\phi$ dipende dalle condizioni iniziali. A posizione fissata, ogni punto compie un moto armonico; a tempo fissato, il profilo è una sinusoide.

La velocità trasversale locale è diversa da quella di propagazione:

$$
u_y=\frac{\partial y}{\partial t}=-A\omega\cos(kx-\omega t+\phi)
$$

$$
a_y=\frac{\partial^2y}{\partial t^2}=-\omega^2y
$$

Quindi $|u_y|_{\max}=A\omega$ e $|a_y|_{\max}=A\omega^2$.

## Onde su una corda tesa

Per una corda ideale uniforme, con piccole deformazioni e tensione costante $\tau$:

$$
\mu=\frac{m}{L},\qquad v=\sqrt{\frac{\tau}{\mu}}
$$

$\mu$ è la densità lineare in kg/m; $\tau$ è in N. La velocità aumenta con la tensione e diminuisce con la densità lineare.

Su un elemento $dx$, di massa $\mu dx$, le componenti trasversali delle tensioni producono:

$$
\mu\frac{\partial^2y}{\partial t^2}=\tau\frac{\partial^2y}{\partial x^2}
$$

Confrontando con l'equazione delle onde si ricava $v^2=\tau/\mu$.

Se la tensione è prodotta da una massa appesa in equilibrio mediante una carrucola ideale, $\tau=mg$. La frequenza è imposta dalla sorgente; il mezzo determina $v$ e, quindi, $\lambda=v/f$.

## Cenni sulle onde sismiche

- **Ipocentro:** punto in profondità in cui ha origine il sisma.
- **Epicentro:** punto della superficie sulla verticale dell'ipocentro.
- **Onde P:** longitudinali, generalmente le prime ad arrivare.
- **Onde S:** trasversali, più lente delle P.
- **Onde superficiali:** si propagano presso la superficie e possono produrre forti oscillazioni.

La magnitudo caratterizza la grandezza del terremoto; l'intensità Mercalli descrive gli effetti in un dato luogo. Un aumento di un'unità di magnitudo corrisponde approssimativamente a un fattore $31.6$ nell'energia.

## Esercizi svolti

### 1. Fune con massa appesa

**Traccia.** Fune di densità lineare $10$ g/m, tesa da una massa di $0.4$ kg. Un estremo oscilla a $5$ Hz con ampiezza $1$ cm. Trovare velocità, lunghezza d'onda e forma analitica.

**Soluzione.** $\mu=0.010$ kg/m e $\tau=mg=3.924$ N.

$$
v=\sqrt{\frac{3.924}{0.010}}\simeq19.81\,\mathrm{m/s},\quad
\lambda=\frac v f\simeq3.962\,\mathrm m
$$

$$
\omega=2\pi f\simeq31.42\,\mathrm{rad/s},\quad
k=\frac{\omega}{v}\simeq1.586\,\mathrm{rad/m}
$$

Una possibile onda progressiva, con origine al gancio e fase nulla, è:

$$
y(x,t)=0.010\sin(1.586x-31.42t)
$$

$x,y$ sono in metri e $t$ in secondi. Se all'inizio il gancio attraversa l'equilibrio nel verso opposto, va modificata la fase di $\pi$.

### 2. Ricavare i parametri da una misura locale

**Traccia.** Una corda con $\mu=4.0$ g/m sostiene un'onda di velocità $40$ cm/s. A $x=10$ cm si misura $y(t)=(5.0\,\mathrm{cm})\sin[1.0-(4.0\,\mathrm{s^{-1}})t]$. Trovare frequenza, lunghezza d'onda, ampiezza, numero d'onda, pulsazione e tensione.

**Soluzione.** $A=0.050$ m, $\omega=4.0$ rad/s e $v=0.40$ m/s.

$$
f=\frac{\omega}{2\pi}\simeq0.637\,\mathrm{Hz},\qquad
k=\frac\omega v=10\,\mathrm{rad/m}
$$

$$
\lambda=\frac{2\pi}{k}\simeq0.628\,\mathrm m,\qquad
\tau=\mu v^2=6.4\cdot10^{-4}\,\mathrm N
$$

Un'onda progressiva compatibile è $y=0.050\sin(10x-4t)$.

### 3. Due corde con densità diverse

**Traccia.** Una massa totale $M=0.5$ kg tende due corde con $\mu_1=3$ g/m e $\mu_2=5$ g/m. Nella prima configurazione il peso si ripartisce ugualmente sulle due corde. Trovare le velocità. Poi dividere la massa in $m_1+m_2=M$ affinché le velocità siano uguali, con masse appese separatamente.

**Soluzione.** Prima $\tau_1=\tau_2=Mg/2=2.4525$ N:

$$
v_1\simeq28.6\,\mathrm{m/s},\qquad v_2\simeq22.1\,\mathrm{m/s}
$$

Successivamente l'uguaglianza $\sqrt{m_1g/\mu_1}=\sqrt{m_2g/\mu_2}$ impone:

$$
\frac{m_1}{m_2}=\frac{\mu_1}{\mu_2}=\frac35
$$

$$
m_1=0.1875\,\mathrm{kg},\qquad m_2=0.3125\,\mathrm{kg}
$$

## Ripasso rapido

- Un'onda armonica ha periodicità sia spaziale sia temporale.
- $v=\omega/k=\lambda f$.
- Sulla corda $v=\sqrt{\tau/\mu}$.
- L'ampiezza dello spostamento locale non è la velocità dell'onda.

Fonte: `INIG17_2417a_44.pdf`.
