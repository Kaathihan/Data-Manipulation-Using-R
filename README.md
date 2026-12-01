# ![R](https://img.shields.io/badge/r-%23276DC3.svg?style=for-the-badge&logo=r&logoColor=white) Data Manipulation Using R

![download (1)](https://github.com/user-attachments/assets/2f970765-0488-4c20-9417-930e0735b7ce)

## Description
This project focuses on analyzing and visualizing renewable energy consumption data across various countries from 1990 to 2019. Using R, the project demonstrates advanced data manipulation techniques, including data cleaning, transformation, and visualization, to uncover trends in renewable energy usage.

The dataset used for this report is the “Renewable energy consumption (% of total final energy consumption)” from the World Bank, which can be found at https://data.worldbank.org/indicator/EG.FEC.RNEW.ZS.

This dataset provides information on renewable energy consumption for each country, expressed as a percentage of total final energy consumption, from 1990 to 2019. The purpose of this report is to visualize the trend of renewable energy consumption across countries, with a focus on the top 20 countries with the highest renewable energy consumption in 2019.

## Table of Contents
- [Installation](#installation)
- [Usage](#usage)
- [Features](#features)
- [Data Sources](#data-sources)
- [Project Structure](#project-structure)
- [Technologies Used](#technologies-used)
- [Visualizations](#visualizations)
- [Contributing](#contributing)

## Installation

### Prerequisites
- R 4.x
- RStudio (optional but recommended)
- R packages: `tidyverse` (includes `dplyr`, `tidyr`, `ggplot2`, `readr`), `sf`, `rnaturalearth`, `rnaturalearthdata`

### Steps
1. **Clone the repository:**
   ```bash
   git clone https://github.com/Kaathihan/Data-Manipulation-Using-R.git
   cd Data-Manipulation-Using-R
   ```
2. **Download the data.** Get the CSV from the [World Bank indicator page](https://data.worldbank.org/indicator/EG.FEC.RNEW.ZS), unzip it, and put `API_EG.FEC.RNEW.ZS_DS2_en_csv_v2_*.csv` in the `data/` folder.
3. **Install the packages:**
   ```r
   install.packages(c("tidyverse", "sf", "rnaturalearth", "rnaturalearthdata"))
   ```
4. **Knit the report.** Open `Renewable Energy Consumption across Countries.Rmd` in RStudio and click **Knit**, or run:
   ```r
   rmarkdown::render("Renewable Energy Consumption across Countries.Rmd")
   ```
   A rendered copy is already in the repo as `Data-Manipulation-Using-R.pdf`.

### Features
- Data Cleaning: Handling missing values and data inconsistencies.
- Data Transformation: Aggregating, summarizing, and reshaping data using dplyr and tidyr.
- Data Visualization: Creating insightful plots using ggplot2 and mapping with sf.
  
### Data Sources
- World Bank: [Renewable energy consumption (% of total final energy consumption)](https://data.worldbank.org/indicator/EG.FEC.RNEW.ZS)

### Project Structure
```
Data-Manipulation-Using-R/
├── data/                                            Put the World Bank CSV here
├── Renewable Energy Consumption across Countries.Rmd  Cleaning, reshaping and plots
├── Data-Manipulation-Using-R.pdf                    Rendered report
└── README.md
```

### Technologies Used
- Programming Language: R
- Packages: tidyverse (dplyr, tidyr, ggplot2, readr), sf, rnaturalearth, rnaturalearthdata
- Tools: RStudio
  
### Visualizations
- Time Series Plot: Trends of renewable energy consumption for the top 20 countries.
- Bar Chart: Top 10 countries with the highest renewable energy consumption in 2019.
- Geographic Map: Renewable energy consumption by country in 2019.
- Line Chart: Renewable energy consumption in Canada from 1990 to 2019.
- Scatter Plot: Relationship between renewable energy consumption and time in Germany.
  
### Contributing
Contributions are welcome:

1. Fork the repository.
2. Create a branch: `git checkout -b feature/YourFeature`
3. Commit your changes: `git commit -m "Add some feature"`
4. Push the branch: `git push origin feature/YourFeature`
5. Open a pull request.

## Security

How this project is secured, its known limits, and how to report a vulnerability privately: [SECURITY.md](SECURITY.md).
