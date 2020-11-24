Perf
| where TImeGenerated >= ago(1h)
  and  (CounterName == “Bytes Received/sec”
            or 
            counterName == “% processor Time”
           )
And counterValue > 0 


Perf
| take 10  pulls 10 rows

Perf
| limit 10

Perf
| count
