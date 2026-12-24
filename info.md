# Music Genre Classification

**Project name:** Crate
**Category:** Audio ML
**Difficulty:** Intermediate

## Overview

Classify audio clips into genres from mel-spectrograms using a CNN, with MFCC-based classical baselines for comparison. Covers audio augmentation (time stretch, pitch shift, SpecAugment).

## Motivation

Turning sound into spectrograms lets vision techniques work on audio, but small music datasets make over-claiming easy.

## Problem definition

- **Input:** A 30-second audio clip
- **Output:** genre

## Data

GTZAN: 1,000 clips, 10 genres. It has documented duplicates, mislabels and artist repetition, plus at least one corrupt file.

- <https://www.kaggle.com/datasets/andradaolteanu/gtzan-dataset-music-genre-classification>
- <https://huggingface.co/datasets/marsyas/gtzan>

## Approach

- **Clean:** Remove known faulty and duplicate tracks and use an artist-aware split.
- **Classical baseline:** MFCC and spectral statistics with SVM and random forest.
- **CNN:** Mel-spectrogram segments with SpecAugment.
- **Pretrained audio model:** Fine-tune an audio transformer or PANNs embeddings.

**Models compared:** MFCC with SVM, small CNN, pretrained audio model.

## How success is measured

Clip-level accuracy over artist-filtered folds, with a comparison to the naive random split.

## Challenges

- Segments of one song in train and test.
- Tiny dataset.

## Deliverable

A demo where uploading audio shows genre probabilities.

## Technology

Python, librosa, torchaudio, scikit-learn, Gradio

## Possible extensions

- Repeat on the larger FMA dataset.
