#### Step 1

Save the content of your database either with the interface or with command lines (see [[General Information|General information]]). 

####Step 2
Create an empty  database and write down informations needed to access it ( database name, login and user’s password with administrative rights on this database).
	
####Step 3
Send files and directory representing the site on its future server location. In order to do that, use a console. You will find the procedure below
- enter sudo mode (1)
- sending files to the distant server (2)
- connect to the server (3)
- copy file (4)
- unzip an archive (5), (6) or (7) depending of the archive format 

> \(1)  $ sudo su    
\(2) $ rsync -apvz [file] [login_name]@[IP_server_adress]:/home/[user_name_dir]    
\(3) $ ssh [IP_server_adress] -l [login_name]    
\(4) $ cp [file] [new_path_for_the_file]/   
\(5) $ unzip [archive_name].zip -d [new_location_for_files_extract_from_archive]    
\(6) $ tar xvf [archive_name].tar    
\(7) $ tar zxvf [archive_name].tar.gz  

#### Step 4
Go to the URL  of your NPT website ([site_URL]/[directory_name]) and start the installation.
	
#### Step 5 
Give more permissions (8) to the default folder, copy the file settings.php (9) and set permission on settings.php (10).

> (8) $ sudo chmod -R xxx [directory_name]/sites/default  
(9) $ cp default.settings.php settings.php  
(10) $ sudo chmod 666 settings.php  
		
####Step 6
Fill in the fields with the information provided by step 2

####Step 7
After finishing all the installation steps, remove the extra right you gave early on site/default and site/default/settings.php (11).

> (11) $ sudo chmod 644 XXX

####Remark
You can find this documentation on a downloadable format in French and in [English](https://docs.google.com/document/d/1nP9gB28p-lD31hrRkMIwbF0q6eXArjfAHOOUi-sCq0A/edit?usp=sharing).
