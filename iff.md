//  syso 1st stament or second statement like ternary operator
Perf
| where countername == “% Free space”
| extend Freestate = iif( countervalue < 50
                                                , “you might want to look at this”
                                                , “you re ok”
                                                )
| project computer
                , countername
                , countervalue
                , freestate

// belongs to the current month or not
Perf
| where countername == “% Free space”
| where TImeGenerated between ( ago (60d)  .. now() )
|extend currentMonth = iif( datepart(“month”, TImeGenerated) == datepart(“month”, now())
                                                , “current Month”
                                                , “Past Months”
)              
| project computer
                , countername
                , countervalue
                , freestate
