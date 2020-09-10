Download MET Norway data and save them on a temporary archive in a format similar to ECA.
* sh: [auto_case_retrieve_metno_data.sh](https://github.com/metno/CASE/blob/master/auto_case_retrieve_metno_data.sh)
* R-program: [case_retrieve_metno_data.R](https://github.com/metno/CASE/blob/master/case_retrieve_metno_data.R)

Output is: 

```
.../case/case_yyyymmdd/tmpXX/XXNO0xxxxx.txt
```

XX=CASE variable
xxxxx=MET Norway station id

Files are organized as (STAID=SOUID=MET Norway station ID):

```
STAID,SOUID,DATE,XX,Q_XX
```
Move tmpXX dirs under aux/