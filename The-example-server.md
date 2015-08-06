## What it is

An example server is provided to easier understand how simple it is to add U2F registration and authentication on a website using FiKey.

## What it uses

The FiKey server example uses the [Dropwizard 0.8.1](http://www.dropwizard.io/) framework for the backend server, FiKey for the registration and authentication functionality, as well as the U2F Javascript API 1.0 to get the responses from the device on the frontend.

## Installation

### Prerequisites

* [Java Development Kit 8+](http://www.oracle.com/technetwork/java/javase/downloads/)
* [Maven 3.3.3+](https://maven.apache.org/download.cgi)

### Packaging

Navigate to the fikey-server-example module:

```
cd fikey-server-example
```

Package with Maven:

```
mvn package
```

## Usage

Make sure your directory contains these files:

* fikey-server-example-x.x.x.jar
* fikey-config.yml
* keystore.jks

Start the server running the command:

```
java -jar fikey-server-example-x.x.x.jar server fikey-config.yml
```

Enter the website by pointing a U2F compatible browser (like Chrome) to:

[https://localhost:8080/](https://localhost:8080/)

Stop the server on the terminal:

```
Ctrl + C
```
