# Hands-On Machine Learning with Scikit-Learn, Keras & TensorFlow

## Code Reproduction and Concept Notes
This repository contains chapter-by-chapter Jupyter notebooks based on *Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow: Concepts, Tools, and Techniques to Build Intelligent Systems* by Aurélien Géron (O’Reilly).

The goal is twofold:
- reproduce key workflows and experiments in runnable form, and
- document the core ideas in plain, practical language directly inside the notebooks.

## Repository Overview
Each chapter lives in its own folder and is documented as a notebook-first “lab book”: brief theory sections, small code snippets, and implementation patterns that reflect the chapter’s main points.

This work was prepared as an individual enrichment task for Machine Learning / Deep Learning coursework, with emphasis on strengthening both conceptual understanding and implementation discipline.

## Main Objectives
- Build strong intuition for classical ML and deep learning fundamentals  
- Practice implementing models with standard Python ML tooling  
- Maintain structured notes per chapter (definitions, trade-offs, failure modes)  
- Keep the project easy to navigate and reuse as a study reference  

## Project Structure
- One folder per chapter (e.g., `chapter-04-training-models/`)
- One primary notebook per chapter (e.g., `chapter-04.ipynb`)
- Notes and explanations are embedded directly in the notebook cells

## Chapter Overview

### Part I — Fundamentals of Machine Learning

| Chapter | Title | What you’ll cover (brief) |
|---:|---|---|
| 1 | [The Machine Learning Landscape](chapter-01-the-machine-learning-landscape/chapter-01.ipynb) | Core ML concepts, learning system types, common pitfalls, evaluation mindset. |
| 2 | [End-to-End Machine Learning Project](chapter-02-end-to-end-machine-learning-project/chapter-02.ipynb) | Full workflow: data, preprocessing, training, validation, deployment considerations. |
| 3 | [Classification](chapter-03-classification/chapter-03.ipynb) | Metrics, error analysis, ROC/PR, multiclass/multilabel patterns. |
| 4 | [Training Models](chapter-04-training-models/chapter-04.ipynb) | Optimization view: GD variants, regularization, learning curves. |
| 5 | [Support Vector Machines](chapter-05-support-vector-machines/chapter-05.ipynb) | Margins, kernels, classification/regression, practical tuning. |
| 6 | [Decision Trees](chapter-06-decision-trees/chapter-06.ipynb) | CART, impurity measures, regularization, instability. |
| 7 | [Ensemble Learning and Random Forests](chapter-07-ensemble-learning-and-random-forests/chapter-07.ipynb) | Voting, bagging, boosting, stacking, variance reduction. |
| 8 | [Dimensionality Reduction](chapter-08-dimensionality-reduction/chapter-08.ipynb) | PCA (+ variants), nonlinear methods, when reduction helps. |
| 9 | [Unsupervised Learning Techniques](chapter-09-unsupervised-learning-techniques/chapter-09.ipynb) | Clustering, mixtures, anomaly/novelty detection, density estimation. |

### Part II — Neural Networks and Deep Learning

| Chapter | Title | What you’ll cover (brief) |
|---:|---|---|
| 10 | [Introduction to Artificial Neural Networks with Keras](chapter-10-introduction-to-artificial-neural-networks-with-keras/chapter-10.ipynb) | Perceptron→MLP, backprop basics, activations, Keras workflow template. |
| 11 | [Training Deep Neural Networks](chapter-11-training-deep-neural-networks/chapter-11.ipynb) | Initialization, normalization, optimizers/schedules, regularization, transfer learning. |
| 12 | [Custom Models and Training with TensorFlow](chapter-12-custom-models-and-training-with-tensorflow/chapter-12.ipynb) | Custom layers/losses, training loops, TensorFlow building blocks. |
| 13 | [Loading and Preprocessing Data with TensorFlow](chapter-13-loading-and-preprocessing-data-with-tensorflow/chapter-13.ipynb) | `tf.data` pipelines, TFRecords, parallelism/prefetching, preprocessing layers. |
| 14 | [Deep Computer Vision Using CNNs](chapter-14-deep-computer-vision-using-convolutional-neural-networks/chapter-14.ipynb) | Convolutions/pooling, classic CNNs, transfer learning, detection/segmentation map. |
| 15 | [Processing Sequences Using RNNs and CNNs](chapter-15-processing-sequences-using-rnns-and-cnns/chapter-15.ipynb) | Sequence modeling, LSTM/GRU, forecasting, 1D CNN alternatives. |
| 16 | [Natural Language Processing with RNNs and Attention](chapter-16-natural-language-processing-with-rnns-and-attention/chapter-16.ipynb) | Embeddings, encoder–decoder, attention, Transformer perspective. |
| 17 | [Representation Learning and Generative Learning](chapter-17-representation-learning-and-generative-learning/chapter-17.ipynb) | Autoencoders, VAEs, GANs, representation vs generation trade-offs. |
| 18 | [Reinforcement Learning](chapter-18-reinforcement-learning/chapter-18.ipynb) | Agent-environment loop, policy gradients, Q-learning, DQN building blocks. |
| 19 | [Training and Deploying TensorFlow Models at Scale](chapter-19-training-and-deploying-tensorflow-models-at-scale/chapter-19.ipynb) | SavedModel, serving/versioning, cloud/edge/web deployment, acceleration, distributed training. |

## Tools and Technologies
- Python
- NumPy
- Pandas
- Matplotlib
- scikit-learn
- TensorFlow 2 / Keras
- Jupyter Notebook

## Reference
Aurélien Géron. *Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow (2nd Edition).* O’Reilly Media.
