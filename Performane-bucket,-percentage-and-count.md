Welcome to the Kusto wiki!

let dataSet = requests
| where name contains "/get/api" and resultCode == 200 and timestamp > ago(30d);
let totalCount = toscalar(dataSet | count);
dataSet
| extend requestPeformanceBucket = iff(duration < 250, "<250ms",
                                   iff(duration > 250 and duration < 500 , "250ms-500ms",
                                   iff(duration > 500 and duration < 1000 , "500ms-1sec",
                                   iff(duration > 1000 and duration < 3000 , "1sec-3sec", ">3sec"))))
| summarize count() by requestPeformanceBucket
| extend bucketIndex = iff(requestPeformanceBucket == "<250ms", 1,
                 iff(requestPeformanceBucket == "250ms-500ms", 2,
                 iff(requestPeformanceBucket == "500ms-1sec", 3,
                 iff(requestPeformanceBucket == "1sec-3sec", 4, 5))))
| project ["bucketIndex"] = bucketIndex,
          ["Bucket"]=requestPeformanceBucket, 
          ["Count"]=count_, 
          ["Percentage"]=strcat(round(todouble(count_) / totalCount * 100, 2), "%")
| sort by bucketIndex asc
|project-away bucketIndex