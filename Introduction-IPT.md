### Introduction
In this wiki section, we will describe GBIF France's IPT installation following these axes:

* Introduction
* [[Installation of the IPT|Installation-IPT]]
* [[Maintenance of the IPT|Maintenance-IPT]]
* [[Customization of the IPT|Customization-IPT]]

You can find this documentation on a downloadable format in [English](https://docs.google.com/document/d/1F_ZpkA5RLMqdxz-4OwxXBrRu8HTNsGzqU2H9Hof_0Cg/edit?usp=sharing).

### Prerequisites

For the necessary drive memory space, it depends on the size and number of IPT you have (of plan to have).

Take as an average estimate 5 M for each IPT + 10 GB for the data folder (eg : at GBIF France, with more than 60 datasets, our data file reach 23 Go).

> **Important**: The server must be accessible 24h/24 from outside!

####Difference between mode 'Test' and 'Production'  

The 'test' mode give you the possibility to  take the tool in hand and make all  tests you want. IPT mode 'test' as the same behaviour of  an IPT in mode 'production' but the connection to  GBIF.org. It can ensure the following function : Archival filing, connection to a database, creating a Data Papers, etc. but it will not create  a DOI (Digital Object Identifier), neither the registration with GBIF.

### IPT instances hosted by the GBIF France

GBIF France, through its servers architecture, hosted several instances of IPT from different countries. 
You will find below a table showing those instances.

| GBIF Nodes        | URL                                                        |
| ----------------- |----------------------------------------------------------- | 
| GBIF France       | [ipt.gbif.fr](http://ipt.gbif.fr)                          | 
| GBIF Benin        | [ipt-benin.gbif.fr](http://ipt-benin.gbif.fr)              |  
| GBIF Burkina-Faso | [ipt-burkinafaso.gbif.fr](http://ipt-brukinafaso.gbif.fr)  | 
| GBIF Cameroun     | [ipt-cameroun.gbif.fr](http://ipt-cameroun.gbif.fr)        |    
| GBIF Guinée       | [ipt-guinee.gbif.fr](http://ipt-guinee.gbif.fr)            |
| MadBif            | [ipt.madbif.mg](http://ipt.madbif.mg)                      |
| GBIF Togo         | [ipt-togo.gbif.fr](http://ipt-togo.gbif.fr)                |