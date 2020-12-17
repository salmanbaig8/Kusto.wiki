Perf
| where CounterName == “%FreeSpace”
| extend Freelevel = case( countervalue <10, “critical”
                                                , countervalue <30, “Danger”
                                                , countervalue <50, “Look at it”
                                                , “you are ok”
                                                )
| project computer
                , countername
                , countervalue
                , Freelevel

Perf
| where CounterName == “%FreeSpace”
| extend Freelevel = case( countervalue <10, “critical (less than 10% of disk space)”
                                                , countervalue <30, “Danger(10 to 30 % free disk space)”
                                                , countervalue <50, “Look at it(30 to 50 % free diskspace”
                                                , “you are ok (More than 50 % free disk space”
                                                )
| summarize ComputerCount = count()
                By FreeLevel
