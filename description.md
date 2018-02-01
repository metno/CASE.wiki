
* Inside Norway, data source is the MET climate database (MET=Norwegian MET institute)
* Outside Norway, data source is ECA (ECA=ECA&D, ecad.eu). Most data is from NO=Norway, SE=Sweden, FI
* Observations have been measured by sensors of weather stations. Sensors are named _sources_ of the data. Each station may have more than one sensor measuring a meteorological variable, therefore more source identifiers may be associated to a single station identifier.
* Observations are unequivocally identified by the pair of: source identifier, date/time.
* Data is organized either by (i) source identifier or (ii) date/time
* Time stamps mark the end of the aggregation period (the NOrsk way)
* CASE includes whenever possible MET and ECA quality flags.
* Automatic data quality control
  * [TITAN](https://github.com/metno/TITAN) is used for temperature TG, TX and TN
  * [POSEIDON](https://github.com/metno/POSEIDON) is used for precipitation RR

