<!-- # Bag of Nodes -->

The Bag of Nodes approach creates vector representations of metabolic hypergraphs based on node-level features and centrality measures.

## Overview

This family of methods focuses on the nodes (metabolic compounds) in the hypergraph rather than the hyperedges. Various centrality measures and node properties are computed to create meaningful embeddings that capture the structural importance of different metabolic compounds.

## Method Description

1. **Hypergraph Loading**: Load hypergraph from input pickle file
2. **Graph Projection**: Convert hypergraph to regular graph (usually clique projection)
3. **Centrality Computation**: Calculate node centrality measures for each organism
4. **Vector Creation**: Create organism vectors where each dimension represents a metabolic compound
5. **Distance Calculation**: Compute Euclidean distances between organisms

## Usage

### Available Scripts

The following node-based embedding implementations are available:

- `DegreeCentralityEmbedding_refactor.py`
    - Computes degree centrality for each node in the clique projection
- `NodeBetweennessEmbedding_refactor.py`
    - Measures how often nodes appear on shortest paths between other nodes
- `NodeDegreeEmbedding_refactor.py` 
    - Simple node degree counts in the original hypergraph
- `PageRankEmbedding_refactor.py`
    - Applies PageRank algorithm to identify important metabolic compounds

### How to Run

```bash
cd EmbeddingsAndKernels/BagOfNodes/

# Run individual scripts
python DegreeCentralityEmbedding_refactor.py
python NodeBetweennessEmbedding_refactor.py
python NodeDegreeEmbedding_refactor.py
python PageRankEmbedding_refactor.py
```

### Input
- **Dataset**: `../../data/MetabolicPathways_DATASET_Python.pkl`
    - Dataset containing metabolic pathway information for multiple organisms

### Output
- **Embeddings**: 
  - `../../data/embeddings/NodeDegreeCentrality.csv`
  - `../../data/embeddings/NodeBetweenness.csv`
  - `../../data/embeddings/NodeDegree.csv`
  - `../../data/embeddings/NodePageRank.csv`
- **Distance Matrices**: 
  - `../../data/distances/DegCentDistance.pkl`
  - `../../data/distances/BetCentDistance.pkl`
  - `../../data/distances/NodeDegreeDistance.pkl`
  - `../../data/distances/PageRankDistance.pkl`
- **Organism Labels**: `../../data/distances/ORG_*Distance.pkl`

Note: the output subfolders (`embeddings` and `distances`), if not already present, will be created by the script.

## Details

### Description of the output files:
- `Node*.csv` files: Each row corresponds to an organism and each column to a unique metabolic compound. The values represent the centrality scores or counts for each compound in the organism's metabolic network;
- `*Distance.pkl` files: NumPy arrays containing pairwise Euclidean distances between organism vectors;
- `ORG_*Distance.pkl` files: Files containing organism labels corresponding to the rows/columns in the distance matrices.

### Centrality Measures

#### Degree Centrality
Measures the relative importance of nodes based on their connections:
```math
    DC(v) = \frac{\text{degree}(v)}{n-1}
```

#### Betweenness Centrality  
Measures how often a node lies on shortest paths between other nodes:
```math
    BC(v) = \sum_{s,t} \frac{\sigma(s,t|v)}{\sigma(s,t)}
```
where $\sigma(s,t)$ is the total number of shortest paths from node $s$ to node $t$, and $\sigma(s,t|v)$ is the number of those paths that pass through node $v$.

#### PageRank
Applies Google's PageRank algorithm to metabolic networks:
```math
    PR(v) = \frac{1-d}{N} + d \sum_{u \in M(v)} \frac{PR(u)}{\text{out\_degree}(u)}
```
where $d$ is the damping factor (typically set to 0.85), $N$ is the total number of nodes, and $M(v)$ is the set of nodes linking to node $v$.

#### Euclidean Distance
L2 distance between centrality vectors:
```math
    \text{Euclidean}(A,B) = \sqrt{\sum_{i} (A_i - B_i)^2}
```

### Clique Projection

Most methods use clique projection to convert hypergraphs to regular graphs:
```python
from hypergraphx.representations.projections import clique_projection
cliquep = clique_projection(hnet, keep_isolated=False)
```
where `hnet` is the input hypergraph object.

### On Parallel Processing
Scripts that rely on clique projections, notably:

- `DegreeCentralityEmbedding_refactor.py`
- `NodeBetweennessEmbedding_refactor.py`
- `PageRankEmbedding_refactor.py`

exploit parallel processing to speed up computations on large datasets. Each thread is designed to read an hypergraph, perform the clique projection, and compute the required centrality measures independently.

The end user can specify the number of processes to use when running the scripts by changing the `num_cores` variable in each script. By default, it is set to utilize all available CPU cores. The scripts exploit plain multiprocessing to overcome Python's Global Interpreter Lock (GIL) limitations. However, this approach may lead to increased memory consumption as each process maintains its own copy of the data. An improvement might be to use shared memory to store the dataset, allowing all processes to access the same data without duplication.

`NodeDegreeEmbedding_refactor.py` does not use parallel processing as it operates directly on the hypergraph structure without projections.

## Jump to

- [Autoencoders](Autoencoders): Neural autoencoder approaches for hypergraph representation learning
- [Bag of Hyperedges](Bag-of-Hyperedges): Hyperedge-based alternatives
- [Kernels](Kernels): Kernel-based similarity methods for hypergraphs
- [Graph2Vec](Graph2Vec): Graph neural network embedding techniques