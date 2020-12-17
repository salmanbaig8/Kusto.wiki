//based on the regular expression placed inside parenthesis
// the second param determines what is returned. A 0 returns 
// the whole expression
Perf
| where ObjectName == “LogicalDisk”
   and InstanceName matches regex “[A-Z]:”
| project Computer
                , CounterName
                , extract (“[A-Z]:”, 0 , Instancename)

//if it is 1 , it just returns just part in parenthesis
extract (“[A-Z]:”, 1, Instancename)

//parse
Event
| where RenderDescription startswith “Event Code:”
|parse RenderDescription with “Event code: ” myEventCode
                                                                “Event message:” myEventMessage
                                                                “Event time:” myEventTime
                                                                “Event time (UTC):” myEventTimeUTC
“Event ID: “ myEventID
“Event Sequence: “myEventSequence
“Event Occurrence:” “ *
| project myEventCode, myEventMessage, myEventTime, myEventTimeUTC, myEventID, myEventSequence
