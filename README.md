# Telecom-AI-Neural-Networks-for-Wireless-Transceivers

An open-source educational repository demonstrating the application of artificial intelligence and neural networks in telecommunications systems. This project focuses on implementing neural network-based modulators and demodulators for wireless communication, showcasing end-to-end transceiver design using deep learning.

## Overview

This repository consolidates AI algorithms specifically applied to wireless telecommunications, a critical and evolving industry. The project implements both transmitter (modulator) and receiver (demodulator) logic using neural networks, providing a complete pipeline for understanding how AI can optimize digital communication systems.

## Features

- **Neural Network Modulator (Module 3)**: Learn how to map binary bit streams to complex QAM symbols using neural networks
  - Binary-to-symbol conversion with configurable modulation schemes
  - 64-QAM constellation mapping based on 3GPP standards
  - Two-layer neural network architecture with trained weights and biases
  - Complete dataset generation and visualization pipeline

- **Neural Network Demodulator (Module 4)**: Understand the decoding process for received signals
  - Symbol-to-bit recovery using neural network inference
  - Pre-trained decoder model with optimized parameters
  - Step-by-step signal processing pipeline
  - Support for various modulation schemes with minimal configuration changes

## Project Structure

```
Telecom-AI-Neural-Networks-for-Wireless-Transceivers/
├── Module_3/                          # Modulator Implementation
│   ├── codes/
│   │   └── NNModulator_code.ipynb     # Complete modulator tutorial
│   ├── datasets/
│   │   └── symbol_mapping_new.csv     # 64-QAM symbol mapping
│   └── model_parameters/
│       └── modulator_weights_and_biases/
│           ├── layer1_weights.csv
│           ├── layer1_biases.csv
│           ├── layer2_weights.csv
│           └── layer2_biases.csv
│
└── Module_4/                          # Demodulator Implementation
    ├── codes/
    │   └── NNdemodulator_code.ipynb   # Complete demodulator tutorial
    ├── datasets/
    │   └── all_demodulated_data_64qam_combined.csv
    └── model_parameters/
        └── final_decoder_model_w_and_b/
            ├── layer_0_weights_decoder.csv
            ├── layer_0_biases_decoder.csv
            ├── layer_1_weights_decoder.csv
            └── layer_1_biases_decoder.csv
```

## Getting Started

### Prerequisites
- Python 3.x
- Jupyter Notebook
- Required libraries: NumPy, Pandas, Matplotlib

### Usage

1. **Module 3 - Neural Network Modulator**
   - Open `Module_3/codes/NNModulator_code.ipynb`
   - Generate binary combinations for your chosen modulation scheme
   - Create ideal symbol mappings using 3GPP standards
   - Train or load pre-trained neural network weights
   - Visualize 64-QAM constellation diagrams

2. **Module 4 - Neural Network Demodulator**
   - Open `Module_4/codes/NNdemodulator_code.ipynb`
   - Load pre-trained decoder model parameters
   - Process received symbols through the neural network
   - Recover original bit streams from modulated signals
   - Validate demodulation accuracy

## How It Works

### Modulation Process
- Converts binary input bits into complex-valued QAM symbols
- Uses a 2-layer neural network trained to approximate ideal 64-QAM mapping
- Supports flexible modulation schemes (configurable bit lengths and constellations)

### Demodulation Process
- Receives complex-valued symbols corrupted by noise and channel effects
- Uses neural network inference to recover original bit streams
- Provides end-to-end communication system simulation

## Key Technologies

- **Modulation Scheme**: 64-QAM (Quadrature Amplitude Modulation)
- **Neural Network**: Multi-layer perceptron with ReLU activation functions
- **Standard**: 3GPP symbol mapping standards
- **Framework**: Pure NumPy and Pandas (no heavy ML dependencies required)

## Learning Objectives

By exploring this repository, you will understand:
- How binary data is mapped to complex symbols in wireless communication
- Neural network architectures for signal processing
- Receiver design and demodulation techniques
- 3GPP standardized modulation schemes
- Python implementation of communication system components

## License

See [LICENSE](LICENSE) file for details.

## Contributing

Feel free to fork, experiment, and contribute enhancements! This repository is designed as an educational tool—modifications for various modulation schemes and configurations are encouraged.

---

**Happy Learning!**

Feel free to plug-and-play with the repository and explore various modulation schemes. Questions and improvements are always welcome!
