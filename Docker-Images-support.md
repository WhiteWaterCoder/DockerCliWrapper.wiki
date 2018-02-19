### Images

Return a list of all images currently installed and do not truncate the data:

`await new DockerImages().DoNotTruncate(true).ShowAll(true).SearchAsync();`

Full list of supported methods:

`ShowDigests(bool ShowDigests);` //Set a flag to denote if digests data should be returned.  
`FormatResults(List<GoFormattingPlaceHolders> placeHolders);` //Pretty-print images using a Go template.  
`ForRepository(string repository);` //Restricts the list to all images that match the argument.  
`ForRepositoryAndTag(string repository, string tag);` //Restricts the list to images that match the argument and TAG.  
_Base support:_  
`ShowAll(bool showAll);` //Set a flag to denote if all results should be shown.  
`SetFilter(string filter, string value);` //Set a filter to be applied on the resultset.  
`DoNotTruncate(bool doNotTruncate);` //Set a flag denoting if the results should be truncated or not.  
`BeQuiet(bool beQuiet);` //Set a flag to denote if only IDs should be populated in the response.

### Image

#### Remove Image

Remove the image called `hello-world`. Returns true if successful, otherwise false along with the error message:

`await new DockerImage("hello-world").Remove(out string s)`

If a container based on that image already exists you will not be able to remove it unless you force remove it:

`await new DockerImage("hello-world").ForceRemove(out string s)`

#### Image History

Checking the history of an image with the default settings:

`await new DockerImage("hello-world").History().SearchAsync()`

Full list of supported methods:


_Base support:_  
`DoNotTruncate(bool doNotTruncate);` //Set a flag denoting if the results should be truncated or not.  
`BeQuiet(bool beQuiet);` //Set a flag to denote if only IDs should be populated in the response.