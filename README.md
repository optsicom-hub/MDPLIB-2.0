# MDPLIB 2.0
# The MDPLIB 2.0 Library of Benchmark Instances for Diversity Problems

**Rafael Martí**<sup>1</sup> · **Abraham Duarte**<sup>2</sup> · **Anna Martínez-Gavara**<sup>1</sup> · **Jesús Sánchez-Oro**<sup>2</sup>  
<sup>1</sup>Department of Statistics and Operations Research, University of Valencia, Spain  
<sup>2</sup>Department of Computer Science, University Rey Juan Carlos, Spain  

**Date:** March 2021

---

## Overview

The **MDPLIB 2.0** library contains **770 instances** for diversity/dispersion problems, organized by data type and source.  
It comprises **470 unconstrained instances** (Euclidean, Real, Integer) and **300 constrained instances** (for CDP and GDP).  
An extensive description of their characteristics follows.

> **Please cite as:**  
> Martí, Duarte, and Martínez-Gavara (2021). *The MDPLIB 2.0 Library of Benchmark Instances for Diversity Problems*, University of Valencia. <https://www.uv.es/rmarti/paper/mdp.html>

> **Please cite as (review paper and book):**  
> Martí, R., & Martínez-Gavara, A. (2023). *Discrete Diversity and Dispersion Maximization*. Springer.  
> Martí, R., Martínez-Gavara, A., Pérez-Peló, S., & Sánchez-Oro, J. (2022). A review on discrete diversity and dispersion maximization from an OR perspective. *European Journal of Operational Research, 299*(3), 795–813.

---

## Unconstrained benchmark instances (470)

We consider three sets depending on the distance matrix type: **Euclidean**, **Real**, and **Integer**.

### Euclidean (160 instances)

- **GKD-c**: 20 matrices (10D points), with *n* = 500 and *m* = 50.  
- **GKD-d**: 140 matrices (2D points). For each *n* ∈ {25, 50, 100, 250, 500, 1000, 2000}, there are 10 instances with *m* = ⌈*n*/10⌉ and 10 with *m* = 2⌈*n*/10⌉. Original coordinates are included to allow solution visualization.

### Real numbers (140 instances)

- **MDG-a**: 60 instances. Random real numbers in [0, 10].  
  20 with *n* = 500, *m* = 50; 20 with *n* = 2000, *m* = 200; plus 20 with *n* = 100 (solvable to optimality).  
- **MDG-b**: 60 instances. Random real numbers in [0, 1000].  
  20 with *n* = 500, *m* = 50; 20 with *n* = 2000, *m* = 200; plus 20 with *n* = 100.  
- **MDG-c**: 20 instances. Random real numbers in [0, 1000] with *n* = 3000 and *m* ∈ {300, 400, 500, 600}.

### Integer numbers (170 instances)

- **ORLIB**: 10 instances with *n* = 2500, *m* = 1000; integers in [−100, 100] off-diagonal.  
- **PI**: 10 instances with densities {10%, 30%, 50%, 80%, 100%};  
  5 with *n* = 3000, *m* = 0.5*n*; 5 with *n* = 5000, *m* = 0.5*n*.  
- **SOM-a**: 50 instances; integers in {0,…,9}.  
  For *n* = 25: *m* ∈ {2, 7}; *n* = 50: *m* ∈ {5, 15}; *n* = 100: *m* ∈ {10, 30}; *n* = 125: *m* ∈ {12, 37}; *n* = 150: *m* ∈ {15, 45}.  
- **SOM-b**: 20 instances; same generator as SOM-a.  
  For *n* = 100: *m* ∈ {10, 20, 30, 40}; *n* = 200: *m* ∈ {20, 40, 60, 80}; *n* = 300: *m* ∈ {30, 60, 90, 120}; *n* = 400: *m* ∈ {40, 80, 120, 160}; *n* = 500: *m* ∈ {50, 100, 150, 200}.  
- **MGPO**: 80 instances with relatively small *m*; integers in [1, 100].  
  40 with *n* = 1000 and *m* ∈ {50, 100} (20 each); 40 with *n* = 2000 and *m* ∈ {50, 100} (20 each).

### Summary table (unconstrained MDP)

| Set     | # Instances | Type             | Range of *n* | Range of *m* |
|---------|-------------|------------------|--------------|--------------|
| GKD-c   | 20          | Euclidean        | 500          | 50           |
| GKD-d   | 140         | Euclidean        | [25, 2000]   | [3, 400]     |
| MDG-a   | 60          | Real numbers     | [100, 2000]  | [50, 200]    |
| MDG-b   | 60          | Real numbers     | [100, 2000]  | [50, 200]    |
| MDG-c   | 20          | Real numbers     | 3000         | [300, 600]   |
| ORLIB   | 10          | Integer numbers  | 2500         | 1000         |
| PI      | 10          | Integer numbers  | {3000, 5000} | {1500, 2500} |
| SOM-a   | 50          | Integer numbers  | [25, 150]    | [2, 45]      |
| SOM-b   | 20          | Integer numbers  | [100, 500]   | [10, 200]    |
| MGPO    | 80          | Integer numbers  | [1000, 2000] | [50, 100]    |
| **Total** | **470**   | —                | **[25, 5000]** | **[2, 2500]** |

---

## Constrained benchmark instances (300)

Derived from MDPLIB subsets following **Peiró et al. (2021)** and **Martínez-Gavara et al. (2021)**.

### Capacitated Dispersion Problem (CDP) — 100 instances

For each original instance: capacities $c_i \sim U(1, 1000)$.  
Let $B = \varphi_b \sum_i c_i$, with $\varphi_b \in \{0.2, 0.3\}$.  
Two instances per original → 100 total (**Const-(CDP)**).

| Set  | # Inst. | Type       | *n*        | Capacity factor \(\varphi_b\) | Cost factor \(\varphi_k\) |
|------|---------|------------|------------|-------------------------------|---------------------------|
| GKD-b | 40     | Euclidean  | 50, 150    | 0.2, 0.3                      | —                         |
| GKD-c | 20     | Euclidean  | 500        | 0.2, 0.3                      | —                         |
| MDG-b | 20     | Real       | 500        | 0.2, 0.3                      | —                         |
| SOM   | 20     | Integer    | 50         | 0.2, 0.3                      | —                         |

### Generalized Dispersion Problem (GDP) — 200 instances

For each original instance:  
$c_i \sim U(1, 1000)$; $a_i \sim U(c_i/2, 2c_i)$; $b_i \sim U(\min(1, a_i), \max(1, a_i))/100$.  
$B = \varphi_b \sum_i c_i$ with $\varphi_b \in \{0.2, 0.3\}$.  
Budget $K$ defined as:
- **GDP-f:** $K = \varphi_k \sum_i a_i$
- **GDP-v:** $K = \varphi_k \sum_i (a_i + b_i c_i)$ 
with $\varphi_k \in \{0.2, 0.3\}$.  
Four instances per original → 200 total (**Const-(GDP)**).

| Set  | # Inst. | Type       | *n*     | \(\varphi_b\) | \(\varphi_k\) |
|------|---------|------------|---------|---------------|---------------|
| GKD-b | 80     | Euclidean  | 50, 150 | 0.2, 0.3      | 0.2, 0.3      |
| GKD-c | 40     | Euclidean  | 500     | 0.2, 0.3      | 0.2, 0.3      |
| MDG-b | 40     | Real       | 500     | 0.2, 0.3      | 0.2, 0.3      |
| SOM   | 40     | Integer    | 50      | 0.2, 0.3      | 0.2, 0.3      |

---

## Important note on applicability (SOM instances)

Some subsets were introduced for **Max-Sum** models and may be unsuitable for other diversity models.  
In particular, **23 SOM instances** have optimal **Max-Min = 0**; thus obtaining value 0 in Max-Min is **not** informative of solution quality. Use caution when testing non-Max-Sum models.

**These 23 instances are:**

- `SOM-a_36_n125_m37`, `SOM-a_37_n125_m37`, `SOM-a_38_n125_m37`,  
  `SOM-a_39_n125_m37`, `SOM-a_40_n125_m37`, `SOM-a_46_n150_m45`,  
  `SOM-a_47_n150_m45`, `SOM-a_48_n150_m45`, `SOM-a_49_n150_m45`,  
  `SOM-a_50_n150_m45`.
- `SOM-b_3_n100_m30`, `SOM-b_4_n100_m40`, `SOM-b_7_n200_m60`, `SOM-b_8_n200_m80`,  
  `SOM-b_10_n300_m60`, `SOM-b_11_n300_m90`, `SOM-b_12_n300_m120`,  
  `SOM-b_14_n400_m80`, `SOM-b_15_n400_m120`, `SOM-b_16_n400_m160`,  
  `SOM-b_18_n500_m100`, `SOM-b_19_n500_m150`, `SOM-b_20_n500_m200`.

---

## How to cite

**Text citation:**  
Martí, R., Duarte, A., & Martínez-Gavara, A. (2021). *The MDPLIB 2.0 Library of Benchmark Instances for Diversity Problems*. University of Valencia. <https://www.uv.es/rmarti/paper/mdp.html>

**BibTeX:**
```bibtex
@misc{MDPLIB20,
  title = {The MDPLIB 2.0 Library of Benchmark Instances for Diversity Problems},
  author = {Mart\'{i}, Rafael and Duarte, Abraham and Mart\'{i}nez-Gavara, Anna and S\'{a}nchez-Oro, Jes\'{u}s},
  howpublished = {\url{https://www.uv.es/rmarti/paper/mdp.html}},
  year = {2021},
  note = {University of Valencia}
}

@book{marti2023discrete,
  title        = {Discrete Diversity and Dispersion Maximization},
  author       = {Mart{\'\i}, Rafael and Mart{\'\i}nez-Gavara, Anna},
  year         = {2023},
  publisher    = {Springer}
}

@article{marti2022review,
  title        = {A review on discrete diversity and dispersion maximization from an OR perspective},
  author       = {Mart{\'\i}, Rafael and Mart{\'\i}nez-Gavara, Anna and P{\'e}rez-Pel{\'o}, Sergio and S{\'a}nchez-Oro, Jes{\'u}s},
  journal      = {European Journal of Operational Research},
  volume       = {299},
  number       = {3},
  pages        = {795--813},
  year         = {2022},
  publisher    = {Elsevier}
}
```
