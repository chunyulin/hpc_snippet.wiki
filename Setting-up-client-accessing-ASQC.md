# Quick start
We will work on the Quantum cluster that already has VPN to ASQC. 

#### 1. First create venv and install QUA/QUAM-related packages.
```
## Create&Activate venv
pip -m venv <venv_path>
source <venv_path>/bin/activate

## Install package
git clone -b as_quam_qualibrate --single-branch https://github.com/asqum/qua-libs.git
pip install -e ./qua-libs/Quantum-Control-Applications-QuAM/Superconducting
```
See also [README on asqum repo (qiskit_to_qua branch)](https://github.com/asqum/qua-libs/blob/qiskit_to_qua/Quantum- Control-Applications-QuAM/Superconducting/README.md)

#### 2. Run a simple Bell circuit
Run the code via `python 0_bell.py` with the code as below:
Config file on brnch as_quam_qualibrate
```
from qiskit import QuantumCircuit, transpile
from quam_libs.components import QuAM
from quam_libs.experiments.qiskit_circuit import design_qua_program_from_qiskit, run_qua_program_and_return_results, create_target

CONFIG="/beegfs/home/lincy/asqc/qua-libs/Quantum-Control-Applications-QuAM/Superconducting/configuration/quam_state/as-qpu-5q4c"
machine = QuAM.load(CONFIG)
qmm = machine.connect()
qm = qmm.open_qm(machine.generate_config(), close_other_machines=True)

n_shots = 1024
manual_transpile = True
target_qubit_indices = [0,1]
target_qubits = [machine.active_qubits[i] for i in target_qubit_indices]

for qubit in target_qubits:
    qubit.macros['reset'].reset_type='thermalize'
    qubit.macros['reset'].thermalize_time = qubit.thermalization_time

## Bell circuit
qc = QuantumCircuit(len(target_qubits), len(target_qubits))
qc.h(0)
qc.cx(0, 1)
qc.measure(0, 0)
qc.measure(1, 1)

if manual_transpile:
    optimization_level = 1
    target = create_target(machine)
    qc = transpile(qc, target=target, initial_layout=target_qubit_indices, optimization_level=optimization_level)
    prog = design_qua_program_from_qiskit(qc, machine, n_shots=n_shots)
    results = run_qua_program_and_return_results(prog, machine, qc, n_shots, qm)
else:
    optimization_level = 1 # Default optimization level is 1, has to be specified if manual_transpile is False
    prog = design_qua_program_from_qiskit(qc, machine, target_qubits, n_shots, optimization_level)
    results = run_qua_program_and_return_results(prog, machine, qc, n_shots, qm)

print(results)   # {"c": {"00": 512, "11": 512} }Press any key to continue...
```  