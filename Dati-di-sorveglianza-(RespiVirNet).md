[![en](https://img.shields.io/badge/lang-en-red.svg)](https://github.com/Predizioni-Epidemiologiche-Italia/Influcast/wiki/Surveillance-data-(RespiVirNet))

I dati della sorveglianza verranno aggiornati nel repository ogni venerdì, in seguito alla pubblicazione del Rapporto RespiVirNet da parte dell'Istituto Superiore di Sanità. I dati forniti in una specifica settimana sono riferiti ai valori riportati nella settimana precedente. A titolo di esempio, il bollettino RespiVirNet relativo alla settimana 45, contrassegnato come `2023-45`, viene pubblicato nella settimana 46. All'interno della cartella `sorveglianza/` che si trova al primo livello del repository sono presenti due cartelle, `ILI/` e `ILI+_FLU/` che contengono i dati di sorveglianza per i diversi target di previsione (maggiori dettagli al fondo).

All'interno della della cartella per ciascun target sarà presente una cartella per la stagione in corso (esempio: `sorveglianza/ILI/2024-2025/`), all'interno della quale verranno verranno caricati ogni settimana i seguenti file:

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

Dove `YYYY` rappresenta l'anno e `WW` la settimana indicata con due cifre (ovvero anteponendo lo 0 per le prime 9 settimane) dell'ultimo bollettino RespiVirNet. 


Ciascun file conterrà i valori per il target di riferimento dall'inizio della stagione influenzale fino alla settimana corrispondente (settimana precedente a quella corrente).

### ILI 
I file saranno in formato CSV (comma-separated values) e conterranno le seguenti colonne:

- anno
- settimana
- incidenza
- numero_casi
- numero_assistiti

Le prime due colonne indicano l'anno e la settimana a cui si riferisce il dato di sorveglianza; la terza è un numero decimale che indica l'incidenza rilevata per 1000 assistiti; la quarta e la quinta rappresentano rispettivamente il numero di casi rilevati e il numero di assistiti cui è riferito. Se i dati per una specifica data sono assenti, la corrispondente riga sarà mancante nel dataset.

**Nota**: per facilitare l'accesso ai dati più recenti, è possibile trovare i file più aggiornati all'interno della cartella denominata `latest` all'interno della directory corrispondente alla stagione in corso (i.e., `sorveglianza/2023-2024/latest`). Ad esempio, per recuperare il dato più recente per l'Italia utilizzando Python, è sufficiente eseguire le seguenti righe di codice:

```python
import pandas as pd

df_italia_latest = pd.read_csv("https://raw.githubusercontent.com/Predizioni-Epidemiologiche-Italia/Influcast/main/sorveglianza/2023-2024/latest/italia-latest.csv")
```