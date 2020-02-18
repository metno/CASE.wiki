Program: [auto_dqc_var.sh](https://github.com/metno/CASE/blob/master/auto_dqc_var.sh)

RR suspect stations :

```
MET Norway's identifier
81775 81680(very bad!) 81750
MET Norway's name
"LOENSDAL STASJON" "SALTDAL" "GRADDIS FJELLSTUE"
```
and again:
```
> t$metnostaid[t$staid %in% c(2745,5867,5868,6918,7871,19418)]
[1] 89950    NA    NA    NA    NA 42890
> t$name[t$staid %in% c(2745,5867,5868,6918,7871,19418)]
[1] "DIVIDALEN"                    "ABISKO_AUT"                  
[3] "ABISKO"                       "KEINOVUOPIO_D"               
[5] "ENONTEKIO KELOTTIJARVI IITTO" "SKREADALEN II"               
> t$
t$X            t$name         t$lat_dec      t$etrs_laea_y  
t$staid        t$cn           t$lon_dec      t$utm33_x      
t$metnostaid   t$z            t$etrs_laea_x  t$utm33_y      
> t$cn[t$staid %in% c(2745,5867,5868,6918,7871,19418)]
[1] "NO" "SE" "SE" "SE" "FI" "NO"
```
