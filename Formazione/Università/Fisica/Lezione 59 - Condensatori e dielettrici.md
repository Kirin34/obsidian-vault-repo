## Dielettrici

I **dielettrici** sono materiali isolanti: le cariche non si muovono liberamente come nei conduttori, ma possono spostarsi leggermente o orientarsi quando è applicato un campo elettrico. Si considerano qui materiali omogenei e isotropi.

La costante dielettrica relativa è

$$\varepsilon_r=\frac{\varepsilon}{\varepsilon_0}$$

dove $\varepsilon_0$ è la permittività del vuoto e $\varepsilon$ quella del materiale.

## Condensatore riempito di dielettrico

Per un condensatore piano con area delle armature $A$ e distanza $d$:

$$C_0=\varepsilon_0\frac{A}{d},\qquad C=\varepsilon\frac{A}{d}=\varepsilon_r C_0$$

Inserendo il dielettrico, la capacità aumenta di un fattore $\varepsilon_r$. A carica fissata, diminuisce la differenza di potenziale:

$$\Delta V=\frac{Q}{C},\qquad E=\frac{\Delta V}{d}=\frac{Q}{\varepsilon A}$$

Quindi, rispetto al vuoto e a parità di carica, $E=E_0/\varepsilon_r$.

## Energia elettrostatica

Le forme equivalenti dell’energia immagazzinata sono

$$U=\frac{1}{2}Q\Delta V=\frac{Q^2}{2C}=\frac{1}{2}C(\Delta V)^2$$

La densità di energia nel dielettrico è

$$u=\frac{U}{Ad}=\frac{1}{2}\varepsilon E^2$$

**Attenzione al vincolo:** se $Q$ resta costante, l’aumento di $C$ riduce $U$; se resta costante la tensione, $U=\frac12 C(\Delta V)^2$ aumenta.

## Dielettrico che riempie solo parte dello spazio

Se una lastra di spessore $s$ riempie tutta l’area ma non tutta la distanza $d$, il sistema equivale a due condensatori in serie: uno con dielettrico e uno con vuoto.

$$C=\frac{\varepsilon_0 A}{(d-s)+\frac{s}{\varepsilon_r}}$$

Se invece si inserisce una lamina **metallica** di spessore $h$, il campo all’interno del metallo è nullo e la distanza efficace diventa $d-h$:

$$C'=\varepsilon_0\frac{A}{d-h}$$

La lamina è attratta nel condensatore. A carica fissata, l’energia diminuisce; la diminuzione è il lavoro compiuto dal campo elettrico.

## Rigidità dielettrica

La **rigidità dielettrica** è il valore massimo del campo che un isolante può sostenere senza scaricarsi e perdere le sue proprietà isolanti. Dipende dal materiale e dalle condizioni delle superfici. Per l’aria è circa $3\,\text{MV/m}$.

Per evitare che un singolo condensatore superi il proprio limite, si possono collegare più condensatori in serie: la tensione complessiva si ripartisce tra gli elementi.

## Esercizio: condensatori in parallelo e inserimento di un dielettrico

Due condensatori hanno $C_1=2\,\mu\text{F}$ e $C_2=4\,\mu\text{F}$ e sono collegati in parallelo. La carica totale è $Q=4\,\mu\text{C}$. Nel secondo si inserisce un dielettrico con $\varepsilon_r=2.5$; il sistema è isolato, quindi $Q$ totale si conserva.

La capacità finale del secondo condensatore è $C'_2=\varepsilon_r C_2=10\,\mu\text{F}$. Pertanto

$$C_{\text{tot},f}=C_1+C'_2=12\,\mu\text{F},\qquad V_f=\frac{Q}{C_{\text{tot},f}}=\frac{1}{3}\,\text{V}$$

Essendo in parallelo, i condensatori hanno la stessa tensione:

$$Q_{1,f}=C_1V_f=\frac{2}{3}\,\mu\text{C},\qquad Q_{2,f}=C'_2V_f=\frac{10}{3}\,\mu\text{C}$$

L’energia iniziale e finale sono

$$U_i=\frac{Q^2}{2(C_1+C_2)}=1.33\,\mu\text{J},\qquad U_f=\frac{Q^2}{2(C_1+C'_2)}=0.67\,\mu\text{J}$$

$$\Delta U=U_f-U_i\simeq-0.67\,\mu\text{J}$$

La diminuzione di energia è coerente con l’attrazione del dielettrico verso l’interno del condensatore.
