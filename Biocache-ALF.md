
#### How to connect to biocache
Connect to the server (vm-6) as root (`$ sudo su`).  
Connect to the biocache interface by typing in command line: `$ biocache`.

#### How to index a dataResource

If the dataResource is not too big : `ingest -dr <resource-id>`  
if the dataResource is too big (> 5M occurrences)

>**Note**:  
The `resource-id` can be found in the URL of the newly created document

![Resource ID]( https://github.com/gbiffrance/documentation/blob/master/screenshot/url-new-dataresource.PNG )
