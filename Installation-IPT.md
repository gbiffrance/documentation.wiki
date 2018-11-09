### Prerequisites

For the necessary drive memory space, it depends on the size and number of IPT you have (of plan to have).

Take as an average estimate 5 M for each IPT + 10 GB for the data folder (eg : at GBIF France, with more than 60 datasets, our data file reach 23 Go).

#### Further information

You can install more than one instances of IPT on a single Tomcat.  
Folder paths given in this guide are purely indicatives. You can choose any folder in your system.  

> **Important**: The server must be accessible 24h/24 from outside! 

### Basic installation

#### Step 1

Create a folder which we will be named DIRNAME_IPT on  the wiki.

    $ mkdir /[path_to_the_future_location_of_your_IPT_directory]/ipt

This folder include  the directory where you will find data indexed through the IPT and its configuration files. The war file, itself,  will be hosted by the Tomcat.

>**Note**: we not recommend to put the IPT data folder into the tomcat folder. 

#### Step 2

Go to DIRNAME_IPT and create another folder.

     DIRNAME_IPT$ mkdir ipt_XXX

This time for the data connected through the IPT that you will installed (named IPT_xxx later in the guide, where XXX is the name you want). It will also contains configuration and log files.

You will need to give full right for this folder.GBIF.org need to be able to harvester the DarwinCore Archive from outside. 

     DIRNAME_IPT$ chmod -R 777 ipt_XXX

Write down the folder path that you just created: DIRNAME_IPT/ipt_XXX. We will re-use it  later in the guide.

#### Step 3
Download the IPT war file on [GBIF.org](http://www.gbif.org/ipt/releases) and rename the archive with ipt_XXX.war

#### Step 4 (solution 1)
Go to the manager page (see [[Tomcat|Tomcat]] chapter) and retrieve the archive from the `Browse` button in the `Deploy > War file to deploy` part and confirm.

#### Step 4 (solution 2)
Send the archive on the remote server

     $ scp ipt_XXX.war server_name@login:/path/to/
 
Stop the Tomcat server (see [[Tomcat|Tomcat]] chapter)  
Copy the new file on the Webapps folder on the Tomcat architecture: 

     $ cp /path/to/ipt_XXX.war /var/lib/tomcat<version>/webapps/ 

Start the Tomcat server (see [[Tomcat|Tomcat]] chapter) 

#### Step 5
Go to the web page  `http://[server_DNS]:[Tomcat_Port]/ipt_xxx` or, in the Tomcat manager page, click on the IPT's name.    
You will see  the first configuration page of the IPT : 
 
    1) check the box (Licence acknowledgement) 
    2) enter `DIRNAME_IPT/ipt_XXX` in the second field.

#### Step 6
2nd configuration page of the IPT : enter information for the administrator account of this IPT. You can configure an IPT instance using either mode 'Test' or mode 'Production'. 

>**Difference between mode 'Test' and 'Production'**:  
The 'test' mode give you the possibility to  take the tool in hand and make all  tests you want. IPT mode 'test' as the same behaviour of  an IPT in mode 'production' but the connection to  GBIF.org. It can ensure the following function : Archival filing, connection to a database, creating a Data Papers, etc. but it will not create  a DOI (Digital Object Identifier), neither the registration with GBIF.

#### Step 7
Create an URL for this specific IPT. At the GBIF France, we unify our URL as you can see on the table below.

| Name              | URL                     |
| ----------------- | ----------------------- |
| GBIF France       | ipt.gbif.fr             |
| GBIF Benin        | ipt-benin.gbif.fr       |
| GBIF Burkina-faso | ipt-burkinafaso.gbif.fr | 
| GBIF Cameroun     | ipt-cameroun.gbif.fr    |
| GBIF Guinée       | ipt-guinee.gbif.fr      |
| GBIF Madagascar   | ipt.madbif.mg           |
| GBIF Togo         | ipt-togo.gbif.fr        |


#### Step 8 (link the new IPT to the new URL)
Create the file `ipt_XXX.gbif.fr.conf` on 

     

Copy the `skeleton.gbif.fr.conf` file into `/etc/apache2/sites-enable/` folder
    
    $ sudo cp /home/ubuntu/skeleton.gbif.fr.conf /etc/apache2/sites-enable/ipt_XXX.gbif.fr.conf

Modify the file with the information below : 

    <serverName> : new URL
    ipt_XXX : name of the IPT war file

#### Step 9 (change the access URL)
Go to Administration space (third tab),   
click on the icon settings (IPT settings) and   
change the value in the Base URL field. 

#### Step 10
Finish installation by restarting Apache on the server (see [[Apache|Apache]] chapter)

### Installation for a new GBIF node (on the GBIF France servers)

#### Step 0
Find a virtual machine where the instance can be hosted  

#### Step 1 
Go to DIRNAME_IPT and create a directory for the new  IPT
  
    /[Path_to_your_IPT_directory]/$ mkdir ipt_XXX` #ipt_XXX with XXX : the country name 

and change permissions of the file. 

    /[Path_to_your_IPT_directory]/$ chmod -R 777 ipt_xxx

#### Follow Step 2 to 10 from Basic Installation

#### Step 10
Create another admin role for the IPT (see "Create an user account").

> **Notes**: the first administrator will be from GBIF France's team and the second one will be someone for the GBIF node's IPT. 

### Create an user account

#### Step 1
Click on the Administration tab and then the user sections logo

#### Step 2
Click on the `create` button

#### Step 3
Enter the requested information and click on the `Save` button

>The roles are :
- admin : they can make changes to all aspects of the instance of the IPT. 
- Manager without registration rights : they are able to create, edit, remove, and manage resources they have created or have been invited to manage within the IPT instance. 
- Manager with registration rights: they have the additional capability to register resources with the GBIF network. 
- users : they can log in to the IPT and view resources, but cannot make any changes.





