# Bag of Hyperedges

The Bag of Hyperedges (BoH) approach creates vector representations of metabolic hypergraphs based on hyperedge frequency distributions.

## Overview

This method treats each hypergraph as a "bag of hyperedges" - counting the occurrence of each unique hyperedge across the metabolic network. The resulting vectors can be used for downstream analysis and comparison between different organisms [[1]](#references), [[2]](#references).

## Method Description

1. **Hyperedge Extraction**: Extract all hyperedges from each metabolic hypergraph
2. **Vocabulary Creation**: Build a global vocabulary of all unique hyperedges across all organisms
3. **Vector Construction**: For each organism, create a vector where each dimension represents the count of a specific hyperedge
4. **Distance Calculation**: Compute pairwise distances between organism vectors

## Implementation

### Main Script
- **File**: `EmbeddingsAndKernels/BagOfHyperedges/BoH_embedding_refactor.py`

<!-- ### Key Features
- Handles large vocabularies efficiently using sparse matrices
- Supports multiple distance metrics (Jaccard, Manhattan)
- Memory-optimized for large datasets
- Progress tracking with tqdm -->

### Usage

```bash
cd EmbeddingsAndKernels/BagOfHyperedges/
python BoH_embedding_refactor.py
```

### Input
- **Dataset**: `../../data/MetabolicPathways_DATASET_Python.pkl`
    - Dataset containing metabolic pathway information for multiple organisms

### Output
- **Embedding**: `../../data/embeddings/BagOfHyperedges.csv`
- **Jaccard Distance**: `../../data/distances/BagOfHyperedgesJaccard.pkl`
- **Manhattan Distance**: `../../data/distances/BagOfHyperedgesManhattan.pkl`
- **Organism Labels**: `../../data/distances/ORG_BagOfHyperedges*.pkl`

Note: the output subfolders (`embeddings` and `distances`), if not already present, will be created by the script.

## Details

### Description of the output files:
- `BagOfHyperedges.csv`: CSV file where each row corresponds to an organism and each column to a unique hyperedge. The values represent the frequency of each hyperedge in the organism's metabolic network;
- `BagOfHyperedgesJaccard.pkl`: A NumPy array containing pairwise Jaccard distances between organism vectors;
- `BagOfHyperedgesManhattan.pkl`: A NumPy array containing pairwise Manhattan distances between organism vectors;
- `ORG_BagOfHyperedges*.pkl`: Files containing organism labels corresponding to the rows/columns in the distance matrices.

### Distance Metrics

#### Jaccard Distance
Measures dissimilarity between sets of hyperedges:
$\text{Jaccard}(A,B) = 1 - \frac{|A \cap B|}{|A \cup B|}$

#### Manhattan Distance
L1 distance between hyperedge count vectors:
$\text{Manhattan}(A,B) = \sum_{i} |A_i - B_i|$

## References

[1] Martino, A., Giuliani, A., Todde, V., Bizzarri, M., & Rizzi, A. (2020). Metabolic networks classification and knowledge discovery by information granulation. _Computational Biology and Chemistry_, 84, 107187. DOI: [10.1016/j.compbiolchem.2019.107187](https://doi.org/10.1016/j.compbiolchem.2019.107187)

[2] Martino, A., Giuliani, A., & Rizzi, A. (2019). (Hyper) graph embedding and classification via simplicial complexes. _Algorithms_, 12(11), 223. DOI: [10.3390/a12110223](https://doi.org/10.3390/a12110223)


## Jump to

- [Autoencoders](Autoencoders.md): Neural autoencoder approaches
- [Bag of Nodes](BagOfNodes.md): Node-based embedding alternatives
- [Kernels](Kernels.md): Additional similarity measures
- [Graph2Vec](Graph2Vec.md): Neural embedding approaches

