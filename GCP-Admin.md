Welcome to the GCP wiki!


 Cheatsheet GCP 

https://googlecloudcheatsheet.withgoogle.com/ 

Google cloud account setup : https://www.youtube.com/watch?v=G5w1rsFe-qA 

https://github.com/sathishvj/awesome-gcp-certifications  

GCP have 
* 24 Regions
* 73 Zone
* 142 Edge Location


One Regions have one or more Zones

Main advantage of GCP :

1. Dedicated ML and Big data 
2. Live Migration 
3. Private  fiber network


## What is IAM ? 
 Identity access management 

control over all the resources 
security 



The Organization resource is the root node in the Google Cloud resource hierarchy and is the hierarchical super node of projects.


Organization have multiple folders
each folder will have multiple projects.
Each project will have  multiple  resources 

 
## VPC ( Virtual private  Cloud  )

Google Cloud VPC is global, scalable, and flexible. It provides networking for Compute Engine VM, GKE containers, and the App Engine environment.

## Computer Engine :

Its like EC2 in AWS.


Compute Engine is a computing and hosting service that lets you create and run virtual machines on Google infrastructure. Compute Engine offers scale, performance, and value that lets you easily launch large compute clusters on Google's infrastructure.



* E Type for General purpose 
* M type for Memory optimised
* N TYpe for General purpose
* C TYpe for Compute optimised


## Cloud storage ( Like S3)

Object storage for companies of all sizes. Secure, durable, and with low latency. Store any amount of data. Retrieve it as often as you'd like.

Available storage classes
The following table summarizes the primary storage classes offered by Cloud Storage. See class descriptions for a complete discussion.

![image](https://user-images.githubusercontent.com/37906918/154798608-9ec11907-73ae-417a-847e-4174f4f28a43.png)



## Databases in GCP

* BigSQL   It  support mysql,postgresql and SQL server
* Bigtable No SQL DB like HBase
* Firestore : MongoDB like document store 
* Memory store  like Redis



### Big Query 
Cloud data warehouse 


## Dataproc 
It is a managed Apache Spark and Apache Hadoop service that lets you take advantage of open source data tools for batch processing, querying, streaming, and machine learning. Dataproc automation helps you create clusters quickly, manage them easily, and save money by turning clusters off when you don't need them. With less time and money spent on administration, you can focus on your jobs and your data.



## Load Balancer 

It distribute the workload to multiple  server 

Load balancer will have "health checks", its like Namenode Heartbeat check to server machine 




