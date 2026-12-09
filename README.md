# light-matter-interaction- qed-heatpipe-tube
This is a C++QED based project. The project is developed to simulate the density matrix evolution of a tube of hot metal vapour in Argon background.
This is a direct next step after the ASL-based heatpipe simulation developed in another project [add git repo of the heatpipe project later].
This project is roughly designed in three major sections:
## Thermodynamic Equillibrium Tube of Hot Ar gas and Alkali matal vapour.
1. Cylinder of gases with r and L cylinder radius and length.
2. Gaussian intensity profile of laser light(s).
## Lindbaldian of the Quenchers as open-quantum system.
1. Add statistical contribution and couplings from Ar and Alkali number densities.

## Master Equation.

## Goal
1. To calculate the spatially resolved density matrix $\rho(\vec{r}, v, t)$.

## Quantum Dynamical Modelling

### 1. Molecular Hamiltonian

Construct the molecular basis from relevant electronic, vibrational and rotational states, $|i\rangle=|\alpha_i,v_i,J_i,M_i\rangle$, resolving magnetic sublevels where necessary.

$$
H_0=\sum_i E_i|i\rangle\langle i|,\qquad E_i=hc\,T_i
$$

The rovibrational term energies $T_i$ (on a common energy reference) and radial transition dipole matrix elements are obtained from LEVEL. Construct the molecular dipole operator using the appropriate angular factors:

$$
\hat{\boldsymbol{\mu}}=\sum_{i,j}\boldsymbol{\mu}_{ij}|i\rangle\langle j|.
$$

### 2. Laser–Molecule Interaction

Define each laser field independently of the molecular transitions. For Gaussian beams and pulses with fixed linear polarization,

$$
\mathbf E_k(\mathbf r,t)=\boldsymbol{\epsilon}_k\mathcal E_k(\mathbf r,t)
\cos(\mathbf k_k\cdot\mathbf r-\omega_k t+\phi_k(t)),
$$

$$
\mathcal E_k(\mathbf r,t)=\mathcal E_{0,k}
\exp\left[-\frac{r_{\perp,k}^2}{w_k^2}
-2\ln 2\frac{(t-t_k)^2}{\tau_k^2}\right].
$$

Here $w_k$ is the beam waist (assuming negligible variation along the interaction region), $\tau_k$ is the intensity FWHM, $t_k$ is the pulse center, and $\phi_k(t)$ can model laser phase fluctuations. The peak field is $\mathcal E_{0,k}=\sqrt{2I_{0,k}/(c\epsilon_0)}$.

$$
H(\mathbf r,t)=H_0-\hat{\boldsymbol{\mu}}\cdot\sum_k\mathbf E_k(\mathbf r,t)+H_{\mathrm{SOC}}.
$$

The transition-specific Rabi frequencies and Doppler-shifted detunings follow automatically:

$$
\Omega_{ij}^{(k)}(\mathbf r,t)=
\frac{\boldsymbol{\mu}_{ji}\cdot\boldsymbol{\epsilon}_k\mathcal E_k(\mathbf r,t)}{\hbar},
$$

$$
\Delta_{ij}^{(k)}(\mathbf v)=\omega_k-\frac{E_j-E_i}{\hbar}-\mathbf k_k\cdot\mathbf v.
$$

Use a suitable rotating frame and rotating-wave approximation, retaining relevant time-dependent couplings between both lasers and all included molecular states. No excitation pathway is hardcoded; relative pulse delay, stimulated emission and secondary excitation emerge from the dynamics.

### 3. Open Quantum System

At each position and molecular velocity, evolve the density matrix using

$$
\frac{d\rho}{dt}=-\frac{i}{\hbar}[H,\rho]+\sum_l\mathcal D[L_l]\rho,
$$

$$
\mathcal D[L]\rho=L\rho L^\dagger-\frac{1}{2}\{L^\dagger L,\rho\}.
$$

Include spontaneous emission between all relevant states, with $L_{i\to f}=\sqrt{A_{if}}|f\rangle\langle i|$. This permits population redistribution among rovibrational levels and subsequent re-excitation by either laser. Include collisional transfer, quenching and dephasing through appropriate jump operators, with rates of the form

$$
\Gamma_{i\to j}^{\mathrm{coll}}(\mathbf r)=\sum_s n_s(\mathbf r)\langle\sigma_{i\to j}^{(s)}v_{\mathrm{rel}}\rangle.
$$

Initialize the ground-state populations thermally. Treat position and velocity as fixed during a single shot if molecular displacement and velocity-changing collisions are negligible; otherwise include transport and velocity redistribution.

### 4. SOC and Predissociation

First establish an uncoupled singlet-only baseline. Introduce symmetry-compatible perturbing states and SOC matrix elements where physically justified:

$$
V_{ij}^{\mathrm{SO}}=\langle i|H_{\mathrm{SOC}}|j\rangle.
$$

These couplings remain active after the lasers are switched off. Initially, model irreversible predissociation through effective jump operators into a dissociated sink state $|d\rangle$:

$$
L_i^{\mathrm{pred}}=\sqrt{\Gamma_i^{\mathrm{pred}}}|d\rangle\langle i|.
$$

Predissociation need not originate from SOC. Unknown coupling strengths, perturbing-state energies and predissociation rates may be investigated by comparison with experimental data.

### 5. Fluorescence Spectrum Reconstruction

Simulate a single laser shot and subsequent field-free relaxation, including emission during the pulses. Independent shots are assumed when the repetition period is sufficiently long for the ensemble to reset.

For resolved, independently radiating transitions, the integrated photon yield is

$$
Y_{if}(\mathbf r,\mathbf v)=A_{if}\int_0^{t_{\mathrm{end}}}\rho_{ii}(\mathbf r,\mathbf v,t)\,dt.
$$

Construct the dispersed fluorescence spectrum from all populated emitting states:

$$
S(\tilde\nu)=\sum_{i,f}\int_V d^3r\int d^3v\,n_{\mathrm{mol}}(\mathbf r)f_T(\mathbf v;\mathbf r)\,Y_{if}(\mathbf r,\mathbf v)\,\eta_{if}(\mathbf r)\,g_{if}(\tilde\nu;\mathbf r,\mathbf v),
$$

where $f_T$ is the normalized molecular velocity distribution, $\eta_{if}$ represents collection and detector efficiency, and $g_{if}$ is a normalized line profile incorporating relevant broadening and spectrometer response. Field-free line centers are $\tilde\nu_{if}=(E_i-E_f)/(hc)$, using mixed-state energies and dipoles when SOC is included.

For excitation spectra, scan the laser frequency and repeat the calculation of the detected fluorescence yield. If coherent emission or overlapping transition interference is important, replace the independent-line approximation with a two-time dipole correlation calculation.

### 6. Inverse Spectroscopic Analysis

Compare the simulated spectra and fluorescence decay curves with experimental data. Establish whether residual features can be explained by ordinary multilevel excitation, laser timing, population redistribution and collisions before introducing SOC or predissociative channels. Fit physically justified perturbation parameters and test against independent spectra and lifetime measurements; a spectral discrepancy alone is not evidence of SOC.
