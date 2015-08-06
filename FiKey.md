## What it is

FiKey is a high-level API for easily taking advantage of the U2F authentication in an online service with embedded user registration and authentication. Through this API with only 6 methods you have a full-blown U2F registration and authentication in a backend system for an online service with minimal micro-managing. The API is also customizable for performance optimizations through setting different storage ways for its data. FiKey wraps the Yubico U2F server in order to provide a highly customizable and vastly easier API to use, along with streamlined functionality and extra features.

## What it uses

FiKey uses the Yubico U2F server library which is included as a separate module. The FiKey server example uses [Dropwizard 0.8.1](http://www.dropwizard.io/) for the backend server, FiKey for the registration and authentication functionality, as well as the U2F Javascript API to get the responses from the device on the frontend.

## Installation

### Prerequisites

* [Java Development Kit 8+](http://www.oracle.com/technetwork/java/javase/downloads/)
* [Maven 3.3.3+](https://maven.apache.org/download.cgi)

### Packaging

Navigate to the fikey-core module:

```
cd fikey-core
```

Package with Maven:

```
mvn package
```

Now you can import the produced _fikey-x.x.x.jar_ to your project.

## Usage

### Initialization

In the starting point of your application initialize the storages:

```java
FiKeyAuth.initDefaultStorage();
```

Create an `Authenticator` object for your backend and pass it the application ID (usually the service's URL):

```java
Authenticator fiKeyAuth = new FiKeyAuth(APP_ID);
```

### Registration

For a new user registration you need to use 3 methods of the FiKey object. Your frontend should first provide you with the username and password of the new user and FiKey will take care of the rest and notify you (through exceptions) if something went wrong. Then you need to trigger the start of the device authentication and it's finishing through the other two FiKey registration operations. FiKey will store all the data that you need so the only thing you would have to do is execute each of the 3 appropriate methods when needed and handling their exceptions.

The basic outline is like this:

1. `fiKeyAuth.registerUser(username, password);`
2. `fiKeyAuth.startDeviceRegistration(username);`
3. `fiKeyAuth.finishDeviceRegistration(response, username);`

#### Register a new user

[[images/diagrams/register-new-user.png|width=200px]]

#### Start device registration

[[images/diagrams/start-device-registration.png|width=200px]]

#### Finish device registration

[[images/diagrams/finish-device-registration.png|width=200px]]

### Authentication

Similarly to registration you only have to execute the 3 appropriate methods again and make sure you handle the exceptions, everything else is taken care of.

Outline:

1. `fiKeyAuth.authenticateUser(username, password);`
2. `fiKeyAuth.startDeviceAuthentication(username);`
3. `fiKeyAuth.finishDeviceAuthentication(response, username);`

#### Authenticate user

[[images/diagrams/authenticate-user.png|width=200px]]

#### Start device authentication

[[images/diagrams/start-device-authentication.png|width=200px]]

#### Finish device authentication

[[images/diagrams/finish-device-authentication.png|width=200px]]

### Documentation

Full documentation can be found [here](http://dkanellis.github.io/FiKey/javadoc/).

## Customization

The FiKey API also offers some runtime customization to make it very easy to increase the performance of your server. Customization includes different ways to store the API required data for the users, devices and requests. One could also specify illegal characters for a password and the minimum amount of allowed characters on a username.

You can set the illegal password characters like so:

```java
FiKeyAuth.setDisallowedPasswordCharacters("%$&");
```

And the minimum amount of username characters like so:

```java
FiKeyAuth.setMinimumUsernameCharacters(5);
```

For customizing the storage, the only thing one would have to do, would be to implement the appropriate interface, add his data structure logic and then _feed_ his object to the API. There are three different type of storages one could implement: `U2fDeviceStorage`, `U2fRequestStorage` and `U2fUserStorage`.

For example someone could use his own custom device storage like this:

_Implement the `U2fDeviceStorage` interface:_

```java
public class CustomDeviceStorage implements U2fDeviceStorage {

    private static CustomDeviceStorage INSTANCE = new CustomDeviceStorage();

    // Add a data structure to store the devices for each user

    private CustomDeviceStorage() {
    }

    public static CustomDeviceStorage getInstance() {
        return INSTANCE;
    }

    @Override
    public void init() {
        // Initialize the data structure and other prerequisites here
    }

    @Override
    public void addDeviceToUser(U2fUser user, DeviceRegistration device) {
        // Add the device to the specific user but make sure you can update the device as well
    }

    @Override
    public Iterable<DeviceRegistration> getDevicesFromUser(U2fUser user) {
        // return an Iterable with all the device registration that the specific user holds
    }
}
```

_Feed the API with an instantiation of the `CustomDeviceStorage`:_

```java
FiKeyAuth.setDeviceStorage(CustomDeviceStorage.getInstance());
```

Other customizations can be done by directly altering the source code as long as the appropriate interfaces are implemented so that the main functionality of the API will not break.