## Prerequisites
Make sure you have [the latest Java SDK installed](http://www.oracle.com/technetwork/java/javase/downloads/index.html).
  
Make sure you have [the latest Maven](https://maven.apache.org/download.cgi)

## Compiling the server
Navigate to the server folder:

`cd fikey-server-example`

Package with Maven:

`mvn package`

## Executing
Make sure your directory contains these files:

* fikey-example-server-x.x.x.jar
* fikey-config.yml
* keystore.jks

Start the server running the command:

`java -jar fikey-example-server-x.x.x.jar server fikey-config.yml`

Enter the website by pointing a U2F compatible browser to:

`https://localhost:8080/`

Stop the server on the terminal:

`Ctrl + C`