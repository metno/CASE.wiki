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
```
 find . -iname "case*.txt" -exec /home/senorge2/projects/CASE/case_check_rename_file_few_observations.r {} --from_year 1970 --nlines 3650 \;
 find . -iname "case_??_lt1000*" -type f -exec rename 's/lt1000/lt3650/g' {} \;
```
to rename files with less than 3650 lines (10 years) such that they are not used to build the archive by date.




OLD-OLD-OLD-OLD-OLD-OLD-OLD-OLD-OLD
Use the command:

```
find . -type f -exec awk -v x=1000 'NR==x{exit 1}' {} \; -exec rename 's/souid/lt1000\_souid/g' {} \;
```
to rename files with less than 1000 lines such that they are not used to build the archive by date.
