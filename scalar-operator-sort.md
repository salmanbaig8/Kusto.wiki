Perf
| where countername == “Free Megabytes”
                And TImeGenerated >= ago(1h)
| project computer
                ,TImegenerated
                , countername
                , Freemegabytes = counterValue
| sort by  computer
,TImegenerated
Perf
| where countername == “Free Megabytes”
                And TImeGenerated >= ago(1h)
| project computer
                ,TImegenerated
                , countername
                , Freemegabytes = counterValue
| sort by  computer asc
,TImegenerated asc

Or order by
