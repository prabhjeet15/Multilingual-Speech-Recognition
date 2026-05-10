# Overview

Multilingual Speech Recognition competition challenges participants to build a system capable of accurately transcribing speech from audio recordings in multiple languages.

The primary goal of this competition is to develop practical skills required for real-world speech recognition tasks, including:

- **Multilingual modeling:** Learning how to build models that generalize across multiple languages with diverse phonetic and linguistic characteristics.
- **Data preprocessing as a core skill:** Developing the ability to clean, normalize, and prepare speech datasets, which is essential for achieving strong performance in ASR systems.
- **Model selection for speech tasks:** Identifying and fine-tuning suitable architectures (e.g., Whisper, wav2vec2, or other sequence-to-sequence models) that can effectively handle multilingual speech under limited computational resources.

This challenge emphasizes practical deep learning expertise, requiring participants to:

- Design a robust data preprocessing pipeline for audio and transcripts.
- Select and fine-tune appropriate ASR models for multilingual transcription.
- Work within strict compute constraints using Kaggle Notebooks only.
- Develop an end-to-end system that converts raw audio into accurate verbatim transcripts.

Participants are encouraged to experiment with:

- Data augmentation
- Language balancing strategies
- Efficient fine-tuning techniques

to improve transcription accuracy across languages.


---

# Evaluation

## Metric: Word Error Rate (WER)

Your submissions will be evaluated using the **Word Error Rate (WER)**, which is the standard metric for assessing the accuracy of automatic speech recognition systems.

It measures the number of errors (**substitutions, deletions, and insertions**) between your predicted transcript and the ground truth.

---

## Goal

To minimize the difference between the predicted and actual verbatim transcript.

---

## Range

`0.0` to `∞`

- A score of `0.0` means a perfect prediction.
- Lower is better.

---

# Scoring Formula

```text
WER = (Substitutions + Deletions + Insertions) / Number of Words in Reference
```

Where:

- **Substitutions:** A word in the reference is replaced by another word.
- **Deletions:** A word in the reference is missing from your prediction.
- **Insertions:** A word is present in your prediction but not in the reference.
