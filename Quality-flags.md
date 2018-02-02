CASE archive, quality flags:

* "qcode" column:
  * 0 = good
  * 1 = reported from MET Norway quality assurance system
  * 2 = reported from MET Norway quality assurance system
  * 9 = reported from ECA (“suspect”)
* "dqc" column:
  * temperature, see [TITAN flags](https://github.com/metno/TITAN/wiki/Data-Quality-Control-codes)
  * precipitation, see [POSEIDON flags](https://github.com/metno/POSEIDON/wiki/Data-Quality-Control-codes)
    * NOTE for release 20180112

CASE metadata, quality flags:
* VARduplicate
  * 0 = ok
  * 1 = duplicate, do not use the station data
  * NA = no information.
* VARblacklist
  * 0 = ok
  * 1 = after visual inspection, the station has been blacklisted
  * NA = no information
