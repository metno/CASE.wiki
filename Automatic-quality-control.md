Program: [auto_dqc_var.sh](https://github.com/metno/CASE/blob/master/auto_dqc_var.sh)

RR suspect stations (20200212 program case_titan_ts_1.r):

```
aux=210904;./case_titan_ts_1.r /lustre/storeB/project/metkl/senorge2/case/case_20200212/RR_souid/case_RR_souid_$aux.txt --var RR --ver 20200212 --from 1970 --to 2020

find /lustre/storeB/project/metkl/senorge2/case/case_20200212/RR_souid/ -iname "case_RR_souid_*.txt" -exec ./case_titan_ts_1.r {} --var RR --ver 20200212 --from 1971 --to 2020 \;
```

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

and again:

```
> ix1<-which(t$staid %in% c(5562,5568,6495,5671,6642,5706,6709,5769,341,1114,1122,1145,1146,1409,78,85,93,6038,6040,5269,5282,6112,5409,6236,5451,5473,3520,6432,5598,3531,5668,6680,5773,6826,6875,5849,7420,7448,7521,7538,7541,7563,7570,7572,7581,7586,725,7638,7640,7685))
> t$name[ix1]
 [1] "KANDALAKSA"                  "ST. PETERSBURG"             
 [3] "PETROZAWODSK"                "MALUNG"                     
 [5] "KAJAANI LENTOASEMA-1"        "DANILOVO"                   
 [7] "PUDOZH"                      "GDOV"                       
 [9] "NIKOLAYEVSKOYE"              "KARESUANDO"                 
[11] "BORLANGE FLYGPLATS"          "SKAGSUDDE A"                
[13] "MOSSEN"                      "OSTERGARNSHOLM_A"           
[15] "LANDSORT_A"                  "AKERS_STYCKEBRUK"           
[17] "LYCKAS"                      "FLATEN"                     
[19] "EGGEGRUND"                   "AGO"                        
[21] "FROSON_D"                    "STORLIEN-STORVALLEN"        
[23] "STORA_STENSJON"              "GIELAS_A"                   
[25] "ABELVATTNET"                 "SATIS"                      
[27] "SMALANDSSTENAR"              "VARNAMO"                    
[29] "MOLLSJONAS_D"                "OREBRO_FLYGPLATS"           
[31] "MILSBO_D"                    "RIMSBO"                     
[33] "RAMSELE"                     "DAL"                        
[35] "VALLINGBERGET"               "LOVLUND"                    
[37] "TJAMOTIS"                    "MUSTASAARI BJORKOBY"        
[39] "ALAVUS SALONKYLA"            "LIPERI AHONKYLA LEPPILAMPI" 
[41] "LIPERI KAATAMO"              "OUTOKUMPU TAIPALE MUSTAPURO"
[43] "LIEKSA HATTUVAARA"           "ILOMANTSI MEKRIJARVI"       
[45] "TANKAR/OJA"                  "ULKOKALLA/KALAJOKI"         
[47] "KALVIA MAUNUMAKI"            "KAJAANI KPKI"               
[49] "SONKAJARVI SUKEVA"           "OULU PATENIEMI"
```
 
and again

```
> t$name[ix1]
 [1] "SLATTEROY FYR"               "TRONDHEIM - VOLL"           
 [3] "LEKNES LUFTHAVN"             "ASKIM II"                   
 [5] "KOLARI VENEJARVI"            "SALLA TUNTSA"               
 [7] "ENONTEKIO KILPISJARVI"       "OVERHALLA-SKOGMO"           
 [9] "KVAM-AKSNESET"               "GVARV - NES BIOFORSK"       
[11] "LIARVATN"                    "RENA - ORNHAUGEN"           
[13] "KLEVAVATNET"                 "TOENSBERG - KILEN"          
[15] "TRYSIL VEGSTASJON"           "NOETTEROEY - BORGHEIM"      
[17] "YTTEROEYANE FYR"             "SAEDALEN"                   
[19] "BERGEN - SANDSLI"            "DOMBAS - KIRKENAER"         
[21] "HAUKELISETER BROEYTESTASJON" "ROLVSOEY - ELVENESVEIEN"    
[23] "SALTDAL"                     "DUEKNIPEN"                  
[25] "OSLO - HAUSMANNSGT"          "AKRA UNGDOMSSKOLE"          
[27] "SANDEFJORD - MOSSEROED"      "BYGDIN"                     
[29] "STRANDHEIM"                  "SAUSVATNET - FLATMO"        
[31] "BRANDAL"                     "PORSGRUNN - KLEVSTRAND"     
[33] "SKJERVOEY - KOBBEPOLLEN"     "BERLEVAG II"                
[35] "TINGVOLL - HAFSTAD"          "ONSOEY - EVJA"
[37] "KVAENANGSBOTN KRAFTSTASJON" 

> t$metnostaid[ix1]
 [1] 48330 68863 85560  3810    NA    NA    NA 72710 50110 32061 45530  7420
[13] 53480 27270   180 27460 57770 50503    NA 16540 33960  3120 81680 39210
[25] 18320 47230 27564 13900 16720 76370 59560 30258 91700 98070 64560 17030
[37] 92190

> t$staid[ix1]
 [1]  2685  2720  5065  5099  7790  7866  7870 18006 18007 18027 18047 18064
[13] 18116 18150 18211 18256 18263 18278 18495 18850 18883 18927 19045 19183
[25] 19201 19210 19222 19260 19287 19391 19435 19442 19478 19479 19501 19528
[37] 19584

```              

and again

```

>  t$name[ix1]
 [1] "BAERUM - HAMANGSKOGEN"     "BREVIK"                   
 [3] "KANSTADBOTN IV"            "LAUPSTAD"                 
 [5] "SAMNANGER II"              "ULLSFJORD II"             
 [7] "OEVRE RENDAL"              "ONSOEY - OEYENKILEN"      
 [9] "STORDAL - OVEROEYE"        "SLETTELVA"                
[11] "KARMOEY - HARALDSVIK"      "KRISTIANSAND - FIDJEASEN" 
[13] "GEIRANGER"                 "SKUDENES INDUSTRI"        
[15] "KRISTIANSAND - BRAVANN"    "TRONDHEIM - NIDARVOLL"    
[17] "BERLEVAG"                  "STAVANGER - TASTA"        
[19] "KRISTIANSAND BRANNSTASJON" "MAR - SYNKEN"             
[21] "NAERBOE - SOEYLAND"        "HAMMERFEST BRANNSTASJON"  
[23] "SANDEFJORD - SENTRUM"      "SANDNES - ROVIK"          
[25] "KRISTIANSUND - KARIHOLA"   "KRUT\xc5 FJELLSTUE II"    
[27] "KVITFOSSEN I V\xc5GAN"     "RAFTSUND - ULV\xd8Y"      
[29] "REINE"                     "\xd8VREVOLL"              
[31] "HAMAR II"                  "MOEN I KVIKNE"            
[33] "YA - HELGESTJ\xd8NNA"      "SKOGER - JONSRUD"         
[35] "LYNG\xd8R FYR"             "BERGEN - SANDSLI"         
[37] "SULA FYR"                  "KARLAUNET"                
[39] "GAMANJUNNI"                "FRUHOLMEN FYR"            
>  t$metnostaid[ix1]
 [1] 19455 30248 85060 85410 50351 91110  7800 17005 60710 90550 47264 39010
[13] 60300 47192 39201 68180 98110 44620 39165 31210 44150 94240 27590 44730
[25] 64300 78710 85440 85290 85660 19510 12290 66860 66890 26999 35860 50480
[37] 65950 71740 91530 94500
> t$staid[ix1]
 [1] 19612 19614 19644 19647 19676 19717 19736 19747 19768 19781 19808 19838
[13] 19864 19869 19873 19889 19892 19896 19908 19922 19975 19983 20061 20488
[25] 20514 20575 20611 20617 20624 20657 20690 20718 20719 20777 20834 20857
[37] 20945 20988 21041 21052
```
