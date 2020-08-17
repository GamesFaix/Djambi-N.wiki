## Deploying locally

- Ensure Docker is installed.
- Run `docker-compose up` to create containers that will run the DB, API, and web server.
- Once the SQL container is started, create the database.
  - Open PowerShell in `Djambi-N/api/api.db.model/`
  - Run `./docker-sql-migrate.ps1`
- Visit `localhost:8080` in a browser.

## Tech stack

- Web client built using TypeScript, React, Redux, Webpack, LESS.
- API built using F# and ASP.NET Core.
- Database is SQL Server, defined used the Entity Framework Core _Code First_ approach.
- Docker used for containers.
- FAKE used for non-container build script.

## Environment variables

- When running apps locally, you shouldn't need to create any system environment variables. The NPM script and .NET Core `launchsettings.json` files will set these.

## Build script

- Written with [Fake](https://fake.build/)
- You can install Fake by itself using the [official instructions](http://fake.build/fake-gettingstarted.html), or if using VS Code, it comes with the [Ionide F#](http://ionide.io/) plugin.
- In repository root, use the command `fake build -t <SomeTarget>`.
- Use `fake --list` to get a list of available targets.

## SQL Server configuration (if not running in container)

- See https://blogs.msdn.microsoft.com/walzenbach/2010/04/14/how-to-enable-remote-connections-in-sql-server-2008/
- In SSMS, right click server in Object Explorer, select _Properties_ > _Connections_, make sure _Allow remote connections to this server_ is checked.
- In Sql Server Configuration Manager
  - In _SQL Server Network Configuration_ > _Protocols for SQLSERVER_, make sure _TCP/IP_ is enabled.
  - Right click _TCP/IP_ > Select _Properties_, make sure _TCP Port_ is set to _1433_.
- Add inbound Windows Firewall rule to allow TCP on port 1433 within the Domain.
- Restart SQL service.