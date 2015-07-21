# Prefix
## What is FIDO
The FIDO (Fast IDentity Online) Alliance is a non-profit organization nominally formed in July 2012 to address the lack of interoperability among strong authentication devices as well as the problems users face with creating and remembering multiple usernames and passwords. The FIDO Alliance plans to change the nature of authentication by developing specifications that define an open, scalable, interoperable set of mechanisms that supplant reliance on passwords to securely authenticate users of online services. This new standard for security devices and browser plugins will allow any website or cloud application to interface with a broad variety of existing and future FIDO-enabled devices that the user has for online security.

## Specifications
There are two sets of specifications, U2F and UAF and the latest revisions can be found [here.](https://fidoalliance.org/specifications/download/)

### Universal Authentication Framework (UAF)
This specification provides a passwordless experience for the user. The user registers just their device on an online service using an authentication mechanism determined by the service like swiping a finger. After the registration the user just has to present the device again and perform the authentication action in order to authenticate himself on the online service.

### Universal Second Factor (U2F)
The U2F protocol is used to enhance security in an online service through a standardised way of doing two-factor authentication. Upon registration the user will user a username and password like before but then he has to present his second factor device in order to complete the registration. THis way the service can simplify its passwords (like 4-digit PIN) without compromising security. Upon authentication, after using his username and password to authenticate himself, the user has to also present the second factor device.