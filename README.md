## Model Calibration: Are Neural Networks Overconfident?

This repository accompanies the tutorial “Model Calibration: Are Neural Networks Overconfident?”, which investigates whether neural network classifiers produce reliable confidence estimates and demonstrates how probabilistic calibration can be improved using temperature scaling.

The project focuses on the distinction between predictive accuracy and confidence reliability, showing that a model can be highly accurate yet poorly calibrated.

## Overview

Neural networks commonly output probabilities via the softmax function, which are often interpreted as confidence scores. However, these probabilities are frequently overconfident and do not accurately reflect true predictive uncertainty. This repository provides an empirical demonstration of this issue and evaluates temperature scaling as a post-hoc calibration technique.

The experiments apply calibration analysis to a neural network trained on the MNIST handwritten digit dataset. Calibration quality is evaluated both visually and quantitatively.

## Dataset

The MNIST dataset is used in this project. 

It consists of grayscale images of handwritten digits with the following properties:

60,000 training images

10,000 test images

Image size: 28 × 28 pixels

Number of classes: 10 (digits 0–9)

The dataset is automatically downloaded using TensorFlow utilities, and images are flattened and normalised prior to training.

## Experiments Performed

The notebook trains a neural network classifier and evaluates its calibration in two stages:

Uncalibrated model evaluation

Test accuracy

Expected Calibration Error (ECE)

Brier score

Reliability diagram

Post-hoc calibration with temperature scaling

Temperature parameter optimised on validation data

Recalculation of ECE and Brier score

Reliability diagram after calibration

The experiments demonstrate that temperature scaling significantly improves confidence calibration while preserving classification accuracy.

## Metrics Used

The following metrics are computed and reported:

Accuracy – overall classification performance

Expected Calibration Error (ECE) – average discrepancy between predicted confidence and empirical accuracy

Brier Score – mean squared error between predicted probabilities and true labels

In addition, reliability diagrams are used to visually assess calibration quality.

## How to Run

Make a copy of Git Repository
  Git clone https://github.com/PranavSangubhotla/24048697-Machine-Learning-Individual-Assignment.git

Install the required dependencies:

TensorFlow

NumPy

Matplotlib

Scikit-learn

Run the Jupyter notebook provided in the repository. 

Executing the notebook will:

Train the neural network.

Compute calibration metrics before and after temperature scaling.

Generate the reliability diagrams used in the tutorial.

All figures and quantitative results in the report are reproducible from the notebook.

## Repository Structure

24048697-pranav.code.ipynb
Full runnable notebook containing all experiments and plots.

tutorial.pdf
The written tutorial submitted for assessment.

figures/
Folder containing generated reliability diagrams.

README.md
Project overview and usage instructions.

LICENSE
Licensing information for reuse.

## Accessibility Considerations

The project includes accessibility-aware design choices:

High-contrast plots

Colour-blind safe visuals

Figures interpretable without colour alone

Clear labelling and descriptive captions

Structured headings suitable for screen readers

## Licence

This project is released under the MIT License. Users are free to reuse, modify, and distribute the content with attribution.
