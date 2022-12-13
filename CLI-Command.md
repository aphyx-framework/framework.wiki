# CLI commands in RyFT Framework, a golang web framework

## Command: Migrate
| name       | params                             | description                                                                                               | usage                                              |
|------------|-------------------------------------|-----------------------------------------------------------------------------------------------------------|---------------------------------------------------|
| migrate    | -fresh (optional), -seed (optional) | migrate the database. pass in -fresh for a clean database table, and -seed to run seeders                 | `go run entrypoint.go migrate -fresh -seed`       |

