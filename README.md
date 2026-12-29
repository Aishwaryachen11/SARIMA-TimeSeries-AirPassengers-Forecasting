# Forecasting airline passengers

A classic puzzle: given monthly passenger numbers from 1949 on, what do the next two years look like? I hid 1959 and 1960 from the model, forecast them, and then looked.

[**Open the notebook**](SARIMA_AirPassengers_Project.ipynb)

![The forecast follows the real shape, but runs a little low](forecast.png)

| Forecast | Average miss over the hidden 24 months |
|---|---|
| "Same month last year" | 15.5% |
| **SARIMA** | **8.5%** |

The model gets the summer peaks and winter dips right, but growth sped up and it didn't see that coming. The real numbers stayed inside its 95% range in all 24 months.

## How it works

1. **Take logs,** because the seasonal swings grow as the airline grows.
2. **Remove the trend,** by comparing each month with the one before and with the same month last year. A test confirms that what's left is steady.
3. **Try 16 combinations** of settings using only the training years. The simplest-looking one won: SARIMA (0,1,1)(0,1,1,12).

An earlier version reported a 4.6% miss, but that was measured on months the model had already seen. This is the honest number.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook
```

Data: the well-known [airline passengers dataset](https://github.com/jbrownlee/Datasets) (Box and Jenkins).
