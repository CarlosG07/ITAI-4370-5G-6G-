# Project Documentation

## ITAI 4370 – AI in 5G/6G Telecommunications

## Overview

This section documents my practical laboratory exercises
and midterm assessment, demonstrating the application
of telecommunications fundamentals, Python programming,
machine learning, and intelligent network optimization.

## Project 1: Digital Communication Systems

### Problem Statement
Understand how digital information is transmitted
through a communication system.

### Methodology
Developed a block diagram representing the communication
process, including modulation, transmission, and reception.

### Learning Outcome
Developed an understanding of the fundamental components
of digital communication systems.

[View Laboratory 1](L01_4370.pdf)

## Project 2: Free-Space Path Loss Simulation

### Problem Statement
Investigate how transmission distance affects wireless
signal strength.

### Tools and Methods
- Python
- Google Colab
- NumPy
- Matplotlib
- Free-space path loss simulation

### Results
At 2.4 GHz, the path loss increased from 100.04 dB
at 1 km to 126.06 dB at 20 km.

### Interpretation
Increasing transmission distance results in greater
signal attenuation, demonstrating the importance of
distance in wireless network design.

[View Laboratory 2](L02_4370.pdf)

## Project 3: AI-Based Network Traffic Prediction

### Problem Statement
Use machine learning to identify network traffic patterns
and predict future network demand.

### Methods
- Historical traffic analysis
- Data visualization
- Time-series analysis
- Machine learning evaluation

### Results

| Metric | Result |
| --- | --- |
| Training R² | 0.946 |
| Testing R² | 0.893 |
| Training MSE | 17.59 |
| Testing MSE | 34.64 |

### Interpretation
The results demonstrate the potential of machine
learning for network traffic forecasting, capacity
planning, and intelligent resource allocation.

[View Laboratory 3](L03_4370.jpg)

## Project 4: Linear Regression and Traffic Prediction

### Problem Statement
Investigate how feature engineering and linear regression
can improve network traffic prediction.

### Methods
- Linear regression
- Lag features
- Moving averages
- Feature engineering
- Model evaluation

### Results
- Training samples: 6,840
- Testing samples: 1,584
- Features: 16
- Reported testing R²: 1.0000

### Interpretation
The model produced nearly perfect reported predictions.
However, these results require further investigation
to rule out potential data leakage and confirm
generalization to unseen network traffic.

[View Laboratory 4](L04_4370.pdf)

## Project 5: Edge AI and Model Optimization

### Problem Statement
Evaluate AI model optimization techniques for
resource-constrained edge computing environments.

### Methods
- Model pruning
- Knowledge distillation
- INT8 quantization
- Model performance comparison

### Results

| Model | Accuracy | Size |
| --- | --- | --- |
| Baseline | 93.50% | 51.26 KB |
| Pruned | 93.05% | 13.76 KB |
| Distilled | 90.85% | 4.89 KB |
| Quantized | 92.60% | 21.81 KB |

### Interpretation
Model compression can reduce computational and storage
requirements while maintaining relatively high accuracy.
These techniques are important for deploying AI models
in edge computing and next-generation networks.

[View Laboratory 5](L05_4370.pdf)

## Project 6: Midterm – Network Traffic Forecasting

### Problem Statement
Analyze and predict network traffic across multiple
communication routes.

### Methodology
Compared actual and predicted network traffic using
data visualization and predictive modeling.

### Learning Outcome
Developed an understanding of how AI-based forecasting
can support proactive network management and resource
allocation.

[View Midterm Assessment](MT_4370.pdf)

## Final Capstone Portfolio

The final capstone integrates knowledge from all
13 course modules, covering telecommunications
fundamentals, 5G/6G, Open RAN, network optimization,
cybersecurity, edge computing, sustainability,
and ethical AI.

[View Capstone Portfolio](Capstone_4370.pdf)

## Source Code and Reproducibility

The following original Google Colab notebooks provide
supporting evidence of my practical Python programming,
machine learning implementation, data analysis,
visualization, and model optimization.

- [Laboratory 3 – Network Traffic Prediction](Laboratory3_ITAI4370.ipynb)
- [Laboratory 4 – Linear Regression](Lab4_ITAI4370.ipynb)
- [Laboratory 5 – Edge AI and Model Optimization](Lab05_4370.ipynb)

These notebooks complement the laboratory results and
provide additional insight into the methodologies,
implementation, and technical skills developed
throughout the course.

## Conclusion

These practical exercises demonstrate my progression
from fundamental telecommunications concepts to
advanced AI applications in modern communication
networks.

[Return to Main Portfolio](README.md)
