# Micro HTTP Server

It is a really simple HTTP server which implements part of HTTP 1.1 for prototyping.

One of the major purpose is that it can be ported on an embedded system (including micro controller unit level).

For writing Micro HTTP Server, the developer has studied [eserv](https://code.google.com/p/eserv/source/browse/) and [Tiny HTTPd](http://tinyhttpd.cvs.sourceforge.net/viewvc/tinyhttpd/tinyhttpd/) ..., etc.
However, most of them use the thread or fork libraries to fulfill the concurrency requirements.
To have an HTTP server on the OS with restricted resource which does not provide thread or fork features, ones may only uses the **select** function to serve multi clients concurrently.
Therefore, Micro HTTP Server is built for the purpose.

## Demo

Get the code ```git clone https://github.com/starnight/MicroHttpServer.git```.

### Python Version

It will need Python 3.2 or above.

```sh
cd py-version
python3 main.py
```

Open your web browser and access the URL: http://localhost:8000

### C Version

It will need make and GCC for building.

```sh
cd c-version
make
./microhttpserver
```

Open your web browser and access the URL: http://localhost:8001

## APIs

* Python Version: [Py API](Py API)

* C Version: [C API](C API)

## Reference

* [RFC 2616 HTTP/1.1](https://tools.ietf.org/html/rfc2616)
* [RFC 3875 CGI](https://tools.ietf.org/html/rfc3875)
* [Wiki FastCGI](https://en.wikipedia.org/wiki/FastCGI)
* [Netscape Server Application Programming Interface (NSAPI)](https://en.wikipedia.org/wiki/Netscape_Server_Application_Programming_Interface)
* [Django & Twisted by Amber Brown @ PyCon Taiwan 2016](https://www.youtube.com/watch?v=4b3rKZTW3WA)
* [eserv](https://code.google.com/p/eserv/source/browse/)
* [Tiny HTTPd](http://tinyhttpd.cvs.sourceforge.net/viewvc/tinyhttpd/tinyhttpd/)
* [GNU Libmicrohttpd](https://www.gnu.org/software/libmicrohttpd/)

## License

Micro HTTP Server's code uses the BSD license, see our **LICENSE.md** file.