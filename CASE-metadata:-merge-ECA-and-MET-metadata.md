R-program: [case_metadata.R](https://github.com/metno/CASE)

CASE metadata is based on ECA NO,SE,FI data on mainland (lon>2.5 deg; lat<72 deg). Consider data outside those three countries up to 300 km of distance (see configuration file, _maxdisthfromNOSEFI_).

MET Norwegian data replaces ECA NO. If MET NO and ECA NO stations are closer than 100m (radial distance, _match_tol_x_ in configuration file) and 1m (altitude difference, _match_tol_z_ in configuration file), then they are identified as the same CASE station. Otherwise, a new station is included in CASE.
All the ECA NO stations without a MET corresponding station are not considered in CASE.

Output is (see also [Metadata files](https://github.com/metno/CASE/wiki/metadata-files)): 

```
.../case/case_yyyymmdd/case_stations_yyyymmdd.txt
```

NOTE:
strange things
MET Norway's stations ids

```
[1] 229200
[1] 60830
[1] 88690
```

are used for more than one station

```
> t$ST_NAME[ix]
 [1] "HOKMARKSBERGET" "HOKMARKSBERGET" "HOKMARKSBERGET" "HOKMARKSBERGET"
 [5] "HOKMARKSBERGET" "HOKMARKSBERGET" "HOKMARKSBERGET" "HOKMARKSBERGET"
 [9] "HOKMARKSBERGET" "HOKMARKSBERGET"
> ix<-which(t$STNR==60830)
> t$ST_NAME[ix]
[1] "SKODJE" "SKODJE"
> ix<-which(t$STNR==88690)
> t$ST_NAME[ix]
[1] "HEKKINGEN FYR" "HEKKINGEN FYR"
```
