This is an overview of the FIDO Alliance specification, the full specification can be found [here](https://fidoalliance.org/specifications/download/).

## Core

### [Architectual Overview](https://fidoalliance.org/specs/fido-u2f-overview-ps-20150514.pdf)

Describes the various design considerations which go into the protocol in detail and describes the user flows in detail. It describes the layering and intention of each of the detailed protocol documents. It describes the various privacy considerations in the protocol design through the document and summarizes these at the end.

### [JavaScript API](https://fidoalliance.org/specs/fido-u2f-javascript-api-ps-20150514.pdf)

Describes the client side API in the web browser for accessing U2F capabilities. An online service or website can leverage U2F by using this API on the client side and pairing it with a server which can verify U2F messages on the server side. (Later specifications will describe APIs in non-browser contexts).

### [Raw Message Formats](https://fidoalliance.org/specs/fido-u2f-raw-message-formats-ps-20150514.pdf)

Describes the binary format of request messages which go from the FIDO U2F server to the FIDO U2F token and the binary format of the response messages from the token to the server. These messages are encoded by the browser (FIDO client) for communication over a particular transport (such as USB) to the cryptographic core of the token which performs key generation and signing. A header file with standard values is also specified.

### [Message Format Headers](https://developers.yubico.com/U2F/Protocol_details/fido-u2f-u2f.h-v1.0.pdf)

A C header file defining the message formats.

### [AppID and Facet Specification](https://fidoalliance.org/specs/fido-appid-and-facets-ps-20150514.pdf)

Defines the scope of user credentials and how a trusted computing base which supports application isolation may make access control decisions about which keys can be used by which applications and web origins.

### [Technical Glossary](https://fidoalliance.org/specs/fido-glossary-ps-20150514.pdf)

Defines the technical terms and phrases used in FIDO Alliance specifications and documents.

## Transports

### [HID Protocol](https://fidoalliance.org/specs/fido-u2f-hid-protocol-ps-20150514.pdf)

Describes how the browser (FIDO client) frames the binary raw messages coming from the javascript API for transport over USB-HID to a U2F token. The binary raw messages are described in the FIDO U2F Raw Message Formats document. A header file with standard values is also specified. [Later specifications will specify how the javascript APIs frames raw messages over other (non-USB) transports].

### [HID Protocol Headers](https://developers.yubico.com/U2F/Protocol_details/fido-u2f-u2f_hid.h-v1.0.pdf)

A C header file defining the HID protocol.

## Other

### [Implementation considerations](https://fidoalliance.org/specs/fido-u2f-implementation-considerations-ps-20150514.pdf)

Describes the client side API in the web browser for accessing U2F capabilities. An online service or website can levearge U2F by using this API on the client side and pairing it with a server which can verify U2F messages on the server side. (Later specifications will describe APIs in non-browser contexts).

### [Security Reference](https://fidoalliance.org/specs/fido-security-ref-ps-20150514.pdf)

Provides an analysis of FIDO security based on detailed analysis of security threats pertinent to the FIDO protocols based on its goals, assumptions, and inherent security measures.