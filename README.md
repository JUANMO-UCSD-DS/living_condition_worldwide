# Living Conditions Worldwide

[Explore the interactive dashboard](https://juanmo-ucsd-ds.github.io/living_condition_worldwide/#internet)

An interactive D3.js dashboard that explores how living conditions and development changed across countries from 1960 to 2020. The project brings together five World Bank indicators covering digital access, infrastructure, research investment, and demographic change.

Developed as a team project for **DSC 209R at the University of California San Diego**.

## Research question

**How have living conditions and development changed across countries from 1960 to 2020?**

The dashboard approaches this question through five indicators. Internet use and electricity access show how access to technology and infrastructure differs across income groups and countries. Research and development spending tracks investment in R&D as a share of economic output. Fertility and population aging show how demographic patterns have changed.

The research question spans six decades. Each chart uses the years available for its indicator.

## Visualization guide

| View | Coverage | Chart | Interaction |
| --- | --- | --- | --- |
| Internet use | Around 2000 and 2019 | Grouped bar chart by country income group, with a global comparison | Hover over a bar to see the exact percentage and observation year. |
| Electricity access | 2000 and 2019 | Side-by-side world maps with a shared color scale | Hover over a country for its access rate. Zoom or pan either map to inspect the same area in both years. |
| R&D expenditure | 1996–2018 | Line chart of average R&D expenditure as a percentage of GDP | Hover over a point to see the year, average expenditure, and number of reporting countries or economies. |
| Fertility | 1960–2019 | Global fertility line chart with a reference line at 2.1 births per woman | Drag across a year range to zoom in. Double-click to restore the full timeline. |
| Population aging | 1960, 1980, 2000, and 2019 | Box plots with individual country points for the population aged 65 and older | Hover over a point for details. Drag to select a group of points and highlight the corresponding countries across all four years. |

### Internet use by country income level

The grouped bars place the earlier and later observations next to each other for each income group. A common 0–100% scale supports comparisons across groups, and a separate World category provides a global reference.

Internet use increased in all four income groups over the displayed periods. The later observation was about **14% in the low-income group in 2017** and **89% in the high-income group in 2019**. Hover over the bars to see the observation year alongside each value.

### Electricity access by country

Two maps compare the percentage of each country's population with access to electricity in 2000 and 2019. The maps use the same color scale, so a given color represents the same access level in both years. Gray indicates a missing observation.

Synchronized zooming and panning keep the maps aligned. This makes it easier to inspect smaller countries or compare a region across the two years. Tooltips show the country, year, and access rate.

### Research and development expenditure

The line chart shows the annual average of R&D expenditure as a percentage of GDP across reporting countries and economies. Each reporting economy receives equal weight. The tooltip includes the number of observations behind each yearly average so readers can see how coverage changes over time.

### Global fertility

The fertility chart follows the World Bank's global series for births per woman. A dashed line at approximately 2.1 births per woman provides a reference for replacement-level fertility. Drag across a period to inspect part of the timeline. The vertical scale stays fixed during zooming, so changes in the visible time range remain visually comparable.

### Population aging across countries

Box plots show how the distribution of the population share aged 65 and older changed across four benchmark years. Each box shows the middle 50% of observations, with a line marking the median. Individual points make country-level differences visible within each distribution.

Brushing over a group of points highlights those countries across all four years. For example, select countries with a high share of older adults in 2019 to see where their available observations appear in earlier years.

## Data preparation and interpretation

The project uses [World Bank Data by Indicators](https://github.com/light-and-salt/World-Bank-Data-by-Indicators). Data preparation selects the relevant indicators and years, removes missing or invalid observations, and writes chart-ready CSV files.

- **Geographic scope.** Country-level comparisons exclude regional and income-group aggregates. The internet chart deliberately uses income-group aggregates and a World benchmark. The fertility chart uses the published World series.
- **Internet observation years.** The chart selects the closest available value within three years of each target year. The later low-income observation is from 2017, and the chart labels that year.
- **Electricity coverage.** Countries without a reported value are shown in gray.
- **R&D coverage and weighting.** The chart averages available observations with equal weight per reporting country or economy. Changes in the line can reflect changes in spending as well as changes in which economies reported data.
- **Interpretation.** The charts describe geographic and historical patterns. They provide context for questions about development, infrastructure, and demographic change.

## Technical implementation

The dashboard is a static site built with **HTML, CSS, JavaScript, and D3.js v7**. D3 handles the charts and maps, including tooltips, linked highlighting, brushing, and synchronized map navigation. The browser loads the prepared data files directly. **GitHub Pages** hosts the site.

| Path | Purpose |
| --- | --- |
| `index.html` | Main dashboard page and project write-up |
| `graphs/` | D3 code for the visualizations |
| `css/` | Page and visualization styles |
| `data/` | Prepared datasets used by the charts |
| `scripts/` | Data preparation code |

## Run locally

Clone the repository and start a local HTTP server from the project directory.

```bash
git clone https://github.com/JUANMO-UCSD-DS/living_condition_worldwide.git
cd living_condition_worldwide
python3 -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000) in your browser. The local server lets the page load the chart data over HTTP.

## Team and contributions

**Juan Mo, Nick Puckdee, Snigdha Tiwari, and Anuradha Jaganathan**

- **Juan Mo** contributed the electricity-access maps, the R&D expenditure chart, and the population-aging chart, including data preparation for those views.
- **Nick Puckdee** prepared the checkpoint video, tested the visualizations, checked project requirements, and worked on the final write-up and submission.
- **Snigdha Tiwari** set up the initial project structure and charts, added interactions for the internet and aging views, and synchronized map zooming.
- **Anuradha Jaganathan** implemented brush zoom for the fertility chart and added the chart navigation controls.
