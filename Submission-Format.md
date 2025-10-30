[![it](https://img.shields.io/badge/lang-it-yellow.svg)](https://github.com/Predizioni-Epidemiologiche-Italia/Influcast/wiki/Formato-richiesto-per-l'invio-dei-dati-delle-previsioni)


For each weekly forecast and for each participating model, a file must be sent to the repository (via a _pull request_ operation). As previously anticipated, the forecast files will have a path within the repository in the form:

`previsioni/Team_X-Model_Y/2025_05.csv`

The forecast files must be CSV (comma-separated values) files with the following columns:

- anno
- settimana
- luogo
- tipo_valore
- id_valore
- orizzonte
- valore
- target


__anno__, __settimana__: the year and the week to which the forecast refers, indicated as integers. These must correspond to the year and the week of the surveillance report. They must also be the same ones used in the file name (minus the initial 0 for the first 9 weeks of the year).
For ease of reference, the file [supporting-files/forecasting_weeks.csv](https://github.com/Predizioni-Epidemiologiche-Italia/Influcast/blob/main/supporting-files/forecasting_weeks.csv) contains, for various forecasting rounds, the values of __anno__, __settimana__, and the dates corresponding to different forecasting horizons. Additionally, the `supporting-files/settimane_<season>.csv` file lists all possible weeks for the season, indicating for each week: year, week number, start date, and end date.


__luogo__: a two-character code (a string) indicating the location to which the forecast refers. The allowed values are: IT, 01, 02, 03, 04, 05, 06, 07, 08, 09, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21. The IT code indicates the national level forecast, while the codes from 01 to 21 refer to the regions according to the following mapping:

- 01 : Abruzzo
- 02 : Basilicata
- 03 : Calabria
- 04 : Campania
- 05 : Emilia Romagna
- 06 : Friuli Venezia Giulia
- 07 : Lazio
- 08 : Liguria
- 09 : Lombardia
- 10 : Marche
- 11 : Molise
- 12 : Autonomous Province of Bolzano
- 13 : Autonomous Province of Trento
- 14 : Piemonte
- 15 : Puglia
- 16 : Sardegna
- 17 : Sicilia
- 18 : Toscana
- 19 : Umbria
- 20 : Valle d'Aosta
- 21 : Veneto

To facilitate reference, the file [supporting-files/region_codes.csv](https://github.com/Predizioni-Epidemiologiche-Italia/Influcast/blob/main/supporting-files/region_codes.csv) contains the correspondence between regions and their codes.


__tipo_valore__: this field must always contain the string 'quantile'. (The field is redundant since all forecasts will currently be provided in the form of quantiles, but it is present to ensure compatibility with similar infrastructures at the European level).


__id_valore__: the quantile for which the forecast values are indicated in the _valore_ column, in the form of a decimal number between 0 and 1. For each forecast, it is mandatory to indicate the values for the following quantiles: 0.01, 0.025, 0.05, 0.1, 0.15, 0.2, 0.25, 0.3, 0.35, 0.4, 0.45, 0.5, 0.55, 0.6, 0.65, 0.7, 0.75, 0.8, 0.85, 0.9, 0.95, 0.975, 0.99.
For example, the 0.025 and 0.975 order quantiles for a given week and location must represent 95% of the estimated values, corresponding to a 95% confidence interval.


__orizzonte__: an integer indicating the target week of the forecast, starting from the reference week corresponding to the surveillance report. Permitted values are -1, 0, 1, 2, 3, and 4. Values -1 and 0 correspond to nowcasting for the last and the second-to-last week. Values 1, 2, 3, and 4 indicate forecasts for one, two, three, or four weeks ahead, respectively.


__valore__: a decimal number indicating the forecast, that is, the estimated weekly incidence value (weekly cases per 1000 patients) at the end of the week (on Sunday) indicated in the _orizzonte_ column, for the quantile and the location indicated in the _id_valore_ and _luogo_ columns.

__target__: a string indicating the target to which the prediction refers. It can take the values `ARI`, `ARI+_FLU_A`, and `ARI+_FLU_B`. Predictions for different targets must be included in the same file.

### Example
The following shows a few lines from an example CSV file complying with the required format:

    anno,settimana,luogo,tipo_valore,id_valore,orizzonte,valore,target
    2025,45,IT,quantile,0.975,1,0.982,ARI
    2025,45,IT,quantile,0.975,2,0.995,ARI
    2025,45,IT,quantile,0.975,3,1.084,ARI
    2025,45,IT,quantile,0.975,4,1.174,ARI
    2025,45,IT,quantile,0.5,1,0.934,ARI+_FLU_A
    2025,45,IT,quantile,0.5,2,0.956,ARI+_FLU_A