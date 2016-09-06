### How to upload a new Dataset into ALF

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
When you receive the email, download the DwC-A and open the txt file. 
Look for the Institution code and Collection code. 

>**Important**: you need to keep the institution and collection code in order to create the mapping between Institution, Collection and DataResource.  

#### Step 3
Go to the [Administration page](http://portail.gbif.fr/collectory/manage/list) of ALF using login and password provided by GBIF France.