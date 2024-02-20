# Protocol

## Test code

```
http 127.0.0.1:5555/hello client_name=test type=Ready
http 127.0.0.1:5555/hello client_name=test from=1 to=100 result=100 type=Solved
```

## Json

### Get new task

```
POST 127.0.0.1:5555/hello
{ "client_name"="<CLIENT_NAME>", "type" = "Ready" }
```

### Report a solved task

```
POST 127.0.0.1:5555/hello
{ "client_name"="<CLIENT_NAME>", "type" = "Solved", "from": 1, "to": 100, "result": "100" }
```
