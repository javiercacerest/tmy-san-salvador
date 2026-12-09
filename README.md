# Typical Meteorological Year for San Salvador from public data

A reproducible workflow to build a Typical Meteorological Year (TMY) for San Salvador, El Salvador, using only open data, with every quality decision made explicit.

At CEL, El Salvador's state-owned power utility, I built TMY datasets for solar resource assessment by cleaning, validating and combining on-site pyranometer measurements with satellite irradiance data. This project builds a TMY from scratch with open sources.

## What the notebook does

1. **Downloads** hourly irradiance and weather data for the same point from two independent sources: NASA POWER (2005–2023) and PVGIS-NSRDB (2005–2015, via the PVGIS 5.2 API).
2. **Quality-controls** the hourly data: missing values, BSRN physical limits, night-time irradiance and timestamp convention. Flagged values are removed, never "corrected".
3. **Compares the sources** at daily resolution (bias, RMSE, correlation, seasonal cycle) to quantify how much they disagree.
4. **Builds a TMY** with a simplified Sandia method: Finkelstein–Schafer statistics on daily GHI, DNI, temperature and wind, with TMY3 weights.
5. **Validates the result** against the long-term record and against the PVGIS TMY.

Output: `tmy_san_salvador_nasa_power.csv`, an hourly TMY (local time, UTC−6) ready for PV simulation tools.

## Run it

Open `tmy_san_salvador.ipynb` in Google Colab or Jupyter and run all cells. Internet access is needed to download the data. Requirements are in `requirements.txt`.

## Limitations

- No ground measurements are used, so the long-term series is not site-adapted. The inter-source difference is reported as part of the resource uncertainty.
- Simplified Sandia method: no dew point, no persistence check, no smoothing between months.

## Data and tools

- [NASA POWER](https://power.larc.nasa.gov/), NASA Langley Research Center
- [PVGIS](https://re.jrc.ec.europa.eu/pvg_tools/en/), European Commission Joint Research Centre
- [pvlib-python](https://pvlib-python.readthedocs.io/)

Author: Javier Cáceres
