# Artificial Intelligence Task Repository

A collection of AI assignments exploring core computational intelligence concepts. Each folder tackles a distinct problem area—from neural networks and constraint satisfaction to search algorithms and logic programming. The work is primarily hands-on, documented in executable notebooks that follow a consistent pattern: define the problem, implement a solution, and analyze results.

## Repository Structure

| Folder | Task Area | What It Covers |
| --- | --- | --- |
| `MNIST-task1` | Machine Learning | Handwritten digit classification with TensorFlow on the MNIST dataset |
| `Constraint_Satisfaction-task2` | Constraint Satisfaction Problems | Map coloring for Australia and Nairobi sub-counties using explicit adjacency constraints |
| `N-QUEENS-task3` | Local Search / Optimization | Hill-climbing solution and visualization for the N-Queens problem |
| `prolog-task4` | Logic Programming | A Prolog family tree knowledge base with relationship inference rules |
| `search-optimization-task5` | Search Algorithms | Breadth-First Search and Depth-First Search on a custom tree structure |

## What Each Task Is About

### `MNIST-task1`

Builds a neural network classifier to recognize handwritten digits using the MNIST dataset (grayscale 0–9 images).

**Implementation details:**

- Loaded MNIST data via TensorFlow and explored the dataset structure
- Normalized pixel values (0–255 → 0–1) and created one-hot encoded labels
- Built and visualized a sequential neural network (`Flatten` → `Dense` layers)
- Trained using Adam optimizer with categorical crossentropy loss (5 epochs)
- Achieved ~97.55% accuracy on the test set

**Files & Dependencies:**
- Notebook: `MNIST-task1/index.ipynb`
- Packages: `tensorflow`, `matplotlib`

### `Constraint_Satisfaction-task2`

Solves map-coloring problems—a classic constraint satisfaction challenge where adjacent regions must have different colors. Begins with Australia's states and scales to Nairobi's 17 sub-counties.

**Implementation details:**

- Integrated real geospatial data for Australian state boundaries
- Modeled adjacency as constraints and solved with `python-constraint`
- Visualized state relationships using `networkx` and `geopandas`
- Extended the model to Nairobi's 17 sub-counties, solved with 4 colors
- Demonstrates symbolic AI: rule satisfaction rather than learning from data

**Files & Dependencies:**
- Notebook: `Constraint_Satisfaction-task2/index.ipynb`
- Packages: `geopandas`, `matplotlib`, `python-constraint`, `networkx`

### `N-QUEENS-task3`

Solves the N-Queens problem using hill-climbing search—placing N queens on a board so no two attack each other.

**Implementation details:**

- Represented the board with one queen per column
- Built a conflict-count heuristic and hill-climbing search engine
- Added Pygame visualization to display board states during search
- Measured success rates across different board sizes
- Openly documents hill climbing's limitations: shows failed searches and success rates, illustrating the local optima problem and the need for strategies like random restarts

**Files & Dependencies:**
- Notebook: `N-QUEENS-task3/index.ipynb`
- Packages: `pygame`, `numpy`, `ipython`, `jupyter`

### `prolog-task4`

Logic programming in Prolog using facts and inference rules to model family relationships—no learning, no search, just symbolic reasoning.

**Implementation details:**

- Defined `parent/2` and gender facts as a knowledge base
- Built inference rules for immediate family (`mother`, `father`, `child`)
- Extended to kinship relations (`sibling`, `uncle`, `aunt`, `cousin`, etc.)
- Included setup instructions for running with SWI-Prolog
- Demonstrates how complex relationships emerge declaratively from simple facts

**Files & Requirements:**
- Files: `prolog-task4/index.pl`, `prolog-task4/index.md`
- Environment: SWI-Prolog ≥ 9.0.0 (VS Code + Prolog extension recommended)

### `search-optimization-task5`

Implements classical search algorithms—specifically BFS and DFS on a custom tree structure—to explore uninformed traversal strategies.

**Implementation details:**

- Created a `Node` class for tree representation
- Implemented BFS (queue-based) and DFS (stack-based) traversal
- Added goal-directed path search
- Visualized trees using `networkx` and `matplotlib`
- A foundational exercise for understanding uninformed search before moving to informed or optimization-based methods

**Files & Dependencies:**
- Notebook: `search-optimization-task5/index.ipynb`
- Packages: `networkx`, `matplotlib`, `collections` (standard library)

## Getting Started

Each folder is self-contained with its own dependencies. Install requirements for the task you want to run:

**For notebooks:**
```bash
pip install -r <folder>/requirements.txt
jupyter notebook
```

**For Prolog:**
```bash
swipl -s prolog-task4/index.pl
```

## Overview

This repository spans five core areas of artificial intelligence: supervised learning (MNIST), constraint satisfaction, local search optimization (N-Queens), logic programming (Prolog), and classical graph search. Each task isolates a single concept and shows its practical implementation—building real code rather than just explaining theory.
