# QNG on the Bures Geometry of Virtually Distilled States

Simulation notebooks for a variational quantum eigensolver (VQE) of the H₂ molecule under noise, optimized with the
quantum natural gradient (QNG) and mitigated in-loop with virtual distillation (VD).

Both the cost function and the metric tensor are evaluated on the distilled state:

$$
E_{\rm VD}=\frac{\mathrm{Tr}(H\rho^M)}{\mathrm{Tr}\ \rho^M},\qquad
g^{B}_{\rm VD}=g^{B}[\rho_{\rm VD}],\qquad
\theta_{t+1}=\theta_t-\eta \big(g^{B}_{\rm VD}+\lambda I\big)^{-1}\nabla_\theta E_{\rm VD},
$$

where $\rho_{\rm VD}=\rho^M/\mathrm{Tr}\ \rho^M$ and $g^{B}$ is the Bures metric.

## Notebooks

| Notebook | Content |
|---|---|
| `bures_deviation_and_spectrum.ipynb` | Deviation $D_B$ of the Bures metric from the noise-free metric along QNG trajectories, and the metric eigenvalue spectrum at the optimum (depolarizing and phase-flip noise) |
| `density_matrix_3d.ipynb` | 3D bar plots of the density matrix: ideal, noisy, and mitigated (VD) |
| `concurrence_map.ipynb` | Maximum pairwise concurrence versus iteration and noise strength, noisy vs mitigated |
| `mae_vs_vd_copies.ipynb` | Mean absolute error over 14 bond lengths versus the number of VD copies $M$ |
| `fidelity_qng.ipynb` | Ground-state fidelity during QNG for depolarizing and phase-flip noise |
| `noise_channels_vd.ipynb` | Energy error and fidelity for five noise channels with $M = 1, 2, 3$ |

Each notebook is self-contained: it builds the Hamiltonian, runs the simulation, and saves its figures (PNG and PDF).

### Appendix: LiH

| Notebook | Content |
|---|---|
| `appendix/lih_appendix.ipynb` | Same analysis for LiH (STO-3G, CAS(2,2) active space → 4 qubits, $R = 1.6$ Å, $\eta = 0.5$): energy and fidelity convergence, MAE versus $M$ over 11 bond lengths (1.0–3.0 Å), metric spectrum at the optimum, and QNG with $g^{B}$ versus $g^{FS}$ |

The appendix notebook is stored with its outputs (executed end to end with PennyLane 0.45.1); the figures are also
in `appendix/figures/`. Main results at $\gamma = 0.1$ (depolarizing): the final energy error drops from
$2.3\times10^{-1}$ Ha (noisy) to $9.3\times10^{-2}$ Ha ($M=2$) and $2.8\times10^{-2}$ Ha ($M=3$), and chemical
accuracy in the MAE is reached with $M = 2, 3, 6$ for $\gamma = 0.01, 0.03, 0.1$.

## Setup

| Setting | Value |
|---|---|
| Molecule | H₂, STO-3G, $R = 1.4$ bohr (4 qubits, Jordan–Wigner) |
| Ansatz | $R_Z R_Y R_Z$ on each qubit + 3 CNOT (12 parameters) |
| Noise | channel of strength $\gamma$ after every gate (depolarizing, phase flip, bit flip, amplitude damping, phase damping) |
| QNG | $\eta = 0.1$, $\lambda = 10^{-3}$, 40 iterations |
| Simulation | exact density matrices (PennyLane `default.mixed`), no shot noise |

## How to run

```bash
pip install pennylane numpy scipy matplotlib
jupyter notebook notebooks/
```

The notebooks also run on Google Colab (the first cell installs PennyLane).
`mae_vs_vd_copies.ipynb` is the slowest (it scans 14 bond lengths and up to 12 copies); it saves a checkpoint
(`results_mae_vs_copies.pkl`) so an interrupted run can be resumed.

## Author

Dwi Cahyo Mariyanto — Universitas Indonesia / Research Center for Quantum Physics, BRIN.
The accompanying manuscript is in preparation.
