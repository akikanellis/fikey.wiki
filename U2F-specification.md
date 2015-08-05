## Technical overview

U2F is a challenge-response protocol extended with _phishing_ and _MitM protection_, _application-specific keys_, _device cloning detection_ and _device attestation_. There are two flows: _registration_ and _authentication_.

### Challenge-response

We start out with a simple challenge-response authentication flow, based on public-key cryptography. The U2F device has a private key k<sub>priv</sub> and the RP is given the corresponding public key k<sub>pub</sub>. The key pair is generated in the device’s tamper-resistant execution environment, from where k<sub>priv</sub> cannot leave.

![](https://developers.yubico.com/U2F/Protocol_details/auth_flow1.svg)

### Phishing and MitM protection

The concept is that the client compiles what it knows about the current HTTP connection (URI and TLS Channel ID). This information is then signed by the U2F device and sent to the RP, which verifies that the information is correct.

Additions to the authentication flow:

* Origin (URI) — prevents phishing.
* TLS Channel ID (optional) — prevents MitM.

![](https://developers.yubico.com/U2F/Protocol_details/auth_flow2.svg)

### Application-specific keys

Application-specific keys prevents relying parties from tracking devices between different user accounts. This means that an online service cannot know whether _User1_ and _User2_ shares the same device.

The U2F device generates a new key pair and key handle for each registration. The handle is stored by the RP and sent back to the device upon authentication. This way, the device knows which key to authenticate with (e.g. _User1_'s key or _User2_'s key).

Additions to the authentication flow:

* Key generation on the device
* Key handle, stored by the server together with k<sub>pub</sub>.
* App ID, used for scoping a key handle.

![](https://developers.yubico.com/U2F/Protocol_details/auth_flow3.svg)

### Device cloning detection

Yubico’s U2F devices are tamper-resistant and k<sub>priv</sub> cannot be read externally (at the very least not undetected). However, to provide cloning detection to U2F devices without tamper-resistant secure elements (e.g software implementations) Yubico adds an authentication counter. The concept is simple: The device increments the counter when authenticating, and the RP verifies that the counter is higher than last time.

Additions to the authentication flow:

* A counter, sent from the device to the RP.

![](https://developers.yubico.com/U2F/Protocol_details/auth_flow4.svg)

### Device attestation

Attestation gives relying parties the _possibility_ to verify token properties, such as token model. It is implemented via an attestation certificate, signed by the device vendor, that the device sends to the RP upon registration. Attestation does not affect the authentication flow.

Additions to the registration flow:

* Attestation certificate

![](https://developers.yubico.com/U2F/Protocol_details/reg_flow.svg)