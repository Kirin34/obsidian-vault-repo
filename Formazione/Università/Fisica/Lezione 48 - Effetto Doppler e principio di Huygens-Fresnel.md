
## Effetto Doppler

È la variazione della frequenza ricevuta quando sorgente e osservatore si muovono rispetto al mezzo. Per il suono, la velocità dell'onda rispetto al mezzo rimane determinata dalle proprietà del mezzo stesso.

Avvicinamento: frequenza percepita maggiore. Allontanamento: frequenza minore.

Le formule seguenti riguardano il suono in un mezzo fermo, con moto lungo la congiungente sorgente-osservatore. Le velocità sono misurate rispetto al mezzo.

## Sorgente e osservatore fermi

$$
f_o=f_s,\qquad \lambda=\frac v{f_s}
$$

$v$ è la velocità del suono, $f_s$ la frequenza emessa, $f_o$ quella ricevuta.

## Sorgente in movimento, osservatore fermo

Se la sorgente si avvicina con velocità di modulo $u_s<v$, la distanza fra i fronti davanti alla sorgente si riduce:

$$
\lambda_{\mathrm{davanti}}=\frac{v-u_s}{f_s}
$$

$$
f_o=f_s\frac v{v-u_s}
$$

Se la sorgente si allontana:

$$
f_o=f_s\frac v{v+u_s}
$$

La sorgente in moto modifica la lunghezza d'onda nel mezzo.

## Osservatore in movimento, sorgente ferma

La lunghezza d'onda nel mezzo resta $v/f_s$, ma cambia la rapidità con cui l'osservatore incontra i fronti.

| Moto dell'osservatore | Frequenza ricevuta |
| --- | --- |
| Verso la sorgente, velocità $u_o$ | $f_o=f_s(v+u_o)/v$ |
| Lontano dalla sorgente, velocità $u_o$ | $f_o=f_s(v-u_o)/v$ |

## Formula generale e segni

Una convenzione comoda è assegnare $u_o>0$ quando l'osservatore va verso la sorgente e $u_s>0$ quando la sorgente va verso l'osservatore. Per i movimenti opposti le corrispondenti velocità sono negative.

$$
\boxed{f_o=f_s\frac{v+u_o}{v-u_s}}
$$

Controllo rapido: se entrambi si avvicinano, il numeratore aumenta e il denominatore diminuisce, quindi la frequenza cresce.

> [!important] Mezzo di propagazione
> Nel Doppler acustico conta il moto rispetto al mezzo: non basta conoscere soltanto la velocità relativa fra sorgente e osservatore. Per la luce si usa una formulazione differente, relativistica.

## Velocità supersoniche e cono di Mach

Quando una sorgente viaggia più velocemente del suono, i fronti emessi formano un inviluppo conico: il **cono di Mach**.

$$
\mathrm{Ma}=\frac{u_s}{v},\qquad
\sin\theta=\frac v{u_s}=\frac1{\mathrm{Ma}}
$$

$\theta$ è il semiangolo del cono. Maggiore è il numero di Mach, più stretto è il cono. L'attraversamento dell'onda d'urto produce il bang supersonico.

Il denominatore del Doppler subsonico tende a zero per $u_s\to v$ davanti alla sorgente: ciò segnala il limite del modello lineare semplice, non un suono reale di frequenza infinita.

## Principio di Huygens-Fresnel

Ogni punto di un fronte d'onda può essere considerato una sorgente di onde secondarie. Il nuovo fronte si ricostruisce tramite il loro inviluppo; la perturbazione in un punto deriva dalla sovrapposizione dei contributi secondari.

Il principio aiuta a descrivere propagazione, riflessione e diffrazione, anche in presenza di ostacoli e aperture.

In un mezzo omogeneo isotropo l'equazione tridimensionale delle onde è:

$$
\nabla^2\psi=\frac1{v^2}\frac{\partial^2\psi}{\partial t^2}
$$

## Esercizio svolto: eco da un muro

**Traccia.** Una sorgente a $440$ Hz si muove verso un muro fermo a $20$ m/s. Calcolare la frequenza percepita da un osservatore fermo sul muro e quella dell'eco ricevuto da un osservatore solidale alla sorgente.

**Soluzione.** In assenza di una velocità del suono assegnata, manteniamo prima $v$ simbolico; per la stima numerica assumiamo $v=343$ m/s.

Il muro riceve la frequenza di una sorgente in avvicinamento:

$$
f_{\mathrm{muro}}=440\frac v{v-20}
\simeq467.2\,\mathrm{Hz}
$$

La riflessione sul muro fermo conserva questa frequenza. L'osservatore mobile si muove incontro all'onda riflessa:

$$
f_{\mathrm{eco}}=f_{\mathrm{muro}}\frac{v+20}{v}
=440\frac{v+20}{v-20}\simeq494.5\,\mathrm{Hz}
$$

L'eco comporta quindi due passaggi Doppler: prima sorgente mobile-muro, poi muro-osservatore mobile.

## Domande di ripasso

1. **Avvicinandosi, il suono diventa più acuto?** Sì, aumenta la frequenza ricevuta.
2. **Una sorgente mobile cambia la velocità del suono nel mezzo?** No, cambia la separazione dei fronti.
3. **Cosa cambia se si muove l'osservatore?** La frequenza con cui intercetta i fronti.
4. **Come si definisce Mach?** Rapporto fra velocità della sorgente e velocità del suono.

Fonte: `INIG17_2417a_48.pdf`.
