
Procedure
=========
1. Download ECA
1. Download MET metadata
1. CASE metadata: merge ECA and MET metadata
1. Download MET data
1. Create CASE archive organized by stations (same as ECA)
1. _TODO: quality control on CASE archive by stations_
1. Create CASE archive organized by date
1. Automatic (and Spatial) quality control on CASE archive by date
1. Update CASE archive organized by stations AND update source metadata files with percentage of available data and percentage of probably erroneous observations
1. replace non-quality controlled files with the quality controlled ones (both archives: by date and by station id)
1. compress (.tar.gz) non-quality controlled files and auxiliary files 
1. _TODO: Merge CASE previous version with CASE archive (dqc flag/blacklists/…)_