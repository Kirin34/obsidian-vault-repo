
## 1. Introduzione

Il **primo principio della termodinamica** estende il principio di conservazione dell'energia ai sistemi termodinamici.

Stabilisce una relazione tra:
- **Calore (Q):** energia scambiata per differenza di temperatura.
- **Lavoro (L):** energia trasferita attraverso l'azione di forze.
- **Energia interna (U):** energia associata allo stato termodinamico del sistema.

Il calore e il lavoro sono due modalità attraverso cui un sistema può scambiare energia con l'ambiente.

---

## 2. Equivalente meccanico della caloria

### Esperimento di Joule

Joule dimostrò sperimentalmente l'equivalenza tra lavoro meccanico e calore.

Nell'esperimento:
1. Un recipiente contiene acqua isolata termicamente.
2. Un peso in caduta aziona alcune palette immerse nell'acqua.
3. Le palette compiono lavoro meccanico sull'acqua.
4. L'attrito provoca un aumento della temperatura dell'acqua.

**Conclusione:** il lavoro meccanico può produrre un aumento dell'energia interna di un sistema.

Joule individuò un rapporto costante tra lavoro e calore:

$$
\frac{L}{Q}=J
$$

Dove $J$ è l'equivalente meccanico della caloria.

$$
\boxed{1\ cal=4.1868\ J}
$$

Quindi calore e lavoro possono essere misurati nella stessa unità di misura: il **joule (J)**.

---

## 3. Primo principio della termodinamica

In una trasformazione ciclica il sistema ritorna allo stato iniziale.

Il bilancio tra calore assorbito e lavoro compiuto è:

$$
Q-L=0
$$

Quindi:

$$
\boxed{Q=L}
$$

Per una trasformazione qualsiasi tra due stati A e B, il calore e il lavoro dipendono dal percorso seguito.

Tuttavia, la differenza:

$$
Q-L
$$

dipende esclusivamente dagli stati iniziale e finale.

Questa proprietà permette di introdurre l'energia interna.

### Convenzione dei segni

| Grandezza | Segno | Significato |
|---|---|---|
| $Q>0$ | Positivo | Il sistema assorbe calore |
| $Q<0$ | Negativo | Il sistema cede calore |
| $L>0$ | Positivo | Il sistema compie lavoro sull'ambiente |
| $L<0$ | Negativo | L'ambiente compie lavoro sul sistema |

**Attenzione:** il segno del lavoro dipende da chi lo compie.

---

## 4. Energia interna

L'**energia interna U** è una funzione di stato.

Significa che dipende soltanto dallo stato termodinamico del sistema e non dal percorso seguito per raggiungerlo.

La sua variazione è:

$$
\Delta U=U_B-U_A
$$

Il primo principio della termodinamica si esprime come:

$$
\boxed{\Delta U=Q-L}
$$

Dove:
- $\Delta U$ = variazione dell'energia interna (J)
- $Q$ = calore scambiato (J)
- $L$ = lavoro compiuto dal sistema (J)

### Interpretazione

- Se $Q>L$, allora $\Delta U>0$: l'energia interna aumenta.
- Se $Q<L$, allora $\Delta U<0$: l'energia interna diminuisce.
- Se $Q=L$, allora $\Delta U=0$: l'energia interna rimane invariata.

### Forma infinitesima

Per una trasformazione quasi statica:

$$
\boxed{dU=\delta Q-\delta L}
$$

La variazione di energia interna è un **differenziale esatto**, perché U è una funzione di stato.

Calore e lavoro, invece, dipendono dalla trasformazione.

---

## 5. Conservazione dell'energia

Il primo principio rappresenta una forma generale del principio di conservazione dell'energia.

In meccanica, la presenza di forze non conservative, come l'attrito, provoca una diminuzione dell'energia meccanica.

Questa energia non scompare, ma può trasformarsi in energia interna.

**Esempio:** strofinando un oggetto metallico, il lavoro compiuto dall'attrito può provocare un aumento della sua temperatura.

L'energia interna può essere:
- Aumentata mediante assorbimento di calore.
- Aumentata mediante lavoro compiuto sul sistema.
- Diminuita mediante cessione di calore.
- Diminuita mediante lavoro compiuto dal sistema.

---

## 6. Casi particolari del primo principio

### 6.1 Trasformazione adiabatica

Una trasformazione è **adiabatica** quando non avvengono scambi di calore con l'ambiente.

$$
Q=0
$$

Dal primo principio:

$$
\boxed{\Delta U=-L}
$$

**Espansione adiabatica:**

Il sistema compie lavoro sull'ambiente:

$$
L>0\Rightarrow\Delta U<0
$$

L'energia interna diminuisce.

**Compressione adiabatica:**

L'ambiente compie lavoro sul sistema:

$$
L<0\Rightarrow\Delta U>0
$$

L'energia interna aumenta.

### 6.2 Trasformazione isocora

Una trasformazione è **isocora** quando il volume rimane costante.

$$
\Delta V=0
$$

Il lavoro associato alla variazione di volume è nullo:

$$
L=0
$$

Quindi:

$$
\boxed{\Delta U=Q}
$$

Conseguenze:
- Se il sistema assorbe calore, l'energia interna aumenta.
- Se il sistema cede calore, l'energia interna diminuisce.

Nel diagramma pressione-volume, una trasformazione isocora è rappresentata da una linea verticale.

### 6.3 Trasformazione isoterma

Una trasformazione è **isoterma** quando la temperatura rimane costante.

$$
T=\text{costante}
$$

Per un gas ideale, l'energia interna dipende soltanto dalla temperatura.

Pertanto:

$$
\Delta U=0
$$

Dal primo principio:

$$
\boxed{Q=L}
$$

Il calore assorbito dal gas viene compensato dal lavoro compiuto.

### 6.4 Trasformazione ciclica

In una trasformazione ciclica il sistema ritorna allo stato iniziale.

Poiché l'energia interna è una funzione di stato:

$$
\Delta U=0
$$

Quindi:

$$
\boxed{Q=L}
$$

Il calore totale scambiato durante il ciclo è uguale al lavoro totale compiuto dal sistema.

---

## 7. Tabella riassuntiva delle trasformazioni

| Trasformazione | Condizione | Primo principio |
|---|---|---|
| Adiabatica | $Q=0$ | $\Delta U=-L$ |
| Isocora | $L=0$ | $\Delta U=Q$ |
| Isoterma (gas ideale) | $\Delta U=0$ | $Q=L$ |
| Ciclica | $\Delta U=0$ | $Q=L$ |

**Da ricordare:** la formula generale rimane sempre:

$$
\boxed{\Delta U=Q-L}
$$

---

## 8. Primo principio nei solidi

Consideriamo un solido metallico sottoposto a riscaldamento.

Nei solidi, la variazione di volume dovuta alla dilatazione termica è generalmente molto piccola e può essere trascurata.

Se non viene compiuto lavoro:

$$
L=0
$$

Allora:

$$
Q=\Delta U
$$

Essendo l'energia interna dipendente dalla temperatura:

$$
\boxed{Q=U(T_f)-U(T_i)}
$$

### Calore specifico

Il calore specifico di un solido è legato alla variazione dell'energia interna rispetto alla temperatura:

$$
\boxed{c_s=\frac{1}{m}\frac{dU}{dT}}
$$

Dove:
- $c_s$ = calore specifico del solido
- $m$ = massa del solido
- $U$ = energia interna
- $T$ = temperatura

L'unità di misura del calore specifico è:

$$
\frac{J}{kg\cdot K}
$$

### Calore specifico costante

Se il calore specifico può essere considerato costante:

$$
U(T)=mc_sT+\text{costante}
$$

Quindi:

$$
\Delta U=mc_s(T_f-T_i)
$$

Applicando il primo principio:

$$
\boxed{Q-L=mc_s(T_f-T_i)}
$$

Se il lavoro è nullo:

$$
\boxed{Q=mc_s\Delta T}
$$

Questa relazione permette di calcolare il calore necessario per modificare la temperatura di un solido.

---

## 9. Esercizi svolti

### Esercizio 1 – Trasformazione ciclica

**Dati:**
- Calore assorbito nel tratto AB: $Q_{AB}=20\ J$
- Nel tratto BC non avviene scambio di calore: $Q_{BC}=0$
- Lavoro totale del ciclo: $L=15\ J$

**Richiesta:** determinare il calore scambiato nel tratto CA.

In una trasformazione ciclica:

$$
\Delta U=0
$$

Quindi:

$$
Q_{tot}=L=15\ J
$$

Il calore totale è:

$$
Q_{tot}=Q_{AB}+Q_{BC}+Q_{CA}
$$

Sostituendo:

$$
15=20+0+Q_{CA}
$$

$$
\boxed{Q_{CA}=-5\ J}
$$

**Risultato:** nel tratto CA il sistema cede 5 J di calore all'ambiente.

### Esercizio 2 – Lavoro e calore

**Dati:**
- Lavoro compiuto sul sistema: $200\ J$
- Calore estratto dal sistema: $70\ cal$

**Richiesta:** determinare L, Q e la variazione di energia interna.

Il lavoro è compiuto dall'ambiente sul sistema:

$$
L=-200\ J
$$

Il calore viene sottratto al sistema:

$$
Q=-70\ cal
$$

Conversione:

$$
Q=-70\cdot4.1868
$$

$$
Q\approx-293\ J
$$

Applicando il primo principio:

$$
\Delta U=Q-L
$$

$$
\Delta U=-293-(-200)
$$

$$
\boxed{\Delta U=-93\ J}
$$

**Risultato:** l'energia interna del sistema diminuisce di 93 J.

### Esercizio 3 – Caduta di un blocco di ferro

**Dati:**
- Massa: $m=1\ kg$
- Altezza iniziale: $H=20\ m$
- Altezza del rimbalzo: $h=1\ m$
- Accelerazione gravitazionale: $g=9.8\ m/s^2$

Si suppone che tutta l'energia meccanica dissipata venga assorbita dal blocco.

**Richiesta:** calcolare l'aumento dell'energia interna.

La variazione dell'energia meccanica è:

$$
L_{nc}=mg(h-H)
$$

Sostituendo:

$$
L_{nc}=1\cdot9.8\cdot(1-20)
$$

$$
L_{nc}=-186.2\ J
$$

L'energia meccanica dissipata viene trasformata in energia interna.

In assenza di scambio di calore:

$$
\Delta U=-L
$$

Pertanto:

$$
\boxed{\Delta U=186.2\ J}
$$

**Risultato:** l'energia interna del blocco aumenta di 186.2 J.

---

## 10. Formulario per l'esame

### Equivalenza caloria-joule

$$
\boxed{1\ cal=4.1868\ J}
$$

### Primo principio

$$
\boxed{\Delta U=Q-L}
$$

### Variazione di energia interna

$$
\boxed{\Delta U=U_f-U_i}
$$

### Trasformazione adiabatica

$$
\boxed{\Delta U=-L}
$$

### Trasformazione isocora

$$
\boxed{\Delta U=Q}
$$

### Trasformazione isoterma (gas ideale)

$$
\boxed{Q=L}
$$

### Trasformazione ciclica

$$
\boxed{\Delta U=0}
$$

### Calore specifico dei solidi

$$
\boxed{c_s=\frac{1}{m}\frac{dU}{dT}}
$$

### Variazione di energia interna nei solidi

$$
\boxed{\Delta U=mc_s\Delta T}
$$

---

## 11. Domande di ripasso

**1. Che cosa afferma il primo principio della termodinamica?**

La variazione dell'energia interna di un sistema è uguale alla differenza tra il calore assorbito e il lavoro compiuto dal sistema.

$$
\Delta U=Q-L
$$

**2. Quanto vale l'equivalente meccanico della caloria?**

$$
1\ cal=4.1868\ J
$$

**3. Che cos'è l'energia interna?**

È una funzione di stato che rappresenta l'energia interna del sistema e la cui variazione dipende soltanto dagli stati iniziale e finale.

**4. Come varia l'energia interna in una trasformazione ciclica?**

$$
\Delta U=0
$$

**5. Che rapporto esiste tra calore e lavoro in un ciclo chiuso?**

$$
Q=L
$$

**6. Cosa succede durante un'espansione adiabatica?**

Il sistema compie lavoro senza assorbire calore e la sua energia interna diminuisce.

**7. Perché in una trasformazione isocora il lavoro è nullo?**

Perché il volume non cambia e quindi non viene compiuto lavoro di espansione o compressione.

**8. Che differenza esiste tra calore, lavoro ed energia interna?**

Calore e lavoro dipendono dal percorso della trasformazione, mentre l'energia interna è una funzione di stato.

---

## 12. Concetti fondamentali da memorizzare

- Il primo principio esprime la **conservazione dell'energia** nei sistemi termodinamici.
- Calore e lavoro sono due forme di trasferimento dell'energia.
- L'energia interna è una **funzione di stato**.
- Il calore è positivo quando viene assorbito.
- Il lavoro è positivo quando viene compiuto dal sistema.
- In una trasformazione adiabatica $Q=0$.
- In una trasformazione isocora $L=0$.
- In una trasformazione isoterma di un gas ideale $\Delta U=0$.
- In una trasformazione ciclica $\Delta U=0$.
- Nei solidi, trascurando il lavoro, il calore scambiato determina la variazione dell'energia interna.

> [!important] Da ricordare per l'esame
> La formula fondamentale è:
>
> $$
> \Delta U=Q-L
> $$
>
> Prima di svolgere un esercizio, controllare sempre i segni di Q e L e individuare il tipo di trasformazione.
