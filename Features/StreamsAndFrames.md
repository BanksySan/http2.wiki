# Streams and Frames

The basic unit of transfer for an h1 communiqué is a request/response pair.  Whilst these still exist in h2, we need to understand two now, lower level concepts.

* Streams
* Frames

A chain of frames comprises a stream, therefore, a frame will be in exactly one stream and a stream will contain a number of frames.

Each stream will encapsulate a single request.  Unlike h1 connections, streams cannot be recycled to send further requests.

## Inside a Communicae

From here on I'll be using Wireshark.  `https://example.com` supports h2 and is a nice, clean and easy response for us to work with (unlike Twitter, Facebook etc.).

Using `ping example.com` we can see that the IP address is `93.184.216.34`; therefore to get the h2 communications we're interested in we can use this Wireshark filter:

```plaintext
http2 &&  (ip.src == 93.184.216.34 || ip.dst == 93.184.216.34)
```

Wireshark shown me the following communication going back and forth.

I have the following HTTP/2 captures (from Wireshark).  They're taken from https://example.com.

It clearly shows the Headers stream being requested before the settings have been agreed on though.

| No | Source          | Destination     | Protocol | Length | Info                                   |
|----|----------------:|----------------:|----------|-------:|:---------------------------------------|
| 22 | `192.168.1.4`   | `93.184.216.34` | HTTP2    | `140`  | `Magic, SETTINGS[0], WINDOW_UPDATE[0]` |
| 23 | `192.168.1.4`   | `93.184.216.34` | HTTP2    | `365`  | `HEADERS[1]: GET /`                    |
| 33 | `93.184.216.34` | `192.168.1.4`   | HTTP2    | `150`  | `WINDOW_UPDATE[0]`                     |
| 35 | `192.168.1.4`   | `93.184.216.34` | HTTP2    |  `85`  | `SETTINGS[0]`                          |
| 36 | `93.184.216.34` | `192.168.1.4`   | HTTP2    |  `85`  | `SETTINGS[0]`                          |
| 37 | `93.184.216.34` | `192.168.1.4`   | HTTP2    | `922`  | `DATA[1]`                              |
| 41 | `93.184.216.34` | `192.168.1.4`   | HTTP2    | `150`  | `WINDOW_UPDATE[0]`                     |
| 45 | `192.168.1.4`   | `93.184.216.34` | HTTP2    | `163`  | `HEADERS[3]: GET /favicon.ico`         |
| 47 | `93.184.216.34` | `192.168.1.4`   | HTTP2    | `853`  | `DATA[3]`                              |



## Magic

Looking at first entry (`326` above) we have an initial, mysterious entry called _Magic_.  These first 24 bytes are the same for every beginning of a set of h2 messages.  They don't have any specific meaning.

```hex
0000|   50 52 49 20 2a 20 48 54     54 50 2f 32 2e 30 0d 0a   PRI * HTTP/2.0..
0010|   0d 0a 53 4d 0d 0a 0d 0a                               ..SM....
```


### The Stream

```plaintext
HyperText Transfer Protocol 2
    Stream: Magic
    Stream: SETTINGS, Stream ID: 0, Length 18
    Stream: WINDOW_UPDATE, Stream ID: 0, Length 4
```

## Stream 0

Stream 0 is _always_ the first stream and all subsiquent streams ultimately branch from it or its dependencies.  It might be better to think of them as branches, rather that streams where stream 0 is the root/trunk.

Stream 0 can only be used for control messages, content must be send in new streams (which will branch from stream 0).

### SETTINGS

This must be the first frame sent (after the Magic frame).  It informs the other party what features of h2 it supports.  It is consists of a series of key/value pairs, though all are optional and if missing will recieve a (currently undefined) default value.

```plaintext
Stream: SETTINGS, Stream ID: 0, Length 18
    Length: 18
    Type: SETTINGS (4)
    Flags: 0x00
        .... ...0 = ACK: False
        0000 000. = Unused: 0x00
    0... .... .... .... .... .... .... .... = Reserved: 0x0
    .000 0000 0000 0000 0000 0000 0000 0000 = Stream Identifier: 0
    Settings - Header table size : 65536
    Settings - Max concurrent streams : 1000
    Settings - Initial Windows size : 6291456
```

Looking above there are three settings being defined:

| Key                    | Value     |              |
|------------------------|----------:|-------------:|
| Header table size      | `65536`   | (`0x‭010000‬`) |
| Max concurrent streams | `1000`    | (`0x03E8`)   |
| Initial Windows size   | `6291456` | (`0x600000`) |

Notice also the single flag `ACK: False`.  This tells us that these settings are being requested, rather than accepted.  In this case, the browser is telling the server what settings it would like to use, the server will either accept these or reject them with a new set of requested settings.

If `ACK` is `false` then there must be a set of settings declared, if it is true then there must not be any settings declared.

If we look at the first reply from the remote server (number `343`) we can see that the server disagrees on our choice of settings.

```plaintext
Stream: SETTINGS, Stream ID: 0, Length 30
    Length: 30
    Type: SETTINGS (4)
    Flags: 0x00
        .... ...0 = ACK: False
        0000 000. = Unused: 0x00
    0... .... .... .... .... .... .... .... = Reserved: 0x0
    .000 0000 0000 0000 0000 0000 0000 0000 = Stream Identifier: 0
    Settings - Header table size : 4096
    Settings - Max concurrent streams : 100
    Settings - Initial Windows size : 1048576
    Settings - Max frame size : 16384
    Settings - Max header list size : 16384
```

| Key                    | Value     |              |
|------------------------|----------:|-------------:|
| Header table size      | `4096`    | (`0x‭1000‬`)   |
| Max concurrent streams | `100`     | (`0x64`)     |
| Initial Windows size   | `1048576` | (`0x100000`) |
| Max frame size         | `16384`   | (`0x4000`)   |
| Max header list size   | `16384`   | (`0x4000`)   |

The server has asked to reduce the size of the three settings we requested and has added two of its own.  We can then see two more messages (numbers `345` and `346`) which contain identical settings frames, both have no settings declared and both have the `ACK` value set to `true`.  This means that we can continue with the job in hand of getting content.

## Receiving the Content

There are too requests for content made by the browser.  One is the HTML page at example.com (which returns a 200 OK) and the other is the favicon (which returns a 404 Not Found).  These are two seperate requests and so two streams are required (streams, unlike TCP connections, cannot be reused).  Two new streams are created

