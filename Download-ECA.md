Download data files TG,RR,TN,TX from source:

```
http://www.ecad.eu/dailydata/predefinedseries.php
```

The reference date for ECA can be seen from elements.txt files (1st line):
"EUROPEAN CLIMATE ASSESSMENT & DATASET (ECA&D), File created on: 12-01-2018"

Then:
* Create directories .../ECA/ECA_yyyymmdd/TG TN TX RR
* unzip files and get: sources.txt, elements.txt, XX_SOUIDxxxxxx.txt
* download station.txt from: hhttps://knmi-ecad-assets-prd.s3.amazonaws.com/download/stations.txt and put it in data/ECA/ECA_yyyymmdd
Note: there is a difference between source and station. IDsource is the unique key.
* try: wget https://knmi-ecad-assets-prd.s3.amazonaws.com/download/ECA_nonblend_tg.zip