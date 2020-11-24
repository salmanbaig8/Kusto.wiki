Perf
| summarize count() by  counterName

//can break down by multiple columns
//rename o/p column for count
Perf
| summarize perfCount=count()
    by objectName, CounterName

// with summarize u can use other aggregate functions
perf
| where counterName == “% Free space”
| summarize NumberOfEntries = count ()
, AverageFreeSpace = avg(CounterValue)
by counterName

>> Bin allows to summarize into logical groups, like days
perf
| summarize numberOfEntries = count()
  By bin(TimeGenerated, 1d)   

//can bin at multiple levels
| summarize numberOfEntries = count()
  By bin(TimeGenerated, 1d)
                , counterName

//you can bin by values other than dates
//here we see number of entries for each level by %free space
perf
| where counterName == “% Free space”
| summarize NumberOfRowsAtThisPercentLevel = count ()
       By bin(CounterValue,10)
