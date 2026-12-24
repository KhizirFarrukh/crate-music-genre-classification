# Crate: Music Genre Classification

Classify audio clips into genres from mel-spectrograms using a CNN, with MFCC-based classical baselines for comparison. Covers audio augmentation (time stretch, pitch shift, SpecAugment).

> **Status: planning.** This repository currently holds the project documentation. There is no code and there are no results yet.

## What it does

Turning sound into spectrograms lets vision techniques work on audio, but small music datasets make over-claiming easy.

| | |
|---|---|
| **Input** | A 30-second audio clip |
| **Output** | genre |
| **Category** | Audio ML |
| **Difficulty** | Intermediate |

## Planned work

1. **Clean**
2. **Classical baseline**
3. **CNN**
4. **Pretrained audio model**

The end product: a demo where uploading audio shows genre probabilities.

## Data

GTZAN: 1,000 clips, 10 genres. It has documented duplicates, mislabels and artist repetition, plus at least one corrupt file.

- <https://www.kaggle.com/datasets/andradaolteanu/gtzan-dataset-music-genre-classification>
- <https://huggingface.co/datasets/marsyas/gtzan>

Data is not stored in this repository. Download it into `data/` (git-ignored) and follow each source's licence and terms.

## Getting started

```bash
git clone <this-repository-url>
cd crate-music-genre-classification
python -m venv .venv
source .venv/bin/activate    # Windows: .venv\Scripts\activate
```

Run instructions will be added as the code is written.

**Planned stack:** Python, librosa, torchaudio, scikit-learn, Gradio

## Planned layout

```text
data/        raw and processed data (not committed)
notebooks/   exploration
src/         pipeline, training and evaluation code
tests/       unit tests
reports/     figures and written results
```

## Documentation

- [plan.md](plan.md): how the work will be done
- [info.md](info.md): full project description
