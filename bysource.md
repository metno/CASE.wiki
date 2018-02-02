Format of files "case_VAR_souid_IDSOUID.txt"

```
staid,metnostaid,souid,date,value,qcode,dqc
```


* "staid"=case station identifier (same as ECA staid. Those ECA-Norwegian stations that do not match any Norwegian stations are excluded. Norwegian stations not included in ECA get a new id)
* "metnostaid"=station identifier in MET Norway database (needed if we want to get dqc info back to MET Norway staff)
* "souid"=source identifier. **This is the unique identifier of a sensor**
* "date"=date time
* "value"= observed value
* "qcode"=quality control flag as it has been retrieved by the original data source (i.e., MET KDVH or ECA)
* "dqc"=quality control flag assigned by the automatic data quality control. See also [quality flags](https://github.com/metno/CASE/wiki/Quality-flags)

Note, that the percentage of available observations and percentage of observations flagged by the data quality control (period of reference 1970.01.01 - 2018.01.01) are available in the file sources.txt, see also [metadata](https://github.com/metno/CASE/wiki/metadata-files).