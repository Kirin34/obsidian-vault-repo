## Principi fondamentali della fluidostatica

Oltre alla **legge di Stevino**, la statica dei fluidi si basa su due principi fondamentali:

- **Principio di Pascal**
- **Principio di Archimede**

Il principio di Pascal descrive la trasmissione della pressione all'interno di un fluido confinato.

Il principio di Archimede descrive invece la **spinta verso l'alto** esercitata da un fluido su un corpo immerso.

---

# Principio di Pascal

Il **principio di Pascal** afferma che:

> In un fluido omogeneo, confinato e in quiete, una variazione di pressione applicata in un punto si trasmette inalterata a tutti gli altri punti del fluido.

Consideriamo un fluido incomprimibile di densità $\rho$.

Alla profondità $h$, dalla legge di Stevino:

$$
P(h)=P_0+\rho gh
$$

dove:

- $P_0$ = pressione sulla superficie del fluido
- $\rho$ = densità del fluido
- $g$ = accelerazione di gravità
- $h$ = profondità

Se sulla superficie viene applicata una pressione aggiuntiva $\Delta P$:

$$
\Delta P(h)=\Delta P_0+\Delta(\rho gh)
$$

Poiché il termine $\rho gh$ non cambia:

$$
\Delta P(h)=\Delta P
$$

Quindi la variazione di pressione viene trasmessa **inalterata in tutto il fluido**.

---

# Martinetto idraulico

Una delle principali applicazioni del principio di Pascal è il **martinetto idraulico**.

Consideriamo due pistoni aventi superfici:

- $S_1$ → pistone piccolo
- $S_2$ → pistone grande

Applicando una forza $F_1$ sul pistone piccolo:

$$
P_1=\frac{F_1}{S_1}
$$

Per il principio di Pascal:

$$
P_1=P_2
$$

quindi:

$$
\frac{F_1}{S_1}=\frac{F_2}{S_2}
$$

da cui:

$$
F_2=F_1\frac{S_2}{S_1}
$$

### Conseguenza

Se:

$$
S_2>S_1
$$

allora:

$$
F_2>F_1
$$

La forza viene quindi **amplificata del rapporto tra le superfici**.

---

## Spostamento dei pistoni

Il volume di fluido spostato deve essere lo stesso:

$$
S_1\Delta h_1=S_2\Delta h_2
$$

quindi:

$$
\frac{\Delta h_1}{\Delta h_2}=\frac{S_2}{S_1}
$$

Il pistone piccolo deve quindi percorrere una distanza maggiore rispetto al pistone grande.

Il lavoro rimane uguale:

$$
L_1=L_2
$$

cioè:

$$
F_1\Delta h_1=F_2\Delta h_2
$$

Il martinetto quindi **non crea energia**: permette di ottenere una forza maggiore in cambio di uno spostamento maggiore del pistone piccolo.

---

# Principio di Archimede

Il **principio di Archimede** afferma che:

> Un corpo immerso totalmente o parzialmente in un fluido riceve una spinta verticale verso l'alto pari al peso del fluido spostato.

La forza di Archimede vale:

$$
F_A=\rho_f V g
$$

dove:

- $\rho_f$ = densità del fluido
- $V$ = volume di fluido spostato
- $g$ = accelerazione di gravità

Il punto di applicazione della forza coincide con il **baricentro del volume di fluido spostato**.

---

# Corpo completamente immerso

Per un corpo completamente immerso:

### Peso del corpo

$$
F_P=\rho_s Vg
$$

dove $\rho_s$ è la densità del corpo.

### Spinta di Archimede

$$
F_A=\rho_f Vg
$$

La forza risultante è:

$$
F=F_A-F_P
$$

quindi:

$$
F=(\rho_f-\rho_s)Vg
$$

---

## Condizioni di galleggiamento

Il comportamento del corpo dipende dal confronto tra le densità.

### Se

$$
\rho_s<\rho_f
$$

la spinta di Archimede è maggiore del peso:

$$
F_A>F_P
$$

Il corpo tende a **salire e galleggiare**.

### Se

$$
\rho_s=\rho_f
$$

$$
F_A=F_P
$$

Il corpo rimane **in equilibrio nel fluido**.

### Se

$$
\rho_s>\rho_f
$$

$$
F_A<F_P
$$

Il corpo tende ad **affondare**.

---

# Galleggiamento

Quando un corpo galleggia:

$$
F_A=F_P
$$

quindi:

$$
\rho_f V_{imm}g=\rho_s V_{tot}g
$$

Semplificando $g$:

$$
\rho_f V_{imm}=\rho_s V_{tot}
$$

da cui:

$$
\frac{V_{imm}}{V_{tot}}=\frac{\rho_s}{\rho_f}
$$

Questa relazione permette di determinare quale frazione del corpo rimane immersa.

La frazione emersa sarà:

$$
\frac{V_{em}}{V_{tot}}
=
1-\frac{\rho_s}{\rho_f}
$$

---

# Esempio: iceberg

Per un iceberg:

$$
\rho_{ghiaccio}\approx900\,kg/m^3
$$

$$
\rho_{acqua\,mare}\approx1025\,kg/m^3
$$

La frazione immersa è circa:

$$
\frac{V_{imm}}{V_{tot}}
=
\frac{900}{1025}
\approx
\frac{9}{10}
$$

Quindi circa il **90% dell'iceberg è immerso**.

Solo una piccola parte rimane fuori dall'acqua.

---

# Barometro di Torricelli

Il barometro di Torricelli permette di misurare la **pressione atmosferica**.

È formato da:

- un recipiente contenente mercurio
- un tubo pieno di mercurio rovesciato nel recipiente

Il mercurio nel tubo scende fino a raggiungere una condizione di equilibrio.

L'altezza della colonna risulta circa:

$$
h=760\,mm=0.760\,m
$$

La pressione atmosferica equilibra il peso della colonna di mercurio:

$$
P_{atm}=\rho_{Hg}gh
$$

con:

$$
\rho_{Hg}=13.6\cdot10^3\,kg/m^3
$$

Quindi:

$$
P_{atm}
=
13.6\cdot10^3
\cdot9.8
\cdot0.76
$$

$$
P_{atm}\approx101.3\,kPa
$$

ossia:

$$
P_{atm}\approx1.013\cdot10^5\,Pa
$$

---

# Esercizio 1 – Corpo con cavità immerso in acqua

## Traccia

Un corpo di forma irregolare occupa un volume:

$$
V=1\,dm^3
$$

e contiene una cavità vuota:

$$
V_C=\frac{V}{3}
$$

Il corpo è completamente immerso in acqua ed è in equilibrio.

Determinare:

1. la spinta di Archimede;
2. la densità del materiale del corpo.

---

## a) Spinta di Archimede

Convertiamo il volume:

$$
1\,dm^3=10^{-3}\,m^3
$$

La spinta di Archimede vale:

$$
F_A=\rho_f Vg
$$

con:

$$
\rho_f=10^3\,kg/m^3
$$

Quindi:

$$
F_A=
10^3\cdot10^{-3}\cdot9.8
$$

$$
\boxed{F_A=9.8\,N}
$$

---

## b) Densità del corpo

Poiché il corpo è in equilibrio:

$$
F_P=F_A
$$

Il materiale occupa solamente il volume:

$$
V-V_C
$$

quindi:

$$
\rho(V-V_C)g=\rho_f Vg
$$

Poiché:

$$
V_C=\frac{V}{3}
$$

abbiamo:

$$
\rho\left(V-\frac{V}{3}\right)g=\rho_f Vg
$$

$$
\rho\frac{2}{3}Vg=\rho_f Vg
$$

Semplificando:

$$
\rho\frac{2}{3}=\rho_f
$$

quindi:

$$
\rho=\frac{3}{2}\rho_f
$$

$$
\rho=\frac{3}{2}\cdot10^3
$$

$$
\boxed{\rho=1.5\cdot10^3\,kg/m^3}
$$

---

# Esercizio 2 – Pressione a 200 m di profondità

## Traccia

Calcolare la pressione alla profondità di:

$$
h=200\,m
$$

nel mare.

Dati:

$$
P_0=1.0\cdot10^5\,Pa
$$

densità relativa dell'acqua marina:

$$
1.03
$$

quindi:

$$
\rho\approx1.03\cdot10^3\,kg/m^3
$$

---

## Soluzione

Usiamo la legge di Stevino:

$$
P=P_0+\rho gh
$$

Sostituendo:

$$
P=
10^5+
1.03\cdot10^3
\cdot9.8
\cdot200
$$

Si ottiene una pressione dell'ordine di:

$$
\boxed{P\approx2.1\cdot10^6\,Pa}
$$

La pressione aumenta con la profondità a causa del peso della colonna d'acqua sovrastante.

---

# Esercizio 3 – Cilindro con pistone

## Traccia

Un cilindro verticale ha sezione:

$$
S=10^{-3}\,m^2
$$

ed è pieno d'acqua fino all'altezza:

$$
h=1.3\,m
$$

Sul pelo dell'acqua si trova un pistone di massa:

$$
M=35\,kg
$$

Sopra il pistone è presente aria alla pressione:

$$
P_0=10^5\,Pa
$$

Calcolare la pressione sul fondo.

---

## Soluzione

La pressione dovuta al pistone vale:

$$
P_{pistone}=\frac{Mg}{S}
$$

La pressione sul fondo è data da:

$$
P_1=
P_0+
\frac{Mg}{S}
+
\rho gh
$$

Sostituendo i dati:

$$
P_1
=
10^5+
\frac{35\cdot9.8}{10^{-3}}
+
10^3\cdot9.8\cdot1.3
$$

Si ottiene:

$$
\boxed{P_1\approx4.56\cdot10^5\,Pa}
$$

---

# Esercizio 4 – Frazione emersa di un iceberg

## Traccia

Calcolare la frazione di volume emersa di un iceberg.

Dati:

$$
\rho_{ghiaccio}=917\,kg/m^3
$$

$$
\rho_{mare}=1025\,kg/m^3
$$

---

## Soluzione

Poiché l'iceberg galleggia:

$$
F_A=F_P
$$

quindi:

$$
\rho_{mare}V_{imm}g
=
\rho_{ghiaccio}V_{tot}g
$$

Da cui:

$$
\frac{V_{imm}}{V_{tot}}
=
\frac{\rho_{ghiaccio}}{\rho_{mare}}
$$

La frazione emersa è:

$$
f=
1-\frac{V_{imm}}{V_{tot}}
$$

quindi:

$$
f=
1-
\frac{917}{1025}
$$

$$
f\approx0.105
$$

ossia:

$$
\boxed{f\approx10.5\%}
$$

Circa il **10.5% dell'iceberg emerge dall'acqua**.

---

# Esercizio 5 – Cubo immerso e sospeso con una corda

## Traccia

Un cubo ha:

$$
L=0.600\,m
$$

$$
m=454\,kg
$$

ed è sospeso tramite una corda all'interno di un liquido di densità:

$$
\rho=1.030\,g/cm^3
$$

ossia:

$$
\rho=1030\,kg/m^3
$$

Determinare:

1. forza sulla superficie superiore;
2. forza sulla superficie inferiore;
3. tensione della corda;
4. spinta di Archimede.

---

## a) Forza sulla superficie superiore

La superficie superiore si trova alla profondità:

$$
h=\frac{L}{2}
$$

La pressione è:

$$
P=P_{atm}+\rho g\frac{L}{2}
$$

La forza sulla superficie vale:

$$
F=PS
$$

con:

$$
S=L^2
$$

Si ottiene:

$$
\boxed{F\approx3.76\cdot10^4\,N}
$$

---

## b) Forza sulla superficie inferiore

Il fondo si trova alla profondità:

$$
h=\frac{3L}{2}
$$

quindi:

$$
F=
\left(
P_{atm}
+
\rho g\frac{3L}{2}
\right)S
$$

Si ottiene:

$$
\boxed{F\approx3.97\cdot10^4\,N}
$$

La forza sul fondo è maggiore perché la pressione aumenta con la profondità.

---

## c) Tensione della corda

In equilibrio:

$$
T+F_A=mg
$$

quindi:

$$
T=mg-F_A
$$

Risultato:

$$
\boxed{T\approx2.27\cdot10^3\,N}
$$

---

## d) Spinta di Archimede

Il volume del cubo è:

$$
V=L^3
$$

quindi:

$$
F_A=\rho Vg
$$

$$
F_A=\rho L^3g
$$

Risultato:

$$
\boxed{F_A\approx2.18\cdot10^3\,N}
$$

La spinta di Archimede corrisponde anche alla differenza tra la forza esercitata sulla superficie inferiore e quella esercitata sulla superficie superiore.

---

# Esercizio 6 – Pressa idraulica

## Traccia

Due pistoni di una pressa idraulica hanno dimensioni rispettivamente:

$$
3.80\,cm
$$

e:

$$
53.0\,cm
$$

Sul pistone maggiore è appoggiato un oggetto di massa:

$$
m=2\,t
$$

Determinare la forza da applicare al pistone più piccolo per mantenere il sistema in equilibrio.

---

## Soluzione

Per il principio di Pascal:

$$
\frac{F_1}{S_1}
=
\frac{F_2}{S_2}
$$

con:

$$
F_2=Mg
$$

quindi:

$$
F_1=
F_2\frac{S_1}{S_2}
$$

Nella soluzione riportata nelle slide si ottiene:

$$
\boxed{F_1\approx100\,N}
$$

Quindi una massa di circa $2$ tonnellate può essere equilibrata applicando sul pistone piccolo una forza equivalente circa al peso di una massa di $10\,kg$.

---

# Formule da ricordare

## Legge di Stevino

$$
P=P_0+\rho gh
$$

## Principio di Pascal

$$
\Delta P=\text{costante in tutto il fluido}
$$

## Pressa idraulica

$$
\frac{F_1}{S_1}=\frac{F_2}{S_2}
$$

$$
F_2=F_1\frac{S_2}{S_1}
$$

## Conservazione del volume

$$
S_1\Delta h_1=S_2\Delta h_2
$$

## Spinta di Archimede

$$
F_A=\rho_fV_{spostato}g
$$

## Peso di un corpo

$$
F_P=\rho_sVg
$$

## Forza risultante su un corpo immerso

$$
F=(\rho_f-\rho_s)Vg
$$

## Galleggiamento

$$
\rho_fV_{imm}=\rho_sV_{tot}
$$

$$
\frac{V_{imm}}{V_{tot}}
=
\frac{\rho_s}{\rho_f}
$$

## Frazione emersa

$$
\frac{V_{em}}{V_{tot}}
=
1-\frac{\rho_s}{\rho_f}
$$

## Barometro di Torricelli

$$
P_{atm}=\rho_{Hg}gh
$$

---

# Quesiti teorici

## Q1 – Enunciare il principio di Pascal

In un fluido omogeneo e in quiete, una variazione di pressione applicata in un punto qualsiasi del fluido si trasmette inalterata in ogni altro punto.

## Q2 – Enunciare il principio di Archimede

Un corpo immerso totalmente o parzialmente in un fluido riceve una spinta verticale verso l'alto pari al peso del fluido spostato.

Il punto di applicazione della spinta coincide con il baricentro della massa di fluido spostata.