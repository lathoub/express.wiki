## Propoerties
### [x] app.locals
The `app.locals` object has properties that are local variables within the application, and will be available in templates rendered with res.render.

```cpp
serial.println(app.locals[F("title")]);
// => "My App"

serial.println(app.locals[F("email")]);
// => "me@myapp.com"
```
Once set, the value of `app.locals` properties persist throughout the life of the application, in contrast with `res.locals` properties that are valid only for the lifetime of the request.

You can access local variables in templates rendered within the application. This is useful for providing helper functions to templates, as well as application-level data. Local variables are available in middleware via `req.app.locals` (see req.app)

```cpp
app.locals[F("title")] = "My App"
app.locals[F("email")] = "me@myapp.com"
```

### [ ] app.mountpath

```cpp
const express = require('express');

const app = express(); // the main app
const admin = express(); // the sub app

admin.get(F("/"), [](request &req, response &res, const NextCallback next) {
  console.log(admin.mountpath) // /admin
  res.send("Admin Homepage");
})

app.use("/admin", admin); // mount the sub app
```

The app.mountpath property contains one or more path patterns on which a sub-app was mounted.
### [ ] app.router
The application’s in-built instance of router. This is created lazily, on first access.

```cpp
const express = require('express')
const app = express()
const router = app.router

router.get(F("/"), [](request &req, response &res, const NextCallback next) {
  res.send("hello world");
})

app.listen(3000);
```
## Events
### [ ] mount
The mount event is fired on a sub-app, when it is mounted on a parent app. The parent app is passed to the callback function.

```cpp
const admin = express()

admin.on('mount', (parent) => {
  console.log('Admin Mounted')
  console.log(parent) // refers to the parent app
})

admin.get(F("/"), [](request &req, response &res, const NextCallback next) {
  res.send("Admin Homepage");
})

app.use("/admin", admin);
```

## Methods
### [ ] app.all()


### [x] app.del()
Routes HTTP DELETE requests to the specified path with the specified callback functions. For more information, see the [routing guide](https://github.com/lathoub/express/wiki/Routing).

```cpp
app.delete("/", [](request &req, response &res, const NextCallback next) => {
  res.send(F("DELETE request to homepage"));
})
```

### [ ] app.disable()
### [ ] app.disabled()
### [ ] app.enable()
### [ ] app.enabled()
### [x] app.engine()
Registers the given template engine callback as ext.

By default, Express will use the engine based on the file extension. For example, if you try to render a “foo.mustache” file, Express invokes the following internally, and caches the the subsequent calls to increase performance.

```cpp
// Register '.mustache' extension with The Mustache MUSTACHE
app.engine(F("mustache"), mustacheEXPRESS());
```

### [x] app.get()
Returns the value of name app setting, where name is one of the strings in the app settings table. For example:

```cpp
app.get(F("title"));
// => undefined

app.set(F("title"), F("My Site"));
app.get(F("title"));
// => "My Site"
```

### [x] app.get()
Routes HTTP GET requests to the specified path with the specified callback functions.

#### Arguments

| Argument  | Description | Default | 
|---|---|---|
| path  | The path for which the middleware function is invoked; can be any of: | F("/") (root path) |
|   | A string representing a path. |   |
| callback  | Callback functions; can be: | None |
|   | - A middleware function. | |
|   | - A series of middleware functions (separated by commas).| |
|   | - A vector of middleware functions. |   |
|   | - A combination of all of the above. |   |
|   |   |   |
|   | You can provide multiple callback functions that behave just like middleware, except that these callbacks can invoke next('route') to bypass the remaining route callback(s). You can use this mechanism to impose pre-conditions on a route, then pass control to subsequent routes if there is no reason to proceed with the current route. |   |

For more information, see the [routing guide](https://github.com/lathoub/express/wiki/Routing).

Example

```cpp
app.get(F("/"), [](request &req, response &res, const NextCallback next) {
  res.send(F("GET request to homepage"));
})
```

### [x] app.listen()
Binds and listens for connections on the specified host and port. 

If port is omitted or is 0, the operating system will assign an arbitrary unused port, which is useful for cases like automated tasks (tests, etc.).

```cpp
#include <Express.h>
using namespace EXPRESS_NAMESPACE;

EXPRESS_CREATE_INSTANCE();

...
  app.listen(80, []() { LOG_I(F("Example app listening on port"), app.port); });
```

### [ ] app.METHOD()
### [ ] app.param()
### [ ] app.path()
### [ ] app.post()
### [ ] app.put()
### [ ] app.render()
### [ ] app.route()
### [ ] app.set()
### [ ] app.use()