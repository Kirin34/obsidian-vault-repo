## 1. Sistemi termodinamici

Un **sistema macroscopico** è un sistema fisico costituito da un elevato numero di componenti microscopici, che può essere studiato attraverso grandezze osservabili senza analizzare ogni singola particella.

Le principali **variabili termodinamiche**, dette anche **parametri di stato**, sono:
- Pressione (P)
- Volume (V)
- Temperatura (T)
- Densità (ρ)

Un **sistema termodinamico** è un sistema macroscopico descritto mediante i propri parametri di stato.

L'**ambiente circostante** comprende i sistemi esterni con cui il sistema studiato può interagire.

## 2. Classificazione dei sistemi

| Sistema | Scambia materia? | Scambia energia? |
|---|---|---|
| Aperto | Sì | Sì |
| Chiuso | No | Può scambiarla |
| Isolato | No | No |

Le **sorgenti** sono i sistemi con cui un sistema non isolato scambia energia.

## 3. Equilibrio termodinamico

Lo stato del sistema è individuato dai valori dei parametri di stato.

Uno **stato stazionario** presenta parametri costanti nel tempo.

Per avere **equilibrio termodinamico** devono sussistere contemporaneamente:

1. **Equilibrio meccanico:** le forze esercitate dal sistema e dall'ambiente sono bilanciate.
2. **Equilibrio termico:** tutte le parti del sistema e l'ambiente hanno la stessa temperatura.
3. **Equilibrio chimico:** non avvengono reazioni che modificano la composizione relativa del sistema.

Un sistema isolato, lasciato per un tempo sufficientemente lungo, raggiunge l'equilibrio termodinamico.

## 4. Calore

Il **calore (Q)** è energia trasferita tra sistemi a causa di una differenza di temperatura.

Due corpi a temperature differenti, messi a contatto, tendono a raggiungere l'equilibrio termico.

**Convenzione dei segni:**
- Q > 0: calore assorbito dal sistema.
- Q < 0: calore ceduto dal sistema.

Il calore è una grandezza scalare.

**Unità di misura:**
- Sistema Internazionale: joule (J).
- Unità tradizionale: caloria (cal).

Una caloria è il calore da sottrarre a 1 g d'acqua per raffreddarla da 15,5 °C a 14,5 °C.

## 5. Calore latente

Durante una transizione di fase, il calore scambiato può modificare lo stato fisico della sostanza senza modificarne la temperatura.

**Esempio:** una miscela di acqua e ghiaccio a 0 °C assorbe calore, ma resta a 0 °C finché tutto il ghiaccio non si è sciolto.

La relazione fondamentale è:

$$Q = Lm$$

Dove:
- Q = calore scambiato
- L = calore latente specifico
- m = massa

**Unità SI di L:** J/kg.

Il calore latente dipende dalla sostanza e dalla trasformazione.

- **Fusione:** solido → liquido, assorbimento di calore.
- **Solidificazione:** liquido → solido, cessione di calore.
- **Evaporazione:** liquido → gas, assorbimento di calore.
- **Condensazione:** gas → liquido, cessione di calore.

### Calorimetro a ghiaccio

Il calorimetro a ghiaccio permette di misurare il calore scambiato attraverso la massa di ghiaccio che fonde.

$$Q = L_f m$$

## 6. Capacità termica e calore specifico

La **capacità termica (C)** indica il calore necessario per variare di un grado la temperatura di un sistema.

$$C = \frac{Q}{\Delta T}$$

Quindi:

$$Q = C\Delta T$$

La capacità termica dipende dalla massa del corpo.

Il **calore specifico (c)** è la capacità termica per unità di massa.

$$c = \frac{C}{m}$$

Di conseguenza:

$$C = mc$$

La legge fondamentale della termologia è:

$$\boxed{Q = mc\Delta T}$$

con:

$$\Delta T = T_f - T_i$$

Dove:
- Q = calore scambiato
- m = massa
- c = calore specifico
- T_f = temperatura finale
- T_i = temperatura iniziale

**Unità SI del calore specifico:** J/(kg·K).

Il calore specifico dipende dal materiale, non dalla massa del corpo.

Se la massa raddoppia, a parità di materiale e variazione di temperatura, raddoppia anche il calore necessario.

## 7. Equilibrio termico tra due corpi

Consideriamo due corpi inizialmente a temperature differenti:

- Corpo 1: massa m₁, calore specifico c₁, temperatura T₁.
- Corpo 2: massa m₂, calore specifico c₂, temperatura T₂.

Supponiamo T₁ < T₂.

Il corpo freddo assorbe calore:

$$Q_1 = m_1c_1(T_e-T_1)$$

Il corpo caldo cede calore:

$$Q_2 = m_2c_2(T_e-T_2)$$

Se non ci sono dispersioni verso l'ambiente:

$$Q_1+Q_2=0$$

Quindi:

$$m_1c_1(T_e-T_1)=-m_2c_2(T_e-T_2)$$

La **temperatura di equilibrio** è:

$$\boxed{T_e=\frac{m_1c_1T_1+m_2c_2T_2}{m_1c_1+m_2c_2}}$$

Se i corpi sono della stessa sostanza, c₁ = c₂:

$$\boxed{T_e=\frac{m_1T_1+m_2T_2}{m_1+m_2}}$$

La temperatura di equilibrio è compresa tra le due temperature iniziali.

## 8. Parametri intensivi ed estensivi

### Grandezze estensive
Dipendono dalla quantità di materia o dalle dimensioni del sistema e sono additive.

Esempi:
- Massa
- Volume

### Grandezze intensive
Non dipendono dalla dimensione del sistema e non sono additive.

Esempi:
- Temperatura
- Pressione
- Densità

In un sistema omogeneo e in equilibrio, una grandezza intensiva presenta lo stesso valore nel sistema intero e nelle sue parti.

Le **grandezze specifiche** si ottengono rapportando una grandezza estensiva alla massa o al volume.

Le **grandezze molari** sono riferite a una mole di sostanza.

## 9. Esercizio: calore specifico del rame

**Dati:**
- Massa rame: 1 kg
- Temperatura iniziale rame: 325 K
- Massa acqua: 1 kg
- Temperatura iniziale acqua: 290 K
- Temperatura di equilibrio: 293 K
- Calore specifico acqua: 1 cal/(g·K)

L'acqua assorbe calore, mentre il rame lo cede.

$$m_ac_a(T_e-T_a)=-m_rc_r(T_e-T_r)$$

Ricaviamo il calore specifico del rame:

$$c_r=\frac{m_ac_a(T_e-T_a)}{m_r(T_r-T_e)}$$

Sostituendo:

$$c_r=\frac{1\cdot1\cdot(293-290)}{1\cdot(325-293)}$$

$$\boxed{c_r\approx0,094\ \text{cal/(g·K)}}$$

## 10. Esercizio: raffreddamento e solidificazione dell'etanolo

Un campione di etanolo passa da gas a 78 °C a solido a -114 °C.

Il processo avviene in tre fasi.

**1. Condensazione del gas:**

$$Q_1=-L_{ev}m$$

**2. Raffreddamento del liquido:**

$$Q_2=mc(T_f-T_i)$$

**3. Solidificazione:**

$$Q_3=-L_{fus}m$$

Il calore totale è:

$$Q_{tot}=Q_1+Q_2+Q_3$$

Nelle slide il risultato riportato è:

$$\boxed{Q_{tot}=-177\ \text{cal}}$$

Il segno negativo indica che il sistema cede calore.

**Nota:** le unità dei calori latenti riportate nella slide risultano incoerenti con il risultato numerico; per ricostruire il calcolo occorre verificare le unità.

## 11. Calore specifico variabile con la temperatura

Quando il calore specifico dipende dalla temperatura, non si può usare direttamente un unico valore costante di c.

Si considera:

$$dQ=mc(T)dT$$

Integrando tra temperatura iniziale e finale:

$$\boxed{Q=m\int_{T_1}^{T_2}c(T)\,dT}$$

**Esercizio delle slide:**

$$c(T)=0,20+0,14T+0,023T^2$$

$$m=2,0\ \text{g},\quad T_1=5\,°C,\quad T_2=15\,°C$$

L'integrale diventa:

$$Q=m\left[0,20T+0,07T^2+\frac{0,023}{3}T^3\right]_5^{15}$$

Il risultato arrotondato è:

$$\boxed{Q\approx82\ \text{cal}}$$

## 12. Esercizio: metallo immerso in acqua

**Dati:**
- Contenitore metallico: 3,6 kg
- Acqua: 14 kg
- Metallo immerso: 1,8 kg
- Temperatura iniziale metallo: 180 °C
- Temperatura iniziale acqua e contenitore: 16 °C
- Temperatura finale: 18 °C
- Calore specifico acqua: 4190 J/(kg·K)

Il calore ceduto dal metallo caldo viene assorbito dall'acqua e dal contenitore.

$$Q_{metallo}+Q_{acqua}+Q_{contenitore}=0$$

Poiché il contenitore è dello stesso materiale del pezzo immerso:

$$c\,m_m(18-180)+c_a m_a(18-16)+c\,m_c(18-16)=0$$

Isolando c:

$$c=\frac{-c_am_a\Delta T_a}{m_m\Delta T_m+m_c\Delta T_a}$$

$$c=\frac{-4190\cdot14\cdot2}{1,8\cdot(-162)+3,6\cdot2}$$

$$\boxed{c\approx412\ \text{J/(kg·K)}}$$

## 13. Esercizio: ghiaccio nel caffè

**Dati:**
- Massa caffè: 130 g
- Temperatura iniziale caffè: 80 °C
- Massa ghiaccio: 12 g
- Temperatura iniziale ghiaccio: -10 °C
- Calore specifico acqua: 4190 J/(kg·K)
- Calore specifico ghiaccio: 2220 J/(kg·K)
- Calore latente di fusione: 333000 J/kg

Il ghiaccio attraversa tre trasformazioni.

**1. Riscaldamento da -10 °C a 0 °C:**

$$Q_1=m_gc_g(0-(-10))=266,4\ \text{J}$$

**2. Fusione a 0 °C:**

$$Q_2=m_gL_f=3996\ \text{J}$$

**3. Riscaldamento dell'acqua fusa:**

$$Q_3=m_gc_a(T_f-0)$$

Il caffè si raffredda:

$$Q_4=m_cc_a(T_f-80)$$

Bilancio energetico:

$$Q_1+Q_2+Q_3+Q_4=0$$

La temperatura finale è:

$$\boxed{T_f\approx66\,°C}$$

Quindi il caffè si raffredda di circa:

$$\boxed{\Delta T=80-66=14\,°C}$$

## 14. Formulario da ricordare

| Grandezza | Formula |
|---|---|
| Calore sensibile | $Q=mc\Delta T$ |
| Capacità termica | $C=Q/\Delta T$ |
| Calore specifico | $c=C/m$ |
| Calore latente | $Q=Lm$ |
| Bilancio termico isolato | $\sum Q_i=0$ |
| Equilibrio tra due corpi | $T_e=(m_1c_1T_1+m_2c_2T_2)/(m_1c_1+m_2c_2)$ |
| Stessa sostanza | $T_e=(m_1T_1+m_2T_2)/(m_1+m_2)$ |
| Calore specifico variabile | $Q=m\int_{T_1}^{T_2}c(T)dT$ |

## 15. Domande d'esame

**1. Qual è l'unità di misura della temperatura nel SI?**
Il kelvin (K).

**2. A quanti kelvin corrispondono 27 °C?**
Circa 300 K.

**3. A quale temperatura bolle l'acqua al livello del mare?**
373,15 K, corrispondenti a 100 °C.

**4. Come viene definita la caloria?**
È il calore necessario per variare di 1 °C la temperatura di 1 g d'acqua, nell'intervallo tra 14,5 °C e 15,5 °C.

**5. Il calore specifico di 1 kg di rame è diverso da quello di 5 kg di rame?**
No. Il calore specifico è una proprietà del materiale e non dipende dalla massa.

**6. Cos'è il calore latente di fusione?**
È il calore per unità di massa necessario a trasformare una sostanza da solida a liquida alla temperatura di fusione.

## 16. Concetti fondamentali da ricordare

- Il sistema termodinamico si descrive attraverso parametri macroscopici.
- I sistemi possono essere aperti, chiusi o isolati.
- L'equilibrio termodinamico richiede equilibrio meccanico, termico e chimico.
- Il calore è energia trasferita tra sistemi a temperature differenti.
- Il calore assorbito è positivo, quello ceduto è negativo.
- Il calore specifico non dipende dalla massa.
- Durante un passaggio di fase la temperatura può rimanere costante.
- In un sistema termicamente isolato la somma dei calori scambiati è zero.
- Le grandezze estensive sono additive, quelle intensive no.
- Se il calore specifico varia con la temperatura bisogna utilizzare un integrale.
