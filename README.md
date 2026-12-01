🌍 🏞 🏖 Climate Diagram Generator 🏜 🏔 🌞 🌈

The Climate Diagram Generator is a fairly simple, open-source web tool designed to produce modern, highly readable climate charts (Climographs) with scientific accuracy.

This project was initiated to address common limitations found in existing climate data visualization tools, specifically concerning poor vertical axis scaling, data crowding, and outdated user interface design.

Key Features and Technical Specifications

✔ Data Visualization Coherence
Generates high-quality charts using a modern UI aesthetic, prioritizing readability and scientific accuracy. Includes the ability to adjust chart height for optimal display and export.

✔ Gaussen Index Compliance
Critical Feature: The vertical axes for temperature and precipitation are scaled to respect Gaussen's Aridity Index (P=2T), ensuring direct visual representation of drought periods.

✔ Standardized Axis Scaling
Precipitation axis consistently starts at zero (0 mm), even when negative temperatures are present, maintaining design (unlike climate-data.org where bars start at the bottom, regardless of negative temperatures, making the charts completely unusable).

✔ Global Data Access
Provides access to climate data for virtually every city above 1000 inhabitants worldwide, covering most countries.

✔ Climate Data Preparation
Monthly average temperature and rainfall values come from WorldClim's global raster maps, with approximately 1 km cell size and a separate map for each month. A Python raster-processing tool was used to sample the cells containing the geographic coordinates of important towns and cities listed by GeoNames. The sampled values were rounded and cleaned before being organized into the continent CSV files. The resulting data was manually reviewed for outliers and locations with missing data; because there are many locations available, places with no data or clearly erroneous values were removed.

✔ Köppen Classification
Integrates an internal, accurate Köppen-Geiger classification algorithm to provide the climate code for the visualized location. Check algorithm in text file.

✔ Tech Stack
Built on a robust foundation of vanilla JavaScript, utilizing popular libraries: Chart.js for rendering professional-grade charts and PapaParse.js for efficient, client-side handling and parsing of raw CSV climate data.

✔ Output & Usability
Each chart includes a fixed-height table of monthly average temperatures and precipitation, aligned with the months. The table is included when exporting a chart as a PNG.

✔ Languages
Choose English, Spanish, French, Italian, German, Simplified Chinese, Korean, Japanese, Portuguese, or Russian in the header. Interface text, country names, chart labels, exported charts, and Köppen descriptions follow the selected language. City names and manual inputs remain unchanged. Manual monthly values must be comma-separated, using a decimal point when needed.

✔ Units
Choose Metric or US in the header to display temperatures in °C or °F and precipitation in mm or inches. For manual data, enter values in the selected units; US inputs are converted to metric before chart calculations so the Gaussen index remains unchanged.

Application JavaScript is in `scripts/`; source CSV, JSON, and text data are in `data/`, with translated Köppen descriptions in `data/locales/`. Interface translations and month names are maintained in `scripts/locales.js`, in the language order defined by `localeCodes`. English Köppen descriptions are in `data/koppen-climate-data.json`; translated descriptions are in `data/locales/koppen-<language>.json`, keyed by the same climate codes. Background images are in `images/`. Serve the project over HTTP so the browser can load these files.


🗺️ Current Roadmap

Future development focuses on improving user experience and visual appeal.

Station Expansion: Integrate climate stations from underrepresented regions, including strange status territories and island I had to remove from the CSV files for simplicity due to lacking country codes, and additional Arctic and Antarctic locations.

Better mobile experience.

Additional languages.
