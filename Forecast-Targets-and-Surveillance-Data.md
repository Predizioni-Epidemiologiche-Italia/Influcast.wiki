[![it](https://img.shields.io/badge/lang-it-yellow.svg)](https://github.com/Predizioni-Epidemiologiche-Italia/Influcast/wiki/Target-di-previsione-e-dati-di-sorveglianza)

The surveillance data will be updated in the repository every Friday, following the publication of the RespiVirNet Report by the Istituto Superiore di Sanità. The data provided for a specific week refer to the values reported in the previous week. For example, the RespiVirNet bulletin for week 45, marked as `2023-45`, is published in week 46. Inside the `sorveglianza/` folder at the top level of the repository, there are two folders, `ILI/` and `ILI+_FLU/`, containing the surveillance data for different forecasting targets:
- `ILI`
- `ILI+_FLU_A`
- `ILI+_FLU_B`

## Forecast Target: ILI

The forecast target `ILI` represents the weekly incidence of influenza-like illnesses per 1,000 patients. This data is reported weekly by the Istituto Superiore di Sanità through the RespiVirNet epidemiological bulletin. The files for this target's surveillance data (both historical and for the current season) are contained in the folder [`sorveglianza/ILI/`](https://github.com/Predizioni-Epidemiologiche-Italia/Influcast/tree/main/sorveglianza/ILI). The files are in CSV (comma-separated values) format and contain the following columns:

- `anno`: the year to which the surveillance data refers
- `settimana`: the week to which the surveillance data refers
- `incidenza`: a decimal number indicating the incidence per 1,000 patients
- `numero_casi`: the number of reported cases (numerator for `incidenza`)
- `numero_assistiti`: the number of patients (denominator for `incidenza`)
- `target`: the forecasting target to which the surveillance data refers (in this case, always `ILI`)

Within the folder `sorveglianza/ILI/2024-2025`, the following files will be uploaded weekly:

- `italia-YYYY_WW-ILI.csv`
- `[region]-YYYY_WW-ILI.csv`

Where `YYYY` represents the year, `WW` the two-digit week (preceded by 0 for the first 9 weeks) of the latest RespiVirNet bulletin, and `[region]` can take one of the 21 possible values (`abruzzo`, `basilicata`, `calabria`, `campania`, `emilia_romagna`, `friuli_venezia_giulia`, `lazio`, `liguria`, `lombardia`, `marche`, `molise`, `pa_bolzano`, `pa_trento`, `piemonte`, `puglia`, `sardegna`, `sicilia`, `toscana`, `umbria`, `valle_d_aosta`, `veneto`).

Each file will contain the values for the reference target from the beginning of the influenza season up to the corresponding week (the week prior to the current one). If data for a specific date is missing, the corresponding row will be absent from the dataset.

**Note**: To facilitate access to the most recent data, the latest files can be found in the `latest` folder within the directory for the current season (i.e., `sorveglianza/ILI/2024-2025/latest`). For example, to retrieve the most recent data for Italy using Python, you can execute the following code:

```python
import pandas as pd

df_italia_latest = pd.read_csv("https://raw.githubusercontent.com/Predizioni-Epidemiologiche-Italia/Influcast/main/sorveglianza/ILI/2024-2025/latest/italia-latest-ILI.csv")
```

## Forecast Target: ILI+ (Flu A and B)
The forecast target `ILI+_FLU` represents the weekly incidence of influenza-like illnesses per 1,000 patients related to influenza viruses (A and B). It is calculated separately for Influenza A and B according to the following formula:

**$ILI_+(FLU_A) = ILI \times \frac{positives_{Flu A}}{total \ positives}$**

Where: 
- ILI: weekly incidence of influenza-like illnesses per 1,000 patients (see above)
- $positives_{Flu A}$: the number of samples positive for Influenza A in a given week
- $total \ positives$: the total number of samples positive for a respiratory virus in a given week

With a similar calculation, $ILI_+(FLU_B)$ can be obtained. The ILI incidence data is reported weekly by the Istituto Superiore di Sanità through the epidemiological bulletin, while information on positive samples is reported weekly through the virological bulletin of the integrated RespiVirNet surveillance.

The files for this target’s surveillance data (both historical and for the current season) are located in the folder [`sorveglianza/ILI+_FLU/`](https://github.com/Predizioni-Epidemiologiche-Italia/Influcast/tree/main/sorveglianza/ILI+_FLU). The files are in CSV (comma-separated values) format and contain the following columns:

- `anno`: the year to which the surveillance data refers
- `settimana`: the week to which the surveillance data refers
- `incidenza`: a decimal number indicating the ILI+ incidence per 1,000 patients
- `target`: the forecast target to which the surveillance data refers (either `ILI+_FLU_A` or `ILI+_FLU_B`)

Within the folder `sorveglianza/ILI+_FLU/2024-2025`, the following files will be uploaded weekly:

- `italia-YYYY_WW-ILI+_FLU_A.csv`
- `italia-YYYY_WW-ILI+_FLU_B.csv`

Where `YYYY` represents the year, `WW` the two-digit week (preceded by 0 for the first 9 weeks) of the latest RespiVirNet bulletin. The file `italia-YYYY_WW-ILI+_FLU_A.csv` relates to the `ILI+_FLU_A` target, while `italia-YYYY_WW-ILI+_FLU_B.csv` relates to the `ILI+_FLU_B` target. These forecast targets are only available at the national level.

Each file will contain the values for the reference target from the beginning of the influenza season up to the corresponding week (the week prior to the current one). If data for a specific date is missing, the corresponding row will be absent from the dataset.

**Note**: To facilitate access to the most recent data, the latest files can be found in the `latest` folder within the directory for the current season (i.e., `sorveglianza/ILI+_FLU/2024-2025/latest`). For example, to retrieve the latest data for Italy using Python, you can execute the following code:

```python
import pandas as pd

# ILI+ Flu A
df_italia_latest_FLU_A = pd.read_csv("https://raw.githubusercontent.com/Predizioni-Epidemiologiche-Italia/Influcast/main/sorveglianza/ILI+_FLU/2024-2025/latest/italia-latest-ILI+_FLU_A.csv")

# ILI+ Flu B
df_italia_latest_FLU_B = pd.read_csv("https://raw.githubusercontent.com/Predizioni-Epidemiologiche-Italia/Influcast/main/sorveglianza/ILI+_FLU/2024-2025/latest/italia-latest-ILI+_FLU_B.csv")
```