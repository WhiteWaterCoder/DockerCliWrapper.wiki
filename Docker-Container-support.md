### Containers

Return a list of all containers and do not truncate the data:

`await new DockerImages().DoNotTruncate(true).ShowAll(true).Execute();`

Full list of supported methods:

`ShowSizes(bool showSizes);` //Include container size in result set.  
`ShowLatestContainers(bool numberOfLatestContainersToShow);` //Set the number of latest containers to show. If set this will override the ShowLatestContainer and ShowAll flags.  
`ShowLatestContainer(bool showLatestContainer);` //Set a flag to denote if only the latest container information should be returned.  
_Base support:_  
`ShowAll(bool showAll);` //Set a flag to denote if all results should be shown.  
`SetFilter(string filter, string value);` //Set a filter to be applied on the resultset.  
`DoNotTruncate(bool doNotTruncate);` //Set a flag denoting if the results should be truncated or not.  
`BeQuiet(bool beQuiet);` //Set a flag to denote if only IDs should be populated in the response.