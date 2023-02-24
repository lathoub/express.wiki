## Properties
### [ ] req.app
### [ ] req.baseUrl
### [ ] req.body
### [ ] req.cookies
### [ ] req.fresh
### [ ] req.host
Contains the host derived from the `Host` HTTP header.

When the `trust proxy` setting does not evaluate to `false`, this property will instead get the value from the `X-Forwarded-Host` header field. This header can be set by the client or by the proxy.

If there is more than one `X-Forwarded-Host` header in the request, the value of the first header is used. This includes a single header with comma-separated values, in which the first value is used.

### [x] req.hostname
Contains the hostname derived from the Host HTTP header.

When the `trust proxy` setting does not evaluate to false, this property will instead get the value from the `X-Forwarded-Host` header field. This header can be set by the client or by the proxy.

If there is more than one `X-Forwarded-Host` header in the request, the value of the first header is used. This includes a single header with comma-separated values, in which the first value is used.

```cpp
// Host: "example.com:3000"
serial.println(req.hostname)
// => 'example.com'
```

### [x] req.ip
Contains the remote IP address of the request.

When the trust proxy setting does not evaluate to false, the value of this property is derived from the left-most entry in the `X-Forwarded-For` header. This header can be set by the client or by the proxy.

```cpp
serial.println(req.ip)
// => "127.0.0.1"
```

### [ ] req.ips
### [x] req.method
Contains a string corresponding to the HTTP method of the request: GET, POST, PUT, and so on.


### [ ] req.originalUrl
### [ ] req.params
### [ ] req.path
### [ ] req.protocol
### [ ] req.query
### [ ] req.route
### [ ] req.secure
### [ ] req.signedCookies
### [ ] req.stale
### [ ] req.subdomains
### [ ] req.xhr

## Methods
### [ ] req.accepts()
### [ ] req.acceptsCharsets()
### [ ] req.acceptsEncodings()
### [ ] req.acceptsLanguages()
### [x] req.get()
Returns the specified HTTP request header field (case-insensitive match). The Referrer and Referer fields are interchangeable.

```cpp
req.get(F("Content-Type"))
// => "text/plain"

req.get(F("content-type"))
// => "text/plain"

req.get(F("Something"))
// => undefined
```

### [ ] req.is()
### [x] req.range()
Range header parser.

The size parameter is the maximum size of the resource.

```cpp
// parse header from request
auto range = req.range(20); // clamp to 20 bytes

// the type of the range
if (range.type == F("bytes")) {
  // the ranges
  for (auto [start, end] : range.ranges)
    // do something with start and end
  })
}
```