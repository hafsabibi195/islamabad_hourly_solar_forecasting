# Islamabad Solar and Weather Data, June 2018

A Python notebook that loads and checks one month of hourly solar irradiance and weather measurements from Islamabad, Pakistan, ready for regression modelling with scikit-learn.

## Status

- **Done:** loading the workbook, building a clean hourly time index, and checking for missing values.
- **Planned:** comparing linear, ridge and lasso regression using time-ordered cross-validation. The notebook already imports the libraries for this, but no model has been trained yet.

## Data

The data file is `Pk-Isb_2018-06.xlsx`, from the ESMAP Tier 1 meteorological station in Islamabad.

| | |
|---|---|
| Station | CSPS.MT.14.214 |
| Location | 33.64191° N, 72.9838° E, 500 m above sea level |
| Period | 1–30 June 2018 |
| Time zone | UTC+5 |
| Sheet used | `1h` (hourly values) |

The notebook uses four of the measured variables. All are hourly averages.

| Column | Meaning | Unit | Minimum | Mean | Maximum |
|---|---|---|---:|---:|---:|
| `GHI` | Global horizontal irradiance | W/m² | 0.0 | 257.0 | 964.7 |
| `Tamb` | Ambient temperature | °C | 21.1 | 31.3 | 42.9 |
| `RH` | Relative humidity | % | 11.8 | 45.3 | 96.7 |
| `WS` | Wind speed | m/s | 0.0 | 2.0 | 7.6 |

The `GHI` mean includes night-time hours, when irradiance is zero.

## Getting started

### Google Colab

1. Open the notebook in [Google Colab](https://colab.research.google.com/).
2. Upload `Pk-Isb_2018-06.xlsx` to the **Files** pane, keeping the file name unchanged.
3. Run the cell.

### On your own computer

1. Install the dependencies:

   ```bash
   pip install notebook pandas numpy matplotlib scikit-learn openpyxl
   ```

2. Put `Pk-Isb_2018-06.xlsx` in the same folder as the notebook.
3. Start Jupyter with `jupyter notebook`, open the notebook and run the cell.

### Expected output

```text
Hourly observations: 720
Missing measurements by column:
GHI     0
Tamb    0
RH      0
WS      0
```

## How the data is prepared

1. **Read the hourly sheet.** The station details above the table and the two rows of units below the header are skipped.
2. **Build the time index.** The workbook labels each hour by its end time. The notebook relabels it by its start time, so the row marked `01:00` becomes `00:00`.
3. **Check for completeness.** The notebook stops with an error unless every hour of June 2018 appears exactly once (30 days × 24 hours = 720 rows).
4. **Convert to numbers.** Any value that is not numeric becomes missing (`NaN`) and is included in the missing-value count.

## Limitations

- The data covers one month at one station, so results may not apply to other seasons or places.
- The file name, sheet layout and dates are fixed in the code. Using another month means updating them.

## Troubleshooting

| Error | Fix |
|---|---|
| `FileNotFoundError: Upload Pk-Isb_2018-06.xlsx...` | Put the workbook in the Colab Files pane or the notebook's folder, with its exact name. |
| `Missing optional dependency 'openpyxl'` | Run `pip install openpyxl`. |
| `The workbook should contain every hour of June 2018 exactly once.` | Use the original, unedited June 2018 workbook. |

## Acknowledgements

The measurements come from the ESMAP Tier 1 meteorological station in Islamabad, Pakistan. Check the data provider's terms before redistributing the workbook.
