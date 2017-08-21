## Institution
In this part, we will describe different functionalities link to Institution :
* Show all institutions stored in ALF
* View an institution
* Create an institution

>**Note**  
See the chapter [[Metadata|Metadata-ALF]] to modify institution's metadata.

### How to show all the institutions registred in ALF

### How to view institution's metadata

### How to create a new institution

## Collection
In this part, we will describe different functionalities link to Collection :
* Show all collection stored in ALF
* View a collection
* Create a collection
* Link a collection to an institution

>**Note**  
See the chapter [[Metadata|Metadata-ALF]] to modify collection's metadata.

### How to show all the collection registred in ALF

### How to view collection's metadata

### How to create a new collection

#### Step 1
Go to the [ALF Administration page](http://portail.gbif.fr/collectory/manage/list) using login and password provided by GBIF France.

#### Step 2
Click on `Ajouter une collection`.

#### Step 3  
No metadata has been filled. You need to read the chapter [[Metadata|Metadata-ALF]] for entering metadata.

## Data Resource
In this part, we will describe the different functionalities link to dataResource :
* Show all dataResources stored in ALF
* View a dataResource
* Create a dataResource
* Upload a dataResource with a dataset connected through GBIF
* Upload all datasets from a specific country

>**Note**  
See the chapter [[Metadata|Metadata-ALF]] to modify dataResource's metadata.

### How to upload a new dataResource with a dataset connected through GBIF
#### Step 0
When a new dataset in connect to [GBIF.org](http://www.gbif.org), the GBIF France's data engineer send a e-mail to `dev@gbif.fr` in order to let us know about this new integration (with the new dataset's webpage). 
You need to request for these informations:
- Institution whose owns the data resource
- Type of data resource (collection or observation)

#### Step 1
Go to the dataset webpage on [GBIF.org](http://www.gbif.org/datasets).   
Click on `Download` than on `GBIF annotated archive`.   
Choose to download the DwC Archive (not the CSV file). It can take between few minutes to several hours to receive the  email. 

>**Note**: you will need to log in in order to download the DwC Archive. 

#### Step 2
When you receive the email, download the DwC-A and open the occurrence.txt file. 

>**Note** (open the occurrence.txt):  
1. Open Excel and an blank workbook  
2. Choose `Data Tab` than click on `From text`  
3. Choose your occurrence.txt  
4. Choose `Delimited` on your `Text import Wizard` and `File origin` as UTF-8 then click `Next`  
5. Choose `Tab` as Delimeters, and `Text` as Format for each columns.

Look for Institution code and Collection code. We recommande you to use the `Filter` commande in order to find all the Collection code and Institution code (possibly more than one).  

>**Important**: you need to keep the institution and collection code in order to create the mapping between Institution, Collection and DataResource.  

#### Step 3
Go to the [ALF Administration page](http://portail.gbif.fr/collectory/manage/list) using login and password provided by GBIF France.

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

> **Note**: we invite you to see the chapter [[Metadata|Metadata-ALF]] for more details.

#### Step 8
If the data resource is a collection, you need to create it (see `How to create a collection` section)
If the Institution that owned the data resource does not exist, you need to create it (see `How to create an institution` section)

>**Important**: in the case of a new institution, you will also need to add it in the partnership tab on the GBIF France website. 

#### Step 9
You need to link the dataResource to the institution and/or the collection.   


**Step 9.1** : creation of provider code  
If you dataResource is link to a collection and an institution, make sure that you create all to provider code (`Administration > Gérer les provider code > Ajouter un Provider Code`) using collectionCode and institutionCode finding in `Step 2`.  


**Step 9.2** : creation of provider map
Go to `Administration > Gérer les provider map > Ajouter un Provider Map` than fill the form with:  
* Institution name
* Collection name
* Institution code (one or more)
* Collection code (one or more)

>**Note**
More information on `How to create a provider code` and `How to create a provider map` sections.

#### Step 10
Connect to server hosting the biocache tool. 
Run `sudo biocache ingest -dr <dr-id>` directly on the command line

>**Note** For more information about the indexation of a new dataResource, see [[Biocache|Biocache-ALF]] chapter.

#### Step 11
Verification step: 
1) Check dataresource page.
2) Check  collection and/or institution page if needed.
3) Check data are well uploaded and link between collection, institution and data resource.

#### Step 12
Go to the dataset document file on the GBIF France drive and add the information about this new dataresource. 