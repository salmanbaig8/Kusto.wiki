Perf
| where counterName == “% Free space”
|where countervalue between (70.0 .. 100.0)

// between dates
Perf
| where counterName == “% Free space”
|where TimeGenerated between (datetime(2018-04-01)  ..  datetime(2018-04-03))


Perf
| where counterName == “% Free space”
|where TimeGenerated between (startofday(datetime(2018-04-01))  ..  endofday(datetime(2018-04-03)))

Perf
| where counterName == “% Free space”
|where countervalue  !between (0.0 .. 69.99)
