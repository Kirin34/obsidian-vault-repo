## Mole ed equazione di stato

La mole misura la quantità di sostanza. Una mole contiene circa $N_A=6.022\cdot10^{23}$ particelle.

$$
n=\frac{N}{N_A}=\frac{m}{M}
$$

$M$ è la massa molare: usando $M$ in g/mol, la massa $m$ deve essere in grammi.

La **legge di Avogadro** afferma che volumi uguali di gas ideali, alla stessa pressione e temperatura, contengono lo stesso numero di particelle. A $0\,^{\circ}\mathrm C$ e $1$ atm, il volume molare è circa $22.414$ L/mol.

Per un gas ideale:

$$
PV=nRT=Nk_BT
$$

- $P$ in Pa, $V$ in m³, $T$ in kelvin, $n$ in mol.
- $R\simeq8.314\,\mathrm{J/(mol\,K)}$; $k_B=R/N_A$.
- $T(\mathrm K)=t(^{\circ}\mathrm C)+273.15$.
- $1\,\mathrm L=10^{-3}\,\mathrm{m^3}$; $1\,\mathrm{atm}=101325\,\mathrm{Pa}$.

Il modello ideale trascura volume proprio e interazioni fra molecole. Descrive bene i gas reali a bassa densità e lontano dalla condensazione.

## Energia interna e primo principio

Per un gas ideale l'energia interna dipende **solo dalla temperatura**:

$$
\Delta U=nC_V(T_f-T_i)
$$

La formula presuppone $C_V$ costante nell'intervallo considerato.

Adottiamo $Q>0$ per il calore assorbito e $L>0$ per il lavoro compiuto dal gas:

$$
\Delta U=Q-L
$$

Per trasformazioni reversibili con solo lavoro di espansione:

$$
\delta Q=nC_V\,dT+P\,dV,\qquad L=\int_{V_i}^{V_f}P\,dV
$$

Nel piano di Clapeyron ($V$ orizzontale, $P$ verticale) il lavoro corrisponde all'area con segno sotto la curva. Espansione: $L>0$; compressione: $L<0$.

Nell'**espansione libera nel vuoto**, in un recipiente isolato e rigido, $Q=L=0$: quindi $\Delta U=0$ e, per il gas ideale, $T_f=T_i$. Il processo è irreversibile.

## Calori molari

Il calore necessario a variare la temperatura dipende dalla trasformazione. I calori molari si misurano in J/(mol K).

$$
Q_V=nC_V\Delta T,\qquad Q_P=nC_P\Delta T
$$

La **relazione di Mayer** è:

$$
C_P-C_V=R,\qquad \gamma=\frac{C_P}{C_V}
$$

A pressione costante serve più calore perché il gas, oltre a scaldarsi, compie lavoro espandendosi.

| Gas (modello a calori molari costanti) | $C_V$ | $C_P$ | $\gamma$ |
| --- | --- | --- | --- |
| Monoatomico | $3R/2$ | $5R/2$ | $5/3$ |
| Biatomico, vibrazioni trascurate | $5R/2$ | $7R/2$ | $7/5$ |
| Poliatomico non lineare, vibrazioni trascurate | $3R$ | $4R$ | $4/3$ |

## Trasformazioni fondamentali

| Trasformazione | Relazione fra stati | Lavoro $L$ | $\Delta U$ | Calore $Q$ |
| --- | --- | --- | --- | --- |
| Isocora: $V$ costante | $P/T$ costante | $0$ | $nC_V\Delta T$ | $nC_V\Delta T$ |
| Isobara: $P$ costante | $V/T$ costante | $P\Delta V=nR\Delta T$ | $nC_V\Delta T$ | $nC_P\Delta T$ |
| Isoterma reversibile | $PV$ costante | $nRT\ln(V_f/V_i)$ | $0$ | $L$ |
| Adiabatica reversibile | $PV^\gamma$ costante | $nC_V(T_i-T_f)$ | $nC_V\Delta T$ | $0$ |

Per l'adiabatica reversibile valgono anche:

$$
TV^{\gamma-1}=\text{costante},\qquad
L=\frac{P_iV_i-P_fV_f}{\gamma-1}
$$

Espandendosi adiabaticamente il gas si raffredda; comprimendosi si riscalda. Le leggi di Poisson richiedono un'adiabatica **reversibile** e $\gamma$ costante.

## Gas reali

L'equazione di van der Waals introduce correzioni per attrazioni intermolecolari e volume proprio delle molecole:

$$
\left(P+a\frac{n^2}{V^2}\right)(V-nb)=nRT
$$

$a$ descrive le attrazioni, $b$ il volume escluso. Per gas poco densi le correzioni diventano piccole e si recupera $PV=nRT$.

## Esercizi svolti

### 1. Pistone collegato a una molla

**Traccia.** Un gas biatomico di massa molare $32$ g/mol è contenuto in un cilindro con pistone di area $S=500$ cm². Inizialmente $V_0=10$ L, $P_0=1$ atm, $T_0=-20\,^{\circ}\mathrm C$. Scaldandosi fino a $27\,^{\circ}\mathrm C$, il pistone sale di $h=1$ cm. Trovare massa, volume e pressione finali, costante elastica, lavoro e calore assorbito.

**Soluzione.** Si trascurano massa e attrito del pistone; la molla inizialmente non esercita forza e la pressione esterna è $P_0$.

$$
n=\frac{P_0V_0}{RT_0}\simeq0.481\,\mathrm{mol},\qquad m=nM\simeq15.4\,\mathrm g
$$

$$
V_f=V_0+Sh=10.5\,\mathrm L,\qquad
P_f=P_0\frac{V_0T_f}{V_fT_0}\simeq1.129\,\mathrm{atm}
$$

L'equilibrio finale impone $P_fS=P_0S+kh$:

$$
k=\frac{(P_f-P_0)S}{h}\simeq6.55\cdot10^4\,\mathrm{N/m}
$$

Il lavoro comprende quello contro l'atmosfera e l'energia immagazzinata nella molla:

$$
L=P_0Sh+\frac12kh^2\simeq53.9\,\mathrm J
$$

$$
\Delta U=n\frac52R(T_f-T_0)\simeq470.3\,\mathrm J,
\qquad Q=\Delta U+L\simeq524.2\,\mathrm J
$$

### 2. Raffreddamento a pressione costante

**Traccia.** Un gas biatomico a $320$ K occupa $5$ L a $1$ atm. Si sottraggono lentamente $20$ cal mantenendo costante la pressione. Trovare temperatura e volume finali, lavoro e variazione di energia interna.

**Soluzione.** $Q=-20\cdot4.184=-83.68$ J; $n=P_0V_0/(RT_0)\simeq0.1904$ mol.

$$
\Delta T=\frac{Q}{n(7R/2)}\simeq-15.10\,\mathrm K,
\qquad T_f\simeq304.90\,\mathrm K
$$

$$
V_f=V_0\frac{T_f}{T_0}\simeq4.764\,\mathrm L
$$

$$
L=nR\Delta T=\frac27Q\simeq-23.91\,\mathrm J,
\qquad \Delta U=\frac57Q\simeq-59.77\,\mathrm J
$$

> [!note] Correzione alle slide
> La variazione di energia interna riportata come $-72$ J non è coerente con i dati: risulta circa $-60$ J.

### 3. Trasformazione lineare nel piano $P$-$V$

**Traccia.** Due moli di gas ideale a $273$ K subiscono una trasformazione reversibile rappresentata da un segmento: il volume raddoppia e la pressione si dimezza. Quanto calore assorbono?

**Soluzione.** $P_fV_f=P_iV_i$, quindi $T_f=T_i$ e $\Delta U=0$. Il lavoro è l'area del trapezio sotto il segmento:

$$
Q=L=\frac{P_i+P_f}{2}(V_f-V_i)
=\frac34P_iV_i=\frac34nRT_i\simeq3.40\cdot10^3\,\mathrm J
$$

La temperatura iniziale e finale è uguale, ma **la trasformazione non è isoterma**: nei punti intermedi può cambiare.

## Domande di ripasso

1. **Quanto pesa una mole?** Una massa pari alla massa molare $M$ della sostanza.
2. **Se la pressione triplica e il volume diventa un terzo, cambia la temperatura?** No: $PV$ resta costante.
3. **Come sono legati $C_P$ e $C_V$?** $C_P=C_V+R$.

Fonte: slide della lezione 38, `INIG17_2417a_38(1).pdf`. Risultati ricalcolati con unità SI.
