Variables
=========
* **RR** (precip 06-06 UTC), corresponds to ECA&D element RR (RR3, RR5, RR6, RR7, RR8, RR9, RR10) and MET Norway RR
* **TG** (daily T 06-06 UTC), ECA&D element TG (TG3, TG5 , TG6 ,TG7 ,TG8, TG10, TG12 , TG13 , TG14, TG15), MET Norway TAMRR
* **TN** (daily Tmin 18-18 UTC), ECA&D element TN (TN2), MET Norway TAN
* **TX** (daily Tmax 18-18 UTC), ECA&D element TX (TX2), MET Norway TAX 

CASE time stamp indicates the end of the aggregation period (same as MET Norway, sometimes different from ECA)

Archive
=======
Archive: /lustre/storeB/project/metkl/senorge2/case/case_20180112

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
1. _TODO: quality control on CASE archive by stations (get here Alice's quality flags for RR)_
1. _TODO: add to CASE metadata: data availability; duplicate; summary of station quality (for RR: get info from Alice)_
1. Create CASE archive organized by date (_TODO: add columns with: data availability; duplicate; summary of station quality_)
1. _TODO: spatial quality control on CASE archive by date_
1. _TODO: Update CASE archive organized by stations_
1. _TODO: Merge CASE previous version with CASE archive (dqc flag/blacklists/…)_