# Alzheimer MRI Viskores-Enhanced Vision Transformer Experiment

This repository contains the Alzheimer MRI generalization experiment for a Viskores-enhanced Vision Transformer framework.

## Goal

The purpose of this experiment was to test whether the standardized MRI Viskores-ViT workflow can generalize beyond the original brain tumor MRI dataset. The workflow was applied to an Alzheimer MRI classification dataset with four classes:

- MildDemented

- ModerateDemented

- NonDemented

- VeryMildDemented

## Dataset Split

The original Alzheimer MRI dataset contained 6,400 images.

| Class | Total | Training | Testing |

|---|---:|---:|---:|

| MildDemented | 896 | 716 | 180 |

| ModerateDemented | 64 | 51 | 13 |

| NonDemented | 3,200 | 2,560 | 640 |

| VeryMildDemented | 2,240 | 1,792 | 448 |

| **Total** | **6,400** | **5,119** | **1,281** |

## Raw MRI ViT Baseline

| Metric | Value |

|---|---:|

| Accuracy | 96.72% |

| Weighted F1 | 96.72% |

| Macro AUC | 0.9979 |

## Viskores Feature Ablation

A total of 89,600 Viskores-enhanced feature images were generated:

```text

6,400 original MRI images × 14 feature combinations = 89,600 images
