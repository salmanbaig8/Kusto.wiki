// start of day month week year
Event
| where TimeGenerated >= ago(7d)
| extend DayGenerated = startofday(TimeGenerated)
| project source
                ,TImeGenerated
                , DayGenerated

Event
| where TimeGenerated >= ago(7d)
| extend DayGenerated = startofday(TimeGenerated)
| project source
                , DayGenerated
|summarize EventCount=count()
                by DayGenerated, source

//startofmonth, startofyear, startofweek
Event
| where TimeGenerated >= ago(7d)
| extend MonthGenerated = startofmonth (TimeGenerated)
| project source
                , MonthGenerated
|summarize EventCount=count()
                by MonthGenerated, source
| sort by MonthGenerated desc
                , source asc

//endofday, endofweek, endofyear
Event
| where TimeGenerated >= ago(7d)
| extend MonthGenerated = endofmonth (TimeGenerated)
| project source
                , MonthGenerated
|summarize EventCount=count()
                by MonthGenerated, source
| sort by MonthGenerated desc
                , source asc

