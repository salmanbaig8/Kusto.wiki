//Extend creates a calculated column and adds to the result set
Perf
| where counterName == “Free MegaBytes”
|extend FreeGB= countervalue/1000

//can extend multiple columns at same time
Perf
| where counterName == “Free MegaBytes”
|extend FreeGB= countervalue/1000
               , FreeKB = countervalue  * 1000

//could use to repeat a column
Perf
| where counterName == “Free MegaBytes”
|extend FreeGB= countervalue/1000
                ,FreeMB = countervalue
               , FreeKB = countervalue  * 1000

//can also use with strcat to create new string columns
Perf
| where TimeGenerated >= ago (10m)
| extend ObjectCounter = strcat(Objectname, “ – “ , Countername)
