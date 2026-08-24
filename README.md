# Concrete Damage Classification

This Colab project classifies concrete crops as **corrosion (0)** or **crack (1)**.

## How it works

- Audit labels and remove missing or unreadable images.
- Split 60/20/20 by source photo to prevent crop leakage.
- Letterbox images to 224 × 224; augment training images only.
- Fine-tune six pretrained CNNs in two stages: classifier head first, final feature
  block second.
- Set the threshold on validation data and run the locked test once.
- Prioritize positive-class Recall; track Precision and review workload as guardrails.

## Result

MobileNetV3-Small reached **99.33% validation Recall**, missing 3 of 445 positives.
The earlier ConvNeXt-Tiny locked test reached **97.32% Recall**.

## Run

Upload `test_data_scientist.zip` to Drive, open `concrete_damage.ipynb` in Colab,
select a GPU, and run all cells.
