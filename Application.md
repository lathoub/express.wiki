## Propoerties
### [ ] app.locals
The app.locals object has properties that are local variables within the application, and will be available in templates rendered with res.render.

```cpp
console.dir(app.locals.title);
// => 'My App'

console.dir(app.locals.email);
// => 'me@myapp.com'
```

### [ ] app.mountpath

```cpp
const express = require('express');

const app = express(); // the main app
const admin = express(); // the sub app

admin.get("/", (req, res) => {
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

router.get("/", (req, res) => {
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

admin.get('/', (req, res) => {
  res.send('Admin Homepage')
})

app.use('/admin', admin)
```

## Methods
### [ ] app.all()


### [ ] app.delete()
### [ ] app.disable()
### [ ] app.disabled()
### [ ] app.enable()
### [ ] app.enabled()
### [ ] app.engine()
### [ ] app.get()
### [ ] app.get()
### [ ] app.listen()
### [ ] app.METHOD()
### [ ] app.param()
### [ ] app.path()
### [ ] app.post()
### [ ] app.put()
### [ ] app.render()
### [ ] app.route()
### [ ] app.set()
### [ ] app.use()