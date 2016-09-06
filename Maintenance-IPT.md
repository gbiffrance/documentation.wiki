### Update an IPT instance

#### Step 0
Make a backup of the data folder following this two command line:  
1. `$ sudo zip -r ipt_data_XXX.zip DIRNAME_IPT/ipt/ipt_data_XXX`  
2. `$ sudo cp ipt_data_XXX.zip /home/sauvegarde/IPT/`  

> IMPORTANT: Keep this link

#### Step 1
Download the new version of the IPT  on [GBIF.org](http://www.gbif.org/ipt/releases) and rename this archive ipt_XXX.war (XXX : the country name for which made the update or the name of the IPT).

#### Step 2 (solution 1)
Send this archive to the remote server: `$ scp ipt_XXX server_name@login`  
Delete the old IPT war file on the Tomcat's webapps directory: `$ sudo rm /var/lib/tomcat7/webapps/ipt_XXX.war`  
Check regulary if the linked directory (`ipt_XXX`) disappear (it can take around 1 minute to remove it) by running `ls` command  
Stop Tomcat (see [[Tomcat|Tomcat]] chapter)  
Copy the new war file on the webapps folder: `$ cp /home/sauvegarde/IPT/ipt_XXX.war /var/lib/tomcat7/webapps/ipt_XXX.war`  
Restart Tomcat (see [[Tomcat|Tomcat]] chapter)  

#### Step 2 (solution 2)
Go to the Tomcat's manager page (see see [[Tomcat|Tomcat]] chapter)  
Remove the IPT instance using button `remove` on the same line  
Retrieve the new archive from the `Browse` button in the `Deploy > War file to deploy` part and confirm.  

#### Step 3
Go to the web page of your IPT
Fill the form of the first page using the link keeped on Step 0 (bottom of the page)
Click `ok`

#### Step 4
Check the IPT version, on the IPT website, in order to see if the update has been done correctly.