## Tre meccanismi di trasmissione

Il calore si trasferisce spontaneamente dalle zone più calde a quelle più fredde.

| Meccanismo | Come avviene | Esempio |
| --- | --- | --- |
| Conduzione | Trasferimento microscopico di energia senza trasporto macroscopico di materia | Cucchiaio metallico che si scalda |
| Convezione | Trasporto di energia attraverso il movimento di un fluido | Correnti nell'acqua riscaldata |
| Irraggiamento | Emissione e assorbimento di onde elettromagnetiche, anche nel vuoto | Calore ricevuto dal Sole |

La **potenza termica** è il calore trasferito nell'unità di tempo:

$$
\dot Q=\frac{dQ}{dt},\qquad [\dot Q]=\mathrm W=\mathrm{J/s}
$$

Se la potenza è costante, $Q=\dot Q\,\Delta t$.

## Conduzione: legge di Fourier

In una dimensione:

$$
\dot Q=-kS\frac{\partial T}{\partial x}
$$

$k$ è la **conducibilità termica**, in W/(m K); $S$ è l'area attraversata dal calore. Il segno meno indica che il flusso è diretto verso temperature decrescenti.

I metalli hanno generalmente conducibilità elevata; gas e materiali isolanti hanno conducibilità bassa.

### Equazione del calore

Per materiale omogeneo, proprietà costanti e senza sorgenti interne:

$$
\frac{\partial T}{\partial t}
=\frac{k}{\rho c}\frac{\partial^2T}{\partial x^2}
=\alpha\frac{\partial^2T}{\partial x^2}
$$

$\rho$ è la densità, $c$ il calore specifico e $\alpha=k/(\rho c)$ la diffusività termica, in m²/s. Una diffusività piccola corrisponde a una propagazione lenta delle variazioni di temperatura.

### Parete piana in regime stazionario

In regime stazionario la temperatura in ciascun punto non cambia nel tempo, ma il calore continua a fluire. Per una parete di spessore $\ell$, estremi a $T_1>T_2$ e $k$ costante:

$$
T(x)=T_1-\frac{T_1-T_2}{\ell}x
$$

$$
\dot Q=\frac{kS}{\ell}(T_1-T_2)=K(T_1-T_2)
$$

La **conduttanza** $K=kS/\ell$ si misura in W/K. La resistenza termica è:

$$
R_{\mathrm{th}}=\frac{\ell}{kS}=\frac1K
$$

Più la parete è spessa, meno calore trasmette; aumentando superficie o conducibilità, la potenza aumenta.

### Materiali diversi in serie

A regime la stessa potenza attraversa tutti gli strati. Le resistenze si sommano:

$$
\dot Q=\frac{T_1-T_2}{\displaystyle\sum_i\frac{\ell_i}{k_iS}}
$$

Per due strati, la temperatura all'interfaccia è:

$$
T_0=\frac{(k_1/\ell_1)T_1+(k_2/\ell_2)T_2}{k_1/\ell_1+k_2/\ell_2}
$$

Due conduttori identici affiancati, collegati alle stesse temperature, trasmettono invece una potenza totale doppia.

## Convezione

Nella convezione naturale il fluido caldo si dilata, diventa meno denso e sale per la spinta di Archimede. Il fluido più freddo scende, formando correnti. Nella convezione forzata il moto è prodotto, per esempio, da una ventola o pompa.

Per uno scambio fra solido e fluido si usa la relazione approssimata:

$$
\dot Q=hS(T_s-T_f)
$$

$h$ è il coefficiente di scambio convettivo, in W/(m² K), e dipende da fluido, velocità e geometria. La formula esprime la potenza ceduta dal solido se $T_s>T_f$.

## Irraggiamento: Stefan-Boltzmann

La potenza emessa da una superficie è:

$$
P_{\mathrm{em}}=\varepsilon\sigma ST^4,
\qquad \sigma\simeq5.67\cdot10^{-8}\,\mathrm{W/(m^2K^4)}
$$

- $0\leq\varepsilon\leq1$ è l'emissività.
- Un **corpo nero** ha $\varepsilon=1$.
- Un **corpo grigio** è un modello con emissività inferiore a 1, assunta indipendente dalla lunghezza d'onda.
- Le temperature vanno espresse **in kelvin**.

Per un corpo grigio circondato da un grande ambiente assimilabile a una cavità nera:

$$
P_{\mathrm{netta,uscente}}=\varepsilon\sigma S(T^4-T_{\mathrm{amb}}^4)
$$

Se il risultato è negativo, il corpo riceve energia netta. All'equilibrio il corpo continua a emettere e assorbire, ma il bilancio è nullo.

Per due grandi superfici grigie parallele affacciate, di area uguale, con effetti di bordo trascurabili:

$$
P_{1\to2}=F\sigma S(T_1^4-T_2^4),\qquad
F=\frac1{1/\varepsilon_1+1/\varepsilon_2-1}
$$

Qui $F$ è il fattore complessivo di scambio usato nelle slide, comprensivo delle emissività.

## Isolamento: thermos e criostati

| Scambio da ridurre | Soluzione |
| --- | --- |
| Conduzione | Materiali con $k$ piccolo, supporti lunghi e sottili |
| Convezione e conduzione attraverso il gas | Intercapedine sotto vuoto |
| Irraggiamento | Superfici riflettenti a bassa emissività |

Il vuoto non elimina l'irraggiamento né la conduzione attraverso i supporti solidi.

## Esercizi svolti

### 1. Spessore del ghiaccio su uno stagno

**Traccia.** Profondità totale acqua + ghiaccio $H=1.4$ m; superficie a $-5\,^{\circ}\mathrm C$, fondo a $4\,^{\circ}\mathrm C$. Le conducibilità sono $k_g=1.7$ e $k_a=0.5$ W/(m K). Trovare lo spessore del ghiaccio nel modello stazionario per conduzione.

**Soluzione.** L'interfaccia acqua-ghiaccio è a $0\,^{\circ}\mathrm C$. Indicando con $x$ lo spessore del ghiaccio, si uguagliano le potenze per unità di area:

$$
\frac{1.7\cdot5}{x}=\frac{0.5\cdot4}{1.4-x}
\quad\Rightarrow\quad x=\frac{8.5\cdot1.4}{8.5+2}\simeq1.13\,\mathrm m
$$

### 2. Scambio radiativo di una sfera

**Traccia.** Sfera di raggio $0.500$ m, temperatura $27\,^{\circ}\mathrm C$ ed emissività $0.850$, circondata da un grande ambiente a $77\,^{\circ}\mathrm C$. Calcolare potenze emessa, assorbita e netta.

**Soluzione.** $S=4\pi r^2=\pi$ m², $T_s=300.15$ K, $T_a=350.15$ K. Nel modello di ambiente nero e superficie grigia:

$$
P_{\mathrm{em}}=\varepsilon\sigma ST_s^4\simeq1.23\,\mathrm{kW}
$$

$$
P_{\mathrm{ass}}=\varepsilon\sigma ST_a^4\simeq2.28\,\mathrm{kW}
$$

$$
P_{\mathrm{netta,entrante}}=P_{\mathrm{ass}}-P_{\mathrm{em}}\simeq1.05\,\mathrm{kW}
$$

### 3. Radiatore di un satellite

**Traccia.** Radiatore con $S=1.0$ m² ed emissività $0.9$, a $45$ K, rivolto verso lo spazio profondo a temperatura effettiva $7.0$ K. Quale potenza massima può smaltire mantenendosi a $45$ K?

**Soluzione.** Trascurando altri apporti termici:

$$
P_{\max}=0.9\sigma(45^4-7^4)\simeq0.209\,\mathrm W
$$

### 4. Ripasso: gas monoatomico a volume costante

**Traccia.** Gas a $10\,^{\circ}\mathrm C$, $100$ kPa e $2.50$ m³, riscaldato a volume costante fino a $300$ kPa. Trovare calore assorbito e variazione di energia interna.

**Soluzione.** $T_f=3T_i=849.45$ K; $L=0$.

$$
Q=\Delta U=\frac32V(P_f-P_i)=750\,\mathrm{kJ}
$$

### 5. Ripasso: gas biatomico a pressione costante

**Traccia.** Gas a $0\,^{\circ}\mathrm C$, $100$ kPa e $0.50$ m³. Riscaldandolo a pressione costante il volume raddoppia. Trovare $Q$, $L$ e $\Delta U$.

**Soluzione.** $T_f=2T_i=546.30$ K.

$$
L=P(V_f-V_i)=50\,\mathrm{kJ}
$$

$$
\Delta U=\frac52P(V_f-V_i)=125\,\mathrm{kJ},
\qquad Q=\Delta U+L=175\,\mathrm{kJ}
$$

> [!note] Correzioni alle slide
> Nei due esercizi precedenti alcuni risultati risentono di refusi nella costante $R$. I valori coerenti con i dati sono $750$ kJ per l'isocora e $125$, $175$ kJ per energia interna e calore dell'isobara.

### 6. Ripasso: compressione isoterma

**Traccia.** Ossigeno inizialmente a $0\,^{\circ}\mathrm C$, $1$ bar e $22.4$ L, compresso reversibilmente fino a $16.8$ L. Trovare il lavoro dell'agente esterno.

**Soluzione.** $nRT=P_iV_i=2240$ J. Il lavoro del gas è negativo:

$$
L=P_iV_i\ln\frac{V_f}{V_i}\simeq-644.4\,\mathrm J
$$

Quindi $L_{\mathrm{est}}\simeq+644.4$ J, $\Delta U=0$ e $Q=L$. Il valore differisce leggermente da quello delle slide per l'uso coerente dei dati iniziali.

### 7. Ripasso: compressione adiabatica reversibile

**Traccia.** Gas con $\gamma=1.4$, inizialmente a $1.2$ bar, $4.3$ L e $310$ K, compresso fino a $0.76$ L. Trovare $P_f$ e $T_f$.

**Soluzione.**

$$
P_f=P_i\left(\frac{V_i}{V_f}\right)^\gamma\simeq13.6\,\mathrm{bar}
$$

$$
T_f=T_i\left(\frac{V_i}{V_f}\right)^{\gamma-1}\simeq620\,\mathrm K
$$

### 8. Ripasso: riconoscere il gas

**Traccia.** Compressione adiabatica reversibile da $P_i=1$ bar, $V_i=10^6$ L, $T_i=0\,^{\circ}\mathrm C$ a $P_f=10^5$ bar e $V_f=10^3$ L. Trovare tipo di gas, temperatura finale, moli ed energia cinetica traslazionale per mole prima e dopo.

**Soluzione.**

$$
\gamma=\frac{\ln(P_f/P_i)}{\ln(V_i/V_f)}=\frac53
$$

Nel modello studiato il gas è **monoatomico**.

$$
T_f=T_i\frac{P_fV_f}{P_iV_i}=27315\,\mathrm K,
\qquad n=\frac{P_iV_i}{RT_i}\simeq4.40\cdot10^4\,\mathrm{mol}
$$

$$
E_{\mathrm{tr,mol}}=\frac32RT:
\quad E_i\simeq3.41\,\mathrm{kJ/mol},\quad E_f\simeq341\,\mathrm{kJ/mol}
$$

Questi risultati seguono l'ipotesi ideale a $\gamma$ costante assegnata nell'esercizio.

## Domande di ripasso

1. **Affiancando una seconda trave conduttrice identica, cosa cambia?** La potenza totale raddoppia.
2. **Quanto emette un corpo di $1$ m², $\varepsilon=0.4$, a $300$ K?** $P=\varepsilon\sigma ST^4\simeq183.7$ W.
3. **Come si limita la convezione in un thermos?** Creando il vuoto nell'intercapedine.

Fonte: slide della lezione 39, `INIG17_2417a_39.pdf`. Esercizi ricalcolati con unità coerenti.
