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

and again:

```
staid
2622 20741 19111 19287
metno staid
14600 14580 14310 16720
source id
209288 210904 210036 210120
```

and again

```
> t$staid[ix1]
 [1]   29   30   86   95   98  106  332  339 1088 1104 1415 1416 2636 4987 5048
[16] 5298 5342 5387 5420 5428 5523 5539 5540 5687 5999 6112 6170 6204 6327> t$name[ix1]
 [1] "JYVASKYLA LENTOASEMA"                  
 [2] "SODANKYLA. LAPIN ILMATIET. TUTK.KESKUS"
 [3] "MURMANSK"                              
 [4] "PSKOV"                                 
 [5] "SORTAVALA"                             
 [6] "HAMMER ODDE FYR"                       
 [7] "LEBA"                                  
 [8] "HAPARANDA"                             
 [9] "UKHTA KALEVALA"                        
[10] "REBOLY"                                
[11] "SAVE"                                  
[12] "SATENAS"                               
[13] "BORSAE"                                
[14] "OVREVOLL"                              
[15] "KRISTIANSUND - KARIHOLA"               
[16] "FAGERHULT"                             
[17] "MASESKAR_A"                            
[18] "AXSTAL_MO"                             
[19] "MARIEDAMM"                             
[20] "UTO"                                   
[21] "EDEBACK"                               
[22] "UNDERSTEN"                             
[23] "VASBY"                                 
[24] "HOLMOGADD A"                           
[25] "ORREFORS_D"                            
[26] "MOLLSJONAS_D"                          
[27] "ASABORG"                               
[28] "TYSTBERGA_D"                           
[29] "SUTTERTJARN"      

```

