<!-- # Autoencoders -->

## Overview
Autoencoders provide neural network-based embedding methods for hypergraphs. These methods use deep learning architectures to learn compressed representations of hypergraph structures through encoder-decoder neural networks.

## Method Description
Autoencoder-based embeddings are computed through the following steps:

1. Data Preprocessing: Load metabolic pathway data and build incidence matrices; construct global indices for node and hyperedge labels
2. Model Specification: Choose the preferred chosen variant (V1/V2/V3)
3. Training: Optimize BCE-with-logits reconstruction loss over epochs; track loss, agreement, and F1; save checkpoints periodically
4. Embedding Extraction: Reload the latest checkpoint and collect a global latent vector per hypergraph; stack into a feature matrix
5. Distance Conversion and Storage: Compute pairwise Euclidean distances (from embeddings) and save matrices, labels, and checkpoints to versioned folders

## Usage

### Available Scripts
The following autoencoder implementations are available:

- `HypergraphAutoencoder_complete_refactor.py`  
  - Complete model with learnable node embeddings, hypergraph convolutions and edge embeddings (Version V1)
- `HypergraphAutoencoder_hyperedgesOnly_refactor.py`  
  - Hyperedges-only model without convolution layers (Version V2)
- `HypergraphAutoencoder_onehotAndHyperedges_refactor.py`  
  - Structural model using one-hot node encoding plus convolution layers and edge embeddings (Version V3)

### How to Run
```bash
cd EmbeddingsAndKernels/Autoencoders/

# Execute the complete autoencoder (V1)
python HypergraphAutoencoder_complete_refactor.py

# Execute the hyperedges-only autoencoder (V2)
python HypergraphAutoencoder_hyperedgesOnly_refactor.py

# Execute the one-hot + hyperedges autoencoder (V3)
python HypergraphAutoencoder_onehotAndHyperedges_refactor.py
```

### Input
- **Dataset**: `../../data/MetabolicPathways_DATASET_Python.pkl`
- **Contents**: List of organism dictionaries with keys: `ID`, `simplices_nodelabels`
- **Preprocessing**: Global indexing of node and hyperedge labels; incidence matrices constructed internally

### Output
Each variant produces version-specific results:

- Embeddings: `../../data/embeddings/AutoencoderV[1|2|3]/feature_matrix.pkl`
- Organism labels: `../../data/embeddings/AutoencoderV[1|2|3]/orglabels.pkl`
- Distance matrices: `../../data/distances/AutoencoderV[1|2|3]/distance_matrix.pkl`
- Organism distance labels: `../../data/distances/AutoencoderV[1|2|3]/ORG_distance_matrix.pkl`
- Training performance log: `../../data/TorchModelCheckpoints/AutoencoderV[1|2|3]/performances.txt`
- Checkpoints (every 3 epochs + last): `../../data/TorchModelCheckpoints/AutoencoderV[1|2|3]/Checkpoint_Epoch_[N].pth`

## Details

### Input/Output Specifications
- **Input**: Hypergraphs from `../../data/MetabolicPathways_DATASET_Python.pkl`
- **Output Structure**: 
  - Feature matrices: `feature_matrix.pkl` in version-specific directories
  - Organism labels: `orglabels.pkl` for result matching
  - Distance matrices: Euclidean distance computation with `distance_matrix.pkl` and `ORG_distance_matrix.pkl`

### Architectural Specifications
- **V1 (Complete)**: `embed_dim=200`, `conv_dim=200`, dual-path node+edge processing with HypergraphConv layers
- **V2 (Hyperedges-Only)**: `embed_dim=400`, simplified edge-only processing without convolution
- **V3 (One-hot+Hyperedges)**: `conv_dim=200`, `emb_dim=200`, one-hot encoding with dual HypergraphConv layers

### Training Configuration
- **Epochs**: 13 training epochs with progress tracking (configurable by changing the `numepochs` variable)
- **Optimizer**: Adam optimizer with `lr=1e-3` learning rate
- **Loss Function**: BCEWithLogitsLoss for binary reconstruction
- **Metrics**: Binary agreement, F1-score, and loss tracking per epoch
- **Checkpointing**: Model state saved every 3 epochs + final epoch in `TorchModelCheckpoints` directories

### On Parallel Processing

AutoEncoders leverage PyTorch's built-in support for GPU acceleration. If a compatible CUDA GPU is available, the code will automatically use it to speed up the training process. If no GPU is available, the code will run on the CPU.

macOS users with Apple Silicon chips can also benefit from GPU acceleration using the Metal Performance Shaders (MPS) backend, which is supported by PyTorch: however, they must manually set the `device` variable to `"mps"` in the code.

## Jump to

- [Kernels](Kernels): Kernel-based similarity methods for hypergraphs
- [Bag of Nodes](Bag-of-Nodes): Node-centric embedding approaches
- [Bag of Hyperedges](Bag-of-Hyperedges): Hyperedge-based representation methods
- [Graph2Vec](Graph2Vec): Graph neural network embedding techniques