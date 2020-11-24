Perf
| where TImeGenerated >= ago(1h)
  and  (CounterName == “Bytes Received/sec”
            or 
            counterName == “% processor Time”
           )
And counterValue > 0 
