[![it](https://img.shields.io/badge/lang-it-yellow.svg)](https://github.com/Predizioni-Epidemiologiche-Italia/Influcast/wiki/Target-di-previsione-e-dati-di-sorveglianza)

The surveillance data will be updated in the repository every Friday, following the publication of the RespiVirNet Report by the Istituto Superiore di Sanità. The data provided for a specific week refer to the values reported in the previous week. For example, the RespiVirNet bulletin for week 45, marked as `2025-45`, is published in week 46. Inside the `sorveglianza/` folder at the top level of the repository, there are two folders, `ARI/` and `ARI+_FLU/`, containing the surveillance data for different forecasting targets:
- `ARI`
- `ARI+_FLU_A`
- `ARI+_FLU_B`

## Forecast Target: ARI

The forecast target `ARI` represents the weekly incidence of acute respiratory infections per 1,000 patients. This data is reported weekly by the Istituto Superiore di Sanità through the RespiVirNet epidemiological bulletin. The files for this target's surveillance data (both historical and for the current season) are contained in the folder [`sorveglianza/ARI/`](https://github.com/Predizioni-Epidemiologiche-Italia/Influcast/tree/main/sorveglianza/ARI). The files are in CSV (comma-separated values) format and contain the following columns:

- `anno`: the year to which the surveillance data refers
- `settimana`: the week to which the surveillance data refers
- `incidenza`: a decimal number indicating the incidence per 1,000 patients
- `numero_casi`: the number of reported cases (numerator for `incidenza`)
- `numero_assistiti`: the number of patients (denominator for `incidenza`)
- `target`: the forecasting target to which the surveillance data refers (in this case, always `ARI`)

Within the folder `sorveglianza/ARI/2025-2026`, the following files will be uploaded weekly:

- `italia-YYYY_WW-ARI.csv`
- `[region]-YYYY_WW-ARI.csv`

Where `YYYY` represents the year, `WW` the two-digit week (preceded by 0 for the first 9 weeks) of the latest RespiVirNet bulletin, and `[region]` can take one of the 21 possible values (`abruzzo`, `basilicata`, `calabria`, `campania`, `emilia_romagna`, `friuli_venezia_giulia`, `lazio`, `liguria`, `lombardia`, `marche`, `molise`, `pa_bolzano`, `pa_trento`, `piemonte`, `puglia`, `sardegna`, `sicilia`, `toscana`, `umbria`, `valle_d_aosta`, `veneto`).

Each file will contain the values for the reference target from the beginning of the influenza season up to the corresponding week (the week prior to the current one). If data for a specific date is missing, the corresponding row will be absent from the dataset.

**Note**: To facilitate access to the most recent data, the latest files can be found in the `latest` folder within the directory for the current season (i.e., `sorveglianza/ARI/2025-2026/latest`). For example, to retrieve the most recent data for Italy using Python, you can execute the following code:

```python
import pandas as pd

df_italia_latest = pd.read_csv("https://raw.githubusercontent.com/Predizioni-Epidemiologiche-Italia/Influcast/main/sorveglianza/ARI/2025-2026/latest/italia-latest-ARI.csv")
```

## Forecast Target: ARI+ (Flu A and B)
The forecast target `ARI+_FLU` represents the weekly incidence of acute respiratory infections per 1,000 patients related to influenza viruses (A and B). It is calculated separately for Influenza A and B according to the following formula:

**$ARI_+(FLU_A) = ARI \times \frac{positives_{Flu A}}{total \ positives}$**

Where: 
- ARI: weekly incidence of acute respiratory infections per 1,000 patients (see above)
- $positives_{Flu A}$: the number of samples positive for Influenza A in a given week
- $total \ positives$: the total number of samples positive for a respiratory virus in a given week

With a similar calculation, $ARI_+(FLU_B)$ can be obtained. The ARI incidence data is reported weekly by the Istituto Superiore di Sanità through the epidemiological bulletin, while information on positive samples is reported weekly through the virological bulletin of the integrated RespiVirNet surveillance.

The files for this target’s surveillance data (both historical and for the current season) are located in the folder [`sorveglianza/ARI+_FLU/`](https://github.com/Predizioni-Epidemiologiche-Italia/Influcast/tree/main/sorveglianza/ARI+_FLU). The files are in CSV (comma-separated values) format and contain the following columns:

- `anno`: the year to which the surveillance data refers
- `settimana`: the week to which the surveillance data refers
- `incidenza`: a decimal number indicating the ARI+ incidence per 1,000 patients
- `target`: the forecast target to which the surveillance data refers (either `ARI+_FLU_A` or `ARI+_FLU_B`)

Within the folder `sorveglianza/ARI+_FLU/2025-2026`, the following files will be uploaded weekly:

- `italia-YYYY_WW-ARI+_FLU_A.csv`
- `italia-YYYY_WW-ARI+_FLU_B.csv`

Where `YYYY` represents the year, `WW` the two-digit week (preceded by 0 for the first 9 weeks) of the latest RespiVirNet bulletin. The file `italia-YYYY_WW-ARI+_FLU_A.csv` relates to the `ARI+_FLU_A` target, while `italia-YYYY_WW-ARI+_FLU_B.csv` relates to the `ARI+_FLU_B` target. These forecast targets are only available at the national level.

Each file will contain the values for the reference target from the beginning of the influenza season up to the corresponding week (the week prior to the current one). If data for a specific date is missing, the corresponding row will be absent from the dataset.

**Note**: To facilitate access to the most recent data, the latest files can be found in the `latest` folder within the directory for the current season (i.e., `sorveglianza/ARI+_FLU/2025-2026/latest`). For example, to retrieve the latest data for Italy using Python, you can execute the following code:

```python
import pandas as pd

# ARI+ Flu A
df_italia_latest_FLU_A = pd.read_csv("https://raw.githubusercontent.com/Predizioni-Epidemiologiche-Italia/Influcast/main/sorveglianza/ARI+_FLU/2025-2026/latest/italia-latest-ARI+_FLU_A.csv")

# ARI+ Flu B
df_italia_latest_FLU_B = pd.read_csv("https://raw.githubusercontent.com/Predizioni-Epidemiologiche-Italia/Influcast/main/sorveglianza/ARI+_FLU/2025-2026/latest/italia-latest-ARI+_FLU_B.csv")
```