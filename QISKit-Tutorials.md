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

  1. Your versions of the tutorials and the SDK match (ie. if using the ``stable``
     tutorials, you are using the ``stable`` release of the SDK). You can find
     more information about the repository convention below.
  2. If the tutorial uses an online backend, ensure that you have setup your
     Quantum Experience API token accordingly in the ``Qconfig.py`` file.
  3. The issue has not been reported already - check this wiki page for common
     issues that might be relevant.

- **A tutorial that uses an online backend fails after** ``Q_program.execute()``.

  Depending on the complexity of the quantum program and other factors, such as
  the amount of users trying to access a particular online backend and the length
  of the queue, some backend calls might *timeout* during your run.

  If the output of a ``Q_program.execute()`` cell displays lines similar to:

  ```
  status = RUNNING (10 seconds)
  status = RUNNING (20 seconds)
  ...
  status = RUNNING (230 seconds)
  status = RUNNING (240 seconds)
  ```

  and the last value (240) is the same as the ``timeout`` parameter for the
  ``Q_program.execute(..., timeout=240)`` call, please try using a higher
  value for the parameter, or executing the tutorial at a different time.

- **A tutorial that uses an online backend fails with a 400 error**.

  Some online backends might be temporarily unavailable. If you encounter a
  error that reports a 400 HTTP code, please try executing the tutorial again
  at a later time, as it might be a temporary availability issue.

- **A problem when permuting the output of measurement on real devices**.

  There are reports that the real-device backends do not give the correct permutation of measurements.
  This is the issue here: https://github.com/QISKit/qiskit-sdk-py/issues/2
  
  For example with the following QASM, the output should be "00010" on the 5-qubit real-device backend.  
  ```
  OPENQASM 2.0;
  include "qelib1.inc";
  qreg q[5];
  creg c[5];

  x q[2];
  measure q[0] -> c[0];
  measure q[1] -> c[2];
  measure q[2] -> c[1];
  ```

  The simulator gives the correct answer but when the above QASM is executed on the real devices, 
  the answer is "00100", which is as if no permutation is applied and therefore is wrong. 
  We are working to correct the problem with the next release of QISKit. 
  The current workaround is to manually apply the permutation in the python code instead of 
  relying on the QASM file. 


Repository convention
---------------------

- **What is the difference between the** ``stable`` **and** ``master`` **branches**?

  The repository is structured in two branches:

  -  ``stable``: contains tutorials that are compatible with the latest stable
     version of the SDK (ie. the one installed with ``pip install qiskit``).
  -  ``master``: contains tutorials that are compatible with the latest development
     version of the SDK (ie. the one installed using
     ``git clone https://github.com/QISKit/qiskit-sdk-py.git``).

- **What branch should I use**?

  In general, using the ``stable`` branch is recommended, as it benefits from a more
  stable and tested environment, along with making it easy to install the SDK.

  However, you might use ``master`` if the tutorial you are interested in (or the one
  you are creating) requires some "bleeding edge" features that run only with the
  development branch of the SDK. In that case, please be aware that you will need to
  clone the `SDK repository <https://github.com/QISKit/qiskit-sdk-py>`__ in order to
  be able to use those features.

- **How can I tell which branch I'm using**?

  If unsure, you can execute ``git branch`` on the folder where you have the tutorials
  installed. The branch with a ``*`` in front is the one currently installed in your
  system.