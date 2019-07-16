# Header Compression

The headers in h1 are repeated for each request, this includes many headers that are immutable across many requests.  To make things worse, headers cannot be compressed in h1.

Cookies and security headers can become very large indeed.  The headers in h2 aren't repeated unnecessarily and are compresses using a protocol called HPACK.  HPACK has been specifically developed for compressing h2 style headers.