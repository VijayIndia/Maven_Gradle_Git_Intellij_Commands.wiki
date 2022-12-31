|Splunk Commands|Usage|
|--|---|
|Extracting field Value|rex field=_raw "extractBeforeText(?<extractField>[0-9a-zA-Z\- ]+)"|
|Mapping to a Table|table field1 field2|
|Where Condition of Extracted fields|where isnotnull(field1)|
|Sorting in Descending order|sort field1|
|Sorting in Ascending order|sort -field1|
|p95 of Specific field<br>p99 of Specific field<br>Max of Specific field<br>Min of Specific field<br>|stats p95(field1)<br>stats p99(field1)<br>stats max(field1)<br>stats min(field1)|
|Avoid duplicates in Splunk|dedup field1|
|Showing Graph TimeChart with time(x-axis) and count(y-axis) for every 1 min|timechart span=1m count by field|
|Renaming a fieldName|rename count(field) as field1|
|Searching a particular string , but want to filter some results|"searchString" NOT "excludeSearchString1" NOT "excludeSearchString2" |