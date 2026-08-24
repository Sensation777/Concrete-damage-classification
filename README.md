# Concrete Damage Classification

The project classifies concrete crops as **corrosion (0)** or **crack (1)**.

## How it works

- Exploratory Data Analysis.
- Split 60/20/20 by source photo to prevent crop leakage.
- Letterbox images to 224 × 224; augment training images only.
- Fine-tune six pretrained models in two stages: classifier head first, final feature
  block second.
- Set the threshold on validation data and run on test data once.

## Run

Upload `test_data_scientist.zip` to Drive, open `concrete_damage.ipynb`,
choose a GPU(such as A100), and run.
