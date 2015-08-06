## What it is

Yubico U2F-server is a library developed by Yubico for providing U2F functionality to a backend server. Yubico also provides plugins for Content Management Systems (CMS), such as Wordpress and Django as well as a standalone authentication server that a server can query using a REST API. 

## Layout

The basic class diagram of the library is this:

[[images/diagrams/yubico-u2f-server.png]]

As you can see the Yubico server library is quite complex and great consideration should be taken when customizing it.

The full layout of the library is this (open the image in a new tab):

[[images/diagrams/yubico-u2f-server-full.png]]

## Attestation and metadata

Upon registration, a device gives the server its attestation certificate. This certificate can be (optionally) used to verify the authenticity of the device. For example, a banking site might wish to only allow devices of certain approved vendors. For other sites it might be more about being able to provide some useful device information to the user, when listing his or her registered devices.

It’s up to each U2F device vendor to decide what type of information goes into the attestation certificates, and how the authenticity of a certificate is validated. In Yubico’s case, all their attestation certificates are signed by their root CA.

### Yubico’s metadata format

The attestation certificates are often small, and do not contain much information about the device model itself. For this reason Yubico has specified a metadata format which allows mapping attestation certificates to additional information about the device model and vendor, providing product images, etc. 

The metadata of Yubico’s devices are these:

```json
{
  "identifier": "2fb54029-7613-4f1d-94f1-fb876c14a6fe",
  "version": 2,
  "vendorInfo": {
    "url": "https://yubico.com",
    "imageUrl": "https://developers.yubico.com/U2F/Images/yubico.png",
    "name": "Yubico"
  },
  "trustedCertificates": [
    "-----BEGIN CERTIFICATE-----\nMIIDHjCCAgagAwIBAgIEG1BT9zANBgkqhkiG9w0BAQsFADAuMSwwKgYDVQQDEyNZ\ndWJpY28gVTJGIFJvb3QgQ0EgU2VyaWFsIDQ1NzIwMDYzMTAgFw0xNDA4MDEwMDAw\nMDBaGA8yMDUwMDkwNDAwMDAwMFowLjEsMCoGA1UEAxMjWXViaWNvIFUyRiBSb290\nIENBIFNlcmlhbCA0NTcyMDA2MzEwggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAwggEK\nAoIBAQC/jwYuhBVlqaiYWEMsrWFisgJ+PtM91eSrpI4TK7U53mwCIawSDHy8vUmk\n5N2KAj9abvT9NP5SMS1hQi3usxoYGonXQgfO6ZXyUA9a+KAkqdFnBnlyugSeCOep\n8EdZFfsaRFtMjkwz5Gcz2Py4vIYvCdMHPtwaz0bVuzneueIEz6TnQjE63Rdt2zbw\nnebwTG5ZybeWSwbzy+BJ34ZHcUhPAY89yJQXuE0IzMZFcEBbPNRbWECRKgjq//qT\n9nmDOFVlSRCt2wiqPSzluwn+v+suQEBsUjTGMEd25tKXXTkNW21wIWbxeSyUoTXw\nLvGS6xlwQSgNpk2qXYwf8iXg7VWZAgMBAAGjQjBAMB0GA1UdDgQWBBQgIvz0bNGJ\nhjgpToksyKpP9xv9oDAPBgNVHRMECDAGAQH/AgEAMA4GA1UdDwEB/wQEAwIBBjAN\nBgkqhkiG9w0BAQsFAAOCAQEAjvjuOMDSa+JXFCLyBKsycXtBVZsJ4Ue3LbaEsPY4\nMYN/hIQ5ZM5p7EjfcnMG4CtYkNsfNHc0AhBLdq45rnT87q/6O3vUEtNMafbhU6kt\nhX7Y+9XFN9NpmYxr+ekVY5xOxi8h9JDIgoMP4VB1uS0aunL1IGqrNooL9mmFnL2k\nLVVee6/VR6C5+KSTCMCWppMuJIZII2v9o4dkoZ8Y7QRjQlLfYzd3qGtKbw7xaF1U\nsG/5xUb/Btwb2X2g4InpiB/yt/3CpQXpiWX/K4mBvUKiGn05ZsqeY1gx4g0xLBqc\nU9psmyPzK+Vsgw2jeRQ5JlKDyqE0hebfC1tvFu0CCrJFcw==\n-----END CERTIFICATE-----"
  ],
  "devices": [
    {
      "deviceId": "1.3.6.1.4.1.41482.1.1",
      "displayName": "Security Key by Yubico",
      "deviceUrl": "https://www.yubico.com/products/yubikey-hardware/fido-u2f-security-key/",
      "imageUrl": "https://developers.yubico.com/U2F/Images/SKY.png",
      "selectors": [
        {
          "type": "x509Extension",
          "parameters": {
            "key": "1.3.6.1.4.1.41482.1.1"
          }
        },
        {
          "type": "x509Extension",
          "parameters": {
            "value": "1.3.6.1.4.1.41482.1.1",
            "key": "1.3.6.1.4.1.41482.2"
          }
        }
      ]
    },
    {
      "deviceId": "1.3.6.1.4.1.41482.1.2",
      "displayName": "YubiKey NEO/NEO-n",
      "deviceUrl": "https://www.yubico.com/products/yubikey-hardware/yubikey-neo/",
      "imageUrl": "https://developers.yubico.com/U2F/Images/NEO.png",
      "selectors": [
        {
          "type": "x509Extension",
          "parameters": {
            "key": "1.3.6.1.4.1.41482.1.2"
          }
        },
        {
          "type": "x509Extension",
          "parameters": {
            "value": "1.3.6.1.4.1.41482.1.2",
            "key": "1.3.6.1.4.1.41482.2"
          }
        }
      ]
    },
    {
      "deviceId": "1.3.6.1.4.1.41482.1.3",
      "displayName": "YubiKey Plus",
      "deviceUrl": "https://www.yubico.com/products/yubikey-hardware/",
      "imageUrl": "https://developers.yubico.com/U2F/Images/PLS.png",
      "selectors": [
        {
          "type": "x509Extension",
          "parameters": {
            "key": "1.3.6.1.4.1.41482.1.3"
          }
        },
        {
          "type": "x509Extension",
          "parameters": {
            "value": "1.3.6.1.4.1.41482.1.3",
            "key": "1.3.6.1.4.1.41482.2"
          }
        }
      ]
    },
    {
      "deviceId": "1.3.6.1.4.1.41482.1.4",
      "displayName": "YubiKey Edge",
      "deviceUrl": "https://www.yubico.com/products/yubikey-hardware/",
      "imageUrl": "https://developers.yubico.com/U2F/Images/YKE.png",
      "selectors": [
        {
          "type": "x509Extension",
          "parameters": {
            "value": "1.3.6.1.4.1.41482.1.4",
            "key": "1.3.6.1.4.1.41482.2"
          }
        }
      ]
    }
  ]
}
```

### Metadata format specification

Attestation and metadata is provided as `MetadataObjects`. These objects might be stored as files in a file system (one object per file), a single file (containing a list of multiple objects), as data in a database, or any combination thereof.

#### MetadataObject

```
dictionary MetadataObject {
  DOMString identifier;
  unsigned long version;
  DOMString[] trustedCertificates;
  optional VendorInfo vendorInfo;
  optional DeviceInfo[]? devices;
}
```

The metadata object is uniquely identified by the identifier property, which MUST be globally unique. The version property identifies the version of the object, with higher versions being newer. The trustedCertificates property consists of a list of PEM encoded certificates that are trusted for attestation certificate validation. Intermediate certificates may be present in the chain, between one of the trusted certificates and the attestation certificates. A certificate in the trustedCertificates list is trusted, and its own signature is not regarded (whether it be self-signed or not). The devices property is optional, and used to provide metadata about different device types.

#### VendorInfo

```
dictionary VendorInfo {
  DOMString name;
  DOMString url;
  DOMString imageUrl;
}
```

The vendor info object contains information about the vendor, such as name and URL. Additional fields may be added to provide more information.

#### DeviceInfo

```
dictionary DeviceInfo {
  DOMString deviceId;
  optional DOMString displayName;
  optional DOMString imageUrl;
  optional DOMString deviceUrl;
  optional Selector[] selectors;
}
```

The device object provides metadata for a U2F device model. The deviceId is a unique identifier for a U2F device model, which can be used to update previously identified devices if the metadata changes. Additional fields may be added to provide more information. The selector is used to match a device object to a given attestation certificate. When not present, the device will match any certificate as long as it is trusted by one of the roots from the same metadata object.

#### Selector

```
dictionary Selector {
  DOMString type;
  optional dictionary parameters;
}
```

The selector object provides a way to match an attestation certificate against a device object. When present in a device object, each supported selector type is tested against the attestation certificate. If any of them match, the device matches. If none of the selectors match, the device does not match. An empty selectors list [], cannot be matched by any attestation certificate. However, a null or missing selectors field is matched by any certificate.

##### Selector types

The selector type is defined by the string in the type field. The parameters field is type dependent and can contain arbitrary data.

###### Fingerprint

Match certificates by their SHA1 fingerprint.	

```	
dictionary FingerprintParameters {
  DOMString[] fingerprints;
}
```

The fingerprints field contains hex values of SHA1 fingerprints of attestation certificates to match against.

###### x509Extension

Match certificates by their extensions.	

```
dictionary X509ExtensionParameters {
  DOMString key;
  optional DOMString value;
}
```

The key field contains the textual representation of the OID of the extension to match against. The value field contains the matching value when compared to the extensions OctetString value when interpreted as an ASCII string. If the value field is missing, any value will be accepted, as long as the certificate has the extension with the given key.

## App ID

### Terminology

#### Application

A set of functionality provided by a common entity (the application owner), and perceived by the user as belonging together. For example, PayPal is an application that allows users to pay for stuff.

#### Facets

An (application) facet is how an application is implemented on various platforms. For example, the application PayPal may have an Android app, an iOS app, and a Web app. These are all facets of the PayPal application.

#### Facet ID

A platform-specific identifier (URI) for an application facet.
* For the Web, the Facet ID is the web origin, written as a URI without a path (and therefore without a trailing slash). For example `https://login.paypal.com`.
* For Android, the Facet ID is the URI `android:apk-key-hash:<hash-of-apk-signing-cert>`.
* For iOS, the Facet ID is the `URI ios:bundle-id:<ios-bundle-id-of-app>`.

### What should someone use for an App ID?

The _Application ID_, or _AppID_, is a string that declares which facets that belong to this application.

#### Single-facet apps

If an app only has one facet the AppID can simply be the ID of that facet. For example:

```
https://example.com
```

#### Multi-facet apps

If an app has many facets the AppID should be an HTTPS URL that resolves to a JSON list of facet IDs. For example:

```
https://example.com/app-id.json
```

which could resolve to the following JSON content:

```json
{
  "trustedFacets" : [{
    "version": { "major": 1, "minor" : 0 },
    "ids": [
        "https://login.example.com",
        "https://secure.example.com",
        "android:apk-key-hash:585215fd5153209a7e246f53286035838a0be227"
    ]
  }]
}
```

## Customization

Customization should be mainly done on the package `Crypto` which holds the cryptographic functionality of the library:

[[images/diagrams/crypto-package.png]] 

For example one could implement the `ChallengeGenerator`:

```java
public interface ChallengeGenerator {
    byte[] generateChallenge();
}
```

and provide a custom one:

```java
public class RandomChallengeGenerator implements ChallengeGenerator {

    private final SecureRandom random = new SecureRandom();

    @Override
    public byte[] generateChallenge() {
        byte[] randomBytes = new byte[32];
        random.nextBytes(randomBytes);
        return randomBytes;
    }
}
```

Customization could also be done on `U2F` which is the main object of the library holding its core functionality:

[[images/diagrams/u2f-class.png]]

## Documentation

Full documentation can be found [here](https://developers.yubico.com/java-u2flib-server/JavaDoc/).