Download MET Norway data and save them on a temporary archive in a format similar to ECA.
* sh: auto_case_retrieve_metno_data.sh
* R-program: case_retrieve_metno_data.R

MET Norway & ECA associated variables: TAMRR = TG; RR = RR; TAX = TN; TAN = TN
CASE time stamp indicates the end of the aggregation period (same as MET Norway, sometimes different from ECA)
Output is: /data/case/case_yyyymmdd/tmpXX/XXNO0xxxxx.txt
XX=CASE variable
xxxxx=MET Norway station id
Files are organized as (STAID=SOUID=MET Norway station ID):
STAID,SOUID,DATE,XX,Q_XX
