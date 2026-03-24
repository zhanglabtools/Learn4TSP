# Learning-Based TSP-Solvers Tend to Be Overly Greedy

![arXiv badge](https://img.shields.io/badge/arXiv-2502.00767-red)

This repository contains the code and resources for our research article titled [**"Learning-Based TSP-Solvers Tend to Be Overly Greedy"**](https://arxiv.org/pdf/2502.00767). The article reveals the greedy behavior of learning-based solvers, i.e., always choosing the nearest neighbor nodes to construct the solution path.

### Our Contributions

In this study, we construct a statistical measure called the *nearest-neighbor density* and validate the greedy behavior of the learning-based solvers introduced by data sampling from uniform or normal distributions and real-world city instances. 
- We provide the asymptotic lower bound of the nearest-neighbor density under uniform distribution and formulate a mathematical conjecture. This conjecture could be a **significant open problem** in probability theory, graph theory, and combinatorial optimization.
- We leverage the nearest-neighbor density to develop augmented instances for TSP deep-learning solvers. These instances are constructed based on distributional shifts and node perturbations. We verify that these more diverse instances effectively interfere with learning-based solvers. By using these instances as augmented TSP instances, we fine-tune some base solvers and confirm a substantial improvement in the generalization performance.
- Although our data augmentation method based on nearest-neighbor density can improve the learning-based solvers' performance, it is not complete. Unless NP = co-NP, there does not exist an effective and complete data augmentation method. Also, we introduce the concept of efficient algorithm covering and demonstrate that unless NP = P, there is no solution to obtain a general-purpose solver by integrating polynomially many (biased) algorithms.

### Introduction to this Github repository

- This GitHub repository contains the drawing files for all the figures in the paper.

- We also provide some datasets. Among them, the *tsp50_test_concorde.txt* is for the accuracy calibration of the existing file in some previous works. *scale_free_test.txt*, *roll_test.txt*, and *TSP-50-10000.pkl* are used to test the model's performance on the **Scale-free Model**, **Drilling Model**, and **Convolution Distribution** datasets, respectively. The *tsp50_Roll_train.txt* is our fine-tuning dataset.

- The base solvers involved in the comparison all have open-source model parameters.You can refers to
  - [**TSP-GNN** https://github.com/chaitjo/learning-tsp](https://github.com/chaitjo/learning-tsp)
  - [**TSP-Transformer** https://github.com/xbresson/TSP_Transformer](https://github.com/xbresson/TSP_Transformer)
  - [**POMO** https://github.com/yd-kwon/POMO](https://github.com/yd-kwon/POMO)
  - [**Pointerformer** https://github.com/Pointerformer/Pointerformer](https://github.com/Pointerformer/Pointerformer)
  - [**CycleFormer** https://github.com/Giventicket/CycleFormer](https://github.com/Giventicket/CycleFormer)

