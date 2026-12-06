# Wind turbine power-curve monitoring

This project uses ten-minute SCADA measurements from ENGIE’s La Haute Borne wind farm to compare the power output of turbine R80711 in 2014 and 2015. The notebook builds a reference curve from median electrical power within 2014 wind-speed bins, then applies that fixed curve to the 2015 measurements to screen for periods of lower-than-expected output.

[View the notebook and saved figures](./wind_turbine_power_curve_monitoring.ipynb)

## Run locally

1. Use Python 3.11 or newer with Jupyter, NumPy, pandas 2.2 or newer, and Matplotlib 3.8 or newer.
2. Download `examples/data/la_haute_borne.zip` from the [OpenOA repository](https://github.com/NatLabRockies/OpenOA#example-notebooks-and-data).
3. Extract `la-haute-borne-data-2014-2015.csv` into a `data/` folder beside the notebook.
4. Open the notebook in Jupyter and run the cells in order.
