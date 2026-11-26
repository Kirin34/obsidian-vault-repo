## Formule da ricordare

Convenzione: $Q>0$ se assorbito dal gas, $L>0$ se compiuto dal gas.

$$
PV=nRT,\qquad \Delta U=Q-L=nC_V\Delta T,\qquad C_P-C_V=R
$$

$T$ va espressa in kelvin. Con $R=8.314$ J/(mol K), usare Pa e m³.

| Gas | $C_V$ | $C_P$ | $\gamma$ |
| --- | --- | --- | --- |
| Monoatomico | $3R/2$ | $5R/2$ | $5/3$ |
| Biatomico, vibrazioni trascurate | $5R/2$ | $7R/2$ | $7/5$ |

## Trasformazioni notevoli

| Tipo | Vincolo | Lavoro | Calore |
| --- | --- | --- | --- |
| Isocora | $V$ costante | $L=0$ | $Q=\Delta U=nC_V\Delta T$ |
| Isobara | $P$ costante | $L=P\Delta V=nR\Delta T$ | $Q=nC_P\Delta T$ |
| Isoterma di gas ideale, reversibile | $T$ costante | $L=nRT\ln(V_f/V_i)$ | $Q=L$, $\Delta U=0$ |
| Adiabatica | $Q=0$ | $L=-\Delta U$ | $0$ |
| Ciclo | Stato finale uguale all'iniziale | $L_{\mathrm{netto}}=Q_{\mathrm{netto}}$ | $\Delta U=0$ |

Per un'adiabatica **reversibile**, con $\gamma$ costante:

$$
PV^\gamma=\text{costante},\qquad TV^{\gamma-1}=\text{costante}
$$

## Macchine termiche e frigoriferi

Per una macchina termica, con $Q_h$ assorbito e $Q_c$ ceduto entrambi espressi come moduli positivi:

$$
L=Q_h-Q_c,\qquad \eta=\frac{L}{Q_h}=1-\frac{Q_c}{Q_h}
$$

Per Carnot:

$$
\eta_C=1-\frac{T_c}{T_h}
$$

Il frigorifero assorbe lavoro per trasferire calore dalla sorgente fredda alla calda:

$$
\mathrm{COP}_{\mathrm{frigo}}=\frac{Q_c}{L_{\mathrm{in}}},\qquad
\mathrm{COP}_{\mathrm{frigo,C}}=\frac{T_c}{T_h-T_c}
$$

## Reversibilità ed entropia

Un processo reversibile può essere invertito ripristinando sistema e ambiente senza effetti residui. Richiede assenza di dissipazione e differenze infinitesime delle grandezze che provocano gli scambi: essere lento, da solo, non basta.

$$
\Delta S=\int_i^f\frac{\delta Q_{\mathrm{rev}}}{T}
$$

Per un gas ideale a calori molari costanti:

$$
\Delta S=nC_V\ln\frac{T_f}{T_i}+nR\ln\frac{V_f}{V_i}
=nC_P\ln\frac{T_f}{T_i}-nR\ln\frac{P_f}{P_i}
$$

L'entropia è una funzione di stato: queste relazioni valgono fra gli stessi stati anche se la trasformazione reale è irreversibile.

Per il sistema complessivo isolato:

$$
\Delta S_{\mathrm{tot}}\geq0
$$

L'uguaglianza vale nei processi reversibili. In un ciclo $\Delta S$ del fluido è zero, ma quella dell'ambiente può aumentare.

## Esercizi svolti

### 1. Macchina di Carnot

**Traccia.** Due moli compiono un ciclo di Carnot fra $227\,^{\circ}\mathrm C$ e $127\,^{\circ}\mathrm C$, assorbendo $13000$ J nell'isoterma calda. Trovare rendimento, lavoro per ciclo e rapporto dei volumi nell'espansione isoterma.

**Soluzione.** $T_h=500.15$ K e $T_c=400.15$ K.

$$
\eta=1-\frac{400.15}{500.15}\simeq0.200=20.0\%
$$

$$
L=\eta Q_h\simeq2.60\,\mathrm{kJ}
$$

Nell'isoterma $Q_h=nRT_h\ln(V_f/V_i)$:

$$
\frac{V_f}{V_i}=\exp\left(\frac{Q_h}{nRT_h}\right)\simeq4.77
$$

### 2. Riscaldamento irreversibile dell'idrogeno

**Traccia.** $20$ g di idrogeno $\mathrm H_2$, massa molare $2$ g/mol, sono riscaldati a pressione costante $1.01\cdot10^5$ Pa da $30$ a $40\,^{\circ}\mathrm C$, mediante una sorgente a $50\,^{\circ}\mathrm C$. Trovare moli, lavoro, variazioni di energia interna e di entropia del gas e dell'universo.

**Soluzione.** $n=20/2=10$ mol; $T_i=303.15$ K, $T_f=313.15$ K, $T_s=323.15$ K. Il gas è biatomico.

$$
L=P_{\mathrm{est}}(V_f-V_i)=nR(T_f-T_i)=831.4\,\mathrm J
$$

$$
\Delta U=n\frac52R\Delta T=2078.5\,\mathrm J
$$

$$
Q=\Delta U+L=n\frac72R\Delta T=2909.9\,\mathrm J
$$

L'entropia del gas si calcola dagli stati estremi:

$$
\Delta S_{\mathrm{gas}}=n\frac72R\ln\frac{313.15}{303.15}\simeq9.444\,\mathrm{J/K}
$$

La sorgente perde il calore assorbito dal gas:

$$
\Delta S_{\mathrm{sorgente}}=-\frac{Q}{T_s}\simeq-9.005\,\mathrm{J/K}
$$

$$
\Delta S_{\mathrm{universo}}\simeq0.439\,\mathrm{J/K}>0
$$

La differenza finita di temperatura rende irreversibile lo scambio. Si considera il processo interrotto quando il gas raggiunge $40\,^{\circ}\mathrm C$.

> [!note] Correzione numerica
> Il lavoro di $909$ J nelle slide deriva dall'arrotondamento anticipato dei volumi. Usando direttamente $nR\Delta T$ si ottiene circa $831$ J.

### 3. Energia cinetica traslazionale

**Traccia.** Trovare l'energia traslazionale per molecola e per mole a $0$ e $100\,^{\circ}\mathrm C$.

**Soluzione.** $\langle K\rangle=3k_BT/2$; $E_{\mathrm{mol}}=3RT/2$.

| Temperatura | Per molecola | Per mole |
| --- | --- | --- |
| $273.15$ K | $5.66\cdot10^{-21}$ J | $3.41$ kJ/mol |
| $373.15$ K | $7.73\cdot10^{-21}$ J | $4.65$ kJ/mol |

### 4. Compressione adiabatica di ripasso

**Traccia.** Gas da $1$ bar, $10^6$ L, $273.15$ K a $10^5$ bar e $10^3$ L, mediante adiabatica reversibile. Trovare tipo di gas, temperatura, moli ed effetti sulle velocità.

**Soluzione.**

$$
\gamma=\frac{\ln(10^5)}{\ln(10^3)}=\frac53
$$

Quindi gas monoatomico nel modello adottato. Si ottengono:

$$
T_f=27315\,\mathrm K,\qquad n\simeq4.40\cdot10^4\,\mathrm{mol}
$$

L'energia traslazionale per mole passa da $3.41$ a $341$ kJ/mol; $v_{\mathrm{rms},f}^2/v_{\mathrm{rms},i}^2=100$ e $v_{\mathrm{rms},f}/v_{\mathrm{rms},i}=10$.

## Metodo per gli esercizi

1. Convertire temperature, pressioni e volumi nelle unità corrette.
2. Identificare la trasformazione e il vincolo.
3. Usare $PV=nRT$ per gli stati e il primo principio per gli scambi.
4. Per l'entropia, distinguere sistema e ambiente.
5. Controllare segni e bilancio $Q=\Delta U+L$.

Fonte: `INIG17_2417a_42.pdf`.
