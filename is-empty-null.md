/ string  -> isempty
Numeric  -> isnull

Perf
| where isempty(Instancename)
| count

Perf
| where TimeGenerated >=  ago(1h)
| extend InstName = iif( isempty(Instancename)
                                                , “No instance name”
                                                , Instancename
                                                )
| project Computer
                , TImeGenerated
                ,InstanceName
