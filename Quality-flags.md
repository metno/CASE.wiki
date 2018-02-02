CASE archive, quality flags:

* "qcode" column:
  * 0 = good
  * 1 = reported from MET Norway quality assurance system
  * 2 = reported from MET Norway quality assurance system
  * 9 = reported from ECA (“suspect”)
* "dqc" column:
  * temperature, see [TITAN flags](https://github.com/metno/TITAN/wiki/Data-Quality-Control-codes)
  * precipitation, see [POSEIDON flags](https://github.com/metno/POSEIDON/wiki/Data-Quality-Control-codes)
    * NOTE for release 20180112. By mistake: flag 5 in CASE is equivalent to flag 6 in [POSEIDON flags](https://github.com/metno/POSEIDON/wiki/Data-Quality-Control-codes); flag 6 in CASE is equivalent to flag 7 in [POSEIDON flags](https://github.com/metno/POSEIDON/wiki/Data-Quality-Control-codes); flag 7 in CASE is equivalent to flag 8 in [POSEIDON flags](https://github.com/metno/POSEIDON/wiki/Data-Quality-Control-codes); flag 8 in CASE is equivalent to flag 9 in [POSEIDON flags](https://github.com/metno/POSEIDON/wiki/Data-Quality-Control-codes); flag 9 in CASE is equivalent to flag 10 in [POSEIDON flags](https://github.com/metno/POSEIDON/wiki/Data-Quality-Control-codes).