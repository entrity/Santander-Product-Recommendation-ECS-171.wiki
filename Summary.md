```
summary(train)
      fecha_dato         ncodpers       ind_empleado pais_residencia    sexo             age         
 2016-05-28: 931453   Min.   :  15889    :   27734   ES     :13553710    :  27804    23    : 779884  
 2016-04-28: 928274   1st Qu.: 452813   A:    2492          :   27734   H:6195253    22    : 736314  
 2016-03-28: 925076   Median : 931893   B:    3566   FR     :    5161   V:7424252    24    : 734785  
 2016-02-28: 920904   Mean   : 834904   F:    2523   AR     :    4835                21    : 675988  
 2016-01-28: 916269   3rd Qu.:1199286   N:13610977   DE     :    4625                25    : 472016  
 2015-12-28: 912021   Max.   :1553689   S:      17   GB     :    4605                20    : 422867  
 (Other)   :8113312                                  (Other):   46639               (Other):9825455  
      fecha_alta         ind_nuevo       antiguedad           indrel          ult_fec_cli_1t    
 2014-07-28:   57389   Min.   :0.00         12:  243160   Min.   : 1.000             :13622516  
 2014-10-03:   54287   1st Qu.:0.00         21:  214795   1st Qu.: 1.000   2015-12-24:     763  
 2014-08-04:   45746   Median :0.00         10:  206165   Median : 1.000   2015-12-28:     521  
 2013-10-14:   40804   Mean   :0.06          9:  177957   Mean   : 1.178   2015-07-09:     443  
 2013-08-03:   33414   3rd Qu.:0.00         23:  177839   3rd Qu.: 1.000   2015-07-06:     405  
           :   27734   Max.   :1.00         33:  174352   Max.   :99.000   2015-07-01:     401  
 (Other)   :13387935   NA's   :27734   (Other):12453041   NA's   :27734    (Other)   :   22260  
  indrel_1mes      tiprel_1mes indresi      indext       conyuemp     canal_entrada     indfall     
 1.0    :9133383    : 149781    :   27734    :   27734    :13645501   KHE    :4055270    :   27734  
 1      :4357298   A:6187123   N:   65864   N:12974839   N:    1791   KAT    :3268209   N:13584813  
        : 149781   I:7304875   S:13553711   S:  644736   S:      17   KFC    :3098360   S:   34762  
 3.0    :   2780   N:      4                                          KHQ    : 591039               
 3      :   1570   P:   4656                                          KFA    : 409669               
 P      :    874   R:    870                                          KHK    : 241084               
 (Other):   1623                                                      (Other):1983678               
    tipodom         cod_prov          nomprov        ind_actividad_cliente     renta         
 Min.   :1       Min.   : 1.00   MADRID   :4409600   Min.   :0.000         Min.   :    1203  
 1st Qu.:1       1st Qu.:15.00   BARCELONA:1275219   1st Qu.:0.000         1st Qu.:   68711  
 Median :1       Median :28.00   VALENCIA : 682304   Median :0.000         Median :  101850  
 Mean   :1       Mean   :26.57   SEVILLA  : 605164   Mean   :0.458         Mean   :  134254  
 3rd Qu.:1       3rd Qu.:35.00   CORUÑA, A: 429322   3rd Qu.:1.000         3rd Qu.:  155956  
 Max.   :1       Max.   :52.00   MURCIA   : 396759   Max.   :1.000         Max.   :28894396  
 NA's   :27735   NA's   :93591   (Other)  :5848941   NA's   :27734         NA's   :2794375   
               segmento       ind_ahor_fin_ult1   ind_aval_fin_ult1  ind_cco_fin_ult1 ind_cder_fin_ult1  
                   : 189368   Min.   :0.0000000   Min.   :0.00e+00   Min.   :0.0000   Min.   :0.0000000  
 01 - TOP          : 562142   1st Qu.:0.0000000   1st Qu.:0.00e+00   1st Qu.:0.0000   1st Qu.:0.0000000  
 02 - PARTICULARES :7960220   Median :0.0000000   Median :0.00e+00   Median :1.0000   Median :0.0000000  
 03 - UNIVERSITARIO:4935579   Mean   :0.0001023   Mean   :2.32e-05   Mean   :0.6555   Mean   :0.0003939  
                              3rd Qu.:0.0000000   3rd Qu.:0.00e+00   3rd Qu.:1.0000   3rd Qu.:0.0000000  
                              Max.   :1.0000000   Max.   :1.00e+00   Max.   :1.0000   Max.   :1.0000000  
                                                                                                         
 ind_cno_fin_ult1  ind_ctju_fin_ult1  ind_ctma_fin_ult1  ind_ctop_fin_ult1 ind_ctpp_fin_ult1 ind_deco_fin_ult1 
 Min.   :0.00000   Min.   :0.000000   Min.   :0.000000   Min.   :0.000     Min.   :0.00000   Min.   :0.000000  
 1st Qu.:0.00000   1st Qu.:0.000000   1st Qu.:0.000000   1st Qu.:0.000     1st Qu.:0.00000   1st Qu.:0.000000  
 Median :0.00000   Median :0.000000   Median :0.000000   Median :0.000     Median :0.00000   Median :0.000000  
 Mean   :0.08087   Mean   :0.009474   Mean   :0.009727   Mean   :0.129     Mean   :0.04331   Mean   :0.001779  
 3rd Qu.:0.00000   3rd Qu.:0.000000   3rd Qu.:0.000000   3rd Qu.:0.000     3rd Qu.:0.00000   3rd Qu.:0.000000  
 Max.   :1.00000   Max.   :1.000000   Max.   :1.000000   Max.   :1.000     Max.   :1.00000   Max.   :1.000000  
                                                                                                               
 ind_deme_fin_ult1  ind_dela_fin_ult1 ind_ecue_fin_ult1 ind_fond_fin_ult1 ind_hip_fin_ult1   ind_plan_fin_ult1 
 Min.   :0.000000   Min.   :0.00000   Min.   :0.00000   Min.   :0.00000   Min.   :0.000000   Min.   :0.000000  
 1st Qu.:0.000000   1st Qu.:0.00000   1st Qu.:0.00000   1st Qu.:0.00000   1st Qu.:0.000000   1st Qu.:0.000000  
 Median :0.000000   Median :0.00000   Median :0.00000   Median :0.00000   Median :0.000000   Median :0.000000  
 Mean   :0.001661   Mean   :0.04297   Mean   :0.08274   Mean   :0.01849   Mean   :0.005887   Mean   :0.009171  
 3rd Qu.:0.000000   3rd Qu.:0.00000   3rd Qu.:0.00000   3rd Qu.:0.00000   3rd Qu.:0.000000   3rd Qu.:0.000000  
 Max.   :1.000000   Max.   :1.00000   Max.   :1.00000   Max.   :1.00000   Max.   :1.000000   Max.   :1.000000  
                                                                                                               
 ind_pres_fin_ult1  ind_reca_fin_ult1 ind_tjcr_fin_ult1 ind_valo_fin_ult1 ind_viv_fin_ult1   ind_nomina_ult1
 Min.   :0.000000   Min.   :0.00000   Min.   :0.00000   Min.   :0.00000   Min.   :0.000000   Min.   :0.000  
 1st Qu.:0.000000   1st Qu.:0.00000   1st Qu.:0.00000   1st Qu.:0.00000   1st Qu.:0.000000   1st Qu.:0.000  
 Median :0.000000   Median :0.00000   Median :0.00000   Median :0.00000   Median :0.000000   Median :0.000  
 Mean   :0.002627   Mean   :0.05254   Mean   :0.04439   Mean   :0.02561   Mean   :0.003848   Mean   :0.055  
 3rd Qu.:0.000000   3rd Qu.:0.00000   3rd Qu.:0.00000   3rd Qu.:0.00000   3rd Qu.:0.000000   3rd Qu.:0.000  
 Max.   :1.000000   Max.   :1.00000   Max.   :1.00000   Max.   :1.00000   Max.   :1.000000   Max.   :1.000  
                                                                                             NA's   :16063  
 ind_nom_pens_ult1 ind_recibo_ult1 
 Min.   :0.000     Min.   :0.0000  
 1st Qu.:0.000     1st Qu.:0.0000  
 Median :0.000     Median :0.0000  
 Mean   :0.059     Mean   :0.1279  
 3rd Qu.:0.000     3rd Qu.:0.0000  
 Max.   :1.000     Max.   :1.0000  
 NA's   :16063                     
> class(train)
[1] "data.frame"
> sapply(train, class)
           fecha_dato              ncodpers          ind_empleado       pais_residencia                  sexo 
             "factor"             "integer"              "factor"              "factor"              "factor" 
                  age            fecha_alta             ind_nuevo            antiguedad                indrel 
             "factor"              "factor"             "integer"              "factor"             "integer" 
       ult_fec_cli_1t           indrel_1mes           tiprel_1mes               indresi                indext 
             "factor"              "factor"              "factor"              "factor"              "factor" 
             conyuemp         canal_entrada               indfall               tipodom              cod_prov 
             "factor"              "factor"              "factor"             "integer"             "integer" 
              nomprov ind_actividad_cliente                 renta              segmento     ind_ahor_fin_ult1 
             "factor"             "integer"             "numeric"              "factor"             "integer" 
    ind_aval_fin_ult1      ind_cco_fin_ult1     ind_cder_fin_ult1      ind_cno_fin_ult1     ind_ctju_fin_ult1 
            "integer"             "integer"             "integer"             "integer"             "integer" 
    ind_ctma_fin_ult1     ind_ctop_fin_ult1     ind_ctpp_fin_ult1     ind_deco_fin_ult1     ind_deme_fin_ult1 
            "integer"             "integer"             "integer"             "integer"             "integer" 
    ind_dela_fin_ult1     ind_ecue_fin_ult1     ind_fond_fin_ult1      ind_hip_fin_ult1     ind_plan_fin_ult1 
            "integer"             "integer"             "integer"             "integer"             "integer" 
    ind_pres_fin_ult1     ind_reca_fin_ult1     ind_tjcr_fin_ult1     ind_valo_fin_ult1      ind_viv_fin_ult1 
            "integer"             "integer"             "integer"             "integer"             "integer" 
      ind_nomina_ult1     ind_nom_pens_ult1       ind_recibo_ult1 
            "integer"             "integer"             "integer"
```

## After removing 27334 rows

```
      fecha_dato         ncodpers       ind_empleado pais_residencia   
 2016-05-28: 931453   Min.   :  15889    :       0   ES     :13553710  
 2016-04-28: 928274   1st Qu.: 452924   A:    2492   FR     :    5161  
 2016-03-28: 925076   Median : 932180   B:    3566   AR     :    4835  
 2016-02-28: 920904   Mean   : 835079   F:    2523   DE     :    4625  
 2016-01-28: 916269   3rd Qu.:1199354   N:13610977   GB     :    4605  
 2015-12-28: 912021   Max.   :1553689   S:      17   US     :    3651  
 (Other)   :8085578                                  (Other):   42988  
 sexo             age               fecha_alta         ind_nuevo      
  :     70    23    : 779884   2014-07-28:   57389   Min.   :0.00000  
 H:6195253    22    : 736314   2014-10-03:   54287   1st Qu.:0.00000  
 V:7424252    24    : 734785   2014-08-04:   45746   Median :0.00000  
              21    : 675988   2013-10-14:   40804   Mean   :0.05956  
              25    : 472016   2013-08-03:   33414   3rd Qu.:0.00000  
              20    : 422867   2012-08-06:   26223   Max.   :1.00000  
             (Other):9797721   (Other)   :13361712                    
   antiguedad           indrel          ult_fec_cli_1t      indrel_1mes     
      12:  243160   Min.   : 1.000             :13594782   1.0    :9133383  
      21:  214795   1st Qu.: 1.000   2015-12-24:     763   1      :4357298  
      10:  206165   Median : 1.000   2015-12-28:     521          : 122047  
       9:  177957   Mean   : 1.178   2015-07-09:     443   3.0    :   2780  
      23:  177839   3rd Qu.: 1.000   2015-07-06:     405   3      :   1570  
      33:  174352   Max.   :99.000   2015-07-01:     401   P      :    874  
 (Other):12425307                    (Other)   :   22260   (Other):   1623  
 tiprel_1mes indresi      indext       conyuemp     canal_entrada    
  : 122047    :       0    :       0    :13617767   KHE    :4055270  
 A:6187123   N:   65864   N:12974839   N:    1791   KAT    :3268209  
 I:7304875   S:13553711   S:  644736   S:      17   KFC    :3098360  
 N:      4                                          KHQ    : 591039  
 P:   4656                                          KFA    : 409669  
 R:    870                                          KHK    : 241084  
                                                    (Other):1955944  
 indfall         tipodom     cod_prov          nomprov       
  :       0   Min.   :1   Min.   : 1.00   MADRID   :4409600  
 N:13584813   1st Qu.:1   1st Qu.:15.00   BARCELONA:1275219  
 S:   34762   Median :1   Median :28.00   VALENCIA : 682304  
              Mean   :1   Mean   :26.57   SEVILLA  : 605164  
              3rd Qu.:1   3rd Qu.:35.00   CORUÑA, A: 429322  
              Max.   :1   Max.   :52.00   MURCIA   : 396759  
              NA's   :1   NA's   :65857   (Other)  :5821207  
 ind_actividad_cliente     renta                        segmento      
 Min.   :0.0000        Min.   :    1203                     : 161634  
 1st Qu.:0.0000        1st Qu.:   68711   01 - TOP          : 562142  
 Median :0.0000        Median :  101850   02 - PARTICULARES :7960220  
 Mean   :0.4578        Mean   :  134254   03 - UNIVERSITARIO:4935579  
 3rd Qu.:1.0000        3rd Qu.:  155956                               
 Max.   :1.0000        Max.   :28894396                               
                       NA's   :2766641                                
 ind_ahor_fin_ult1   ind_aval_fin_ult1  ind_cco_fin_ult1 ind_cder_fin_ult1  
 Min.   :0.0000000   Min.   :0.00e+00   Min.   :0.0000   Min.   :0.0000000  
 1st Qu.:0.0000000   1st Qu.:0.00e+00   1st Qu.:0.0000   1st Qu.:0.0000000  
 Median :0.0000000   Median :0.00e+00   Median :1.0000   Median :0.0000000  
 Mean   :0.0001025   Mean   :2.32e-05   Mean   :0.6563   Mean   :0.0003944  
 3rd Qu.:0.0000000   3rd Qu.:0.00e+00   3rd Qu.:1.0000   3rd Qu.:0.0000000  
 Max.   :1.0000000   Max.   :1.00e+00   Max.   :1.0000   Max.   :1.0000000  
                                                                            
 ind_cno_fin_ult1  ind_ctju_fin_ult1  ind_ctma_fin_ult1  ind_ctop_fin_ult1
 Min.   :0.00000   Min.   :0.000000   Min.   :0.000000   Min.   :0.0000   
 1st Qu.:0.00000   1st Qu.:0.000000   1st Qu.:0.000000   1st Qu.:0.0000   
 Median :0.00000   Median :0.000000   Median :0.000000   Median :0.0000   
 Mean   :0.08099   Mean   :0.009475   Mean   :0.009711   Mean   :0.1292   
 3rd Qu.:0.00000   3rd Qu.:0.000000   3rd Qu.:0.000000   3rd Qu.:0.0000   
 Max.   :1.00000   Max.   :1.000000   Max.   :1.000000   Max.   :1.0000   
                                                                          
 ind_ctpp_fin_ult1 ind_deco_fin_ult1 ind_deme_fin_ult1  ind_dela_fin_ult1
 Min.   :0.00000   Min.   :0.00000   Min.   :0.000000   Min.   :0.00000  
 1st Qu.:0.00000   1st Qu.:0.00000   1st Qu.:0.000000   1st Qu.:0.00000  
 Median :0.00000   Median :0.00000   Median :0.000000   Median :0.00000  
 Mean   :0.04337   Mean   :0.00175   Mean   :0.001664   Mean   :0.04304  
 3rd Qu.:0.00000   3rd Qu.:0.00000   3rd Qu.:0.000000   3rd Qu.:0.00000  
 Max.   :1.00000   Max.   :1.00000   Max.   :1.000000   Max.   :1.00000  
                                                                         
 ind_ecue_fin_ult1 ind_fond_fin_ult1 ind_hip_fin_ult1   ind_plan_fin_ult1 
 Min.   :0.00000   Min.   :0.00000   Min.   :0.000000   Min.   :0.000000  
 1st Qu.:0.00000   1st Qu.:0.00000   1st Qu.:0.000000   1st Qu.:0.000000  
 Median :0.00000   Median :0.00000   Median :0.000000   Median :0.000000  
 Mean   :0.08282   Mean   :0.01851   Mean   :0.005883   Mean   :0.009185  
 3rd Qu.:0.00000   3rd Qu.:0.00000   3rd Qu.:0.000000   3rd Qu.:0.000000  
 Max.   :1.00000   Max.   :1.00000   Max.   :1.000000   Max.   :1.000000  
                                                                          
 ind_pres_fin_ult1  ind_reca_fin_ult1 ind_tjcr_fin_ult1 ind_valo_fin_ult1
 Min.   :0.000000   Min.   :0.0000    Min.   :0.00000   Min.   :0.00000  
 1st Qu.:0.000000   1st Qu.:0.0000    1st Qu.:0.00000   1st Qu.:0.00000  
 Median :0.000000   Median :0.0000    Median :0.00000   Median :0.00000  
 Mean   :0.002535   Mean   :0.0519    Mean   :0.04446   Mean   :0.02565  
 3rd Qu.:0.000000   3rd Qu.:0.0000    3rd Qu.:0.00000   3rd Qu.:0.00000  
 Max.   :1.000000   Max.   :1.0000    Max.   :1.00000   Max.   :1.00000  
                                                                         
 ind_viv_fin_ult1   ind_nomina_ult1   ind_nom_pens_ult1 ind_recibo_ult1 
 Min.   :0.000000   Min.   :0.00000   Min.   :0.00000   Min.   :0.0000  
 1st Qu.:0.000000   1st Qu.:0.00000   1st Qu.:0.00000   1st Qu.:0.0000  
 Median :0.000000   Median :0.00000   Median :0.00000   Median :0.0000  
 Mean   :0.003854   Mean   :0.05476   Mean   :0.05946   Mean   :0.1281  
 3rd Qu.:0.000000   3rd Qu.:0.00000   3rd Qu.:0.00000   3rd Qu.:0.0000  
 Max.   :1.000000   Max.   :1.00000   Max.   :1.00000   Max.   :1.0000  
                    NA's   :217       NA's   :217                       
```