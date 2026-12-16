# Bernevig–Hughes–Zhang Model

### Electronic band topology, toroidal and cylindrical geometries, and bulk–boundary correspondence

**Amr Abdelwahab** · Theoretical and computational condensed matter physics

This project investigates the lattice Bernevig–Hughes–Zhang (BHZ) model through analytical calculations and numerical diagonalisation in Python. It compares periodic, cylindrical and fully open boundary conditions, connecting momentum-space topological invariants with the emergence, localisation and finite-size hybridisation of boundary states. The original two-orbital implementation is extended to a time-reversal-symmetric, spin-conserving four-band model and an explicit finite two-dimensional real-space lattice.

## Numerical results — 28 figures

![Overview of the 28 numerical figures](BHZ_28_figures_overview.jpg)

## Complete project

**[Download the complete source code, numerical data and figures (ZIP)](BHZ_Model_GitHub_v2_complete.zip)**

The archive contains the original Python code, extended simulations, 28 figures in PNG and PDF formats, numerical datasets, scientific documentation and reproduction scripts. Extract it locally to preserve the directory structure.

## Theoretical framework

The dimensionless two-band lattice Hamiltonian is

$$
h(\mathbf{k})=\sin k_x\,\sigma_x+\sin k_y\,\sigma_y+(m+\cos k_x+\cos k_y)\sigma_z.
$$

The full spin-conserving model is $H(\mathbf{k})=\operatorname{diag}[h(\mathbf{k}),h^*(-\mathbf{k})]$. The torus is periodic in both directions; the cylinder is open along $x$ and periodic along $y$; the rectangle is open in both directions.

## Scope

- Bulk electronic dispersion and mass-dependent gap closures.
- Berry curvature, gauge-invariant lattice Chern numbers, Wilson loops and momentum-space pseudospin textures.
- Topological phase diagrams and the $\mathbb{Z}_2$ invariant in the spin-conserving limit.
- Boundary-resolved spectra, helical edge modes, localisation lengths, inverse participation ratios and group velocities.
- Finite-width hybridisation, density of states (DOS) and local density of states (LDOS).
- Explicit real-space torus, cylinder and rectangle; twisted boundary conditions and flux-induced spectral flow.

## Selected results

The bulk gap closes at $m=-2,0,2$. With Berry connection convention $\mathcal A=-i\langle u|\nabla_k u\rangle$ and orientation $(k_x,k_y)$, the insulating phases are:

| Mass range | Block Chern number | Time-reversed block | Z₂ |
|---|---:|---:|---:|
| m < −2 | 0 | 0 | 0 |
| −2 < m < 0 | −1 | +1 | 1 |
| 0 < m < 2 | +1 | −1 | 1 |
| m > 2 | 0 | 0 | 0 |

For a finite 10 × 12 lattice at $m=-1.5$:

| Geometry | Central spectral gap (lattice units) |
|---|---:|
| Torus | 1.000000 |
| Cylinder | 0.00146485 |
| Open rectangle | 0.16142064 |

Increasing the cylinder width from 10 to 20 reduces its central gap at $k_y=0$ from approximately $1.465\times10^{-3}$ to $1.431\times10^{-6}$, consistent with exponentially suppressed edge-state hybridisation. Real-space and independent Fourier spectra agree within $2.3\times10^{-14}$ for the finite torus and cylinder benchmark.

## Reproducing the calculations

Download and extract the ZIP archive, then run the following commands from its `bhz-model` directory:

```bash
python -m venv .venv
# Activate the virtual environment before installing dependencies.
python -m pip install -r requirements.txt
python run_all.py
```

The archived calculations use Python 3.13.5, NumPy 2.3.5 and Matplotlib 3.10.8. The archive includes a detailed README, data dictionary and the original December 2024 implementation.

## Model scope

All quantities are expressed in dimensionless lattice units. The four-band extension preserves spin-block conservation; its Z₂ index is obtained from the parity of a block Chern number. The calculations concern a minimal lattice model rather than a material-specific fit. Momentum-space pseudospin winding is distinct from real-space magnetic skyrmion charge.

## References

1. B. A. Bernevig, T. L. Hughes and S.-C. Zhang, *Quantum Spin Hall Effect and Topological Phase Transition in HgTe Quantum Wells*, Science **314**, 1757–1761 (2006). [DOI](https://doi.org/10.1126/science.1133734).
2. T. Fukui, Y. Hatsugai and H. Suzuki, *Chern Numbers in Discretized Brillouin Zone: Efficient Method of Computing (Spin) Hall Conductances*, J. Phys. Soc. Jpn. **74**, 1674–1677 (2005). [DOI](https://doi.org/10.1143/JPSJ.74.1674).
