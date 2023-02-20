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
### [ ] req.hostname
### [ ] req.ip
### [ ] req.ips
### [ ] req.method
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
### [ ] req.get()
### [ ] req.is()
### [ ] req.range()
Range header parser.

The size parameter is the maximum size of the resource.
