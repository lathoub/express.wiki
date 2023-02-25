Creates an Express application. The express() function is a top-level function exported by the express module.

```cpp
#include <Express.h>
using namespace EXPRESS_NAMESPACE;

EXPRESS_CREATE_NAMED_INSTANCE(app);
```

## Methods
### [ ] express.json()
This is a built-in middleware function in Express. It parses incoming requests with JSON payloads and is based on body-parser.

Returns middleware that only parses JSON and only looks at requests where the Content-Type header matches the type option. This parser accepts any Unicode encoding of the body.

A new body object containing the parsed data is populated on the request object after the middleware (i.e. req.body), or an empty object ("") if there was no body to parse, the Content-Type was not matched, or an error occurred.

application wide json body parser
```cpp
app.use(express::json());
```

json parser in a Route
```cpp
app.post("/", express::json(), [](request &req, response &res, const NextCallback next) {
       res.send(req.body);
    });
```


### [ ] express.static()
This is a built-in middleware function in Express. It serves static files and is based on serve-static
### [x] express.Router()
Creates a new [router](https://github.com/lathoub/express/wiki/Router) object.

```cpp
auto router = express::Router();
```

You can add middleware and HTTP method routes (such as get, put, post, and so on) to router just like an application.

For more information, see [Router](https://github.com/lathoub/express/wiki/Router).

### [ ] express.urlencoded()
This is a built-in middleware function in Express. It parses incoming requests with urlencoded payloads and is based on body-parser.

Returns middleware that only parses urlencoded bodies and only looks at requests where the Content-Type header matches the type option. This parser accepts only UTF-8 encoding of the body and supports automatic inflation of gzip and deflate encodings.

A new body object containing the parsed data is populated on the request object after the middleware (i.e. req.body), or an empty object ({}) if there was no body to parse, the Content-Type was not matched, or an error occurred. This object will contain key-value pairs, where the value can be a string or array (when extended is false), or any type (when extended is true).