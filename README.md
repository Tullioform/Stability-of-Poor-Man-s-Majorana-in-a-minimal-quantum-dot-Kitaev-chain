# Stability-of-Poor-Man-s-Majorana-in-a-minimal-quantum-dot-Kitaev-chain
Extract from my Master's thesis. Studied open quantum system dynamics of logical states of a topological qubit built on minimal Kitaev chains.

## Lindblad Dynamics
Implemented QuTip's Lindblad Master equation solver for small Kitaev chains under local Markovian charge noise

### Features
- Hamiltonian dynamics in a fermionic environment
- Logical parity states of a qubit
- Simulation of Lindblad dynamics


## NON Markovian (Quasistatic) stability
Developed statistical methods to study the stability of the system under quasistatic local charge noise

### Features
- Statistical analysis of an ensemble of perturbed Kitaev Hamiltonians under quasistatic local charge noise
- Theoretical modeling of the results using convolution of known energy distributions
- Kolmogorov-Smirnov tests


## Asymptotic behaviour
Studied the stability of the system for longer chains under an ensemble of rates to uncover an asymptotic behaviour.

# Important !
It is not recommended to implement these scripts for longer Kitaev chains (N>5), as it scales terribly with size. To simulate up to 9 sites Kitaev chains I implemented a parallelized script that could run on HPC facilities, vastly reducing the computation time. If you were interested in the script for longer Kitaev chains, feel free to contact me at tullio.formisano@hotmail.com.
