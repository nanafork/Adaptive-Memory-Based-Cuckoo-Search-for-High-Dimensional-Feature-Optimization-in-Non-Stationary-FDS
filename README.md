# Drift-based-Framework-with-Memory-Enhanced-CSA-for-Credit-Card-Fraud-Detection
Credit card fraud has become a significant concern in the financial sector, particularly as businesses increasingly adopt cashless payment systems. One of the critical challenges in fraud detection is concept drift where there is the change in statistical properties or the shift in data distribution over time. Many existing solutions fail to address this comprehensively. This study tackles this challenge by introducing a novel mechanism designed to effectively adapt to evolving patterns and improve fraud detection performance in dynamic environments.

## Methodological Framework
The implementation process is broken down into five major blocks i.e., Dataset Collection, Data Preprocessing, Feature Selection, Drift-Based Online Model, and Output Prediction 

<p align="center">
  <img width="400" height="530" alt="image" src="https://github.com/user-attachments/assets/3ca7d645-441f-419f-8bbe-5b0115a4fc6c" />
</p>

## Dataset
The study makes use of three datasets i.e. European Credit Cardholders Dataset (2013, 2023) and the  Synthetically Generated Dataset from Sparkov

## Data Preprocessing
The study applies normalization, removal of redundant features, feature transformation, and label encoding.

The issue of class imbalance was handled using MAHAKIL- A diversity-based oversampling technique based on the chromosomal theory of inheritance. It uses the mahalanobis distance to segregate the minority class into two bins i.e. typical and atypical. Below is the conceptual diagram

<p align="center">
  <img width="400" alt="image" src="https://github.com/user-attachments/assets/67016ceb-4dab-4252-8ff9-6635f38e5d38" />
</p>

## Feature Selection
Relevant features were selected using the Memory-Based Cuckoo Search (MCS) Algorithm. Below is pipeline of MCS.

<p align="center">
  <img width="300" alt="image" src="https://github.com/user-attachments/assets/96a6fb74-c4ce-4659-a896-9ea89eead6a2" />
</p>

## Drift-Based Online LSTM Architecture Integrated with Drift Detection Mechanisms
The Drift-Based Online LSTM Architecture is designed to handle sequential data streams in a real-time manner. Adaptive Windowing (ADWIN) and Early Drift Detection Mechanism (EEDM) were employed to handle sudden and graudal drifts respectively.

## Results
**Performance Across the Three Datasets Using Early Drift Detection Method (EDDM)**
| Datasets                                                     | Accuracy | Precision | Recall | F1-score | AUC    |
|--------------------------------------------------------------|----------|-----------|--------|----------|--------|
| European Credit Cardholders Dataset (2013)                   | 99.96%   | 99.98%    | 99.96% | 99.97%   | 99.96% |
| European Credit Cardholders Dataset (2023)                   | 99.97%   | 99.98%    | 99.96% | 99.97%   | 99.97% |
| Credit Card Transaction Fraud Detection Dataset              | 99.94%   | 99.97%    | 99.57% | 99.77%   | 99.76% |

**Performance Across the Three Datasets Using Adaptive Windowing (ADWIN)**
| Datasets                                                     | Accuracy | Precision | Recall | F1-score | AUC    |
|--------------------------------------------------------------|----------|-----------|--------|----------|--------|
| European Credit Cardholders Dataset (2013)                   | 99.97%   | 99.99%    | 99.96% | 99.97%   | 99.97% |
| European Credit Cardholders Dataset (2023)                   | 99.97%   | 99.98%    | 99.96% | 99.97%   | 99.97% |
| Credit Card Transaction Fraud Detection Dataset              | 99.75%   | 99.99%    | 99.57% | 99.78%   | 99.78% |



