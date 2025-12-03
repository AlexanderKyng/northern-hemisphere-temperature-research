# Northern Hemisphere Temperature Analysis

A Python-based project for analyzing temperature trends across countries in the Northern Hemisphere using historical climate data.

## Project Overview

This project processes and visualizes temperature anomalies from global climate datasets, focusing exclusively on nations located in the Northern Hemisphere. It leverage statistical analysis and visualization libraries to identify patterns, seasonal variations, and long-term warming trends.

## Key Features

- Load and clean temperature anomaly datasets
- Filter data by Northern Hemisphere countries (102 total)
- Calculate annual and decadal temperature trends
- Generate time series visualizations with Seaborn and Matplotlib
- Export results as static images and interactive plots

## Dependencies

The project relies on the following Python packages:

- `pandas` — Data manipulation and analysis
- `numpy` — Numerical computing
- `PyYAML` — Configuration file parsing (for country lists)
- `scipy` — Scientific computing and statistical functions
- `seaborn` — Statistical data visualization
- `matplotlib` — Plotting and chart generation

These dependencies are managed via `uv` and defined in `pyproject.toml`.

## Northern Hemisphere Countries

The analysis includes the following 100+ countries and territories:

```
Åland, Albania, Algeria, Andorra, Armenia, Austria, Azerbaijan, Bahamas,
Bahrain, Belarus, Belgium, Belize, Benin, Bhutan, Bosnia And Herzegovina,
Bulgaria, Cambodia, Canada, China, Croatia, Cuba, Cyprus, Czech Republic,
Denmark, Djibouti, Dominican Republic, Egypt, Eritrea, Estonia, Ethiopia,
Finland, France, Georgia, Germany, Greece, Guatemala, Hungary, India, Iran,
Iraq, Ireland, Israel, Italy, Japan, Jordan, Kazakhstan, North Korea,
South Korea, Kuwait, Kyrgyzstan, Latvia, Lebanon, Liechtenstein, Lithuania,
Luxembourg, Macedonia, Mali, Malta, Mexico, Moldova, Monaco, Mongolia,
Montenegro, Morocco, Nepal, Netherlands, Nicaragua, Niger, Nigeria,
Northern Mariana Islands, Norway, Pakistan, Palestina, Poland, Portugal,
Qatar, Romania, Russia, Saudi Arabia, Senegal, Serbia, Slovakia, Slovenia,
Spain, Sudan, Sweden, Switzerland, Syria, Taiwan, Tajikistan, Turkey,
Turkmenistan, Ukraine, United Arab Emirates, United Kingdom (Europe),
United Kingdom, United States, Uzbekistan, Vietnam
```
> **Note**: The list is sourced from `configs/hemisphere_countries.yaml`.

## Usage

1. Install dependencies:
   ```bash
   uv sync
   ```

2. Run the main analysis notebook:
   ```bash
   jupyter lab main.ipynb
   ```

3. Explore visualizations and statistical outputs in the interactive notebook environment.

## Data Sources

Temperature data is sourced from publicly available climate datasets (e.g., NASA GISTEMP, NOAA GHCN). The country list is curated based on geographic coordinates and UN regional classifications.

## Contributing

Contributions are welcome! Please open an issue or submit a pull request with your improvements.

## License

This project is licensed under the MIT License.