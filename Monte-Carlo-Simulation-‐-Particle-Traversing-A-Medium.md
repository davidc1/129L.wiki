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
