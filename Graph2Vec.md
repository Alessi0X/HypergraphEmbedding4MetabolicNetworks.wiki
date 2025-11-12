<!-- # Graph2Vec -->

Graph2Vec provides whole-graph embedding methods by combining Weisfeiler–Lehman (WL) neighborhood relabelling with Doc2Vec-style neural language modelling. For metabolic hypergraphs, we first build clique projections (each hyperedge becomes a clique) so that standard graph feature extraction can be applied.

## Overview

Graph2Vec treats each graph as a "document" composed of WL subtree pattern hashes. A Doc2Vec model then learns dense vector representations of graphs that capture structural similarity. Separate scripts handle hyperparameter optimisation for each taxonomic level (C1/C2, C3, C4), embedding generation, and distance matrix construction.

## Method Description

1. Clique Projection: Convert each hypergraph to a standard graph where every hyperedge induces a clique.
2. WL Pattern Extraction: Iteratively relabel nodes using neighborhood hashes; collect hashed labels as a multiset of patterns (the graph "document").
3. Embedding Learning: Train a Doc2Vec model on these documents to obtain fixed-size graph embeddings.
4. Taxonomic Filtering: For C3 and C4, filter organisms by minimum class occurrence thresholds (100 for C3, 20 for C4) before embedding.
5. Distance Computation: Use Euclidean distances on embeddings to produce organism-level distance matrices.

## Usage

### Available Scripts

The Graph2Vec workflow is split across the following scripts:

- `Graph2Vec_Optuna_C1C2_refactor.py`  
    Hyperparameter optimisation for combined C1/C2 levels (Hopkins-based objective).
- `Graph2Vec_Optuna_C3_refactor.py`  
    Hyperparameter optimisation for C3 (filters rare classes, min 100 occurrences).
- `Graph2Vec_Optuna_C4_refactor.py`  
    Hyperparameter optimisation for C4 (filters rare classes, min 20 occurrences).
- `ComputeFinalGraph2Vecs_C1C2_refactor.py`  
    Generates final embeddings for C1/C2 using best Optuna parameters.
- `ComputeFinalGraph2Vecs_C3_refactor.py`  
    Generates final embeddings for C3 with class filtering.
- `ComputeFinalGraph2Vecs_C4_refactor.py`  
    Generates final embeddings for C4 with class filtering and removal of missing labels.
- `CreateGraph2VecDistances_refactor.py`  
    Builds Euclidean distance matrices for each taxonomic level from saved embeddings.

### How to Run
```bash
cd EmbeddingsAndKernels/Graph2Vec/

# (Optional) run hyperparameter optimisation
python Graph2Vec_Optuna_C1C2_refactor.py
python Graph2Vec_Optuna_C3_refactor.py
python Graph2Vec_Optuna_C4_refactor.py

# Generate embeddings per taxonomic level
python ComputeFinalGraph2Vecs_C1C2_refactor.py
python ComputeFinalGraph2Vecs_C3_refactor.py
python ComputeFinalGraph2Vecs_C4_refactor.py

# Create distance matrices
python CreateGraph2VecDistances_refactor.py
```

### Input
- Dataset: `../../data/MetabolicPathways_DATASET_Python.pkl` (organism hypergraphs)
- Labels: `../../data/organismsLabels.csv` (taxonomic levels C1, C2, C3, C4)
- Optuna Studies: `../../data/optuna_studies/graph2vec[C1C2|C3|C4].pkl`

### Output
- Embeddings: `../../data/embeddings/Graph2Vec/[C1C2|C3|C4]_embedding.pkl`
    - Pickle dict: `{ 'classlev': <level>, 'embedding': np.ndarray, 'orglist': list }`
- Distance Matrices: `../../data/distances/Graph2Vec/Graph2Vec_<Level>_Dist.pkl`
- Organism Labels (for matrices): `../../data/distances/Graph2Vec/ORG_Graph2Vec_<Level>_Dist.pkl`

### Per-script Inputs and Outputs

#### Optuna scripts
- `Graph2Vec_Optuna_C1C2_refactor.py`
    - Inputs:
        - `../../data/MetabolicPathways_DATASET_Python.pkl`
        - `../../data/organismsLabels.csv`
    - Outputs:
        - `../../data/optuna_studies/graph2vecC1C2.pkl` (Optuna study)

- `Graph2Vec_Optuna_C3_refactor.py`
    - Inputs:
        - `../../data/MetabolicPathways_DATASET_Python.pkl`
        - `../../data/organismsLabels.csv` (filter classes with < 100 occurrences)
    - Outputs:
        - `../../data/optuna_studies/graph2vecC3.pkl` (Optuna study)

- `Graph2Vec_Optuna_C4_refactor.py`
    - Inputs:
        - `../../data/MetabolicPathways_DATASET_Python.pkl`
        - `../../data/organismsLabels.csv` (filter classes with < 20 occurrences; drop missing C4)
    - Outputs:
        - `../../data/optuna_studies/graph2vecC4.pkl` (Optuna study)

#### Final embedding scripts
- `ComputeFinalGraph2Vecs_C1C2_refactor.py`
    - Inputs:
        - `../../data/MetabolicPathways_DATASET_Python.pkl`
        - `../../data/organismsLabels.csv`
        - `../../data/optuna_studies/graph2vecC1C2.pkl`
    - Outputs:
        - `../../data/embeddings/Graph2Vec/C1C2_embedding.pkl`  
            Dict: `{ 'classlev': 'C1C2', 'embedding': np.ndarray, 'orglist': list }`

- `ComputeFinalGraph2Vecs_C3_refactor.py`
    - Inputs:
        - `../../data/MetabolicPathways_DATASET_Python.pkl`
        - `../../data/organismsLabels.csv` (filter classes with < 100 occurrences)
        - `../../data/optuna_studies/graph2vecC3.pkl`
    - Outputs:
        - `../../data/embeddings/Graph2Vec/C3_embedding.pkl`  
            Dict: `{ 'classlev': 'C3', 'embedding': np.ndarray, 'orglist': list }`

- `ComputeFinalGraph2Vecs_C4_refactor.py`
    - Inputs:
        - `../../data/MetabolicPathways_DATASET_Python.pkl`
        - `../../data/organismsLabels.csv` (filter classes with < 20 occurrences; drop missing C4)
        - `../../data/optuna_studies/graph2vecC4.pkl`
    - Outputs:
        - `../../data/embeddings/Graph2Vec/C4_embedding.pkl`  
            Dict: `{ 'classlev': 'C4', 'embedding': np.ndarray, 'orglist': list }`

#### Distance script
- `CreateGraph2VecDistances_refactor.py`
    - Inputs:
        - `../../data/embeddings/Graph2Vec/C1C2_embedding.pkl`
        - `../../data/embeddings/Graph2Vec/C3_embedding.pkl`
        - `../../data/embeddings/Graph2Vec/C4_embedding.pkl`
    - Outputs:
        - `../../data/distances/Graph2Vec/Graph2Vec_C1C2_Dist.pkl`
        - `../../data/distances/Graph2Vec/ORG_Graph2Vec_C1C2_Dist.pkl`
        - `../../data/distances/Graph2Vec/Graph2Vec_C3_Dist.pkl`
        - `../../data/distances/Graph2Vec/ORG_Graph2Vec_C3_Dist.pkl`
        - `../../data/distances/Graph2Vec/Graph2Vec_C4_Dist.pkl`
        - `../../data/distances/Graph2Vec/ORG_Graph2Vec_C4_Dist.pkl`

Note: Each script creates its output subfolder(s) when missing.

## Details

### Description of the Output Files
- `<Level>_embedding.pkl`: Contains the dense feature matrix (rows = organisms) and matching organism list.
- `Graph2Vec_<Level>_Dist.pkl`: Symmetric Euclidean distance matrix over embeddings.
- `ORG_Graph2Vec_<Level>_Dist.pkl`: List/array of organism identifiers aligned with distance matrix rows/columns.

### Hyperparameter Optimisation
Optuna search spaces typically include:
- Dimensions (vector size)
- WL iterations (depth of neighborhood hashing)
- Epochs (Doc2Vec training passes)
- Learning rate
- Min count (minimum pattern frequency to include in vocabulary)

Hopkins statistic is used as an internal objective to target clustering tendency reflective of taxonomic structure.

By default, Optuna runs for 300 trials (can be adjusted via the `ITERATION_NUMBER` variable). Trials do not run in parallel to avoid resource contention (can be adjusted via the `nWorkers_Optuna` variable); however, Graph2Vec itself uses multiple workers for embedding computation (defaults to using all CPU cores, can be changed via the `nWorkers_Graph2Vec` variable).

<!-- ### Filtering Logic
- C1/C2: No class frequency filtering; all organisms included.
- C3: Remove classes with fewer than 100 occurrences; exclude organisms in those rare classes.
- C4: Remove classes with fewer than 20 occurrences and drop organisms lacking a C4 label.

### On Preparing Graphs
Each hypergraph is projected via a clique expansion; nodes receive a simple `feature` attribute equal to their original identifier before integer relabelling for Graph2Vec processing. -->

## Jump to
- [Kernels](Kernels): Kernel-based similarity methods for hypergraphs
- [Bag-of-Nodes](Bag-of-Nodes): Node-centric embedding approaches
- [Bag-of-Hyperedges](Bag-of-Hyperedges): Hyperedge-based representation methods
- [Autoencoders](Autoencoders): Neural autoencoder approaches for hypergraph representation learning