# C

### CHMOD 

Commande qui permet de changer les permissions d’accès d’un fichier ou d’un répertoire

    $ chmod –R XYZ nom_du_fichier

X représente le USER dont appartient le fichier
Y représente le GROUP dont appartient le USER
Z représente les AUTRES.
X, Y et Z sont la sommes des droits suivants :
-	Ecriture : 4
-	Lecture : 2
-	Exécuter : 1

R donne les droits définis récursivement dans tous les dossiers. 

Il est possible de devoir exécuter la commande en mode sudo pour avoir les droits de modifier le fichier ou le dossier. Cela dépend de l’endroit de celui-ci.
Exemple

Si on veut donner les droits de lecture à tous le monde, d’écriture et lecture à notre groupe et tous les droits pour nous pour le fichier test.txt, il faudra exécuter la commande suivante :

    $[sudo] chmod 762 test.txt

# D

### DIFF

Commande qui permet de comparer deux éléments (source et cible). 

a) Les deux éléments sont des fichiers : diff compare le contenu du fichier source et celui du fichier cible.

b) L’élément source est un répertoire et l’élément cible est un document : diff compare le compare le fichier cible avec le fichier placé dans le répertoire source et dont le nom soit identique à la cible. La situation réciproque est aussi possible.

c) Les deux éléments sont des répertoires : diff compare les fichiers correspondant dans les deux répertoires, dans l’ordre alphabétique. Cette comparaison n’est pas récursive à moins de mettre l’option –r qui permet de faire la récursivité dans les répertoires. 

Lien utile
http://www.linux-france.org/article/man-fr/man1/diff-1.html

### DU

How to find the size of a folder 

    $ du -hs  

# F

### FIND  

Trouver un fichier dans l'arborescence 

    $ find / -name <filename>

Récupérer les lignes d'un fichier 

    $ find . -type f -exec grep <filename> {} \;

Récupère les lignes et le nom du fichier 

    $ find <dossier>/ -type f -exec grep <filename> {} \; -print

# J

### JAVA  

Knowing the java version installed and the folder where it is installed

    $ sudo update-java-alternatives -l

Changer le Java home  
 
    $ export JAVA_HOME=/PATH/FOR/JAVA

# L

### LS
List files with size human readable  

    $ ls -lh   

Count number of files in a specific folder  

    $ ls -Al | wc -l  

# S

### SCREEN

This program allows you to use more than one windows in Unix. Moreover, if you local computer crashes or if you lose the connection, the processes and other commands you ran through `screen` don't go away.

*Features*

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

# U
### UNZIP

    $ tar -xv name_archive.tar  
    $ unzip [archive_name].zip -d [new_location_for_files_extract_from_archive]  
    $ tar xvf [archive_name].tar   
    $ tar zxvf [archive_name].tar.gz  



