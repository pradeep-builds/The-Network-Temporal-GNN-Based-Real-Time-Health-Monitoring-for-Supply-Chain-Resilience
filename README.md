# The Network Pulse: Temporal GNN-Based Real-Time Health Monitoring for Supply Chain Resilience

## Overview

Modern supply chains are complex, dynamic, and highly sensitive to disruptions. A delay or failure at one node can quickly propagate across the network, leading to large-scale inefficiencies.

This project introduces **“The Network Pulse”**, a framework designed to monitor the health of a supply chain in real time and predict potential risks before they escalate. By modeling the supply chain as a time-evolving graph, the system captures both structural relationships and temporal patterns.

---

## Key Features

* Real-time supply chain health monitoring
* Risk prediction and early warning system
* Identification of high-risk (critical) nodes
* Modeling of disruption propagation across the network
* Integration of spatial and temporal dependencies

---

## Models Used

### 1. DCRNN (Diffusion Convolutional Recurrent Neural Network)

* Captures spatio-temporal dependencies
* Models how risk diffuses across the network over time

### 2. GCN-RNN (Graph Convolutional Recurrent Neural Network)

* Combines graph structure with sequential learning
* Learns node behavior and temporal evolution

---

## Project Structure

```
delhivery-risk-prediction/
│
├── data/
│   └── delhivery_data.csv
│
├── notebooks/
│   ├── dcrnn.ipynb
│   └── gcn-rnn.ipynb
│
├── requirements/
│   ├── dcrnn_requirements.txt
│   └── gcn-rnn_requirements.txt
│
├── README.md
└── .gitignore
```

---

## Installation

### 1. Clone the Repository

```
git clone https://github.com/pradeep-builds/The-Network-Temporal-GNN-Based-Real-Time-Health-Monitoring-for-Supply-Chain-Resilience.git
cd The-Network-Temporal-GNN-Based-Real-Time-Health-Monitoring-for-Supply-Chain-Resilience
```

---

### 2. Create Virtual Environment

```
python -m venv venv
```

Activate environment:

* Windows:

```
venv\Scripts\activate
```

* Linux / Mac:

```
source venv/bin/activate
```

---

## Usage

### Run DCRNN Model

Install dependencies:

```
pip install -r requirements/dcrnn_requirements.txt
```

Run:

```
jupyter notebook notebooks/dcrnn.ipynb
```

---

### Run GCN-RNN Model

Install dependencies:

```
pip install -r requirements/gcn-rnn_requirements.txt
```

Run:

```
jupyter notebook notebooks/gcn-rnn.ipynb
```

---

## Dataset

The project uses a logistics dataset:

* `delhivery_data.csv`

Ensure the dataset is placed inside the `data/` directory or update the file path in the notebooks.

---

## Requirements

* Python 3.9 or above
* Jupyter Notebook

Dependency files:

* DCRNN → 
* GCN-RNN → 

---

## Output

The models generate:

* Risk prediction scores
* Identification of critical nodes
* Temporal behavior of disruptions
* Network-level insights

---

## Applications

* Supply chain risk management
* Logistics and transportation systems
* Real-time monitoring platforms
* Smart infrastructure systems

---

## Future Work

* Integration with real-time streaming data
* Deployment using dashboards (e.g., Streamlit)
* Scaling to larger and more complex networks
* GPU optimization for faster training

---

## Conclusion

This project demonstrates how Temporal Graph Neural Networks can be used to monitor and analyze complex supply chain systems. By continuously tracking the “Network Pulse,” it enables early detection of risks and supports more resilient and efficient operations.

---

## Author

Pradeep Rajkumar
MSc Data Science
