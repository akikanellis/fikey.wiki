# Installing
Import the fikey-core module to your Java project.

# Usage

## Basic
In the starting point of your application initialize the storages:

`FiKeyAuth.initDefaultStorage();`

Create an Authenticator object for your backend and pass it the application ID (usually the service's URL):

`Authenticator fiKeyAuth = new FiKeyAuth(APP_ID);`

## Registration
For a new user registration you need to use 3 methods of the FiKey object. Your frontend should first provide you with the username and password of the new user and FiKey will take care of the rest and notify you (through exceptions) if something went wrong. Then you need to trigger start of the device authentication and it's finishing through the other 2 FiKey registration operations. FiKey will store all the data that you need so the only thing you would have to do is execute each of the 3 appropriate methods when needed and handling their exceptions.

The basic outline is like this:

1. `fiKeyAuth.registerUser(username, password);`
2. `fiKeyAuth.startDeviceRegistration(username);`
3. `fiKeyAuth.finishDeviceRegistration(response, username);`

## Authentication
Similarly to registration you only have to execute the 3 appropriate methods again and make sure you handle the exceptions, everything else is taken care of.

Outline:

1. `fiKeyAuth.authenticateUser(username, password);`
2. `fiKeyAuth.startDeviceAuthentication(username);`
3. `fiKeyAuth.finishDeviceAuthentication(response, username);`