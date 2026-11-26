## Descrizione

In un'onda longitudinale le particelle oscillano **parallelamente** alla direzione di propagazione. Il suono nei fluidi consiste in compressioni e rarefazioni, senza trasporto complessivo del fluido insieme all'onda.

La perturbazione può essere descritta mediante spostamento $s(x,t)$, variazione di pressione $\delta p$ o variazione di densità $\delta\rho$.

## Proprietà elastiche

### Modulo di Young

Per una barra sottile nel regime elastico lineare:

$$
\frac FS=E\frac{\Delta L}{L}
$$

$F/S$ è lo sforzo, $\Delta L/L$ la deformazione relativa ed $E$ il modulo di Young, in Pa. Tolta la forza, la barra recupera la forma iniziale entro il limite elastico.

### Modulo di compressibilità

Per una variazione di pressione e volume:

$$
\delta p=-B\frac{\delta V}{V},\qquad B=-V\frac{dp}{dV}
$$

$B$ si misura in Pa. Il segno meno indica che un aumento di pressione riduce il volume. A massa costante, per piccole perturbazioni:

$$
\frac{\delta\rho}{\rho_0}=-\frac{\delta V}{V},\qquad
\delta p=B\frac{\delta\rho}{\rho_0}
$$

## Velocità delle onde longitudinali

Per una barra sottile con superfici laterali libere:

$$
\frac{\partial^2s}{\partial t^2}=\frac E\rho\frac{\partial^2s}{\partial x^2},\qquad
v=\sqrt{\frac E\rho}
$$

Per un fluido:

$$
v=\sqrt{\frac B\rho}
$$

La velocità aumenta con la rigidità elastica e diminuisce, a parità di modulo, con la densità.

> [!note] Campo di validità
> La formula $\sqrt{E/\rho}$ riguarda il modello di barra sottile. In un solido esteso isotropo la velocità delle onde longitudinali dipende anche dalla rigidità al taglio: $v_P=\sqrt{(B+4G/3)/\rho}$.

### Suono in un gas ideale

Le compressioni e rarefazioni sonore sono approssimativamente adiabatiche. Da $PV^\gamma=\text{costante}$ si ricava $B=\gamma P$:

$$
v=\sqrt{\frac{\gamma P}{\rho}}=\sqrt{\frac{\gamma RT}{M}}
$$

$M$ deve essere in kg/mol e $T$ in kelvin. A composizione e $\gamma$ costanti:

$$
\frac{v_2}{v_1}=\sqrt{\frac{T_2}{T_1}}
$$

## Spostamento e pressione

Per piccole deformazioni in una dimensione:

$$
\delta p=-B\frac{\partial s}{\partial x}
$$

Se $s=A\sin(kx-\omega t)$:

$$
\delta p=-BkA\cos(kx-\omega t)
$$

Pressione e spostamento sono sfasati di un quarto di periodo. L'ampiezza della pressione è $p_m=BkA$.

## Interferenza e differenza di cammino

Per due sorgenti coerenti che emettono in fase:

$$
\Delta\phi=k\Delta d=\frac{2\pi\Delta d}{\lambda}
$$

| Interferenza | Differenza di cammino |
| --- | --- |
| Costruttiva | $\Delta d=m\lambda$ |
| Distruttiva | $\Delta d=(m+1/2)\lambda$ |

La cancellazione completa richiede anche uguale ampiezza nel punto di osservazione.

## Esercizi svolti

### 1. Suono nell'aria e nella barra

**Traccia.** Una barra di alluminio ha $\rho=2700$ kg/m³ ed $E=7\cdot10^{10}$ Pa. Un colpo arriva all'estremo opposto attraverso barra e aria con ritardo di $0.12$ s. Nell'aria a $20\,^{\circ}\mathrm C$, $v_a=343$ m/s. Trovare lunghezza e ritardo a $-20\,^{\circ}\mathrm C$.

**Soluzione.**

$$
v_b=\sqrt{\frac E\rho}\simeq5092\,\mathrm{m/s}
$$

Il suono nella barra arriva prima:

$$
\Delta t=\frac L{v_a}-\frac L{v_b},\qquad
L=\frac{0.12}{1/343-1/5092}\simeq44.1\,\mathrm m
$$

Assumendo invariate le proprietà della barra:

$$
v'_a=343\sqrt{\frac{253.15}{293.15}}\simeq318.7\,\mathrm{m/s}
$$

$$
\Delta t'=L\left(\frac1{v'_a}-\frac1{v_b}\right)\simeq0.130\,\mathrm s
$$

### 2. Modulo elastico dalla velocità sismica

**Traccia.** Nella crosta, $\rho=2.7$ g/cm³ e $v_P=5.4$ km/s. Stimare il modulo dal modello semplificato delle slide.

**Soluzione.** $\rho=2700$ kg/m³, $v_P=5400$ m/s:

$$
B_{\mathrm{eff}}=\rho v_P^2\simeq7.87\cdot10^{10}\,\mathrm{Pa}
$$

In un solido esteso questo valore rappresenta il modulo longitudinale efficace $B+4G/3$: non basta a ricavare separatamente il modulo volumetrico $B$.

### 3. Deviazione semicircolare

**Traccia.** Un'onda di lunghezza d'onda $40.0$ cm percorre un tubo che si divide in un tratto rettilineo e una semicirconferenza di raggio $r$, poi si ricongiunge. Trovare il minimo raggio che produce interferenza distruttiva.

**Soluzione.** Fra gli stessi estremi, il cammino rettilineo è $2r$, quello curvo è $\pi r$:

$$
\Delta d=(\pi-2)r
$$

Per il primo minimo $\Delta d=\lambda/2$:

$$
r_{\min}=\frac{\lambda}{2(\pi-2)}\simeq0.175\,\mathrm m=17.5\,\mathrm{cm}
$$

## Ripasso rapido

- Nei fluidi $v=\sqrt{B/\rho}$; nel gas ideale $B=\gamma P$.
- Nella barra sottile $v=\sqrt{E/\rho}$.
- Pressione e spostamento armonici sono sfasati di $\pi/2$.
- Il primo minimo d'interferenza per sorgenti in fase richiede $\Delta d=\lambda/2$.

Fonte: `INIG17_2417a_46.pdf`.
