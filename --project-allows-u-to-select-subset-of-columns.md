Perf
| project objectname
                , Countername
                , InstanceName
, CounterValue
,TimeGenerated

//project allows u to select subset of columns can combine with extend
Perf
| project objectname
                , Countername
                , InstanceName
, CounterValue
,TimeGenerated
| extend FreeGB = countervalue/1000

// you don’t want in final o/p (Countevalue) omit
Perf
|where countername== “FreeMegabytes”
| extend FreeGB = countervalue/1000
,FreeKB = countervalue *1000
| project objectname
                , Countername
                , InstanceName
,TimeGenerated
, FreeGB
, FreeKB

or
Perf
| project objectname
                , Countername
                , InstanceName
, FreeGB = countervalue/1000
,TimeGenerated

//project-away , project all except columns listed
Perf
|where  TImeGenerated > ago(1h)
| project-away TenantID
, sourceSystem
, counterpath

//if we want to rename a column
Perf
|where  TImeGenerated > ago(1h)
| project-rename myRenamedComputer  = computer
