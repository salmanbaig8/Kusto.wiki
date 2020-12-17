// Takes json stored in a string and lets you address its individual values

Ex:
Column ExtendedProperties
“{
“”source””: “” IP Address: 175.0.0.0””,
“”Existing users””: “”1””,
“”Reporting system””: “”Azure””
}”

After converting it dynamically, use the key in [] to get the value
Can do column renaming
SecurityAlert
| extend ExtProps=todynamic(ExtendedProperties)
| project Alertname
                , Existing users =  ExtProps[“Existing users”]
, source = Extprops.source
                ,Extprops[“Reporting system”]  
