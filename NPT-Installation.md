#### Warning: This tool is no longer supported by GBIF.


#### Step 1

Save the content of your database either with the interface or with command lines (see section `How to save Database` in the [[Database Management System (DBMS)|DBMS]] chapter). 

####Step 2
Create an empty  database and write down informations needed to access it ( database name, login and user’s password with administrative rights on this database).
	
####Step 3
Send files and directory representing the site on its future server location. In order to do that, use a console. You will find the procedure below
- enter sudo mode: `$ sudo su`
- sending files to the distant server: `$ rsync -apvz [file] [login_name]@[IP_server_adress]:/home/[user_name_dir]`
- connect to the server: `$ ssh [IP_server_adress] -l [login_name]`
- copy file: `$ cp [file] [new_path_for_the_file]/`
- unzip an archive (see section `Unzip an archive` in [[Tips|linux-commands]] chapter`)

#### Step 4
Go to the URL  of your NPT website ([site_URL]/[directory_name]) and start the installation.
	
#### Step 5 
Give more permissions to the default folder: `$ sudo chmod -R 755 [directory_name]/sites/default`.   
Copy the file settings.php: `$ cp default.settings.php settings.php`.   
Set permission on settings.php: `$ sudo chmod 666 settings.php`.
		
####Step 6
Fill in the fields with the information provided by step 2

####Step 7
After finishing all the installation steps, remove the extra right you gave early on `site/default` and `site/default/settings.php`: `$ sudo chmod 644 XXX`.

> **Notes**: you can find this documentation on a downloadable format in French and in [English](https://docs.google.com/document/d/1nP9gB28p-lD31hrRkMIwbF0q6eXArjfAHOOUi-sCq0A/edit?usp=sharing).
