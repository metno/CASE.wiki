R-program: .../projects/case/case_archive_by_staid.R
Output directory: /data/case/case_20171001/XX_souid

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
