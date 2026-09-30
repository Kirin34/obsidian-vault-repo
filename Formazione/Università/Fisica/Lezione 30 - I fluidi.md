## 1. Solidi, liquidi e gas

La **meccanica dei fluidi** studia principalmente liquidi e gas, cioè sistemi che non possono essere trattati come corpi rigidi.

- **Solidi** → hanno forma e volume propri.
- **Liquidi** → sono sostanzialmente incomprimibili:
  - volume definito;
  - densità praticamente costante;
  - assumono la forma del recipiente.
- **Gas** → sono comprimibili:
  - non hanno forma propria;
  - non hanno volume proprio.

Nella meccanica dei fluidi si utilizzano principalmente **grandezze macroscopiche**, senza analizzare direttamente il comportamento dei singoli atomi o molecole.

---

## 2. Scorrimento nei fluidi

Una caratteristica fondamentale dei fluidi è la possibilità di **scorrere**.

Immaginiamo due porzioni di fluido a contatto.

### Fluido perfetto

In un fluido ideale lo scorrimento tangenziale tra le due porzioni avviene:

- senza forze di resistenza;
- senza attrito tangenziale.

### Fluido reale

Nei fluidi reali compare invece una forza di resistenza dovuta alla **viscosità**.

> Nei fluidi non esiste un attrito statico capace di impedire completamente lo scorrimento tangenziale.

---

# Pressione

Consideriamo una forza infinitesima $dF$ esercitata su una superficie infinitesima $dS$.

La **pressione** è definita come:

$$
P = \frac{dF}{dS}
$$

Nel caso di forza uniforme su una superficie $S$:

$$
P = \frac{F}{S}
$$

da cui:

$$
F = PS
$$

## Unità di misura

Nel Sistema Internazionale:

$$
1 \ Pa = 1 \frac{N}{m^2}
$$

Altre unità utilizzate sono:

$$
1 \ bar = 10^5 \ Pa
$$

$$
1 \ atm = 1.0132 \cdot 10^5 \ Pa
$$

$$
1 \ atm = 760 \ torr = 760 \ mmHg
$$

---

## 3. Pressione come grandezza scalare

Anche se la pressione è definita a partire dalla **forza**, che è una grandezza vettoriale, la pressione è una **grandezza scalare**.

Questo significa che il suo valore non dipende dalla direzione della superficie sulla quale viene misurata.

In un fluido in quiete:

- non esistono forze tangenziali;
- la forza esercitata dal fluido è sempre **normale alla superficie**.

---

# Fluidi a riposo in gravità

Consideriamo un piccolo volume cilindrico di fluido di:

- superficie $S$;
- altezza $dz$;
- densità $\rho$.

Sul volume agiscono:

- la pressione del fluido superiore;
- la pressione del fluido inferiore;
- il peso del fluido stesso.

Essendo il fluido in equilibrio:

$$
F_1 + F_p = F_2
$$

Utilizzando:

$$
F = PS
$$

e:

$$
F_p = mg
$$

con:

$$
m = \rho Sdz
$$

si ottiene:

$$
P(z+dz)S + \rho gSdz = P(z)S
$$

Passando al limite per $dz \rightarrow 0$:

$$
\boxed{\frac{dP}{dz} = -\rho g}
$$

dove l'asse $z$ è orientato **verso l'alto**.

### Significato

La pressione:

- **diminuisce** salendo;
- **aumenta** scendendo nel fluido.

---

# Legge di Stevino

Se $\rho$ e $g$ sono costanti:

$$
\Delta P = P_1-P_0
$$

e integrando:

$$
\Delta P = -\int_{z_0}^{z_1}\rho g\,dz
$$

si ottiene:

$$
\boxed{P_1-P_0=-\rho g(z_1-z_0)}
$$

Questa è la **legge di Stevino**.

Se utilizziamo una coordinata verticale $h$ orientata verso l'alto:

$$
P(h)=P_0-\rho gh
$$

Quindi maggiore è la quota, minore è la pressione.

Se invece $h$ rappresenta la **profondità verso il basso**, la stessa relazione si può scrivere:

$$
\boxed{P=P_0+\rho gh}
$$

> La pressione aumenta linearmente con la profondità.

---

## Pressione idrostatica

Il termine:

$$
\boxed{\rho gh}
$$

rappresenta la **pressione idrostatica** prodotta da una colonna di fluido di altezza $h$.

La pressione dipende quindi da:

- densità del fluido $\rho$;
- accelerazione di gravità $g$;
- dislivello $h$.

Non dipende direttamente dalla forma del recipiente.

---

## Superfici isobare

Le superfici caratterizzate dalla stessa pressione prendono il nome di **superfici isobare**.

In un fluido statico sottoposto alla gravità, la pressione dipende solo dalla quota.

Di conseguenza:

> punti alla stessa altezza nello stesso fluido hanno la stessa pressione.

---

# Non direzionalità della pressione

La pressione in un punto di un fluido in equilibrio è uguale in tutte le direzioni.

Per mostrarlo si può utilizzare il **principio di solidificazione**, immaginando una piccola porzione di fluido come se fosse un corpo rigido.

Consideriamo il prisma triangolare della lezione, con pressioni:

- $P_1$ sulla superficie inclinata;
- $P_2$ sulla superficie orizzontale;
- $P_3$ sulla superficie verticale.

Dall'equilibrio delle forze lungo l'asse orizzontale si ricava:

$$
P_3=P_1
$$

Dall'equilibrio lungo l'asse verticale:

$$
P_2=P_1
$$

Quindi:

$$
\boxed{P_1=P_2=P_3}
$$

La pressione è quindi **indipendente dalla direzione della superficie**.

---

# Esercizio 1 - Recipiente sotto vuoto

## Traccia

In un recipiente a tenuta viene fatto il vuoto.

La superficie dell'apertura è:

$$
S=1 \ m^2
$$

Calcolare la forza esercitata dall'esterno:

1. quando il recipiente si trova in aria al livello del mare;
2. quando si trova a $10.34 \ m$ di profondità in acqua.

---

## Soluzione

### a) Livello del mare

La pressione esterna è quella atmosferica:

$$
P_{atm}=1.013\cdot10^5 \ Pa
$$

Poiché:

$$
F=PS
$$

si ha:

$$
F=P_{atm}S
$$

$$
F=1.013\cdot10^5\cdot1
$$

$$
\boxed{F=1.013\cdot10^5 \ N}
$$

---

### b) Profondità di $10.34 \ m$

Utilizziamo Stevino:

$$
P=P_0+\rho gh
$$

con:

$$
\rho=1000 \ kg/m^3
$$

La forza sarà:

$$
F=(P_0+\rho gh)S
$$

$$
F=
\left(
1.013\cdot10^5+
1000\cdot9.8\cdot10.34
\right)\cdot1
$$

$$
\boxed{F=2.026\cdot10^5 \ N}
$$

### Osservazione

Una colonna d'acqua alta circa:

$$
10.34 \ m
$$

produce una pressione circa uguale alla pressione atmosferica.

---

# Esercizio 2 - Portellone di un sottomarino

## Traccia

Un sottomarino si trova a:

$$
h=100 \ m
$$

di profondità.

Il portellone misura:

$$
1.2 \ m \times 0.6 \ m
$$

La densità dell'acqua di mare è:

$$
\rho=1025 \ kg/m^3
$$

Calcolare la forza esercitata sul portellone.

---

## Soluzione

La superficie del portellone è:

$$
S=1.2\cdot0.6
$$

$$
S=0.72 \ m^2
$$

All'interno del sottomarino la pressione è mantenuta circa uguale alla pressione atmosferica.

La differenza di pressione tra interno ed esterno è quindi:

$$
\Delta P=\rho gh
$$

La forza sul portellone è:

$$
F=\Delta P S
$$

$$
F=\rho ghS
$$

Sostituendo:

$$
F=
1025\cdot9.8\cdot100\cdot0.6\cdot1.2
$$

$$
\boxed{F=7.23\cdot10^5 \ N}
$$

---

# Esercizio 3 - Tubo a U

## Traccia

Un tubo a U contiene mercurio con densità:

$$
\rho_{Hg}=13.6\cdot10^3 \ kg/m^3
$$

In uno dei due rami vengono versati:

$$
h=15 \ cm
$$

di acqua.

Determinare di quanto sale il livello del mercurio nell'altro ramo.

Acqua e mercurio non si mescolano.

---

## Soluzione

All'equilibrio, due punti del mercurio posti alla **stessa altezza** devono avere la stessa pressione.

Quindi:

$$
\rho_{Hg}gd=\rho_{H_2O}gh
$$

Semplificando $g$:

$$
\rho_{Hg}d=\rho_{H_2O}h
$$

da cui:

$$
d=\frac{\rho_{H_2O}}{\rho_{Hg}}h
$$

Sostituendo:

$$
d=
\frac{1000}{13.6\cdot10^3}\cdot15 \ cm
$$

$$
d\approx1.1 \ cm
$$

Questo valore rappresenta la **differenza totale tra i due livelli del mercurio**.

Poiché in un ramo il mercurio sale della stessa quantità con cui scende nell'altro:

$$
2x=d
$$

quindi:

$$
x=\frac{d}{2}
$$

$$
x=\frac{1.1}{2}
$$

$$
\boxed{x=0.55 \ cm}
$$

Il mercurio sale quindi di circa **0.55 cm** nel ramo opposto.

---

# Quesiti della lezione

## Q1. Come sono caratterizzati solidi, liquidi e gas in base a forma e volume?

- **Solido:** forma e volume propri.
- **Liquido:** volume definito ma assume la forma del recipiente.
- **Gas:** può variare sia forma sia volume.

---

## Q2. Come è definito il Pascal?

Il Pascal è l'unità SI della pressione:

$$
\boxed{1 \ Pa = 1 \frac{N}{m^2}}
$$

È la pressione prodotta da una forza di $1 \ N$ applicata normalmente su una superficie di $1 \ m^2$.

---

## Q3. Enunciare la legge di Stevino

La differenza di pressione tra due punti di un fluido statico sottoposto alla gravità è:

$$
\boxed{\Delta P=-\rho g\Delta z}
$$

se la coordinata verticale è orientata verso l'alto.

Equivalentemente, considerando una profondità $h$ positiva verso il basso:

$$
\boxed{P=P_0+\rho gh}
$$

---

# Formule da ricordare

### Pressione

$$
\boxed{P=\frac{F}{S}}
$$

### Forza dovuta alla pressione

$$
\boxed{F=PS}
$$

### Equilibrio idrostatico

$$
\boxed{\frac{dP}{dz}=-\rho g}
$$

### Legge di Stevino

$$
\boxed{\Delta P=-\rho g\Delta z}
$$

oppure, usando la profondità:

$$
\boxed{P=P_0+\rho gh}
$$

### Pressione idrostatica

$$
\boxed{P_{idrostatica}=\rho gh}
$$

---

# Concetti chiave

- I liquidi hanno volume definito ma non forma propria.
- I gas non hanno né forma né volume propri.
- La pressione è una grandezza **scalare**.
- Nei fluidi statici la forza di pressione è **normale alla superficie**.
- La pressione aumenta andando verso il basso.
- Due punti dello stesso fluido alla stessa quota hanno la stessa pressione.
- La pressione idrostatica vale $\rho gh$.
- La pressione in un punto di un fluido statico è uguale in tutte le direzioni.