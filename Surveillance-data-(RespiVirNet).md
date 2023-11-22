[![it](https://img.shields.io/badge/lang-it-yellow.svg)](https://github.com/Predizioni-Epidemiologiche-Italia/Influcast/wiki/Dati-di-sorveglianza-(RespiVirNet))


Surveillance data will be updated in the repository every Friday, following the publication of the RespiVirNet Report by the Higher Institute of Health. The data provided in a specific week are related to the values reported in the previous week. As an example, the RespiVirNet bulletin for week 45, labeled as `2023-45`, is published in week 46.
Inside the `sorveglianza/` folder that is located at the first level of the repository, there will be a folder for the current season (example: `sorveglianza/2023-2024/`), inside which the following files will be uploaded every week:

- `italia-YYYY_WW.csv`
- `abruzzo-YYYY_WW.csv`
- `basilicata-YYYY_WW.csv`
- `calabria-YYYY_WW.csv`
- `campania-YYYY_WW.csv`
- `emilia_romagna-YYYY_WW.csv`
- `friuli_venezia_giulia-YYYY_WW.csv`
- `lazio-YYYY_WW.csv`
- `liguria-YYYY_WW.csv`
- `lombardia-YYYY_WW.csv`
- `marche-YYYY_WW.csv`
- `molise-YYYY_WW.csv`
- `pa_bolzano-YYYY_WW.csv`
- `pa_trento-YYYY_WW.csv`
- `piemonte-YYYY_WW.csv`
- `puglia-YYYY_WW.csv`
- `sardegna-YYYY_WW.csv`
- `sicilia-YYYY_WW.csv`
- `toscana-YYYY_WW.csv`
- `umbria-YYYY_WW.csv`
- `valle_d_aosta-YYYY_WW.csv`
- `veneto-YYYY_WW.csv`

Where `YYYY` represents the year and `WW` the week indicated with two digits (i.e., prefixing 0 for the first 9 weeks) of the last RespiVirNet report.

Each file will contain the incidence values reported by the Integrated Influenza Surveillance System from the start of the flu season up to the corresponding week (the week before the current one).
The files will be in CSV (comma-separated values) format and will contain the following columns:

- anno
- settimana
- incidenza
- numero_casi
- numero_assistiti

The first two columns indicate the year and the week to which the surveillance data refers; the third is a decimal number that indicates the incidence detected per 1000 patients; the fourth and fifth represent the number of detected cases and the number of patients referred to, respectively. If the data for a specific date is missing, the corresponding row will be absent in the dataset.

**Note**: To facilitate access to the latest data, you can find the most updated files within the folder named `latest` in the directory corresponding to the current season (i.e., `sorveglianza/2023-2024/latest`). For instance, to retrieve the latest data for Italy using Python, simply execute the following lines of code:

```python
import pandas as pd

df_italia_latest = pd.read_csv("https://raw.githubusercontent.com/Predizioni-Epidemiologiche-Italia/Influcast/main/sorveglianza/2023-2024/latest/italia-latest.csv")
```