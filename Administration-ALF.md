## Institution
In this part, we will describe the different functionalities link to Institution :
* Show all institutions stored in ALF
* View an institution
* Create an institution

>**Note**  
See the chapter `[[Metadata|Metadata-ALF]]` to modify institution's metadata.

### How to show all the institutions registred in ALF

### How to view institution's metadata

### How to create a new institution

## Data Resource
In this part, we will describe the different functionalities link to dataResource :
* Show all dataResources stored in ALF
* View a dataResource
* Create a dataResource
* Upload a dataResource with a dataset connected through GBIF
* Upload all datasets from a specific country
* Link a dataResource to Collection(s) or/and Institution

>**Note**  
See the chapter `[[Metadata|Metadata-ALF]]` to modify dataResource's metadata.

### How to upload a new dataResource with a dataset connected through GBIF
#### Step 0
When a new dataset in connect to [GBIF.org](http://www.gbif.org), the GBIF France's data engineer send a e-mail to `dev@gbif.fr` in order to let us know about this new integration (with the new dataset's webpage). 
You need to request for these informations:
- Institution whose owns the data resource
- Type of data resource (collection or observation)

#### Step 1
Go to the dataset webpage on [GBIF.org](http://www.gbif.org/datasets).   
Click on `View occurrence` than `Download`.   
Choose to download the DwC Archive (not the CSV file). It can take between few minutes to several hours to receive the download email. 

>**Note**: you will need to log in in order to download the DwC Archive. 

#### Step 2
When you receive the email, download the DwC-A and open the occurrence.txt file. 

>**Note** (open the occurrence.txt):  
1. Open Excel and an blank workbook  
2. Choose `Data` Tab than click on `From text`  
3. Choose your occurrence.txt  
4. Choose `Delimited` on your `Text import Wizard` then click `Next`  
5. Choose `Tab` as Delimeters, and `General` as Format

Look for the Institution code and Collection code. We recommande you to use the `Filter` commande in order to find all the Collection code and Institution code (possibly more than one).  

>**Important**: you need to keep the institution and collection code in order to create the mapping between Institution, Collection and DataResource.  

#### Step 3
Go to the [Administration page](http://portail.gbif.fr/collectory/manage/list) of ALF using login and password provided by GBIF France.

#### Step 4
Go to [Télécharger le fichier GBIF](http://metadonnee.gbif.fr/dataResource/gbifUpload) in order to download the DwC-A. 

#### Step 5
In the mail that GBIF send you after requesting a dataset download, copy the link (in red on the screenshot below).   

![GBIF Email]( https://github.com/gbiffrance/documentation/blob/master/screenshot/gbif_email.PNG )

Paste the link into the `Fichier d'archive du Darwin core GBIF` form than click on `Download file and create/update resource`

#### Step 6
If the file has been successfully download by the system, you will see the message below  

> A resource has been created from this archive with the name:  
[NAME OF THE RESOURCE].  
Click here to view this resource.

#### Step 7
Click on the `Click here to view this resource` link in order to see the data resource created.  
Not all of the metadata has been filled. For example, Contact and Location need to be fill after downloading the DwC-A.

> **Note**: we invite you to see the chapter `[[Metadata|Metadata-ALF]]` for more details.

#### Step 8
If the data resource is a collection, you need to create it (see `How to create a collection` section)
If the Institution that owned the data resource does not exist, you need to create it (see `How to create an institution` section)

>**Important**: in the case of a new institution, you will also need to add it in the partnership tab on the GBIF France website. 

#### Step 9
Index the new dataResource (see [[Biocache|Biocache-ALF]] section)

### How to index a dataResource
#### Step 1
Connect to the server (vm-6) as root (`$ sudo su`).

#### Step 2
Connect to the biocache interface by typing in command line: `$ biocache`.

#### Step 3 (if the dataResource is not too big) :
Run the following command : `ingest -dr <resource-id>`

>**Note**:  
The `resource-id` can be found in the URL of the newly created document

![Resource ID]( https://github.com/gbiffrance/documentation/blob/master/screenshot/url-new-dataresource.PNG )

#### Step 3 (if the dataResource is too big > 5M occurrences)

### How to link a dataResource to Collection(s) and/or Institution(s)

