🚀 Project Overview
This repository contains the implementation of a hybrid diagnostic framework. It bridges the gap between state-of-the-art boosting algorithms (XGBoost) and emerging quantum-enhanced kernels (QSVC).

🧠 Classical Implementation (XGBoost)
Dataset: CDC BRFSS 2015 (253,680 records).

Best Model: XGBoost with scale_pos_weight to handle 85/15 class imbalance.

Metric: 0.83 ROC-AUC.

⚛️ Quantum Implementation (QML)
Framework: Qiskit Machine Learning.

Feature Map: ZZFeatureMap (3-qubit, linear entanglement) to map classical features into Hilbert space.

Kernel: QuantumKernel evaluation integrated with Scikit-learn SVC.

Feature Selection: Mutual Information (SelectKBest) used to optimize dimensionality for quantum circuit constraints.

🛠️ Tech Stack
Classical: Python, Pandas, Scikit-learn, XGBoost.

Quantum: Qiskit v0.43, Qiskit Machine Learning, Aer Simulator.
