# adaption-indian-agri-botany-instruct

Domain-adapted instruction model for Indian agriculture and botany, built for the HackCulture x Adaption **Adaptive Intelligence Challenge** (Dec 2026).

## What it is

A custom instruction-tuned model built end-to-end on the Adaption platform. Base model: Qwen/Qwen3.5-4B, fine-tuned as a LoRA adapter (rank 32, alpha 64) on a curated Indian-agriculture and botany instruction dataset covering crop science, agronomy, plant physiology, and exam-style question answering (UPSC/IFoS Agriculture and Botany optional domain).

## Measurable gain

The AutoScientist pipeline on Adaption reports a gain of **56.2%** for the best run (dataset 87470445-6408-40c1-93f3-fceae60d0ffe), measured as the tuned model's win rate over the base model under an LLM-as-judge evaluation.

## Open weights (public, Apache-2.0)

- **Hugging Face (LoRA adapter, 340 MB):** https://huggingface.co/fo-wajo/adaption_indian_agri_botany_instruct
- **Kaggle (dataset, 13 files, 360 MB):** https://www.kaggle.com/datasets/fowajo/adaption-indian-agri-botany-instruct

## Model card and reproducibility

The Hugging Face README carries the full model card: base model, LoRA hyperparameters, intended use, limitations, and training provenance. Training was run on Adaption's AutoScientist pipeline; the adapter merges onto Qwen/Qwen3.5-4B with standard PEFT tooling.

## Author

Akshay Wagh (IISER Pune). Trained and released by Akshay Wagh.

## License

Apache-2.0.
