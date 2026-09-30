

## 1. Equazione di Bernoulli

L'equazione di **Bernoulli** descrive il moto di un fluido ideale in presenza della gravità.

Per un fluido ideale in **moto stazionario**:

$$
P+\frac{1}{2}\rho v^2+\rho gy=\text{costante}
$$

Tra due punti del fluido:

$$
P_1+\frac{1}{2}\rho v_1^2+\rho gy_1
=
P_2+\frac{1}{2}\rho v_2^2+\rho gy_2
$$

dove:

- $P$ = pressione
- $\rho$ = densità del fluido
- $v$ = velocità
- $g$ = accelerazione di gravità
- $y$ = quota

### Significato dei termini

$$
P
$$

rappresenta il contributo dovuto alla **pressione**.

$$
\frac{1}{2}\rho v^2
$$

rappresenta l'energia cinetica per unità di volume.

$$
\rho gy
$$

rappresenta l'energia potenziale gravitazionale per unità di volume.

> In un fluido ideale in moto stazionario, la somma di questi tre contributi rimane costante.

---

## 2. Bernoulli e velocità del fluido

Se due punti si trovano alla stessa altezza:

$$
y_1=y_2
$$

Bernoulli diventa:

$$
P_1+\frac{1}{2}\rho v_1^2
=
P_2+\frac{1}{2}\rho v_2^2
$$

Quindi:

- se la velocità aumenta → la pressione diminuisce;
- se la velocità diminuisce → la pressione aumenta.

---

# Portanza

Un'applicazione dell'equazione di Bernoulli è la **portanza** generata sull'ala di un aeroplano.

Sopra l'ala le linee di flusso sono più fitte e la velocità è maggiore:

$$
v+\Delta v
$$

Sotto l'ala la velocità è minore:

$$
v-\Delta v
$$

Trascurando la differenza di altezza:

$$
P_0+\frac{1}{2}\rho v^2
=
P_1+\frac{1}{2}\rho(v+\Delta v)^2
$$

e

$$
P_0+\frac{1}{2}\rho v^2
=
P_2+\frac{1}{2}\rho(v-\Delta v)^2
$$

La differenza di pressione risulta:

$$
\Delta P=P_2-P_1=2\rho v\Delta v
$$

La pressione maggiore nella parte inferiore contribuisce quindi alla forza verso l'alto.

---

# Esercizio 1 - Velocità di uscita da un foro

## Traccia

Un serbatoio cilindrico contiene acqua.

Si pratica un piccolo foro laterale posto a:

$$
h=30\text{ cm}=0.30\text{ m}
$$

sotto la superficie libera.

Calcolare la velocità con cui l'acqua esce dal foro.

## Soluzione

La superficie superiore del liquido scende molto lentamente, quindi:

$$
v_1\simeq0
$$

Sia la superficie dell'acqua sia il foro sono esposti alla pressione atmosferica:

$$
P_1=P_2=P_{atm}
$$

Applicando Bernoulli:

$$
P_{atm}+\rho gy_0
=
P_{atm}+\rho gy_1+\frac{1}{2}\rho v^2
$$

Da cui:

$$
v=\sqrt{2gh}
$$

Sostituendo:

$$
v=\sqrt{2\cdot9.81\cdot0.30}
$$

$$
\boxed{v\approx2.4\text{ m/s}}
$$

Questa relazione è detta anche **legge di Torricelli**.

---

# Esercizio 2 - Portata, continuità e Bernoulli

## Traccia

In un tubo orizzontale scorre acqua.

Dati:

$$
v_1=15\text{ m/s}
$$

Diametro di uscita:

$$
d_1=3.0\text{ cm}
$$

Diametro della sezione di ingresso:

$$
d_2=5.0\text{ cm}
$$

Calcolare:

1. il volume d'acqua che esce in $10$ minuti;
2. la velocità nella sezione di ingresso;
3. la pressione nella sezione di ingresso.

---

## a) Portata

La portata vale:

$$
Q=v_1S_1
$$

con:

$$
S_1=\pi\left(\frac{d_1}{2}\right)^2
$$

Quindi:

$$
Q=v_1\pi\left(\frac{d_1}{2}\right)^2
$$

$$
Q\approx0.01\text{ m}^3/\text{s}
$$

In:

$$
t=10\text{ min}=600\text{ s}
$$

il volume è:

$$
V=Qt
$$

$$
\boxed{V=6\text{ m}^3}
$$

---

## b) Velocità nella sezione maggiore

Per l'equazione di continuità:

$$
Q=v_1S_1=v_2S_2
$$

Quindi:

$$
v_2=\frac{Q}{S_2}
$$

Si ottiene:

$$
\boxed{v_2=5.1\text{ m/s}}
$$

---

## c) Pressione all'ingresso

Il tubo è orizzontale, quindi i termini gravitazionali si eliminano.

All'uscita:

$$
P_1=P_{atm}
$$

Bernoulli:

$$
P_2+\frac{1}{2}\rho v_2^2
=
P_{atm}+\frac{1}{2}\rho v_1^2
$$

Da cui:

$$
P_2=P_{atm}+\frac{1}{2}\rho(v_1^2-v_2^2)
$$

Risultato:

$$
\boxed{P_2\approx2.0\cdot10^5\text{ Pa}}
$$

---

# Esercizio 3 - Getto da un serbatoio

## Traccia

Un serbatoio contiene acqua fino all'altezza:

$$
H=40\text{ cm}
$$

Un foro viene praticato a profondità:

$$
h=10\text{ cm}
$$

sotto la superficie.

Calcolare:

1. la distanza dalla parete alla quale cade il getto;
2. un'altra profondità che produca la stessa gittata;
3. la profondità che produce la gittata massima.

---

## a) Distanza raggiunta dal getto

La velocità orizzontale di uscita è:

$$
v_0=\sqrt{2gh}
$$

Il foro si trova ad altezza dal suolo:

$$
H-h
$$

Il tempo di caduta è:

$$
t=\sqrt{\frac{2(H-h)}{g}}
$$

La distanza orizzontale è:

$$
x=v_0t
$$

quindi:

$$
x=
\sqrt{2gh}
\sqrt{\frac{2(H-h)}{g}}
$$

$$
\boxed{x=2\sqrt{h(H-h)}}
$$

Per:

$$
H=40\text{ cm},\qquad h=10\text{ cm}
$$

si ottiene:

$$
\boxed{x\approx35\text{ cm}}
$$

---

## b) Altra profondità con stessa gittata

Quadrando:

$$
x^2=4h(H-h)
$$

ovvero:

$$
4h^2-4Hh+x^2=0
$$

Le soluzioni sono:

$$
h=\frac{H}{2}\pm\frac{1}{2}\sqrt{H^2-x^2}
$$

Una soluzione è:

$$
h=10\text{ cm}
$$

l'altra è:

$$
\boxed{h=30\text{ cm}}
$$

Quindi due fori simmetrici rispetto a $H/2$ producono la stessa gittata.

---

## c) Gittata massima

Partiamo da:

$$
x^2=4h(H-h)
$$

Massimizziamo rispetto ad $h$:

$$
\frac{d}{dh}(x^2)=4H-8h
$$

Ponendo:

$$
4H-8h=0
$$

otteniamo:

$$
\boxed{h=\frac{H}{2}}
$$

Con:

$$
H=40\text{ cm}
$$

$$
\boxed{h=20\text{ cm}}
$$

La gittata massima è:

$$
\boxed{x_{max}=40\text{ cm}}
$$

---

# Ripasso sui fluidi ideali

## Equazione di continuità

In moto stazionario:

$$
Q=Sv=\text{costante}
$$

Quindi:

$$
S_1v_1=S_2v_2
$$

Se la sezione diminuisce:

$$
S\downarrow\quad\Rightarrow\quad v\uparrow
$$

---

## Bernoulli

$$
\boxed{P+\frac{1}{2}\rho v^2+\rho gy=\text{costante}}
$$

---

## Legge di Stevino come caso particolare

Se il fluido è fermo:

$$
v=0
$$

Bernoulli diventa:

$$
P+\rho gy=\text{costante}
$$

da cui deriva la legge di Stevino.

---

# Fluidi reali

Nei fluidi reali compare la **viscosità**, che rappresenta l'attrito interno tra gli strati di fluido.

A basse velocità il moto può essere considerato **laminare**.

A velocità maggiori può diventare **turbolento**.

---

# Viscosità

Consideriamo una lastra di area $A$ che si muove sopra un fluido.

La viscosità genera una forza che si oppone al moto.

Gli strati di fluido hanno velocità differenti:

- il fluido vicino alla lastra si muove con essa;
- il fluido vicino al fondo è fermo;
- gli strati intermedi hanno velocità intermedie.

La forza viscosa vale:

$$
\boxed{F=\eta A\frac{dv}{dy}}
$$

dove:

- $\eta$ = coefficiente di viscosità;
- $A$ = superficie di contatto;
- $\frac{dv}{dy}$ = gradiente di velocità.

Nel caso semplice di distanza $D$ tra lastra e fondo:

$$
\frac{dv}{dy}=\frac{v_0}{D}
$$

quindi:

$$
F=\eta A\frac{v_0}{D}
$$

---

# Moto laminare nei condotti

Consideriamo un fluido reale che scorre in un tubo cilindrico.

A causa della viscosità:

- sulla parete del tubo:

$$
v=0
$$

- andando verso il centro la velocità aumenta;
- al centro del tubo si raggiunge la velocità massima.

Il profilo delle velocità è quindi **parabolico**.

Inoltre si ha una **perdita di carico**:

$$
P_1>P_2
$$

La pressione diminuisce lungo il verso del moto.

---

# Legge di Poiseuille

Considerando un cilindro di fluido di raggio $r$:

$$
\Delta P\pi r^2
+
\eta\frac{dv}{dr}2\pi rL
=0
$$

Da cui:

$$
\frac{dv}{dr}
=
-\frac{\Delta P}{2\eta L}r
$$

Integrando:

$$
\boxed{
v(r)=
\frac{\Delta P}{4\eta L}(R^2-r^2)
}
$$

Il profilo della velocità è parabolico.

---

## Portata di Poiseuille

Integrando la portata sui vari strati:

$$
dQ=v(r)\,2\pi r\,dr
$$

si ottiene:

$$
\boxed{
Q=
\frac{\pi R^4}{8\eta}
\frac{\Delta P}{L}
}
$$

oppure:

$$
\boxed{
Q=
\frac{\pi R^4\Delta P}{8\eta L}
}
$$

### Dipendenze importanti

La portata:

$$
Q\propto\Delta P
$$

$$
Q\propto R^4
$$

$$
Q\propto\frac{1}{\eta}
$$

$$
Q\propto\frac{1}{L}
$$

> Il raggio è particolarmente importante perché compare alla quarta potenza.

---

# Moto turbolento

La legge di Poiseuille è valida soprattutto per basse velocità e moto laminare.

Aumentando la velocità, il moto può diventare:

- vorticoso;
- caotico;
- turbolento.

La presenza di ostacoli nel condotto può favorire la transizione al moto turbolento.

---

# Numero di Reynolds

Il parametro utilizzato per distinguere il regime di moto è il **numero di Reynolds**:

$$
\boxed{
Re=\frac{\rho vR}{\eta}
}
$$

Secondo la lezione:

### Moto laminare

$$
Re<1000
$$

### Moto turbolento

$$
Re>2000-10000
$$

Tra questi valori è presente un ampio **regime di transizione**, che dipende dal fluido e dalle caratteristiche del condotto.

---

# Resistenza del mezzo

Un oggetto che si muove all'interno di un fluido subisce una forza resistente.

## Alte velocità - regime vorticoso

La forza resistente dipende dal quadrato della velocità:

$$
\boxed{
F_{res}=
\frac{1}{2}C_S\rho v^2
}
$$

dove:

- $C_S$ = coefficiente di resistenza;
- $\rho$ = densità del fluido;
- $S$ = superficie normale al moto;
- $v$ = velocità.

---

## Basse velocità - regime laminare

A basse velocità domina l'attrito viscoso e la forza dipende linearmente dalla velocità.

Per una sfera di raggio $R$:

$$
\boxed{
F_{res}=6\pi\eta Rv
}
$$

Questa è la **legge di Stokes**.

---

# Esercizio 4 - Confronto tra viscosità

## Traccia

In uno stesso tubo, con stessa differenza di pressione, vengono fatti scorrere due liquidi.

Primo liquido:

$$
V_R=3\text{ L}
$$

in:

$$
t_R=200\text{ s}
$$

Secondo liquido:

$$
V=0.5\text{ L}
$$

in:

$$
t=400\text{ s}
$$

Calcolare:

$$
\frac{\eta}{\eta_R}
$$

---

## Soluzione

Dalla legge di Poiseuille:

$$
Q\propto\frac{1}{\eta}
$$

quindi:

$$
\frac{Q}{Q_R}
=
\frac{\eta_R}{\eta}
$$

Calcoliamo le portate:

$$
Q_R=\frac{3}{200}
$$

$$
Q=\frac{0.5}{400}
$$

Quindi:

$$
\frac{\eta}{\eta_R}
=
\frac{Q_R}{Q}
$$

$$
=
\frac{3/200}{0.5/400}
$$

$$
\boxed{
\frac{\eta}{\eta_R}=12
}
$$

Il secondo liquido ha quindi una viscosità **12 volte maggiore**.

---

# Formule da ricordare

## Continuità

$$
\boxed{Q=Sv}
$$

$$
\boxed{S_1v_1=S_2v_2}
$$

## Bernoulli

$$
\boxed{
P+\frac{1}{2}\rho v^2+\rho gy=\text{costante}
}
$$

## Torricelli

$$
\boxed{
v=\sqrt{2gh}
}
$$

## Viscosità

$$
\boxed{
F=\eta A\frac{dv}{dy}
}
$$

## Profilo di Poiseuille

$$
\boxed{
v(r)=\frac{\Delta P}{4\eta L}(R^2-r^2)
}
$$

## Portata di Poiseuille

$$
\boxed{
Q=\frac{\pi R^4\Delta P}{8\eta L}
}
$$

## Reynolds

$$
\boxed{
Re=\frac{\rho vR}{\eta}
}
$$

## Resistenza ad alte velocità

$$
\boxed{
F_{res}=\frac{1}{2}C_S\rho v^2
}
$$

## Legge di Stokes

$$
\boxed{
F_{res}=6\pi\eta Rv
}
$$

---

# Concetti chiave

- Se la sezione di un condotto diminuisce, la velocità aumenta.
- Bernoulli esprime la conservazione dell'energia nel moto di un fluido ideale.
- La legge di Stevino è ottenibile da Bernoulli ponendo $v=0$.
- Nei fluidi reali compare la viscosità.
- Nel moto laminare gli strati scorrono ordinatamente.
- Nei tubi il fluido reale ha velocità nulla sulle pareti e massima al centro.
- La viscosità provoca una perdita di pressione lungo il tubo.
- La legge di Poiseuille descrive la portata nel regime laminare.
- La portata dipende da $R^4$: piccole variazioni del raggio producono grandi variazioni della portata.
- Il numero di Reynolds permette di distinguere moto laminare e turbolento.
- A basse velocità la resistenza è circa proporzionale a $v$.
- Ad alte velocità la resistenza è circa proporzionale a $v^2$.