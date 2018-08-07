## The *screen* program

This program allows you to use more than one windows in Unix. Moreover, if you local computer crashes or if you lose the connection, the processes and other commands you ran through `screen` don't go away.

### Features

**Launch a new screen session**  

    $ screen

**Quit screen without killing the process**  

    $ ctrl a + d 
    or close the terminal

**Quit screen with killing the session** (after the process are finished)  

    $ exit  

**Resume your session** (with just one active session)  

    $ screen -r  

**Resume your session** (with more than one active session)

     (1) ubuntu@vm-6:~$ screen -r *to see the different suitable screens* 

     There are several suitable screens on:
     21593.pts-0.vm-6	(11/02/16 15:00:21)	(Detached)
     21493.pts-0.vm-6	(11/02/16 14:59:13)	(Detached)  
     17585.pts-0.vm-6	(11/01/16 18:38:32)	(Detached)
     Type "screen [-d] -r [pid.]tty.host" to resume one of them. 
 
     (2) ubuntu@vm-6:~$ screen -r 17585.pts-0.vm-6 *with the right pid* 

## Miscellaneous Linux commands

We will find here some commands that we use a lot at the GBIF France.

**La commande FIND**  

Trouver un fichier dans l'arborescence 

    $ find / -name <filename>

Récupérer les lignes d'un fichier :

    $ find . -type f -exec grep <filename> {} \;

Récupère les lignes et le nom du fichier 

    $ find <dossier>/ -type f -exec grep <filename> {} \; -print

**JAVA**  
Knowing the java version installed and the folder where it is installed

    $ sudo update-java-alternatives -l

Changer le Java home   

    $ export JAVA_HOME=/PATH/FOR/JAVA

**Unzip an archive (depending of the archive format)**  

    $ tar -xv name_archive.tar  
    $ unzip [archive_name].zip -d [new_location_for_files_extract_from_archive]  
    $ tar xvf [archive_name].tar   
    $ tar zxvf [archive_name].tar.gz  

**Divers**

***How to find the size of a folder***  
  
    $ du -hs  

***List files with size human readable***  

    $ ls -lh   

***Count number of files in a specific folder***  

    $ ls -Al | wc -l  


