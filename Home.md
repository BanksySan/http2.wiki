# HTTP/2

## Introduction

HTTP/2 is very different and very the same as HTTP/1.

### Key Aspects

* Multiplexing
* Flow control
* Stream prioritisation
* Header compression
* Server push

### The HTTP/2 Scheme

The scheme(s) for h2 is the same as for h1, gthat being `http` or `https`.  Whilst this means that there's no new scheme for browsers to confuse users with, it does mean that the server cannot use the scheme to determine whether the client supports h2 or not and so there needs to be some sort of protocol negotiation that wasn't needed previously.

There are four possible mechanisms for achieving h2 communication.

* Assumption.  i.e. Just start sending h2 communications and assume the server supports it.
* Using the HTTP/1 `Upgrade` header.
* Via the TLS handshake.  (Not an option is you aren't using TLS).
    * NPN (obsolete)
    * ALPN
* The `alt-srv` header.


### Negotiation HTTP/1 Headers

Not widely supported.

### Negotiation via TLS

ALPN and NPN are very similar, both rely on a extension within TLSv1.3.  In NPN (the older of the two) the client chooses the protocol, on ALPN, the server does.

The following pcap shows the ALPN entry in the a TLS negotiation with `https://example.com` before HTTP/2 is accepted.

```plaintext
Transport Layer Security
    TLSv1.3 Record Layer: Handshake Protocol: Server Hello
        Content Type: Handshake (22)
        Version: TLS 1.2 (0x0303)
        Length: 155
        Handshake Protocol: Server Hello
    TLSv1.3 Record Layer: Handshake Protocol: Encrypted Extensions
        Opaque Type: Application Data (23)
        Version: TLS 1.2 (0x0303)
        Length: 36
        [Content Type: Handshake (22)]
        Handshake Protocol: Encrypted Extensions
            Handshake Type: Encrypted Extensions (8)
            Length: 15
            Extensions Length: 13
            Extension: server_name (len=0)
            Extension: application_layer_protocol_negotiation (len=5)
                Type: application_layer_protocol_negotiation (16)
                Length: 5
                ALPN Extension Length: 3
                ALPN Protocol
                    ALPN string length: 2
                    ALPN Next Protocol: h2
```

