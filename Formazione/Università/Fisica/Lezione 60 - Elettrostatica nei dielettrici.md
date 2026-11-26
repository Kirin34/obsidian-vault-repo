## Polarizzazione microscopica

In un isolante le cariche sono legate agli atomi o alle molecole. Un campo elettrico esterno può:

- **deformare** gli atomi, separando leggermente i centri delle cariche positive e negative;
- **orientare** molecole che possiedono già un dipolo elettrico permanente.

In entrambi i casi si genera una polarizzazione del materiale. Il vettore di polarizzazione $\mathbf P$ è il momento di dipolo elettrico medio per unità di volume:

$$\mathbf P=n\langle\mathbf p\rangle$$

Per un dielettrico lineare, isotropo e omogeneo:

$$\mathbf P=\varepsilon_0\chi_e\mathbf E$$

dove $\chi_e$ è la suscettività elettrica.

## Cariche di polarizzazione

La polarizzazione produce cariche legate, dette anche **cariche di polarizzazione**. La densità superficiale è

$$\sigma_b=\mathbf P\cdot\hat{\mathbf n}$$

con $\hat{\mathbf n}$ normale uscente alla superficie. Se la polarizzazione varia nello spazio, nel volume compare anche la densità

$$\rho_b=-\nabla\cdot\mathbf P$$

Per una polarizzazione uniforme non c’è carica legata nel volume; possono però esserci cariche sulle superfici. Le cariche positive e negative legate si compensano complessivamente.

## Campo elettrico e legge di Gauss

Il campo elettrostatico resta conservativo:

$$\nabla\times\mathbf E=0,\qquad \oint\mathbf E\cdot d\mathbf l=0$$

La legge di Gauss per $\mathbf E$ considera tutte le cariche, libere e legate:

$$\oint_S\mathbf E\cdot d\mathbf A=\frac{Q_{\text{tot}}}{\varepsilon_0},\qquad \nabla\cdot\mathbf E=\frac{\rho_{\text{tot}}}{\varepsilon_0}$$

## Induzione elettrica

Si definisce il vettore induzione elettrica, o spostamento elettrico,

$$\mathbf D=\varepsilon_0\mathbf E+\mathbf P$$

La sua legge di Gauss dipende solo dalle cariche **libere**:

$$\oint_S\mathbf D\cdot d\mathbf A=Q_{\text{libera}},\qquad \nabla\cdot\mathbf D=\rho_{\text{libera}}$$

In un dielettrico lineare e isotropo:

$$\mathbf D=\varepsilon\mathbf E=\varepsilon_0\varepsilon_r\mathbf E,\qquad \varepsilon_r=1+\chi_e$$

Vicino alla superficie di un conduttore carico, $\mathbf D$ è normale alla superficie e il suo modulo è pari alla densità superficiale di carica libera.

## Interfaccia tra due dielettrici

In assenza di carica libera superficiale, attraversando l’interfaccia tra due mezzi:

$$E_{1t}=E_{2t},\qquad D_{1n}=D_{2n}$$

Per mezzi lineari, dato che $\mathbf D=\varepsilon\mathbf E$, la componente normale di $\mathbf E$ può cambiare al variare della permittività.

## Equazioni elettrostatiche nei mezzi

Le relazioni generali sono

$$\nabla\times\mathbf E=0,\qquad \nabla\cdot\mathbf D=\rho_{\text{libera}}$$

In un mezzo omogeneo che riempie la regione, a parità di cariche libere rispetto al vuoto:

$$\mathbf D=\mathbf D_0,\qquad \mathbf E=\frac{\mathbf E_0}{\varepsilon_r},\qquad V=\frac{V_0}{\varepsilon_r}$$

## Esercizio: combinazione di condensatori e rigidità dielettrica

Sono disponibili condensatori da $C=2\,\mu\text{F}$, con distanza tra le armature $d=1\,\text{mm}$ e rigidità dielettrica $E_{\max}=200\,\text{kV/m}$. La tensione massima per ciascun condensatore è

$$V_{\max}=E_{\max}d=(200\,000)(0.001)=200\,\text{V}$$

Per ottenere $1000\,\text{V}$ occorrono almeno cinque condensatori in serie. La capacità della serie è

$$C_s=\frac{C}{5}=0.4\,\mu\text{F}$$

Questa configurazione realizza la capacità richiesta di $0.4\,\mu\text{F}$ e sostiene $1000\,\text{V}$. Per ottenere $1.2\,\mu\text{F}$ alla stessa tensione, si collegano in parallelo tre serie uguali da cinque condensatori:

$$C_{\text{eq}}=3C_s=1.2\,\mu\text{F}$$
