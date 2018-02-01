R-program: [case_metadata.R](https://github.com/metno/CASE)

CASE metadata is based on ECA NO,SE,FI data on mainland (lon>2.5 deg; lat<72 deg). Consider data outside those three countries up to 300 km of distance (see configuration file, _maxdisthfromNOSEFI_).

MET Norwegian data replaces ECA NO. If MET NO and ECA NO stations are closer than 100m (radial distance, _match_tol_x_ in configuration file) and 1m (altitude difference, _match_tol_z_ in configuration file), then they are identified as the same CASE station. Otherwise, a new station is included in CASE.
All the ECA NO stations without a MET corresponding station are not considered in CASE.

Output is: 

```
.../case/case_yyyymmdd/case_stations_yyyymmdd.txt
```

Table summarizing the number of stations:

Columns in output file:

```
"","staid","metnostaid","name","cn","z","lat_dec","lon_dec","etrs_laea_x","etrs_laea_y","utm33_x","utm33_y"
```

Meanings:
* ""= count row number (get it for free when using write.csv in R)
* "staid"=case station identifier (same as ECA staid. Those ECA-Norwegian stations that do not match any Norwegian stations are excluded. Norwegian stations not included in ECA get a new id)
* "metnostaid"=station identifier in MET Norway database (needed if we want to get dqc info back to MET Norway staff)
* "name"=station name
* "Cn"= country abbreviation
* "z"= elevation (m amsl)
* "lat_dec"=latitude (decimal)
* "lon_dec"=longitude (decimal)
* "etrs_laea_x"=easting coordinate ETRS LAEA (m) (used for NGCD)
* "etrs_laea_y"=northing coordinate ETRS LAEA (m) (used for NGCD)
* "utm33_x"=easting coordinate UTM zone 33 (m) (used for seNorge)
* "utm33_y"=northing coordinate UTM zone 33 (m) (used for seNorge)
