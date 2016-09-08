## Introduction

In this section, we will describe how GBIF France IT Team manage their Tomcat installation.

### Pre-requisites

As the default port of Tomcat is 8080, we will use it during all the procedure. You can change the default port (see Step 4 of the installation procedure).

Tomcat Home Page : `http://[server_DNS]:8080/`  
Tomcat Manager Page : `http://[server_DNS]:8080/manager/html`  
Tomcat Status Information Page : `http://[server_DNS]:8080/manager/status` 

> **Note**: in the entire wiki, we will use the global variable `CATALINA_HOME`. It represent the path to Tomcat repository (`/usr/local/tomcat` for example).   

Current version at GBIF France : tomcat 7.

### Starting commands
There is three ways to start Tomcat. At the GBIF France, we usually use the third one. 
> \(1) $ CATALINA_HOME/bin/startup.sh  
\(2) $ CATALINA_HOME/bin/catalina.sh start  
\(3) $ sudo service tomcat<version> start

There is also three ways to stop Tomcat. At the GBIF France, we usually use the third one. 
> \(1) $ CATALINA_HOME/bin/shutdown.sh  
\(2) $ CATALINA_HOME/bin/catalina.sh stop  
\(3) $ sudo service tomcat<version> stop

There is two ways to restart Tomcat. At the GBIF France, we usually use the second one. 
> \(1) $ CATALINA_HOME/bin/catalina.sh restart   
\(2) $ sudo service tomcat<version> restart

## Installation

### Tomcat 

**Step 1**  
There is two ways to install tomcat:
- Install through apt-get (simplest method but not for every version of Tomcat)
- Download the binary distribution from Apache Tomcat [website](http://tomcat.apache.org/).

_1. Trough Apache Tomcat website_  
Go to http://tomcat.apache.org/ then go to the left pane to choose your version of Tomcat, in the "Download" part ; take the package for your server type from the "Core" part of "Binary Distributions.".   
After downloading the package, go to the "Documentation" section corresponding to the selected version “Documentation” section is just below the "Download" part.  

_2. Through apt-get command (for version 7)_  
Update your apt-get package lists: `$ sudo apt-get update`  
Run the following command to start the installation: `$ sudo apt-get install tomcat7`

**Step 2**  
Send the package you download on your server, then unzip the archive in the `/usr/local/` (you can change the name if you wish).

> **Note**: as a reminder, CATALINA_HOME will be the path to Tomcat directory.   

**Step 3**  
Create `/CATALINA_HOME/conf/setenv.sh` file: `$ sudo vi /CATALINA_HOME/conf/setenv.sh`  
Write the following line into it: `JDK_HOME=/usr/lib/jvm/java-6-openjdk-amd64`  

**Step 4**  
Give the extended permissions to the repertories `conf`, `logs`, `webapps` and `work` that you will find in the CATALINA_HOME folder using the following commands:  
`$ chmod -R u+w /CATALINA_HOME/conf/`   
`$ chmod -R u+w /CATALINA_HOME/logs/`   
`$ chmod -R u+w /CATALINA_HOME/webapps/`       
`$ chmod -R u+w /CATALINA_HOME/work/`    
  
> If you have another application that uses port 8080, follow the instructions below, otherwise jump to step 5.  

Open the `CATALINA_HOME/conf/server.xml` and search for `8080`.  
Change it to a number between 1025 and 8079, the corresponding number becomes your new Tomcat’s port .

**Step 5**  
Open `CATALINA_HOME/conf/tomcat-users.xml` and add the following line:  

    <tomcat-users> 
        <user username="admin" password="[password]" roles="admin,manager"/>
    </tomcat-users>

**Step 6**  
Now start Tomcat (see Starting commands)   
Check if the installation is completed by going to the Tomcat homepage	
