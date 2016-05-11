# C API

## Macro defined varables

* MAX_HEADER_SIZE		1024

* MAX_BODY_SIZE		2048

* MTS_PORT		8001

* MAX_HTTP_CLIENT		5

* MAX_HEADER_FIELDS	20

## Datatypes & Structures

* Declare socket datatype
```c
typedef int SOCKET
```

* Declare and define HTTP server basic structure
```c
typedef struct _HTTPServer {
	SOCKET sock;
	SOCKET _max_sock;
	fd_set _read_sock_pool;
	fd_set _write_sock_pool;
} HTTPServer;
```

* Declare and define the field structure of HTTP Header
```c
typedef struct _HTTPHeaderField {
	char *key;
	char *value;
} HTTPHeaderField;
```

* Enumerate HTTP methods
```c
typedef enum {
	HTTP_GET,
	HTTP_POST,
	HTTP_PUT,
	HTTP_DELETE,
	HTTP_NUM_METHOD
} HTTPMethod;
````

* Declare and define HTTP request header structure
```c
typedef struct _HTTPReqHeader {
	HTTPMethod Method;
	char *URI;
	char *Version;
	HTTPHeaderField Fields[MAX_HEADER_FIELDS];
	unsigned int Amount;
} HTTPReqHeader;
```

* Declare and define HTTP request message structure
```c
typedef struct _HTTPReqMessage {
	HTTPReqHeader Header;
	uint8_t *Body;
	uint8_t *_buf;
	uint16_t _index;
} HTTPReqMessage;
```

* Declare and define HTTP response header structure
```c
typedef struct _HTTPResHeader {
	char *Version;
	char *StatusCode;
	char *Description;
	HTTPHeaderField Fields[MAX_HEADER_FIELDS];
	unsigned int Amount;
} HTTPResHeader;
```

* Declare and define HTTP response message structure
```c
typedef struct _HTTPResMessage {
	HTTPResHeader Header;
	uint8_t *Body;
	uint8_t *_buf;
	uint16_t _index;
} HTTPResMessage;
```