# Streams and Frames

The basic unit of transfer for an h1 communiqué is a request/response pair.  Whilst these still exist in h2, we need to understand two now, lower level concepts.

* Streams
* Frames

A chain of frames comprises a stream, therefore, a frame will be in exactly one stream and a stream will contain a number of frames.

Each stream will encapsulate a single request.  Unlike h1 connections, streams cannot be recycled to send further requests.
