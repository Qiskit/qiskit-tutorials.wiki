Welcome to the qiskit-tutorial wiki!
====================================

[IMPORTANT] The Order of the Qubits
-----------------------------------
Please note that in the real devices and simulators, the qubits are numbered from right-to-left. That is, if a measurement on a five-qubit real device (or, simulator) gives the result "00101", this means `q[0]=1`, `q[1]=0`, `q[2]=1`, `q[3]=0`, and `q[4]=0`. The ordering from right-to-left is different from the usual ordering used in the [IBM Q Experience tutorial](https://quantumexperience.ng.bluemix.net/qx/tutorial?sectionId=full-user-guide&page=003-Multiple_Qubits_Gates_and_Entangled_States~2F041-Multiple_Qubits), 
where the qubits are ordered from left-to-right.

The ordering of the qubits is also mentioned [here](https://nbviewer.jupyter.org/github/QISKit/qiskit-tutorial/blob/stable/1_introduction/quantum_gates_and_linear_algebra.ipynb). Notice that the unitary matrices that represent the gates can be different due to the ordering.  

Troubleshooting
---------------

- **A tutorial is not working on my system**

  Please make sure that:

  1. You have the latest qiskit installed. You can check the version of your qiskit by `pip install -U qiskit`. 
  2. If the tutorial uses an online backend, ensure that you have setup your
     Quantum Experience API token accordingly in the ``Qconfig.py`` file.
  3. The issue has not been reported already - check this wiki page for common
     issues that might be relevant.

- **Running tutorials with older version of qiskit**

  Some of the tutorial notebooks do not work with the latest qiskit. In that case, you can create a conda environment that uses older qiskit, say, version 0.4.15 by running `conda create env -f QISKitenvOld.yml` where the `QISKitenvOld.yml` contains the following lines:
```
name: QISKitenvOld
dependencies:
- python=3
- pip
- notebook
- scipy
- pip:
  - qiskit==0.4.15
```
  You can then install the `QISKitenvOld` kernel into jupyter notebook by running:
```
ipython kernel install --name QISKitenvOld --user
```
  After that, when running the notebook change the kernel to `QISKitenvOld` to use the older version of qiskit.
  