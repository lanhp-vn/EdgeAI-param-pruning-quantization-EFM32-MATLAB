# Edge AI Project: Parameter Pruning and Quantization of Image Classification Network

This project implements and evaluates parameter pruning and quantization techniques for deploying a digit classification convolutional neural network onto resource-constrained edge devices (EFM32 microcontroller). The project explores performance-efficiency tradeoffs by training a baseline model, applying iterative and one-shot pruning techniques, and further compressing models through 8-bit quantization.

## Project Overview

The project consists of three main phases:
1. **Baseline Model Training and Deployment** - Training a CNN for digit classification and deploying it on EFM32
2. **Model Pruning** - Applying both iterative and one-shot pruning techniques to reduce model size
3. **Model Quantization** - Converting the best pruned model to 8-bit precision for further compression

## Key Results Summary

### Model Performance Comparison

| Model Stage | Accuracy (%) | Parameters | Energy (mJ) | RAM (bytes) | Flash (bytes) |
|------------|--------------|------------|-------------|-------------|---------------|
| Baseline Model | 99.36 | 21,578 (full) | 9.39 | 844 | 13,248 |
| 90% Iterative Pruning | 99.04 | 2,158 (10% remaining) | 9.89 | 844 | 13,248 |
| 8-bit Quantization | 94.3 | 2,158 (quantized) | - | - | - |

### Pruning Analysis Results

**Iterative Pruning Performance:**
- Best performance achieved at 90% pruning ratio with 99.04% accuracy
- Maintained high accuracy (>99%) up to 90% sparsity
- Gradual accuracy degradation: 99.64% (10%) � 99.04% (90%)

**One-Shot Pruning Performance:**
- Significant accuracy drop at higher pruning ratios
- 50% pruning: 98.36% accuracy
- 90% pruning: 80.08% accuracy
- Less stable than iterative pruning approach

### Hardware Deployment Metrics

**Baseline Model (EFM32 Giant Gecko):**
- Power consumption: 46.933 mW (200ms window)
- Energy per inference: 9.39 mJ
- Memory footprint: 844 bytes RAM, 13,248 bytes Flash

**90% Pruned Model (EFM32 Giant Gecko):**
- Power consumption: 49.466 mW (200ms window)  
- Energy per inference: 9.89 mJ
- Memory footprint: 844 bytes RAM, 13,248 bytes Flash
- Note: Similar resource usage due to model structure preservation

## Technical Implementation

### Model Architecture
The baseline model is a convolutional neural network designed for handwritten digit classification (0-9) with:
- Input: 28x28 grayscale images
- Multiple convolutional layers with varying filter sizes
- Fully connected layers for classification
- Output: 10-class softmax for digit predictions

### Pruning Methodology

**Iterative Pruning:**
- Progressive removal of parameters across multiple iterations
- Allows model to adapt gradually to parameter reduction
- Maintains network functionality through fine-tuning between iterations
- Achieved optimal results at 90% sparsity

**One-Shot Pruning:**
- Immediate removal of target percentage of parameters
- No intermediate training or adaptation
- More aggressive approach leading to accuracy degradation
- Less suitable for high pruning ratios

### Quantization Process
- Applied 8-bit quantization to the best performing pruned model (90% iterative)
- Used calibration dataset for determining quantization parameters
- Resulted in further accuracy reduction to 94.3%
- Enables additional memory and computational savings on edge devices

## Code Generation and Deployment

### MATLAB Code Generation
- Used MATLAB Coder to generate C code for EFM32 deployment
- Configured for ARM Cortex-M processor with 48MHz CPU frequency
- Stack size set to 128kB according to EFM32 Giant Gecko specifications
- Deep learning code generation enabled with no compression

### EFM32 Integration
- Generated C packages contain all necessary inference functions
- `digitsNetPredict()` serves as the main entry point
- Includes optimized convolution operations and softmax layer implementations
- Compatible with Simplicity Studio development environment

## Performance Analysis

### Energy Efficiency
- Both baseline and pruned models show similar energy consumption patterns
- Energy per inference remains around 9-10 mJ
- Power consumption slightly increased in pruned model (49.466 mW vs 46.933 mW)
- Indicates that memory access patterns and computational overhead remain similar

### Memory Utilization
- No significant reduction in RAM/Flash usage between baseline and pruned models
- Both models use identical memory footprint (844 bytes RAM, 13,248 bytes Flash)
- Suggests that model structure and inference pipeline overhead dominates memory usage
- Quantization would be expected to provide more significant memory reductions

### Accuracy vs Efficiency Tradeoffs
- Iterative pruning provides excellent accuracy retention up to 90% sparsity
- 90% pruned model achieves 99.04% accuracy with minimal degradation
- Quantization introduces more significant accuracy loss (94.3%)
- Combined pruning + quantization offers substantial model compression

## Key Findings

1. **Iterative pruning significantly outperforms one-shot pruning** for maintaining model accuracy at high sparsity levels
2. **90% parameter reduction is achievable** with less than 1% accuracy loss using iterative pruning
3. **Memory footprint remains constant** due to fixed network architecture requirements
4. **Energy consumption shows minimal variation** between baseline and pruned models
5. **Quantization provides additional compression** but with more substantial accuracy tradeoffs

## Usage Instructions

### Running Inference
```matlab
% Load test data
testData = readimage(imdsTrain, 1);
testData = reshape(testData, [28, 28, 1]);

% Run prediction using 90% pruned model
score = digitsNetPredict(testData);
```

### Model Training and Pruning
Refer to `MAIN.mlx` for complete implementation of:
- Baseline model training
- Iterative and one-shot pruning procedures
- Model evaluation and comparison
- Quantization workflow

## Requirements

### MATLAB Toolboxes
- Statistics and Machine Learning Toolbox
- Embedded Coder
- MATLAB Coder Interface for Deep Learning
- Embedded Coder Support Package for ARM Cortex-M Processors

### Hardware
- EFM32 Giant Gecko Starter Kit (BRD2200C Rev A01)
- Simplicity Studio v5 development environment

## Conclusion

This project successfully demonstrates the effectiveness of iterative pruning for neural network compression while maintaining high accuracy performance. The 90% pruned model achieves excellent results (99.04% accuracy) suitable for edge deployment scenarios. While memory and energy savings were limited by the fixed inference architecture, the reduced parameter count provides benefits for model storage and potential acceleration on specialized hardware. The combination of pruning and quantization techniques offers a comprehensive approach to model optimization for resource-constrained edge computing applications.