## Il modello microscopico

La teoria cinetica collega pressione e temperatura al moto delle molecole.

Nel modello di gas ideale:

- le particelle sono in moto continuo e disordinato;
- all'equilibrio non c'è una direzione privilegiata del moto;
- gli urti sono elastici;
- il volume proprio delle molecole è trascurabile;
- le interazioni fra molecole sono trascurabili, tranne durante gli urti.

La velocità media vettoriale del gas a riposo è nulla, ma la media dei quadrati delle velocità è positiva.

## Pressione e velocità quadratica media

La pressione deriva dagli impulsi trasferiti dalle molecole alle pareti. Per una molecola di massa $m$ che urta normalmente una parete, la componente della quantità di moto cambia di modulo $2m|v_x|$.

Per isotropia:

$$
\langle v_x^2\rangle=\langle v_y^2\rangle=\langle v_z^2\rangle=\frac13\langle v^2\rangle
$$

Si ricava:

$$
P=\frac{Nm}{3V}\langle v^2\rangle=\frac13\rho v_{\mathrm{rms}}^2
$$

$$
v_{\mathrm{rms}}=\sqrt{\langle v^2\rangle}=\sqrt{\frac{3P}{\rho}}
$$

$\rho$ è la densità del gas, in kg/m³.

## Temperatura ed energia cinetica

Confrontando la relazione precedente con $PV=Nk_BT=nRT$:

$$
\frac12m\langle v^2\rangle=\frac32k_BT
$$

La temperatura assoluta misura l'energia cinetica **traslazionale media** delle molecole.

$$
v_{\mathrm{rms}}=\sqrt{\frac{3k_BT}{m}}=\sqrt{\frac{3RT}{M}}
$$

Nell'ultima formula $M$ va espressa in kg/mol. A parità di temperatura, molecole più leggere si muovono mediamente più velocemente.

Per una mole:

$$
E_{\mathrm{tr,mol}}=\frac32RT
$$

## Distribuzione di Maxwell

Le molecole non hanno tutte la stessa velocità. La distribuzione dei moduli delle velocità è:

$$
f(v)=4\pi\left(\frac{m}{2\pi k_BT}\right)^{3/2}v^2e^{-mv^2/(2k_BT)},\qquad v\geq0
$$

$f(v)\,dv$ è la frazione di molecole con velocità fra $v$ e $v+dv$; l'integrale della distribuzione è 1.

Aumentando $T$, la distribuzione si allarga e si sposta verso velocità maggiori. Non confondere:

$$
v_{\mathrm{prob}}=\sqrt{\frac{2k_BT}{m}},\quad
\langle v\rangle=\sqrt{\frac{8k_BT}{\pi m}},\quad
v_{\mathrm{rms}}=\sqrt{\frac{3k_BT}{m}}
$$

## Equipartizione e calori molari

Ogni termine quadratico indipendente dell'energia contribuisce in media con $k_BT/2$ per molecola. Se sono attivi $f$ gradi di libertà:

$$
U=\frac f2nRT,\qquad C_V=\frac f2R,\qquad C_P=C_V+R
$$

| Modello molecolare | $f$ | $C_V$ | $\gamma=C_P/C_V$ |
| --- | --- | --- | --- |
| Monoatomico | 3 | $3R/2$ | $5/3$ |
| Biatomico con vibrazioni trascurate | 5 | $5R/2$ | $7/5$ |
| Poliatomico non lineare con vibrazioni trascurate | 6 | $3R$ | $4/3$ |

Per un biatomico, i cinque gradi attivi sono tre traslazioni e due rotazioni. L'energia traslazionale resta $3k_BT/2$, anche quando l'energia totale include rotazioni.

## Entropia e probabilità

Un **macrostato** descrive il sistema mediante grandezze globali; i **microstati** sono le diverse configurazioni microscopiche compatibili con esso.

La formula di Boltzmann è:

$$
S=k_B\ln W
$$

$W$ è il numero di microstati compatibili con il macrostato. Stati con più realizzazioni sono più probabili e hanno entropia maggiore. Il riferimento al “disordine” è una descrizione intuitiva: il significato preciso è la molteplicità dei microstati.

Per sottosistemi indipendenti $W_{AB}=W_AW_B$, quindi $S_{AB}=S_A+S_B$.

## Esercizi svolti

### 1. Densità, velocità e massa molare

**Traccia.** A $273$ K e $1.00\cdot10^{-2}$ bar, un gas ha densità $1.24\cdot10^{-5}$ g/cm³. Trovare velocità quadratica media e massa molare.

**Soluzione.** $P=1000$ Pa e $\rho=0.0124$ kg/m³.

$$
v_{\mathrm{rms}}=\sqrt{\frac{3P}{\rho}}\simeq492\,\mathrm{m/s}
$$

Da $\rho=m_{\mathrm{tot}}/V=nM/V$ e $PV=nRT$:

$$
M=\frac{\rho RT}{P}\simeq0.0281\,\mathrm{kg/mol}=28.1\,\mathrm{g/mol}
$$

### 2. Energia cinetica a due temperature

**Traccia.** Calcolare energia cinetica traslazionale media per molecola e per mole a $0\,^{\circ}\mathrm C$ e $100\,^{\circ}\mathrm C$.

**Soluzione.** Usare $\langle K\rangle=3k_BT/2$ e $E_{\mathrm{tr,mol}}=3RT/2$.

| Temperatura | Energia per molecola | Energia per mole |
| --- | --- | --- |
| $273.15$ K | $5.66\cdot10^{-21}$ J | $3.41$ kJ/mol |
| $373.15$ K | $7.73\cdot10^{-21}$ J | $4.65$ kJ/mol |

### 3. Compressione adiabatica

**Traccia.** Un gas ideale è compresso reversibilmente da $1$ bar, $10^6$ L, $273.15$ K a $10^5$ bar e $10^3$ L. Determinare tipo di gas, temperatura, moli, energia traslazionale e rapporto fra i quadrati delle velocità quadratiche medie.

**Soluzione.**

$$
\gamma=\frac{\ln(P_f/P_i)}{\ln(V_i/V_f)}=\frac53
$$

Nel modello adottato il gas è monoatomico.

$$
T_f=T_i\frac{P_fV_f}{P_iV_i}=100T_i=27315\,\mathrm K
$$

$$
n=\frac{P_iV_i}{RT_i}\simeq4.40\cdot10^4\,\mathrm{mol}
$$

L'energia traslazionale per mole passa da $3.41$ a $341$ kJ/mol. Inoltre:

$$
\frac{v_{\mathrm{rms},f}^2}{v_{\mathrm{rms},i}^2}=\frac{T_f}{T_i}=100,
\qquad \frac{v_{\mathrm{rms},f}}{v_{\mathrm{rms},i}}=10
$$

Il rapporto inverso fra i quadrati vale $0.01$. Si mantiene l'ipotesi dell'esercizio di gas ideale a $\gamma$ costante.

## Ripasso rapido

- La pressione nasce dagli urti contro le pareti.
- $T$ determina l'energia cinetica traslazionale media.
- $C_V=fR/2$ collega calore molare e gradi di libertà.
- $S=k_B\ln W$ collega entropia e molteplicità microscopica.

Fonte: `INIG17_2417a_41.pdf`.
