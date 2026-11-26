## Trasporto di energia

Un'onda meccanica trasferisce energia attraverso il mezzo mentre gli elementi materiali oscillano localmente. L'energia comprende un contributo cinetico e uno elastico.

## Potenza su una corda

Per un'onda progressiva armonica $y=A\sin(kx-\omega t)$ su una corda ideale di tensione $\tau$ e densità lineare $\mu$:

$$
P(x,t)=-\tau\frac{\partial y}{\partial x}\frac{\partial y}{\partial t}
=\tau k\omega A^2\cos^2(kx-\omega t)
$$

Poiché la media di $\cos^2$ su un periodo è $1/2$ e $v=\sqrt{\tau/\mu}$:

$$
\overline P=\frac12\mu v\omega^2A^2
$$

La densità lineare media di energia è:

$$
\overline u_L=\frac12\mu\omega^2A^2,\qquad
\overline P=\overline u_Lv
$$

$u_L$ si misura in J/m e la potenza in W. A parità di mezzo e frequenza, raddoppiare l'ampiezza quadruplica la potenza.

## Intensità di un'onda

L'intensità è la potenza media che attraversa l'unità di area perpendicolare alla propagazione:

$$
I=\frac{\overline P}{S},\qquad [I]=\mathrm{W/m^2}
$$

Per un'onda armonica longitudinale piana, con ampiezza di spostamento $A$:

$$
\overline u=\frac12\rho\omega^2A^2,\qquad
I=\overline uv=\frac12\rho v\omega^2A^2
$$

In termini di ampiezza della pressione $p_m$:

$$
I=\frac{p_m^2}{2\rho v}
$$

La densità volumica di energia $u$ è in J/m³. In una propagazione bidimensionale si considera invece potenza per unità di lunghezza; in una dimensione si usa direttamente la potenza trasportata.

## Onde sferiche

Una sorgente puntiforme isotropa di potenza costante $P_0$, senza assorbimento, distribuisce la stessa potenza su sfere di area crescente:

$$
I(r)=\frac{P_0}{4\pi r^2}
$$

$$
\frac{I_2}{I_1}=\left(\frac{r_1}{r_2}\right)^2
$$

Raddoppiando la distanza, l'intensità diventa un quarto. Poiché $I\propto A^2$, l'ampiezza diminuisce come $1/r$.

## Livello sonoro e decibel

L'intervallo convenzionale delle frequenze udibili è circa $20$ Hz - $20$ kHz; sotto si parla di infrasuoni, sopra di ultrasuoni.

Il livello d'intensità sonora è:

$$
\beta=10\log_{10}\frac I{I_0},\qquad I_0=10^{-12}\,\mathrm{W/m^2}
$$

$\beta$ si misura in decibel, dB. La relazione inversa è:

$$
I=I_0\,10^{\beta/10}
$$

| Variazione | Effetto sul livello |
| --- | --- |
| Intensità moltiplicata per 10 | $+10$ dB |
| Intensità raddoppiata | Circa $+3.01$ dB |
| Distanza raddoppiata da sorgente sferica | Circa $-6.02$ dB |

Per confrontare due intensità:

$$
\beta_2-\beta_1=10\log_{10}\frac{I_2}{I_1}
$$

I decibel non si sommano direttamente: per sorgenti indipendenti si sommano prima le intensità.

Nelle stime degli esercizi viene adottata $I=1$ W/m², corrispondente a $120$ dB, come soglia convenzionale del dolore. È un riferimento del modello, non una soglia di sicurezza per l'esposizione.

## Caratteri del suono

| Carattere | Collegamento fisico |
| --- | --- |
| Intensità percepita | Intensità fisica e sensibilità dell'ascolto |
| Altezza o tono | Frequenza: bassa = grave, alta = acuta |
| Timbro | Forma d'onda e contenuto di armoniche |

Un'ottava corrisponde a un rapporto di frequenze pari a 2. Due strumenti possono produrre la stessa fondamentale e avere timbri diversi.

## Esercizi svolti

### 1. Intensità a due distanze

**Traccia.** Una sorgente isotropa emette $10$ W. Trovare intensità e livello sonoro a $3$ e $6$ m.

**Soluzione.** Si usano $I=P_0/(4\pi r^2)$ e $\beta=10\log_{10}(I/I_0)$.

| Distanza | Intensità | Livello |
| --- | --- | --- |
| $3$ m | $8.84\cdot10^{-2}$ W/m² | $109.5$ dB |
| $6$ m | $2.21\cdot10^{-2}$ W/m² | $103.4$ dB |

La differenza è circa $6$ dB, coerentemente con il raddoppio della distanza.

### 2. Microfono e potenza intercettata

**Traccia.** Una sorgente puntiforme isotropa emette $30$ W. Un microfono è posto a $200$ m e ha area efficace $0.750$ cm², perpendicolare ai raggi. Trovare intensità, potenza intercettata e distanza alla quale l'intensità scende a $1$ W/m².

**Soluzione.**

$$
I=\frac{30}{4\pi(200)^2}\simeq5.97\cdot10^{-5}\,\mathrm{W/m^2}
$$

Convertendo $S=7.50\cdot10^{-5}$ m²:

$$
P_{\mathrm{mic}}=IS\simeq4.48\cdot10^{-9}\,\mathrm W
$$

La distanza richiesta dal riferimento convenzionale dell'esercizio è:

$$
r=\sqrt{\frac{30}{4\pi\cdot1}}\simeq1.55\,\mathrm m
$$

Per $r>1.55$ m il modello fornisce $I<1$ W/m².

## Ripasso rapido

- Intensità: potenza media per unità di area.
- A mezzo e frequenza fissati, $I\propto A^2$.
- Onda sferica senza dissipazione: $I\propto1/r^2$.
- Decibel: scala logaritmica riferita a $I_0$.

Fonte: `INIG17_2417a_47.pdf`.
