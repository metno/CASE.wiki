Format of files "case_VAR_date_YYYYMMDD.txt"

```
staid;metnostaid;souid;cn;elev;lat;lon;etrs_laea_x;etrs_laea_y;utm33_x;utm33_y;date;value;qcode;prid;dqc;sct;rep
```

* "staid"=case station identifier (same as ECA staid. Those ECA-Norwegian stations that do not match any Norwegian stations are excluded. Norwegian stations not included in ECA get a new id)
* "metnostaid"=station identifier in MET Norway database (needed if we want to get dqc info back to MET Norway staff)
* "souid"=source identifier. **This is the unique identifier of a sensor**
* "cn"= country abbreviation
* "elev"= elevation (m amsl)
* "lat"=latitude (decimal)
* "lon"=longitude (decimal)
* "etrs_laea_x"=easting coordinate ETRS LAEA (m) (used for NGCD)
* "etrs_laea_y"=northing coordinate ETRS LAEA (m) (used for NGCD)
* "utm33_x"=easting coordinate UTM zone 33 (m) (used for seNorge)
* "utm33_y"=northing coordinate UTM zone 33 (m) (used for seNorge)
* "date"=date time
* "value"= observed value
* "qcode"=quality control flag as it has been retrieved by the original data source (i.e., MET KDVH or ECA)
* "dqc"=quality control flag assigned by the automatic data quality control. See also [quality flags](https://github.com/metno/CASE/wiki/Quality-flags)
* "prid"=not used
* "sct"=spatial consistency test diagnostic. (observation - CrossValidationPrediction)^2 / (VarObs + VarCrossValPred), the highest the value, the more likely the observation is flagged as suspect
* "rep"=spatial consistency test diagnostic. Coefficient of representativeness.