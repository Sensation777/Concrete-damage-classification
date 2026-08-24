# Concrete Damage Classification

This project classifies concrete image crops into:

- `0` — corrosion
- `1` — crack

Everything is contained in one Colab notebook: data checks, leakage-safe splitting,
preprocessing, model training, comparison, and final evaluation.

## Run it

1. Put `test_data_scientist.zip` in the root of Google Drive (`MyDrive`).
2. Open [`concrete_damage.ipynb`](./concrete_damage.ipynb) in Google Colab.
3. Select a GPU runtime.
4. Run the cells from top to bottom.

Results and trained models are saved to:

```text
MyDrive/concrete_damage_full_results
```

## Models compared

ResNet18, MobileNetV3-Small, EfficientNet-B0, ConvNeXt-Tiny,
ConvNeXt V2-Atto, and ConvNeXt V2-Pico.

## Main result

The business goal is to avoid missing positive samples, so positive-class Recall is
more useful than Macro F1.

On validation, **MobileNetV3-Small reached 99.33% Recall**, missing 3 of 445 positive
samples. The earlier locked test used ConvNeXt-Tiny under the original Macro-F1 rule;
its positive-class Recall was 97.32% (435/447).

For a real deployment, the Recall requirement should be agreed first. Among models
that meet it, Precision or manual-review workload can be used to choose the final
threshold.

## Note

The dataset is not included in this repository. The notebook contains saved outputs
for reproducibility, but the Recall-based conclusion is a retrospective re-evaluation,
not a newly tuned locked-test result.
