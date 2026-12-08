# Analytical inputs

Obtain GBD 2023 NPC estimates through your own registered account at the [IHME GBD Results Tool](https://vizhub.healthdata.org/gbd-results/). In this directory, create `Project/Data/Raw Data/GBD 2023 NPC/` and place your authorized CSV ZIP exports there. The [manifest](input_manifest.csv) lists the original eleven archive names for reference. Downloads may have different names. Each archive must contain one CSV with the numeric GBD identifiers and the estimate and interval columns (`val`, `lower`, `upper`).

Select nasopharynx cancer (cause 447), incidence and deaths (measure IDs 6 and 1), number and rate (metric IDs 1 and 3), 2000–2023, both sexes together and each sex separately. Include the 33 locations in the Meta Data worksheet, Global, and the GBD Western Pacific Region (location ID 44568). Include all ages, age-standardized rates and five-year groups from 0–4 through 95+. The notebook checks the location, age, year and record coverage after import.

| Resource | Use |
|---|---|
| Project/Tables/NPC burden in WPR and Meta Data.xlsx | The Meta Data worksheet supplies location identifiers, population and all 15 ecological predictors. The four 2023 NPC counts and rates for both sexes are read from the authorized GBD extracts and aligned by location when the notebook runs. |
| indicator_dictionary.csv and mir_model_specifications.csv | Indicator names, units and missing-value coding, plus the initial and final model formulas. |
| Project/Data/Meta Data/codebook2023.rds and std_GBD2021.rds | GBD identifiers and standard population weights. |
| Source_package_snapshots/easyGBDR_3.1.1/GBDpopulation_2023.rds | Historical population denominators. |
| Project/Data/Meta Data/GBDprediction2.rds | Projected population denominators from the [IHME 2017–2100 forecasts](https://doi.org/10.6069/MJND-3671). |
| Cartography/ and Source_package_snapshots/rnaturalearth*/ | Map boundaries. |
| Registry/registry_survival_reports.csv | Published registry estimates for the external survival comparison. |

The optional comparison against the earlier projection models skips automatically when those archived fits are absent.
