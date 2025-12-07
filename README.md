# Slice Rank and Its Applications: Seminar Materials

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

> Repository containing seminar materials on **slice rank of tensors** and its applications in extremal combinatorics and algebraic complexity.

---

## Table of Contents

1. [Opening](#0-opening-1-minute)
   - [Theme](#01-theme)
   - [Central Motivating Question](#02-central-motivating-question)
   - [Goal](#03-goal)
2. [Motivation and Applications](#1-motivation-and-applications)
3. [Definitions and Key Concepts](#2-definitions-and-key-concepts)
4. [Examples](#3-examples)
5. [References](#4-references)

---

## 0. Opening (1 minute)

### 0.1 Theme

The **slice rank of tensors** constitutes a unified algebraic framework for establishing upper bounds on extremal combinatorial structures. Its primary applications include:

- **Coding theory:** Construction of maximal sets devoid of specified linear dependencies, foundational to the design of error-correcting codes.  
- **Network design:** Mitigation of interference patterns, such as triangles and sunflowers, within network topologies.  
- **High-dimensional pattern avoidance:** Regulation of correlations in datasets, combinatorial designs, and distributed computational systems.

---

### 0.2 Central Motivating Question

**Research Question:**  
*“What is the asymptotically fastest algorithm for matrix multiplication?”*

**Significance:**  
The exponent governing the asymptotic complexity of matrix multiplication affects the computational efficiency of linear algebra routines, graph algorithms, machine learning models, and numerous scientific simulations. Reductions in this exponent yield substantial theoretical and practical improvements.

**Formal Definition:**  
Let \(\omega\) denote the infimum of real numbers \(c\) for which \(n \times n\) matrices can be multiplied in \(O(n^{c+\varepsilon})\) time for all \(\varepsilon > 0\). The central objective is to determine or tightly bound \(\omega\).

**Historical Context:**

- **Strassen (1969):** Demonstrated \(\omega < 3\), establishing the first sub-cubic matrix multiplication algorithm and initiating the tensor/rank methodology.  
- **Coppersmith–Winograd and subsequent refinements:** Progressively improved upper bounds on \(\omega\).  
- **Modern perspective:** Matrix multiplication is interpreted as a problem of finding low-rank decompositions of the **matrix multiplication tensor**, so advances in tensor techniques can directly lead to faster algorithms.

**Relation to Seminar:**  
Slice-rank and related tensor methods — originally developed for extremal combinatorial problems such as capsets and sunflower-free sets — provide conceptual insight and technical tools for bounding tensor rank, connecting combinatorial and algebraic complexity considerations.

---

### 0.3 Goal

**Seminar Objective:**  
Demonstrate that combinatorial upper bounds derived via slice rank can simultaneously elucidate structures in extremal combinatorics and inform questions in algebraic complexity.

**Importance:**  
A single algebraic construct — the slice rank of tensors — provides:

- Sharp upper bounds on sizes of forbidden-pattern sets (e.g., capsets, sunflowers, equilateral triangles).  
- Structural insight into tensor rank problems that underpin asymptotically efficient matrix multiplication.

**Key Points:**

- Identical slice-rank techniques apply to both extremal combinatorial bounds and low-rank tensor decomposition analyses relevant to algorithm design.  
- Two primary consequences: rigorous limits on combinatorial designs and constructive insights for algorithmic strategies.  
- Concrete examples include the Ellenberg–Gijswijt capset bound (with Tao’s symmetric formulation), Naslund–Sawin sunflower-free bounds, and equilateral-triangle coloring results — which connect to tensor-rank considerations for matrix multiplication.

---

## Suggested Repository Structure

