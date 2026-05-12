We will attempt to simulate a particle traversing a medium, accounting for the possible collisions and other interactions that the particle may be subject to.

We want to be able to describe the realistic time-evolution of a particle but need to do so without the deterministic collisions that we might be able to calculate in a classical system when dealing with a small number of particles. What we instead will rely on is the probabilistic nature of collisions that particle can undergo when propagating through a medium made up of a very large ($N_A \sim 10^{23}$) number of particles.

The fundamental quantity that will serve as input to our calculations is the "cross section": the probability that we will "hit" a particle in the medium. Cross sections are denoted by the greek letter $\sigma$ and have units of ${\textrm{distance}}^{2}$. The average distance traveled between collisions, referred to as the "mean free path", is labeled $\lambda$ and is given by:

```math
\lambda = \frac{1}{\sigma n}
```
where $n$ is the number density of particles in the medium we are traversing. The larger the cross section and the larger the density, the smaller the distance we will travel.

### Electron-Helium Scattering

We will focus on simulating the propagation of an electron through a gas of helium. To do this, we will rely on scattering data from the [LxCat](nl.lxcat.net) database. The figure below shows the full set of interaction modes:

* elastic scattering (1) dominates at lower energies and simply causes electrons to bounce off helium atoms like a billiard ball.
* ionization (51) causes an initially bound electron to be stripped from the helium atom, leading to two free electrons in the final state.
* excitation (all other curves) bring the helium atom to an excited state.

<img src="https://github.com/davidc1/129L/blob/main/images/e-He-xsec-LxCat.png" alt="..." style="width:50%">

Excitation and ionization events need a minimum energy to occur, which for helium is roughly 20 eV.

### Monte Carlo Implementation

The basic ingredients of our simulation will require:

1. Updating the electron's position according to our current velocity.
2. Determining the type of interaction to undergo
3. Updating the electron's momentum and energy given the interaction that has just occurred.

All of this will be done probabilistically. For the first step, even determining the time interval $\delta t$ to move forward in time by will be a probabilistic process. For how long we will be moving forward before undergoing a collision depends on the cross section $\sigma$ and the helium gas density. The larger $\sigma \times n$ is, the more likely a collision is and therefore the smaller time-step we can propagate our electron before having to simulate a collision.

To implement our simulation, we will make use of the "null-collision" Monte Carlo method. This technique adds to all existing collision methods an additional "null collision" possibility, which artificially increases the cross section and therefore reduces the time-step in the simulation. After each time-step, we will determine probabilitstically which collision mode to implement based on the relative size of their probabilities. The inclusion of the "null collision" hypothesis allows to model the correct fine-grained segmentation of the particle's trajectory minimizing approximations due to the coarse sampling of the particle's trajectory. What follows is a step-by-step description of the implementation.

**Step 1: time-step calculation**

Given an electron with an energy $E$, we need to calculate for how long it will move in one direction before undergoing a collision. This will be done probabilitiscally based on a calculated collision timescale $\tau$ given by the cross section, velocity, and particle density:

```math
K = 2 \times \sigma(E)_{\textrm{tot}} \times v
```
```math
\frac{1}{\tau} = K \times n.
```
Where $\sigma_{\textrm{tot}}$ is the total cross section, $v$ is the velocity of the electron, $n$ the number density of the helium gas.

The total cross section $\sigma_{\textrm{tot}(E)}$ is given by the sum of all possible interaction modes:

```math
\sigma(E)_{\textrm{tot}} = \sigma(E)_{\textrm{scatter}} + \sigma(E)_{\textrm{escitation}} + \sigma(E)_{\textrm{ionization}}.
``` 

The factor of x2 in the expression for $K$ is meant to increase the overall collision rate to allow for null-collisions.

Once $\tau$ is calculated, we can sample a specific time-step from an exponential distribution with time-constant $\tau$. This quantity, $\delta t$, will be the time-step by which we propagate forward in time.

**Step 2: Propagation**

Next, we move the electron forward in time by the time interval $\delta t$. We need to update our position and velocity accordingly:

```math
\vec{x}(t+\delta t) = \vec{x}(t) + \vec{v} \times \delta t \newline
```
```math
\vec{v}(t+\delta t) = \vec{v}(t) + \vec{a} \times \delta t
```

Where the magnitude of the velocity of the particle is given by the conversion of its total energy. This conversion can be done classically. For the electron to be relativistic in needs an energy that is a significant fraction of the electron's rest mass of $5 \times 10^{5}$ eV, but the electrons we are dealing with have kinetic energy of $\sim 10^2$ eV at most.

Given the kinetic energy of the electron in eV, you can convert to Joules (1 eV = $1.6 \times 10^{-19}$ J) and then get the electron's velocity from $K = 1/2 m_e v^2$, with the mass of the electron $9.8 \times 10^{-28}$ grams (0.511 keV).

**Step 3: Collision Simulation**

Simulating the collision is where the null-collision MC method is implemented. After stepping forward the electron, we pick an interaction mode via a random number draw choosing between the possible interaction modes proportionally to their relative probability. Given the term $K = 2 \times \sigma(E)_{\textrm{tot}} \times v$, we compute:

```math
p_{\textrm{scatter}} = \sigma(E)_{\textrm{scatter}} \times v
```
```math
p_{\textrm{ionization}} = \sigma(E)_{\textrm{ionization}} \times v
```
```math
p_{\textrm{excitation}} = \sigma(E)_{\textrm{excitation}} \times v
```
By construction $p_{\textrm{scatter}} + p_{\textrm{ionization}} + p_{\textrm{excitation}} < 1$. 

Given a random number $R$ drawn in the range (0,1), we simulate the interaction mode as follows:

1. $0 < R < p_{\textrm{scatter}} \rightarrow$ simulate an elastic scatter
2. $p_{\textrm{scatter}} < R < (p_{\textrm{scatter}} + p_{\textrm{excitation}}) \rightarrow$ simulate an excitation event
3. $(p_{\textrm{scatter}} + p_{\textrm{excitation}}) < R < (p_{\textrm{scatter}} + p_{\textrm{excitation}} + p_{\textrm{ionization}}) \rightarrow$ simulate an ionization event
4. $(p_{\textrm{scatter}} + p_{\textrm{excitation}} + p_{\textrm{ionization}}) < R < 1 \rightarrow$ simulate a null-collision (do nothing!)

And we update the simulation based on the chosen interaction.

** Step 4: Electron Updates**

Once we have chosen the interaction mode, we update our simulation accordingly:

1. For a simple scatter event, we only need to update the momentum of the electron. Given that the collision involves hitting an atom of much larger mass ($M_{\textrm{He}} << M_e$, by about 4 orders of magnitude!) the collision resembles hitting a fixed targeet and bouncing back. The electron loses virtually no momentum, and scatters in a different direction. For our simulation, we can approximate  the scattering by updating the electron's direction to a random vector. If you want to take a closer look at what the differential cross section looks like for the scattering angle as a function of different electron energies you can find that on [this](https://nl.lxcat.net/cache/6a015c483c9db/) LxCat database page.
2. For an excitation interaction, we subtract from the electron's energy the energy level difference of the excitation.
3. For an ionization interaction, we need to create a new - secondary - electron. We then need to update the energy and momenta of the two electrons. Given the primary electron's original energy ($E_i$), we subtract the ionization energy so that we have $E_f = E_i - 24.6$ eV). Finally, we split the energy between the two electrons randomly by simulating a random number $R$ in the range (0,1) and assigning $R \times E_f$ to the primary and $(1-R) \times E_f$ to the secondary. The primary electron continues along its original trajectory, while the secondary is generated propagating in a random direction.

### Particle Class & Simulation Instructions

To make all this work, you want to have a simulation that builds most functionality within a "Particle" class. Your class should have the following characteristics:

**Class Attributes**

1. 3D position
2. Kinetic energy
3. 3D velocity (this and the item above need to always be self-consistent!) If you update one, you need to update the other.

**Class Functions**

1. An initialization function that sets the electron up at the origin (0,0,0) moving in a random direction with a user-defined initial energy.
2. `def update(self, ...)` which is the main function responsible for updating the simulation step-by=step.
3. `def scatter(self, ...)` implement a scattering event.
4. `def excite(self, ...)` implement an excitation event.
5. `def ionization(self, ...)` implement an ionization event.
6. `def total_xsec(self, ...)` calculate the total cross section at a given energy
7. `def choose_interaction(self, ...)` simulate which of the various interaction modes is occurring (using the null-collision method).
8. `def update_position(self, dt, ...)` update the position of the electron based on the time-step $\delta t$.

The items above are not an exhaustive list, but should help frame your class structure to guide the development of the simulation.

**XSEC Data**

The scattering data to use for your simulation can be found in the repository: [OOP/GAS-SIM/eHexsec.txt](https://github.com/davidc1/129L/blob/main/OOP/GAS-SIM/eHexsec.txt)

**Simulation Settings**

When running your simulation, assume a gas pressure of 1 atmosphere and 25 degrees Celsius. This should give a number density $n \sim 2.5 \times 10^{26}$ atoms / ${\textrm{m}}^3$.

### Appendix: Random 3D Vector

To generate a random 3D vector you can generate three random numbers drawn from a gaussian of mean 0 and spread 1:

```
from numpy.random import normal
r1, r2, r3 = normal(0,1), normal(0,1), normal(0,1)
mag = (r1**2 + r2**2 + r3**2)
dir = [r1/mag, r2/mag, r3/mag]
```