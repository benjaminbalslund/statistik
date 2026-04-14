# Statistik
Statistik kursus, Amanda Leisner F2026, Medicin 

Hej Amanda,
Du skal læse det her og følge anvisningerne for, at komme i gang med at kode i R her. 

## Sådan er projektet bygget op
Først får du en beskrivelse af hvordan det her er bygget op:

statistik/
├── README.md          ← Det her dokument du læser lige nu — start her
├── data/              ← Læg dine rå datafiler her (.csv, .xlsx osv.) — redigér aldrig i dem direkte
├── output/            ← Figurer og resultater gemmes automatisk her
├── scripts/           ← Her ligger alle R-scripts — det er her du koder
└── .gitignore         ← Kan ignoreres

# Her er sådan du kommer igang

## Trin 1: Åbn projektet i browseren

Du behøver ikke installere noget, alt kører i browseren via GitHub Codespaces.
Du skal starte et codespace eller genstarte det du allerede har brugt. 

1. Gå til projektets GitHub-side
2. Klik på den grønne **`< > Code`** knap øverst til højre
3. Vælg fanen **Codespaces**
4. Klik **"Create codespace on main"** (eller åbn en eksisterende)

Efter et øjeblik åbner et kodeeditor-vindue direkte i browseren — det er her du arbejder.

---

## Trin 2: Installér pakker

Første gang du åbner Codespace skal du installere de pakker projektet bruger.

1. Find **Terminal** nederst i vinduet (eller åbn den via `Terminal → New Terminal`)
2. Skriv `R` og tryk Enter, så starter R
(Jeg burde have gjort sådan at du ikke behøver installere noget, men hvis det ikke fungerer skal du gå ned til: "Hvis pakkerne ikke er installeret!!!")

---

## Trin 3: Sådan kører du et script

1. Find filen du vil køre i **filbrowseren** til venstre under `scripts/`
2. Klik på filen for at åbne den
3. Kør hele scriptet ved at skrive følgende i terminalen:

```r
source("scripts/filnavn.R")
```

4. Resultater gemmes automatisk i `output/`

## Hvis pakkerne ikke er installeret!!!

Åbn terminalen og kør følgende kommando:

```bash
R -e "install.packages(c('tidyverse', 'ggplot2', 'readxl', 'rmarkdown', 'dplyr', 'tidyr', 'stringr', 'lubridate', 'forcats', 'purrr', 'tibble', 'knitr', 'kableExtra', 'broom', 'car', 'lme4', 'emmeans', 'multcomp', 'psych', 'Hmisc', 'corrplot', 'ggpubr', 'patchwork', 'scales', 'janitor', 'skimr'), repos='https://cran.rstudio.com/')"
```

Det tager noget tid, vent til terminalen er færdig før du koder videre.
Det kan godt tage op mod 30 minutter, derfor det er vigtigt at bruge det samme codespace som før, på den måde undgår download.
Du ved den er færdig når du ser en: ">"