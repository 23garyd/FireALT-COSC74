# Predicting Post-Fire Permafrost Thaw Depth with ML (COSC 74 Final Project)

Course project for COSC 74 (Machine Learning), Dartmouth College, Fall 2026.

I used the FireALT dataset (active layer thickness measured in burned and unburned
Arctic and boreal plots) to predict thaw depth, then tested how well the models
generalize to sites, fires, research teams and regions they never saw in training.

## Key result

A model that looks useful under a random train/test split does worse than a constant
guess once whole sites are held out.

9,446 plot-years from 197 sites, 81 fires and 18 contributing research teams.
Mean absolute error (cm) of the best learned model against predicting the training median:

| Split | Best learned model | MAE | Median baseline | R² |
|---|---|---|---|---|
| Random 5-fold | KNN | 16.7 | 20.2 | 0.45 |
| By site, 5-fold | Lasso | 26.4 | 20.7 | -0.27 |
| By fire, 5-fold | Lasso | 19.4 | 20.5 | 0.08 |
| Leave one research team out | Lasso | 20.1 | 20.8 | 0.02 |
| Train Alaska, test Canada | Ridge | 21.7 | 22.8 | -0.18 |
| Train North America, test Russia | KNN | 17.8 | 24.9 | 0.37 |

- **Random splits overstate accuracy.** Plots from the same site land on both sides of a
  random split, so the model is partly recognising places it has already seen. Holding
  out whole sites turns the best model's 3.5 cm gain over the baseline into a 5.7 cm loss.
- **Leakage check.** Adding the fields the thaw-depth label is computed from pushes R² to
  0.92–0.95 under the random, by-site and by-fire splits, which is why they are excluded.
- **What the models do learn.** The final Lasso keeps 2 of 45 coefficients: burned plots
  run about 16% deeper, and the effect fades with time since fire.
- Uncertainty is reported with 2,000-sample site-level bootstrap intervals.

![Validation curves: random-split validation tracks training error, site-held-out validation does not](figures/validation_curves.png)

Training error and random-split validation error move together; error on held-out
sites stays well above both across every hyperparameter.

## Repository contents

| File | Description |
|---|---|
| `FireALT_models_final.ipynb` | All code: data cleaning, models, cross-validation experiments, figures |
| `FireAltEstimatedRawData.csv` | FireALT dataset (estimated raw data), used as input |
| `figures/` | Figures from the notebook |
| `requirements.txt` | Python package versions used |

## Data

Talucci et al. (2024), FireALT synthesis dataset, NSF Arctic Data Center,
[doi:10.18739/A2RN3092P](https://doi.org/10.18739/A2RN3092P), CC BY 4.0.

A copy is included in this repo. If `FireAltEstimatedRawData.csv` is missing, the notebook
downloads it automatically. Missing values coded as `-9999` are converted to NaN when the
file is loaded.

## How to reproduce

```bash
git clone https://github.com/23garyd/FireALT-COSC74.git
cd FireALT-COSC74
pip install -r requirements.txt
jupyter notebook FireALT_models_final.ipynb
```

Then run all cells (Kernel → Restart & Run All); a full run takes about 12 minutes.
Figures are saved to `figures/`. Random seeds are fixed (`SEED = 74`), so results should
match the tables above.

Tested with Python 3.13, numpy 2.4.6, pandas 2.2.3, scikit-learn 1.6.1, matplotlib 3.10.0.
The notebook also runs in Google Colab.

## Author

Gary Ding
