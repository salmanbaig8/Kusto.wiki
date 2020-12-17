Perf
| top 20 by TimeGenerated desc

Perf
| where countername == “Free Megabytes”
                And TImeGenerated >= ago(1h)
| project computer
                ,TImegenerated
                , countername
                , Freemegabytes = counterValue
| distinct computer
,TImegenerated
                , countername
| top 25 by Freemegabytes asc

//List all sources that had an error event
Event
| where EventLevelName == “Error”
| distinct Source
