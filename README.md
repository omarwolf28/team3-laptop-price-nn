# Team 3 · Laptop Price Prediction

This Neural Networks project estimates laptop prices in euros from hardware specifications. It follows Track A2 of the end-of-term brief and uses a linear regression baseline and dense Keras models.

## Run the project

Use Python 3.11. From this folder, create an environment and install the dependencies.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyter lab
```

Open **Team3_Laptop_Price.ipynb**, select the environment's Python kernel and run **Restart Kernel and Run All Cells**. The executed notebook includes tables and plots for reference. Training uses the CPU.

The source is [Laptop Price by muhammetvarl on Kaggle](https://www.kaggle.com/datasets/muhammetvarl/laptop-price). If `data/laptop_price.csv` already exists, the notebook uses it directly. On a fresh checkout, the notebook downloads and extracts the Kaggle CSV. If Kaggle is unavailable, download the ZIP from the source link and place the extracted CSV at that path.

## Method

The dataset contains 1,303 listings. After removing 28 exact repeats and averaging the remaining prices for each configuration, 1,252 records are split into 800 training, 201 validation and 251 test examples. Test errors are measured against the observed configuration mean.

The preprocessor is fitted on the training set. Linear regression and the dense neural networks use the same prepared features. Controlled experiments vary network width, optimizer and target units. A separate diagnostic compares prolonged training with dropout, L2 regularization and early stopping.

## Model Comparison

Rows are ordered by validation MAE. The diagnostic run is included to illustrate overfitting; the selected network is chosen from the eligible neural models before test evaluation.

| Model | Role | Validation MAE (EUR) | Test MAE (EUR) | Test R² |
|---|---|---:|---:|---:|
| A: wider network | Selected | 174.72 | 195.02 | 0.854 |
| Large: regularized + early stop | Comparison | 182.62 | 198.71 | 0.840 |
| Large: prolonged training | Diagnostic | 183.96 | 184.60 | 0.877 |
| Reference / C: thousands | Comparison | 199.59 | 211.28 | 0.840 |
| C: raw euros | Comparison | 203.10 | 208.73 | 0.800 |
| B: SGD | Comparison | 219.88 | 244.21 | 0.771 |
| Linear Regression | Baseline | 238.63 | 240.90 | 0.768 |

## External Price Estimate

The selected network estimated EUR 1,466.05 for a [Lenovo IdeaPad Slim 3 15AMN8](https://www.coolblue.be/fr/produit/981973/lenovo-ideapad-slim-3-15amn8-82xq01vemb-azerty.html) with a recorded asking price of EUR 899.00. The weight was withheld and imputed using the training median. The asking price was used only for comparison.
