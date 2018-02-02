Files
=====

* station metadata:
  ```
  /lustre/storeB/project/metkl/senorge2/case/case_20180112/case_stations_yyyymmdd.txt
  ```
* sources metadata (one file for each variable):
  ```
  /lustre/storeB/project/metkl/senorge2/case/case_20180112/VAR_souid_dqc/sources.txt
  ```

Station metadata
=================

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

sources metadata
================

Columns in output file:
```
staid,metnostaid,souid,percobs,percerr
```

* "staid"=case station identifier (same as ECA staid. Those ECA-Norwegian stations that do not match any Norwegian stations are excluded. Norwegian stations not included in ECA get a new id)
* "metnostaid"=station identifier in MET Norway database (needed if we want to get dqc info back to MET Norway staff)
* "souid"=source identifier. **This is the unique identifier of a sensor**
* "percobs"=percentage of available observations (period of reference 1970.01.01 - 2018.01.01)
* "percerr"=percentage of observations flagged by the data quality control (period of reference 1970.01.01 - 2018.01.01)

