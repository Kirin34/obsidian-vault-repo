## 1. Fluido ideale o perfetto

Per studiare la dinamica dei fluidi si introduce un modello semplificato chiamato **fluido ideale** o **fluido perfetto**.

Un fluido ideale presenta tre caratteristiche fondamentali:

- **incomprimibile** → la densità $\rho$ è omogenea e costante;
- **non viscoso** → non sono presenti forze dissipative dovute allo scorrimento tra strati di fluido;
- **moto irrotazionale** → le particelle di fluido non ruotano attorno a un proprio asse, ma compiono solo moto traslatorio.

> [!important]
> **Fluido ideale = incomprimibile + non viscoso + irrotazionale**

---

## 2. Descrizione del moto di un fluido

Esistono due modi principali per descrivere il moto di un fluido:

1. **schema lagrangiano**
2. **schema euleriano**

---

## 3. Schema lagrangiano

L'approccio di **Lagrange** consiste nel seguire nel tempo ogni singolo elemento di fluido.

La posizione di una particella viene descritta tramite una legge del tipo:

$$
\vec r_i = \vec r_i(x,y,z,t)
$$

In pratica si segue una determinata particella e se ne osserva la traiettoria nel tempo.

Un esempio è quello di un **colorante immerso nel fluido**: osservandone il movimento è possibile visualizzare il percorso seguito dal fluido.

In condizioni ideali, tale percorso assume la forma di una **linea di corrente**.

> [!example]
> **Lagrange → seguo la particella durante il suo movimento.**

---

## 4. Schema euleriano

Lo schema sviluppato da **Eulero** è quello più comunemente utilizzato.

In questo caso non si segue una specifica particella, ma si osserva un **punto fisso dello spazio** e si studia la velocità del fluido che lo attraversa.

Si definisce quindi un campo di velocità:

$$
\vec v = \vec v(x,y,z,t)
$$

Il campo di velocità associa a ogni punto dello spazio e a ogni istante la velocità posseduta dal fluido in quel punto.

> [!example]
> **Eulero → osservo cosa succede in un punto dello spazio.**

### Confronto

| Schema lagrangiano | Schema euleriano |
|---|---|
| Segue una particella | Osserva un punto dello spazio |
| Studia la traiettoria | Studia il campo di velocità |
| Descrive la posizione | Descrive la velocità |

---

## 5. Moto stazionario

Un fluido si trova in **moto stazionario** quando il campo di velocità non dipende dal tempo.

Quindi:

$$
\vec v = \vec v(x,y,z)
$$

Questo significa che, osservando uno stesso punto dello spazio, tutte le particelle che passano da quel punto in istanti differenti possiedono la **stessa velocità**.

> [!important]
> Moto stazionario non significa che la velocità sia uguale in tutti i punti.
>
> Significa che **in uno stesso punto la velocità non cambia nel tempo**.

---

## 6. Linee di flusso

Nel moto stazionario il movimento del fluido può essere rappresentato attraverso le **linee di flusso**.

La velocità del fluido è, in ogni punto, **tangente alla linea di flusso**.

Una particella che si trova su una linea di flusso segue quindi quella stessa linea.

In condizioni ideali e stazionarie, le linee di flusso **non possono intersecarsi**.

Se si intersecassero, nello stesso punto dello spazio dovrebbero esistere due differenti direzioni della velocità, cosa incompatibile con la definizione del campo di velocità.

---

## 7. Moto laminare

Quando il moto è descritto da linee di flusso:

- contigue;
- indipendenti;
- che non si intersecano;

si parla di **moto laminare**.

Il raggruppamento di più linee di flusso adiacenti forma un:

### Tubo di flusso

Un **tubo di flusso** è quindi una regione costituita da un insieme di linee di corrente.

---

## 8. Equazione di continuità

Consideriamo un tubo di flusso con sezione variabile.

Prendiamo due sezioni:

$$
S_1
$$

e

$$
S_2
$$

nelle quali il fluido possiede rispettivamente velocità:

$$
v_1
$$

e

$$
v_2
$$

In condizioni stazionarie e per un fluido incomprimibile, la massa che attraversa la sezione $S_1$ in un intervallo di tempo $dt$ deve essere uguale alla massa che attraversa la sezione $S_2$ nello stesso intervallo.

Quindi:

$$
dm_1 = dm_2
$$

Da cui:

$$
\rho_1 S_1 v_1 dt =
\rho_2 S_2 v_2 dt
$$

Eliminando $dt$:

$$
\rho_1 S_1 v_1 =
\rho_2 S_2 v_2
$$

Questa relazione prende il nome di **equazione di continuità**.

---

## 9. Caso di fluido incomprimibile

Per un fluido incomprimibile la densità è costante:

$$
\rho_1 = \rho_2
$$

L'equazione di continuità diventa quindi:

$$
S_1v_1 = S_2v_2
$$

In generale:

$$
\boxed{Sv = \text{costante}}
$$

---

## 10. Conseguenza dell'equazione di continuità

Dalla relazione:

$$
S_1v_1 = S_2v_2
$$

si deduce che la velocità è inversamente legata alla sezione del condotto.

Quindi:

- se la **sezione diminuisce**, la **velocità aumenta**;
- se la **sezione aumenta**, la **velocità diminuisce**.

> [!important]
> **Condotto più stretto → fluido più veloce**
>
> **Condotto più largo → fluido più lento**

---

## 11. Portata volumica

Si definisce **portata volumica** la quantità:

$$
Q = vS
$$

La portata rappresenta il **volume di fluido che attraversa una determinata sezione nell'unità di tempo**.

L'unità di misura nel Sistema Internazionale è:

$$
[Q] = m^3/s
$$

Le dimensioni fisiche della portata sono:

$$
[Q] = [L^3T^{-1}]
$$

Per un fluido ideale incomprimibile in moto stazionario:

$$
\boxed{Q = Sv = \text{costante}}
$$

La portata si conserva quindi lungo tutto il tubo di flusso.

---

# Formule da ricordare

### Equazione di continuità generale

$$
\rho_1S_1v_1 = \rho_2S_2v_2
$$

### Fluido incomprimibile

$$
S_1v_1 = S_2v_2
$$

### Forma generale

$$
Sv = \text{costante}
$$

### Portata volumica

$$
Q = Sv
$$

### Unità di misura della portata

$$
[Q] = m^3/s
$$

---

# Concetti chiave

- **Fluido ideale:** incomprimibile, non viscoso e irrotazionale.
- **Lagrange:** segue il moto di una particella.
- **Eulero:** osserva il campo di velocità in un punto dello spazio.
- **Moto stazionario:** la velocità in un punto non varia nel tempo.
- **Linea di flusso:** linea tangente al vettore velocità.
- **Moto laminare:** moto organizzato lungo linee di flusso che non si intersecano.
- **Tubo di flusso:** insieme di linee di flusso adiacenti.
- **Continuità:** la massa che entra deve essere uguale alla massa che esce.
- **Portata:** volume di fluido che attraversa una sezione nell'unità di tempo.
- **Sezione minore → velocità maggiore.**