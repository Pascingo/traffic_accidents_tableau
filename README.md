# 🚗 Road Traffic Accidents in Switzerland: A Tableau Data Story

**When, where and why do road accidents happen in Switzerland, and has road safety actually improved?**

![Tableau](https://img.shields.io/badge/Tableau-Story-E97627?logo=tableau&logoColor=white)
![Open Data](https://img.shields.io/badge/Data-Swiss%20Open%20Government%20Data-lightgrey)
![HSLU](https://img.shields.io/badge/HSLU-Open%20Government%20Data-lightgrey)

An interactive Tableau story with seven dashboards on Swiss road traffic accidents involving personal injury. It combines geolocated accident records from the Federal Roads Office (ASTRA) with accident and vehicle statistics from the Federal Statistical Office (BFS). The story looks at accidents over time, by location, by cause and severity, and relative to the number of registered vehicles. It closes with concrete recommendations for road safety.

📊 **Workbook:** [`dashboard/traffic_accidents_story.twbx`](dashboard/traffic_accidents_story.twbx). It can be opened in Tableau Desktop or the free [Tableau Public](https://public.tableau.com/app/discover) desktop app; all data is packaged in the file.

![Where and when accidents happen](img/02_where_and_when.png)
*Story point 2: accident locations by severity and the time-of-day profile, with a clear peak between 16:00 and 18:00.*

---

## Story Structure

| # | Story point | Key question |
|---|---|---|
| 1 | [**Overview of Road Traffic Accidents**](img/01_overview.png) | How have accidents developed per year and month, by severity? |
| 2 | [**Where and When Accidents Happen**](img/02_where_and_when.png) | Which regions and times of day are most affected? (point map + time-of-day profile) |
| 3 | [**Accidents Relative to Vehicle Registrations**](img/03_accidents_per_vehicles.png) | Is road safety improving once exposure is taken into account? (cantonal map) |
| 4 | [**Seasonal and Monthly Trends**](img/04_seasonal_trends.png) | Are there recurring seasonal patterns? |
| 5 | [**Involvement of Other Road Users**](img/05_other_road_users.png) | How often are pedestrians, cyclists and motorcyclists involved? |
| 6 | [**Accident Causes and Severities**](img/06_causes_and_severity.png) | Which causes dominate, and on which road types? (heatmap) |
| 7 | [**Conclusions and Recommendations**](img/07_conclusions.png) | What should road safety policy focus on? |

Click a story point to see its dashboard, or expand the gallery:

<details>
<summary><b>All seven dashboards</b></summary>

**1. Overview of Road Traffic Accidents**

![Overview of Road Traffic Accidents](img/01_overview.png)

**2. Where and When Accidents Happen**

![Where and When Accidents Happen](img/02_where_and_when.png)

**3. Accidents Relative to Vehicle Registrations**

![Accidents Relative to Vehicle Registrations](img/03_accidents_per_vehicles.png)

**4. Seasonal and Monthly Trends**

![Seasonal and Monthly Trends](img/04_seasonal_trends.png)

**5. Involvement of Other Road Users**

![Involvement of Other Road Users](img/05_other_road_users.png)

**6. Accident Causes and Severities**

![Accident Causes and Severities](img/06_causes_and_severity.png)

**7. Conclusions and Recommendations**

![Conclusions and Recommendations](img/07_conclusions.png)

</details>

## Key Findings

- **Road safety has improved relative to exposure.** The number of registered vehicles keeps growing, yet accidents per 1,000 vehicles fell from about **3.2 in 2011 to about 2.5** in recent years.
- **Accidents follow traffic exposure.** They peak during commuting hours (especially **16:00–18:00**), in spring and summer, and in the densely populated **Swiss Plateau**.
- **Behaviour is the main cause.** Inattention, right-of-way violations and general driving behaviour account for the largest share of accidents. Most accidents result in slight injuries.
- **Road type shapes the accident type.** Crossing, rear-end and pedestrian accidents cluster on main and secondary roads. Motorways show more loss-of-control and overtaking accidents.
- **Gaps in the data:** Fatal accidents are rare but are often recorded with an *unknown* cause, which limits targeted prevention.

### Recommendations

1. Target everyday driving behaviour (attention, right of way) in urban, interaction-dense areas.
2. Prioritise interventions during peak exposure: commuting hours and high-accident seasons.
3. Focus infrastructure and traffic management on main and secondary roads.
4. Improve how causes of severe and fatal accidents are recorded.
5. Monitor accident rates relative to vehicle ownership, not only absolute counts.

## Data Sources

| File | Content | Publisher |
|---|---|---|
| `data/raw/astra_accident_locations/` | Geolocated road traffic accidents with personal injury (type, severity, road type, time, coordinates, involvement of pedestrians/bicycles/motorcycles) | [Federal Roads Office ASTRA via geo.admin.ch](https://data.geo.admin.ch/ch.astra.unfaelle-personenschaeden_alle/) |
| `data/raw/bfs_unfaelle_kanton.csv` | Accidents with personal injury by severity, canton, road type, location and year | Federal Statistical Office (BFS) |
| `data/raw/bfs_unfaelle_ursachen.csv` | Accidents by presumed cause, road user type, road type, location, severity and year | Federal Statistical Office (BFS) |
| `data/raw/bfs_fahrzeugbestand_*.csv` | Stock of road vehicles by canton, vehicle type, year of first registration and fuel (1990–2024) | Federal Statistical Office (BFS) |

The data is Swiss open government data; when reusing it, cite the source. See `license.txt` for ASTRA's terms of use.

## Data Preparation

The data was prepared in **Tableau Prep** with two flows in `prep/`:

```mermaid
flowchart LR
    R[data/raw/<br/>ASTRA + BFS CSVs] -->|01_cleaning.tfl| C[4 cleaned tables<br/>German labels]
    C -->|02_translation_en.tfl| E[4 extracts<br/>English labels]
    E --> T[traffic_accidents_story.twbx]
```

| Flow | What it does |
|---|---|
| `prep/01_cleaning.tfl` | Loads the five raw CSVs, removes unused columns, renames and retypes fields, derives date parts and involvement flags, applies filters and combines the two vehicle stock periods. Writes the four analysis tables. |
| `prep/02_translation_en.tfl` | Remaps the German category values (severity, road type, cause, accident type, …) to English for the story. |

The raw files were cleaned and harmonised into four analysis tables. Their German versions are stored in `data/cleaned/`:

| Cleaned table | Based on | Main transformations |
|---|---|---|
| `Unfaelle_mit_Location.csv` | ASTRA accident locations | German labels, flags for pedestrian/bicycle/motorcycle involvement, year/month/weekday/hour, coordinates for the point map |
| `Unfaelle_Kanton.csv` | BFS accidents by canton | Long format by canton, road type and severity |
| `Unfaelle_Ursache.csv` | BFS accidents by cause | Long format by cause, road user, road type and severity |
| `Fahrzeugzulassungen.csv.gz` | BFS vehicle stock (both periods merged) | Long format by year, canton, vehicle type, first registration and fuel |

**Running the flows:** Open the flows in Tableau Prep Builder. The file paths in them start with the placeholder `/path/to/traffic_accidents_tableau/`. Point each input to the matching file in `data/raw/` and each output to `prep/output/` (gunzip the ASTRA file first, see below). Run `01_cleaning.tfl` first, then `02_translation_en.tfl`.

In Tableau, the tables are combined into one multi-connection extract. The accident and vehicle data are related through **canton** and **year**, which allows the exposure-adjusted indicator *accidents per 1,000 vehicles*.

## Repository Structure

```
├── dashboard/
│   └── traffic_accidents_story.twbx      # packaged Tableau story (data included)
├── img/                                # dashboard screenshots
├── prep/
│   ├── 01_cleaning.tfl                   # Tableau Prep: raw → cleaned tables
│   └── 02_translation_en.tfl             # Tableau Prep: German → English labels
└── data/
    ├── raw/                              # original downloads (ASTRA, BFS)
    │   └── astra_accident_locations/     # large file gzipped, plus ASTRA readme and license
    └── cleaned/                          # analysis tables used in Tableau
```

Two files are larger than GitHub's 100 MB limit and are stored **gzipped**. Unpack them with:

```bash
gunzip -k data/raw/astra_accident_locations/RoadTrafficAccidentLocations.csv.gz data/cleaned/Fahrzeugzulassungen.csv.gz
```

## Team

Pascal Ingold · Henrik Szent-Ivany · Michael Nguyen · Elisaveta Kryukova

*Group project in Open Government Data with Tableau, MSc Applied Information and Data Science, Lucerne University of Applied Sciences and Arts (HSLU), 2025.*
