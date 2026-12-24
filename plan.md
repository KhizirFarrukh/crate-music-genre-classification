# Plan: Crate (Music Genre Classification)

## Objective

**Given:** A 30-second audio clip.

**Produce:** genre.

## Success criteria

- The targets under Evaluation below are met, or the shortfall is explained.
- A working deliverable: a demo where uploading audio shows genre probabilities.
- Another person can reproduce the results from a clean clone.

## Phases

### Phase 0: Setup and data

- Create the environment and pin dependencies.
- Obtain the data from the sources in [info.md](info.md), read the licence terms and record versions.
- Note the known issues before modelling: GTZAN: 1,000 clips, 10 genres. It has documented duplicates, mislabels and artist repetition, plus at least one corrupt file.
- Fix the evaluation split and random seeds before training anything.

### Phase 1: Clean

Remove known faulty and duplicate tracks and use an artist-aware split.

### Phase 2: Classical baseline

MFCC and spectral statistics with SVM and random forest.

### Phase 3: CNN

Mel-spectrogram segments with SpecAugment.

### Phase 4: Pretrained audio model

Fine-tune an audio transformer or PANNs embeddings.

### Phase 5: Package and write up

- Build the deliverable: a demo where uploading audio shows genre probabilities.
- Add tests for data processing and evaluation code.
- Write up results, failure cases and limitations, and update the README with run instructions.

## Models to compare

MFCC with SVM, small CNN, pretrained audio model.

Start with the simplest option and keep each added piece of complexity only if it measurably helps.

## Evaluation

Clip-level accuracy over artist-filtered folds, with a comparison to the naive random split.

## Risks and mitigations

| Risk | Mitigation |
|---|---|
| Segments of one song in train and test | Split by track and artist |
| Tiny dataset | Use transfer learning and report variance |

## Tools

Python, librosa, torchaudio, scikit-learn, Gradio

## Progress

- [ ] Phase 0: Setup and data
- [ ] Phase 1: Clean
- [ ] Phase 2: Classical baseline
- [ ] Phase 3: CNN
- [ ] Phase 4: Pretrained audio model
- [ ] Phase 5: Package and write up
