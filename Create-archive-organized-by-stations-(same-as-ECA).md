R-program: [case_archive_by_staid.R](https://github.com/metno/CASE/blob/master/case_archive_by_staid.R)

Output directory: 
```
.../case/case_yyyymmdd/XX_souid
```

Files are organized as:
staid,metnostaid,souid,date,value,qcode

Meanings:
* staid=case station identifier
* metnostaid= MET Norway station identifier (if any)
* souid=case source identifier (unique key)
* date=date (yyyymmdd) mark the end of aggregation period
* value=daily value
* qcode=quality control code (0=good; 1,2=MET Norway “suspect but not that much”; 9= “suspect”)

Each XX_souid directory has a “sources.txt” file, which is organized as:
staid,metnostaid,souid

NEW-NEW-NEW-NEW-NEW-NEW-NEW-NEW-NEW-NEW
Pre-processing of data, i) select time series with more than 1095 (3 years) of daily observations; ii) remove "isolated" years with less than 50% of data 

* TN
   ```
   export ver="20210119"
   export dir_case=/lustre/storeB/project/metkl/senorge2/case/case_$ver
   cd $dir_case/TN_souid
   find . -iname "case_TN_souid*.txt" -exec /home/senorge2/projects/CASE/case_check_rename_file_few_observations.r {} --min_val _60 --max_val 40 --from_year 1957 --to_year 2021 --perc_one_year 50 --nlines 1095 --rewrite --dir_rewrite $dir_case/TN_souid_adjusted \;
   cp $dir_case/TN_souid/sources.txt $dir_case/TN_souid_adjusted
   mv $dir_case/TN_souid $dir_case/aux/TN_souid_before_adjustment
   mv $dir_case/TN_souid_adjusted $dir_case/TN_souid
   ```
* TX
   ```
   export ver="20210119"
   export dir_case=/lustre/storeB/project/metkl/senorge2/case/case_$ver
   cd $dir_case/TX_souid
   find . -iname "case_TX_souid*.txt" -exec /home/senorge2/projects/CASE/case_check_rename_file_few_observations.r {} --min_val _60 --max_val 45 --from_year 1957 --to_year 2021 --perc_one_year 50 --nlines 1095 --rewrite --dir_rewrite $dir_case/TX_souid_adjusted \;
   cp $dir_case/TX_souid/sources.txt $dir_case/TX_souid_adjusted
   mv $dir_case/TX_souid $dir_case/aux/TX_souid_before_adjustment
   mv $dir_case/TX_souid_adjusted $dir_case/TX_souid
   ```
* TG
   ```
   export ver="20210119"
   export dir_case=/lustre/storeB/project/metkl/senorge2/case/case_$ver
   cd $dir_case/TG_souid
   find . -iname "case_TG_souid*.txt" -exec /home/senorge2/projects/CASE/case_check_rename_file_few_observations.r {} --min_val _60 --max_val 45 --from_year 1957 --to_year 2021 --perc_one_year 50 --nlines 1095 --rewrite --dir_rewrite $dir_case/TG_souid_adjusted \;
   cp $dir_case/TG_souid/sources.txt $dir_case/TG_souid_adjusted
   mv $dir_case/TG_souid $dir_case/aux/TG_souid_before_adjustment
   mv $dir_case/TG_souid_adjusted $dir_case/TG_souid
   ```
* RR
   ```
   export ver="20210119"
   export dir_case=/lustre/storeB/project/metkl/senorge2/case/case_$ver
   cd $dir_case/RR_souid
   find . -iname "case_RR_souid*.txt" -exec /home/senorge2/projects/CASE/case_check_rename_file_few_observations.r {} --min_val 0 --max_val 400 --from_year 1957 --to_year 2021 --perc_one_year 50 --nlines 1095 --rewrite --dir_rewrite $dir_case/RR_souid_adjusted \;
   cp $dir_case/RR_souid/sources.txt $dir_case/RR_souid_adjusted
   mv $dir_case/RR_souid $dir_case/aux/RR_souid_before_adjustment
   mv $dir_case/RR_souid_adjusted $dir_case/RR_souid
   ```


