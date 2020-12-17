Perf
| take 100
| project countername
                , countervalue
                , TImeGenerated
                , year = datetime_part(“year”, TimeGenerated)
                , quarter = datetime_part(“quarter”, TimeGenerated)
                , month = datetime_part(“month”, TimeGenerated)
                , weekofyear = datetime_part(“weekofyear”, TimeGenerated)
                , day = datetime_part(“day”, TimeGenerated)
                , dayofyear = datetime_part(“dayofyear”, TimeGenerated)
                , hour = datetime_part(“hour”, TimeGenerated)
                , minute = datetime_part(“minute”, TimeGenerated)
                , second = datetime_part(“second”, TimeGenerated)
                , millisecond = datetime_part(“millisecond”, TimeGenerated)
                , microsecond = datetime_part(“microsecond”, TimeGenerated)
                , nanosecond = datetime_part(“nanosecond”, TimeGenerated)

// can be useful if we grp the number of events by part of 
// calendar, regardless of specific data
// well count no of events by hour to see which hour of the day has most events
Event
| where TimeGenerated >= ago(7d)
| extend HourOfDay = datetime_part(“hour”, TImeGenerated)
| project HouroFDay
| summarize EventCount = count()
                By hourOfDay
|sort by HourOFDay asc
