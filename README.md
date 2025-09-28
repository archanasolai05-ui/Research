## Abstract  

The growing sophistication of network-based attacks underscores the need for advanced intrusion detection systems (IDS). While machine learning techniques have significantly improved detection capabilities, quantum machine learning (QML) offers a promising new frontier. This paper investigates the use of quantum neural networks (QNNs) for network anomaly detection, focusing on optimizing performance within the constraints of noisy intermediate-scale quantum (NISQ) devices.  

We propose an ultralean QNN architecture combined with an efficient feature encoding scheme that maps NetFlow data from the NF-UNSW-NB15 dataset into compact quantum circuits. Our approach achieved an F1 score of **0.86** on IonQ’s Aria-1 quantum computer, advancing the state-of-the-art in quantum-based intrusion detection.  

Furthermore, we introduce a novel *certainty factor* metric that quantifies prediction confidence and provides insights into the susceptibility of classifications to quantum noise. The results demonstrate that streamlined QNNs can deliver detection performance comparable to classical machine learning models while paving the way for uncertainty-aware quantum intrusion detection systems.  

This work highlights both the opportunities and challenges of deploying QML in cybersecurity under current quantum hardware limitations.  
