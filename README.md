# estimating-pi
 
Notebooks for estimating π with classical Monte Carlo, quantum random numbers and quantum amplitude estimation (QAE), including runs on IBM quantum hardware.
 
This repository is the supplementary material of an article submitted to the *Revista Brasileira de Ensino de Física* (RBEF). It uses the estimation of π to ask whether quantum methods offer an advantage over classical ones, and under which conditions. Each experiment compares the methods under a different criterion:
 
| Criterion | Result |
|---|---|
| Same geometric resolution (14 bits per coordinate) | Classical and quantum estimates are statistically indistinguishable; both converge to the grid value, not to π |
| Same budget of random bits | An optimal resolution exists, and it does not depend on the origin of the bits |
| Same number of oracle queries (ideal simulation) | QAE error scales close to M⁻¹, against M⁻¹ᐟ² for Monte Carlo, but QAE does not remove the discretization bias |
| Real hardware (`ibm_fez`, 156 qubits) | Qubit imbalance with no measurable effect on π; the QAE signal approaches noise from 98 two-qubit gates on |
 
The notebooks are written in **Portuguese** and organized as laboratory guides for teachers and students. The theory, equations and full discussion are in the article.
 
## Notebooks
 
| Notebook | Content | Runtime |
|---|---|---|
| `Exper1_MesmaResolucao.ipynb` | Experiment 1: pseudorandom generator vs. ideal quantum circuit at the same resolution; discretization bias; sensitivity to bit imbalance | about 1 min |
| `Exper2_MesmaEntropia.ipynb` | Experiment 2: fixed budget of random bits; bias, variance and mean squared error; optimal resolution | 1 to 2 min |
| `Exper3_QAE_OraculoCirculo.ipynb` | Experiment 3: circle oracle, Grover rotation, four QAE variants vs. Monte Carlo, effect of noise | about 25 min (about 6 min with `R = 5`) |
| `Exper4_Hardware_IBM.ipynb` | Experiment 4: quantum random numbers and QAE on an IBM processor; local rehearsal, real hardware, or re-analysis of the recorded data | 2 to 5 min locally; about 1 min of QPU on hardware |
| `Exper5_Figuras_Ruido_Hardware.ipynb` | Generates the noise and hardware figures of the article (600 dpi) from the recorded data | under 1 min |
 
Every notebook follows the same structure:
 
1. **Pense antes de executar**: guiding questions and predictions to answer before running anything.
2. **Implementação**: commented code, with an explanation of each step and of its editable parameters.
3. **Análise dos resultados**: plots and tables with reading questions; the interpretation is collapsed until opened.
4. **Desafio**: exercises and open investigations.
5. **Notas para o professor**: expected answers. Remove this section before handing a notebook to students, if you wish.
 
All notebooks keep the outputs of the reference run, so they can be studied without being executed.
 
## Data files
 
The result files written by the notebooks are included, so every figure and table of the article can be reproduced without rerunning the experiments or using quantum hardware.
 
| File | Written by | Content |
|---|---|---|
| `exp1_resumo.csv`, `exp1_runs.csv`, `exp1_vies_vs_bits.csv`, `exp1_sensibilidade_delta.csv` | Notebook 1 | Summary statistics, the 1000 estimates of each model, bias vs. bits, sensitivity to bit imbalance |
| `exp2_mse_vs_bits.csv` | Notebook 2 | Bias, standard deviation and RMSE vs. bits per coordinate |
| `exp3_qae_varredura.csv`, `exp3_recursos_portas.csv`, `exp3_ruido_fakefez.csv` | Notebook 3 | QAE vs. Monte Carlo sweep, two-qubit gate counts, estimates under the `FakeFez` noise model |
| `exp4_hardware_dados_hardware.npz` | Notebook 4 (hardware) | Raw bits and QAE counts from `ibm_fez` (100 000 shots × 140 qubits; 10 000 shots per Grover depth), with job IDs |
| `exp4_qrng_por_qubit_hardware.csv`, `exp4_pi_hardware_hardware.csv`, `exp4_qae_hardware_hardware.csv` | Notebook 4 (hardware) | Per-qubit imbalance, π from hardware bits, QAE estimates |
| `exp4_hardware_dados_ensaio.npz` and the three `*_ensaio.csv` files | Notebook 4 (local rehearsal) | The same analyses on the simulated `FakeFez` processor |
 
Notebook 4 saves its files without the `_hardware` / `_ensaio` suffix. The suffixes were added afterwards to keep the results of both modes. If you run notebook 4 yourself, rename its output accordingly before using it in notebook 5.
 
## How to run
 
### Google Colab (recommended)
 
Open a notebook directly from this repository:
 
```
https://colab.research.google.com/github/eriminas/estimating-pi/blob/main/<notebook>.ipynb
```
 
Notebooks 1 to 4 begin with a step that installs the required packages; run it, then run the cells in order. Notebook 5 asks you to upload the data files it needs if they are not in the working folder.
 
### Locally
 
Clone the repository and keep the notebooks and data files in the same folder:
 
```bash
git clone https://github.com/eriminas/estimating-pi.git
cd estimating-pi
pip install numpy scipy pandas matplotlib qiskit qiskit-aer qiskit-algorithms qiskit-ibm-runtime
jupyter lab
```
 
### IBM quantum hardware
 
Notebook 4 runs in three modes, set in its first step:
 
| Mode | Setting | Cost |
|---|---|---|
| Local rehearsal (default) | `USE_REAL_HARDWARE = False` | No account, no QPU time |
| Real hardware | `USE_REAL_HARDWARE = True` and an IBM Quantum token | About 1 min of QPU time |
| Re-analysis of the recorded data | `USE_REAL_HARDWARE = False`, `OUT_FILE = "exp4_hardware_dados_hardware.npz"`, and skip the execution step | No QPU time |
 
For the real-hardware mode, store your token in Colab's *Secrets* under the name `IBM_QUANTUM_TOKEN`, or save it with `QiskitRuntimeService.save_account(...)` outside Colab. Never write the token in a notebook.
 
## Reproducibility
 
Random seeds are fixed (`SEED = 2026`), so rerunning notebooks 1 to 3 should reproduce the recorded outputs, up to small differences between library versions. Hardware results depend on the processor's calibration and will differ from run to run.
 
## Citation
 
If you use this material, please cite the article:
 
```
[Authors]. Estimativa de π com métodos clássicos e quânticos: uma investigação sobre
vantagem quântica organizada como sequência didática baseada em problemas.
Revista Brasileira de Ensino de Física (submitted).
```
 
## License
 
Released under the MIT License. See `LICENSE`.
 
