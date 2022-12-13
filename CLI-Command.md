Ryft Provides some nice CLI commands to easily create boilerplates, do migrations, etc

## Command: Migrator
migrates the database. pass in -fresh for a clean database table, and -seed to run seeders
| Key          | Value                                                                                         |
|--------------|-----------------------------------------------------------------------------------------------|
| Params       | `-fresh` _(optional)_ `-seed` _(optional)_`                                                   |
| Descriptions | migrate the database. pass in `-fresh` for a clean database table, and `-seed` to run seeders |
| Usage        | `go run entrypoint.go migrate -fresh -seed`                                                   |

## Command: Maker
RyFt Provides some convenient file generators for you to use

### Make: Controller
| Key          | Value                                                                                                                    |
|--------------|--------------------------------------------------------------------------------------------------------------------------|
| Params       | make controller `<controllerName>` `<handlerName>`                                                                       |
| Descriptions | Make a controller with handler. If the controller folder exists, it will be skipped and only the handler will be created |
| Usage        | `go run enterypoint.go make controller UserController UserHandler`                                                       |
