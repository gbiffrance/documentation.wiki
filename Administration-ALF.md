## Institution
In this part, we will describe different functionalities link to Institution :
* Show all institutions stored in ALF
* View an institution
* Create an institution

>**Note**  
See the chapter [[Metadata|Metadata-ALF]] to modify institution's metadata.

### How to show all institutions
#### Step 1
Go to the [ALF Administration page](http://portail.gbif.fr/collectory/manage/list) using login and password provided by GBIF France.

>**Notes**   
In the `FOURNISSEURS DE DONNEE` section, you will be able to manage institution.   
In the `RAPPORTS` section, you will be able to view the list of all institution with a possibility to show or edit institution.

#### Step 2
1) Click on `Voir toutes les insitutions`. 
2) Click on `Afficher les rapports` than `Lister toutes les institutions` in the last section of the page. 

#### Step 3
1) You can select any institution to see by clicking on its `name` (contact management).
2) You will access to the institution page by clicking on `Afficher` or you can edit it by clicking on `Editer` (report).  

### How to view institution's metadata

### How to create a new institution
#### Step 1
Go to the [ALF Administration page](http://portail.gbif.fr/collectory/manage/list) using login and password provided by GBIF France.

#### Step 2
Click on `Voir toutes les institutions` then `Ajouter une nouvel institution`.

#### Step 3  
No metadata has been filled. You need to read the chapter [[Metadata|Metadata-ALF]] for entering metadata.

## Collection
In this part, we will describe different functionalities link to Collection :
* Show all collection stored in ALF
* View a collection
* Create a collection
* Link a collection to an institution

>**Note**  
See the chapter [[Metadata|Metadata-ALF]] to modify collection's metadata.

### How to show all collections
#### Step 1
Go to the [ALF Administration page](http://portail.gbif.fr/collectory/manage/list) using login and password provided by GBIF France.

>**Notes**   
In the `COLLECTION` section, you will be able to manage collections.   
In the `RAPPORTS` section, you will be able to view some reports linked to collections (list, list of data publisher code , list of taxonomic indication, etc.)

#### Step 2
1) Click on `Voir toutes les collections`. 
2) Click on `Afficher les rapports` than `Liste de toutes les collections` in the `COLLECTIONS` section. 

#### Step 3
1) You can select any collection to see by clicking on its `name` (contact management).
2) You will access to the collection page by clicking on `Afficher` or you can edit it by clicking on `Editer` (report). 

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

## Contact
In this part, we will describe the different functionalities link to contacts :
* Show all contacts stored in ALF
* View a contact
* Create a contact
* Link an existing contact to an institution / collection / data resource
* Upload all contact from a country via GBIF.org API [code]

### How to view contacts 

#### Step 1
Go to the [ALF Administration page](http://portail.gbif.fr/collectory/manage/list) using login and password provided by GBIF France.

>**Notes**   
In the `METADONNEES` section, you will be able to manage contacts.   
In the `RAPPORTS` section, you will be able to view some reports linked to contacts (list, duplicate contacts, contacts linked to collections, etc.)

#### Step 2
1) Click on `Afficher tous les contacts`. 
2) Click on `Afficher les rapports` than `Lister tous les contacts` in the last section of the page. 

#### Step 3
1) You can select any contact to see by clicking on its specific `ID` (contact management).
2) You will access to the contact page by clicking on its name (report).  

### How to create a contact
To create a contact, you will be able to do directly on the contact management part or using the contact section in the institution/collection/data resource pages. Both way will bring you in the same creation form.

#### Step 1 (using contact management section)
Click on `Gérer les contacts` link than `Ajouter un Contact`.

#### Step 1 (through institution/collection/data resource pages)
On the contact section, click on the `Editer` button.   
In the following page, you will have two choices : add an existing contact and create a new contact. You will click on `Ajouter un contact` to add a new contact to your system.  

#### Step 2
You need to fill information about this new contact as: 
- Titre (Dr, Prof, Ms, Mr, etc.)
- Prénom et nom
- Téléphone et/ou portable
- Email
- Fax
- Commentaire  

You will also be able to make this new contact public by checking `Rendre public`.

### How to link an existing contact to an institution, collection or data resource

#### Step 1 
On the contact section, click on the `Editer` button.   
In the following page, you will have two choices : add an existing contact and create a new contact. 

#### Step 2
Choose the contact you want to add to this ressource than click on `Ajouter un contact existant`.
The new contact will be display on the `Liste des contacts de cette collection` section.
