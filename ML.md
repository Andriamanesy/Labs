# 🤖 Machine Learning & AI - Programme Expert

## Vue d'ensemble

Programme complet de **100 exercices** pour maîtriser **linear algebra, statistics, supervised/unsupervised learning, neural networks**.

- **Format** : Python (NumPy, Pandas, scikit-learn, TensorFlow, PyTorch)
- **Progression** : Débutant ML → ML engineer/researcher
- **Durée Estimée** : 16-20 semaines (20-25 ex/semaine)
- **Prérequis** : Linear algebra, calculus, statistics, Python programming

---

## ⚙️ Setup & Outils Essentiels

### Installation
```bash
# Data science stack
pip install numpy pandas scipy matplotlib seaborn

# Machine learning libraries
pip install scikit-learn xgboost lightgbm

# Deep learning
pip install tensorflow keras torch torchvision

# Notebooks & visualization
pip install jupyter matplotlib plotly

# Advanced tools
pip install optuna wandb ray
pip install transformers huggingface-hub

# Datasets
pip install datasets kaggle
```

### Environment Setup
```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
```

---

## 🟥 Module 1 : Linear Algebra Fundamentals (Exercices 1-15)

### Exercice 1 : Vectors & Vector Operations
- **Objectif** : Vector basics for ML
- **Consigne** : Addition, scalar multiplication, dot product
- **Numpy** : np.array, np.dot, np.linalg.norm

### Exercice 2 : Matrices & Matrix Operations
- **Objectif** : 2D arrays, fundamental to ML
- **Consigne** : Addition, multiplication, transpose
- **Property** : Matrix multiplication non-commutative

### Exercice 3 : Matrix Decomposition (SVD)
- **Objectif** : Singular Value Decomposition
- **Consigne** : A = U * Σ * V^T, rank approximation
- **Usage** : Dimensionality reduction, image compression

### Exercice 4 : Eigenvalues & Eigenvectors
- **Objectif** : A*v = λ*v, principal directions
- **Consigne** : Find eigenvalues of covariance matrix
- **PCA** : Eigenvectors are principal components

### Exercice 5 : Determinant & Inverse
- **Objectif** : Matrix properties
- **Determinant** : Volume scaling, invertibility
- **Inverse** : A^-1 such that A*A^-1 = I

### Exercice 6 : Rank & Linear Independence
- **Objectif** : Dimensionality of vector space
- **Rank** : Number of independent rows/columns
- **Full Rank** : Invertible matrix (rank = min(m,n))

### Exercice 7 : Vector Spaces & Basis
- **Objectif** : Span, dimension, basis vectors
- **Consigne** : Represent any vector in space via basis
- **Change of Basis** : Transform coordinates

### Exercice 8 : Norms & Distance Metrics
- **Objectif** : L1, L2, L∞ norms
- **L2 Norm** : Euclidean distance (sqrt of sum of squares)
- **L1 Norm** : Manhattan distance (sum of absolute values)

### Exercice 9 : Orthogonality & Gram-Schmidt
- **Objectif** : Orthogonal vectors, orthonormal basis
- **Gram-Schmidt** : Algorithm to orthogonalize vectors
- **Usage** : QR decomposition

### Exercice 10 : Positive Semi-Definite Matrices
- **Objectif** : Covariance matrices are PSD
- **Property** : All eigenvalues ≥ 0
- **Usage** : Kernel methods, Cholesky decomposition

### Exercice 11 : Matrix Calculus & Gradients
- **Objectif** : ∇f = derivative with respect to vector
- **Chain Rule** : ∂L/∂w = ∂L/∂z * ∂z/∂w
- **Critical** : Core of backpropagation

### Exercice 12 : Quadratic Forms
- **Objectif** : x^T * A * x functions
- **Consigne** : Hessian matrix (second derivative)
- **Optimization** : Critical for convexity

### Exercice 13 : Matrix Norms
- **Objectif** : Frobenius, spectral norms
- **Consigne** : Measure matrix "size"
- **Usage** : Regularization, convergence analysis

### Exercice 14 : Numerical Stability
- **Objectif** : Floating point precision issues
- **Consigne** : Avoid subtraction of similar numbers
- **Example** : Numerically stable variance computation

### Exercice 15 : Practical Linear Algebra in ML
- **Consigne** : Solve normal equations, matrix factorization
- **Code** : NumPy operations for ML algorithms

---

## 🟧 Module 2 : Statistics & Probability (Exercices 16-30)

### Exercice 16 : Probability Distributions
- **Objectif** : Normal, Bernoulli, Categorical, etc.
- **Consigne** : PDF/PMF, CDF, sampling
- **Parameter** : Mean, variance characterize distribution

### Exercice 17 : Bayes Theorem
- **Objectif** : P(A|B) = P(B|A)*P(A) / P(B)
- **Consigne** : Update beliefs with new evidence
- **Usage** : Naive Bayes, probabilistic models

### Exercice 18 : Maximum Likelihood Estimation (MLE)
- **Objectif** : Find parameters maximizing likelihood
- **Consigne** : Loss = -log(likelihood)
- **Connection** : Cross-entropy loss for classification

### Exercice 19 : Bayesian Estimation
- **Objectif** : Posterior = Likelihood * Prior / Evidence
- **Prior** : Domain knowledge, regularization
- **Advantage** : Uncertainty quantification

### Exercice 20 : Confidence Intervals & Hypothesis Testing
- **Objectif** : Statistical inference
- **Consigne** : t-test, p-values, significance level
- **Caution** : p-hacking, multiple testing corrections

### Exercice 21 : Variance & Bias Decomposition
- **Objectif** : Error = Bias² + Variance + Irreducible
- **Bias** : Underfitting, too simple model
- **Variance** : Overfitting, too complex model

### Exercice 22 : Central Limit Theorem
- **Objectif** : Sample mean ~ Normal(μ, σ²/n)
- **Consigne** : Distribution of estimators
- **Usage** : Confidence intervals, hypothesis tests

### Exercice 23 : Correlation & Covariance
- **Objectif** : Measure linear relationship
- **Correlation** : Normalized (-1 to 1)
- **Causation** : Correlation ≠ causation!

### Exercice 24 : Entropy & Information Theory
- **Objectif** : Shannon entropy, KL divergence
- **Entropy** : -Σ p(x) * log(p(x)), uncertainty
- **Usage** : Information gain for decision trees

### Exercice 25 : Conditional Probability & Independence
- **Objectif** : P(A|B), conditional vs joint
- **Independence** : P(A,B) = P(A)*P(B)
- **Usage** : Probabilistic graphical models

### Exercice 26 : Continuous vs Discrete Distributions
- **Objectif** : Integral vs summation for probability
- **Consigne** : PDF integrates to 1, PMF sums to 1
- **Approximation** : Monte Carlo sampling

### Exercice 27 : Likelihood Ratios & Log-Odds
- **Objectif** : Compare model evidence
- **Likelihood Ratio** : P(data|M1) / P(data|M2)
- **Log-Odds** : Numerical stability

### Exercice 28 : Regularization & Prior Selection
- **Objectif** : Prevent overfitting
- **L1** : Laplace prior, feature selection
- **L2** : Gaussian prior, weight decay

### Exercice 29 : Expectation-Maximization (EM)
- **Objectif** : Find MLE with latent variables
- **E-step** : Compute expected latent values
- **M-step** : Update parameters

### Exercice 30 : Practical Statistics in ML
- **Consigne** : Cross-validation, metrics interpretation
- **Code** : Scikit-learn, statistical tests

---

## 🟨 Module 3 : Supervised Learning (Exercices 31-60)

### Exercice 31 : Linear Regression
- **Objectif** : y = w*x + b, minimize MSE
- **Closed Form** : w = (X^T*X)^-1 * X^T * y
- **Normal Equations** : Solve directly

### Exercice 32 : Logistic Regression
- **Objectif** : Binary classification, σ(w*x) outputs probability
- **Consigne** : Cross-entropy loss
- **Decision Boundary** : Linear in feature space

### Exercice 33 : Softmax Regression
- **Objectif** : Multi-class classification
- **Consigne** : Softmax outputs probability distribution
- **Loss** : Cross-entropy per class

### Exercice 34 : Support Vector Machines (SVM)
- **Objectif** : Maximum margin classifier
- **Consigne** : Solve quadratic program
- **Kernel Trick** : Non-linear decision boundaries

### Exercice 35 : Kernel Methods
- **Objectif** : Transform to higher dimensions without explicit mapping
- **RBF Kernel** : exp(-γ*||x1-x2||²), non-linear
- **Polynomial Kernel** : (x1*x2 + c)^d

### Exercice 36 : Decision Trees
- **Objectif** : Hierarchical splitting
- **Consigne** : Information gain, entropy
- **Overfitting** : Prune or limit depth

### Exercice 37 : Random Forests
- **Objectif** : Ensemble of trees
- **Bagging** : Bootstrap samples → different trees
- **Robustness** : Averaging reduces variance

### Exercice 38 : Gradient Boosting (XGBoost, LightGBM)
- **Objectif** : Sequential trees correcting errors
- **Consigne** : Build tree → add to ensemble
- **Performance** : Often wins competitions

### Exercice 39 : Naive Bayes
- **Objectif** : Probabilistic classifier
- **Assumption** : Features conditionally independent
- **Simplicity** : Fast training & prediction

### Exercice 40 : k-Nearest Neighbors (kNN)
- **Objectif** : Classify by majority vote of k neighbors
- **Consigne** : Distance metric, k selection
- **Lazy Learning** : No training, prediction slow

### Exercice 41 : Neural Networks Basics
- **Objectif** : Universal function approximators
- **Consigne** : Layers, activations, weights
- **Non-linearity** : ReLU, sigmoid, tanh

### Exercice 42 : Backpropagation
- **Objectif** : Compute gradients via chain rule
- **Consigne** : ∂L/∂w = ∂L/∂output * ∂output/∂w
- **Algorithm** : Efficient via dynamic programming

### Exercice 43 : Activation Functions
- **Objectif** : Add non-linearity
- **ReLU** : max(0, x), most common
- **Sigmoid** : σ(x) = 1/(1+e^-x), squashes to [0,1]
- **Tanh** : tanh(x), squashes to [-1,1]

### Exercice 44 : Weight Initialization
- **Objectif** : Prevent vanishing/exploding gradients
- **Xavier** : N(0, 1/n_in)
- **He** : N(0, 2/n_in), for ReLU

### Exercice 45 : Batch Normalization
- **Objectif** : Stabilize training
- **Consigne** : Normalize layer inputs to N(0,1)
- **Benefit** : Higher learning rates, faster convergence

### Exercice 46 : Dropout Regularization
- **Objectif** : Prevent overfitting
- **Consigne** : Randomly drop activations during training
- **Effect** : Ensemble averaging, noise robustness

### Exercice 47 : Optimization Algorithms
- **SGD** : Stochastic gradient descent
- **Momentum** : Accelerate in consistent direction
- **Adam** : Adaptive momentum + RMSprop

### Exercice 48 : Learning Rate Scheduling
- **Objectif** : Decrease LR during training
- **Consigne** : Exponential decay, step decay, cosine annealing
- **Warmup** : Increase LR initially

### Exercice 49 : Hyperparameter Tuning
- **Objectif** : Grid search, random search, Bayesian optimization
- **Optuna** : Efficient hyperparameter search
- **Trade-off** : Exploration vs exploitation

### Exercice 50 : Cross-Validation Strategies
- **Objectif** : k-fold validation, time-series split
- **Consigne** : Estimate generalization error
- **Nested CV** : Tuning + evaluation

### Exercice 51 : Class Imbalance
- **Objectif** : Handle unbalanced datasets
- **Oversampling** : SMOTE synthetic samples
- **Undersampling** : Remove majority samples
- **Weight** : Penalize minority differently

### Exercice 52 : Metric Selection
- **Objectif** : Accuracy, precision, recall, F1, AUC
- **Accuracy** : Bad for imbalanced data
- **F1** : Harmonic mean of precision & recall
- **AUC** : Threshold-independent metric

### Exercice 53 : ROC Curves & Threshold Selection
- **Objectif** : Plot TPR vs FPR at different thresholds
- **AUC** : Area under curve, probability ranking metric
- **Threshold** : Choose based on business needs

### Exercice 54 : Ensemble Methods (Voting, Stacking)
- **Voting** : Majority vote or averaging
- **Stacking** : Learn how to combine base models
- **Blending** : Holdout set for combination

### Exercice 55 : Transfer Learning
- **Objectif** : Reuse pre-trained models
- **Fine-tuning** : Adjust weights for new task
- **Benefit** : Faster training, better performance

### Exercice 56 : Attention Mechanisms
- **Objectif** : Weight importance of inputs
- **Self-Attention** : Attend to all positions
- **Transformer** : Architecture using attention

### Exercice 57 : Sequence Models (LSTM, GRU)
- **Objectif** : Handle sequential data
- **LSTM** : Long Short-Term Memory, vanishing gradient solution
- **GRU** : Gated Recurrent Unit, simpler

### Exercice 58 : Time Series Forecasting
- **Objectif** : Predict future values
- **ARIMA** : Autoregressive model
- **Neural** : LSTM, Transformer for sequences

### Exercice 59 : Interpretability & Explainability
- **Objectif** : Understand model decisions
- **SHAP** : Feature importance via shapley values
- **LIME** : Local interpretable model-agnostic

### Exercice 60 : Practical Supervised Learning
- **Consigne** : Build end-to-end pipeline
- **Dataset** : Exploration → preprocessing → training → evaluation

---

## 🟩 Module 4 : Unsupervised & Advanced Learning (Exercices 61-100)

### Exercice 61 : K-Means Clustering
- **Objectif** : Partition into k clusters
- **Consigne** : Minimize within-cluster variance
- **Limitation** : Need to specify k, sensitive to initialization

### Exercice 62 : Hierarchical Clustering
- **Objectif** : Build dendrogram
- **Agglomerative** : Bottom-up merging
- **Divisive** : Top-down splitting

### Exercice 63 : DBSCAN Clustering
- **Objectif** : Density-based, find arbitrary shapes
- **Eps** : Neighborhood radius
- **Core Points** : At least minPts neighbors

### Exercice 64 : Gaussian Mixture Models (GMM)
- **Objectif** : Probabilistic clustering
- **EM Algorithm** : Soft cluster assignment
- **Advantage** : Uncertainty quantification

### Exercice 65 : Dimensionality Reduction (PCA)
- **Objectif** : Project to lower dimensions
- **Consigne** : Keep maximum variance directions
- **Eigenvalues** : Explained variance per component

### Exercice 66 : t-SNE & UMAP
- **Objectif** : Non-linear dimensionality reduction
- **t-SNE** : Good for visualization, expensive
- **UMAP** : Faster, preserves local/global structure

### Exercice 67 : Autoencoders
- **Objectif** : Unsupervised representation learning
- **Encoder** : x → z (compressed)
- **Decoder** : z → x (reconstruction)

### Exercice 68 : Variational Autoencoders (VAE)
- **Objectif** : Generative model with latent space
- **Consigne** : Regularize latent distribution to N(0,I)
- **Generation** : Sample z, decode to generate data

### Exercice 69 : Generative Adversarial Networks (GANs)
- **Objectif** : Generator vs discriminator adversarial training
- **Consigne** : Generator fools discriminator
- **Training** : Minimax game

### Exercice 70 : Anomaly Detection
- **Objectif** : Identify outliers/unusual patterns
- **Isolation Forest** : Isolation anomalies
- **Autoencoder** : High reconstruction error = anomaly

### Exercice 71 : Recommendation Systems (Collaborative Filtering)
- **Objectif** : Predict user preferences
- **User-Based** : Similar users like similar items
- **Item-Based** : Similar items liked by same users

### Exercice 72 : Matrix Factorization
- **Objectif** : Decompose user-item matrix
- **SVD** : Singular value decomposition
- **NMF** : Non-negative matrix factorization

### Exercice 73 : Natural Language Processing (NLP) Basics
- **Objectif** : Tokenization, vectorization
- **Bag of Words** : Word frequency
- **TF-IDF** : Term frequency, inverse document frequency

### Exercice 74 : Word Embeddings (Word2Vec, GloVe)
- **Objectif** : Word to vector representation
- **Skip-gram** : Predict context from word
- **CBOW** : Predict word from context

### Exercice 75 : Transformer Models & BERT
- **Objectif** : Self-attention, bidirectional context
- **BERT** : Pre-trained transformer encoder
- **Fine-tuning** : Task-specific classification

### Exercice 76 : Language Models & GPT
- **Objectif** : Predict next token
- **Autoregressive** : Left-to-right generation
- **Large Scale** : Billions of parameters

### Exercice 77 : Sentiment Analysis
- **Objectif** : Classify positive/negative text
- **Approaches** : Lexicon-based, ML-based, transformer
- **Challenge** : Sarcasm, context-dependence

### Exercice 78 : Named Entity Recognition (NER)
- **Objectif** : Identify entities (persons, locations)
- **Tagging** : BIO tagging scheme
- **Models** : CRF, LSTM, transformer

### Exercice 79 : Computer Vision Basics
- **Objectif** : Image classification, object detection
- **CNN** : Convolutional neural networks
- **Filters** : Learn visual features hierarchically

### Exercice 80 : Image Classification (CNNs)
- **Architectures** : LeNet, VGG, ResNet, DenseNet
- **Transfer Learning** : Pre-trained ImageNet models
- **Data Augmentation** : Rotation, cropping, flipping

### Exercice 81 : Object Detection (YOLO, Faster R-CNN)
- **Objectif** : Locate & classify objects
- **YOLO** : Single-shot detector, fast
- **Faster R-CNN** : Two-stage, more accurate

### Exercice 82 : Semantic Segmentation
- **Objectif** : Pixel-level classification
- **FCN** : Fully convolutional networks
- **U-Net** : Encoder-decoder architecture

### Exercice 83 : Reinforcement Learning Basics
- **Objectif** : Agent learns from environment rewards
- **MDP** : Markov Decision Process
- **Policy** : Map state → action

### Exercice 84 : Q-Learning & DQN
- **Objectif** : Learn action-value function
- **Bellman Equation** : Q(s,a) = R + γ*max(Q(s',a'))
- **DQN** : Neural network approximation

### Exercice 85 : Policy Gradient Methods
- **Objectif** : Directly optimize policy
- **REINFORCE** : Monte Carlo policy gradient
- **Actor-Critic** : Combine value & policy learning

### Exercice 86 : Unsupervised Representation Learning
- **Objectif** : Learn features without labels
- **Contrastive Learning** : Maximize similarity of related pairs
- **SimCLR** : Contrastive framework

### Exercice 87 : Self-Supervised Learning
- **Objectif** : Use unlabeled data as own supervision
- **Masked LM** : Predict masked tokens
- **Contrastive** : Positive/negative pairs

### Exercice 88 : Few-Shot Learning
- **Objectif** : Learn from few examples
- **Prototypical Networks** : Class prototype in latent space
- **Meta-Learning** : Learn to learn

### Exercice 89 : Active Learning
- **Objectif** : Select most informative samples to label
- **Uncertainty Sampling** : Choose high-uncertainty predictions
- **Budget** : Label strategically

### Exercice 90 : Federated Learning
- **Objectif** : Train on distributed data without centralization
- **Privacy** : Keep raw data local
- **Communication** : Only share model updates

### Exercice 91 : Causal Inference
- **Objectif** : Determine cause-effect, not just correlation
- **RCT** : Randomized controlled trials
- **Propensity Score** : Match treatment/control

### Exercice 92 : Multi-Task Learning
- **Objectif** : Learn multiple related tasks simultaneously
- **Shared Representation** : Transfer knowledge between tasks
- **Regularization** : Prevent negative transfer

### Exercice 93 : Domain Adaptation
- **Objectif** : Train on one domain, test on another
- **Distribution Shift** : Handle dataset shift
- **Techniques** : Adversarial alignment, self-training

### Exercice 94 : Meta-Learning & Few-Shot
- **Objectif** : Learn to learn quickly
- **MAML** : Model-agnostic meta-learning
- **Matching Networks** : Attention-based one-shot learning

### Exercice 95 : Fairness in ML
- **Objectif** : Prevent algorithmic bias
- **Disparate Impact** : Unequal treatment of groups
- **Fairness Metrics** : Demographic parity, equalized odds

### Exercice 96 : Robustness & Adversarial Examples
- **Objectif** : Defend against adversarial attacks
- **Perturbation** : Tiny input changes fool model
- **Defense** : Adversarial training

### Exercice 97 : Model Compression & Deployment
- **Objectif** : Reduce size for inference
- **Quantization** : Reduce precision (int8 vs float32)
- **Pruning** : Remove unimportant weights

### Exercice 98 : Edge ML & TinyML
- **Objectif** : Deploy on resource-constrained devices
- **TensorFlow Lite** : Lightweight models
- **Latency** : Optimize for edge inference

### Exercice 99 : ML Pipeline & MLOps
- **Objectif** : Production ML system
- **Data Ingestion** : Collect, validate data
- **Training** : Version control, experiment tracking
- **Deployment** : Serve models, monitor drift

### Exercice 100 : Advanced ML Integration Project
- **Consigne** : Build production ML system
- **Scope** : Data → preprocessing → model → evaluation → deployment
- **Monitoring** : Performance tracking, retraining triggers

---

## 📚 Ressources Essentielles

- **"Hands-On ML"** (Aurélien Géron) - Practical guide
- **"Deep Learning"** (Goodfellow, Bengio, Courville) - Theory
- **"Probabilistic ML"** (Murphy) - Bayesian perspective
- **"Papers with Code"** - Latest research with implementations
- **FastAI** - Top-down learning approach
- **Kaggle** - Competitions & datasets

---

## 🎯 Timeline Réaliste

| Module | Ex | Semaines |
|--------|----|---------| 
| **1 - Linear Algebra** | 1-15 | 2-3 |
| **2 - Statistics** | 16-30 | 2-3 |
| **3 - Supervised** | 31-60 | 4-5 |
| **4 - Unsupervised** | 61-100 | 5-7 |

**Total : 16-20 semaines intensive**

---

## 🏆 Machine Learning Expert

Après 100 exercices, vous pouvez :
✅ Build production ML systems
✅ Choose appropriate algorithms
✅ Optimize model performance
✅ Handle edge cases & fairness
✅ Deploy & monitor models
✅ Understand cutting-edge research

**Vous êtes maintenant ML/AI Expert !** 🚀
