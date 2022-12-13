# CLI commands in RyFT Framework, a golang web framework

## migrate
### params:
-fresh (optional)
-seed (optional)

### description:
migrate the database. pass in -fresh for a clean database table, and -seed to run seeders

### usage:
```
go run entrypoint.go migrate -fresh -seed
```

## Make controller
### params:
make controller <controllerName> <handlerName>

### description:
Make a controller with handler. If the controller folder exists, it will be skipped and only the handler will be created

### example usage:
```
go run enterypoint.go make controller UserController UserHandler
```