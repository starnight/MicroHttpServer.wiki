# Micro HTTP Server

It is a really simple HTTP server which implements part of HTTP 1.1 for prototyping.

For writing Micro HTTP Server, the developer has studied [eserv](https://code.google.com/p/eserv/source/browse/) and [Tiny HTTPd](http://tinyhttpd.cvs.sourceforge.net/viewvc/tinyhttpd/tinyhttpd/) ..., etc.
However, most of them use the thread or fork libraries to fulfill the concurrency requirements.
To have an HTTP server on the OS with restricted resource which does not provide thread or fork features, ones may only uses the **select** function to serve multi clients concurrently.
Therefore, Micro HTTP Server is built for the purpose.
