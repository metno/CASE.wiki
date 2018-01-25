Variables
=========
* RR (precip 06-06 UTC)
* TG (daily T 06-06 UTC)
* TN (daily Tmin 18-18 UTC), ECA&D element TN2
* TX (daily Tmax 18-18 UTC), ECA&D element TN2

Archive
=======
Archive: /lustre/storeB/project/metkl/senorge2/case/case_20180125

Implementation choices
======================
* Inside Norway, use MET climate database (MET=Norwegian MET institute)
* Outside Norway, use ECA (ECA=ECA&D, ecad.eu). Most data are from NO=Norway, SE=Sweden, FI
* Create two CASE archives: organized by stations; organized by date
* CASE time stamps mark the end of the aggregation period (NOrsk way)
* CASE includes MET and ECA quality flags.

Procedure
=========
1. Download ECA
1. Download MET metadata
1. CASE metadata: merge ECA and MET metadata
1. Download MET data
1. Create CASE archive organized by stations (same as ECA)
1. Create CASE archive organized by date
1. Merge CASE previous version with CASE archive (dqc flag/blacklists/…)

Download ECA
============
Download data files TG,RR,TN,TX from source:

```
http://www.ecad.eu/dailydata/predefinedseries.php
```

The reference date for ECA can be seen from elements.txt files (1st line):
"EUROPEAN CLIMATE ASSESSMENT & DATASET (ECA&D), File created on: 12-01-2018"

Then:
* Create directories .../data/ECA/ECA_yyyymmdd/TG TN TX RR
* unzip files and get: sources.txt, elements.txt, XX_SOUIDxxxxxx.txt
* download station.txt from: http://www.ecad.eu/download/stations.txt and put it in data/ECA/ECA_yyyymmdd
Note: there is a difference between source and station. IDsource is the unique key.
