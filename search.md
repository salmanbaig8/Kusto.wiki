3 type of columns
Clock icon -> datetime column
T -> text based column
# - > numeric column

Perf 
| search “Memory”  not case sensitive

Perf 
| search kind=case_sensitive “memory”

Search in (perf, Event, Alert) “Contoso”

Search CounterName == “AvailMBytes”

Search counterName:”Mbytes”  ; All columns containing Mbytes

Search *Bytes

Search * startswith “Bytes” // begin with bytes then any text after it

Search * endswith  “Bytes” // begin with bytes then any text after it
Search Free*Bytes //Begins with free ends with bytes
Search Free*Bytes and (“C:” or “D:”)
Search InstanceName matches regex “[A-Z]:” any character Atoz followed by :
