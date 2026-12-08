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

## What the notebook covers

Start with Part 1 to inspect the raw data and view feature distributions. Part 2 removes 28 exact repeats, averages the remaining prices for each configuration, and splits the resulting 1,252 rows using train_test_split. The split has 800 training, 201 validation, and 251 test rows. Test errors are measured against the observed mean price for each configuration. Part 5 follows the Keras lab with separate cells for building, compiling, and fitting the reference network.

| Requirement | Notebook section |
|---|---|
| Inspect raw features, missingness, duplicates, rare values and price distribution | 1 |
| Split before preparation. Keep matching configurations together and fit preprocessing on training data | 2–4 |
| Fit a LinearRegression baseline | 4 |
| Train a dense Keras model and plot training and validation loss | 6–7 |
| Overfit a large network and compare with regularization and early stopping | 8–9 |
| Compare width, optimizer, and target units with one controlled change per experiment | 6–7, 9 |
| Explain the five largest absolute errors with row-specific evidence | 10 |
| Predict a current retail listing while deliberately withholding weight | 11 |
| Summarize results and limitations | 12 |

### Experiment C

The raw-target model learns prices in euros. The rescaled-target model learns prices in thousands of euros. They share training data, input preprocessing, architecture, optimizer, learning rate, epoch budget, and checkpoint rule. Predictions are converted to euros for MAE and R². The loss plot converts both MSE curves to EUR².

### External sample

The notebook estimates the price of a [Lenovo IdeaPad Slim 3 15AMN8 listed on Coolblue](https://www.coolblue.be/fr/produit/981973/lenovo-ideapad-slim-3-15amn8-82xq01vemb-azerty.html). It hides weight and uses the median learned from training data. The captured asking price of EUR 899.00 is a comparison value. It can change after the recorded date and represents a different market period from the training data.

## Recorded results

| Model | Validation MAE (EUR) | Test MAE (EUR) | Test R² |
|---|---:|---:|---:|
| LinearRegression | 238.63 | 240.90 | 0.768 |
| Reference / C: thousands | 199.59 | 211.28 | 0.840 |
| A: wider network | 174.72 | 195.02 | 0.854 |
| B: SGD | 219.88 | 244.21 | 0.771 |
| C: raw euros | 203.10 | 208.73 | 0.800 |
| Large: prolonged training | 183.96 | 184.60 | 0.877 |
| Large: regularized + early stop | 182.62 | 198.71 | 0.840 |

The final model was selected by validation MAE: **A: wider network**.

For the external listing, it estimated EUR 1,466.05 against an asking price of EUR 899.00.
