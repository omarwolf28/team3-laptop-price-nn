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

The source is [Laptop Price by muhammetvarl on Kaggle](https://www.kaggle.com/datasets/muhammetvarl/laptop-price). The notebook first looks for `data/laptop_price.csv` and otherwise downloads the Kaggle archive. If the service is inaccessible, download that archive and extract the CSV to the same location before rerunning. The CSV is ignored by Git so the project can be shared while the dataset remains at its source.

## What the notebook covers

Start with Part 1 to inspect the raw data and view feature distributions. Part 2 compares the row-level split from the lab with the grouped split used for this CSV. Part 5 follows the Keras lab with separate cells for building, compiling, and fitting the reference network.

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
| LinearRegression | 214.56 | 253.69 | 0.758 |
| Reference NN / C: thousands of euros | 163.62 | 206.18 | 0.842 |
| A: wider network | 161.73 | 209.84 | 0.834 |
| B: SGD | 211.88 | 236.23 | 0.792 |
| C: raw euros | 173.04 | 216.80 | 0.806 |
| Large: prolonged training | 170.70 | 197.75 | 0.849 |
| Large: regularization + early stopping | 153.87 | 200.88 | 0.843 |

Scaling the target to thousands of euros reduced test MAE by EUR 10.61 relative to raw-euro training. With prolonged training, validation error rose while training error fell. The regularized model had the lowest validation MAE, and the prolonged run scored slightly better on this particular test split. The selected network's test MAE was EUR 52.81 lower than linear regression's.

For the external listing, the selected network estimated EUR 1,542.66 against an asking price of EUR 899.00. The EUR 643.66 gap illustrates how prediction quality can change when moving from historical data to a new product.
