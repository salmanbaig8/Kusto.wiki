Perf
| take 100
| project countername
                , countervalue
                , TImeGenerated
                , format_datetime(TimeGenerated, “y-M-d”)
                , format_datetime(TimeGenerated, “yy-MM-dd”)
                , format_datetime(TimeGenerated, “MM/dd/yyyy  hh:mm:ss tt “)
                , format_datetime(TimeGenerated, “MM/dd/yyyy  HH:mm:ss “)
                , format_datetime(TimeGenerated, “MM/dd/yyyy  HH:mm:ss.ffff“)

h  1 to 12
H 1 to 23
MM 01 to 12
mm minute
s second
tt am/pm

Perf
| take 100
| project countername
                , countervalue
                , TImeGenerated
                , format_timespan(totimespan(TImeGenerated),  “hh:mm:ss”)


// timespans are typically the result of datetime math
Perf
| where TimeGenerated between (ago(7d) .. ago(2d))
| take 100
| extend TImeGen = now()  - TImeGenerated
| project countername
                , countervalue
                , TImeGenerated
                , format_timespan(TImeGen,  “hh:mm:ss”)
, format_timespan(TImeGen,  “hh:mm:ss.FFFF”)
