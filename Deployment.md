You can use the `micro` CLI for `npm start`:

```json
{
  "name": "my-microservice",
  "dependencies": {
    "micro": "x.y.z"
  },
  "main": "microservice.js",
  "scripts": {
    "start": "micro"
  }
}
```

Then simply run `npm start`!

#### Port based on environment variable

When you want to set the port using an environment variable you can use:

```
micro -p $PORT
```

Optionally you can add a default if it suits your use case:

```
micro -p ${PORT:-3000}
```

`${PORT:-3000}` will allow a fallback to port `3000` when `$PORT` is not defined