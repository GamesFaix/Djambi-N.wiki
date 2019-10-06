# Web Client
- Written using TypeScript and React
- Scripts require NPM and Webpack
- Using `http-server` to host in development
  - `npm install http-server -g`

# API
- Self-hosting .NET Core application
- Written in F# using Giraffe framework
- Requires .NET Core 2.1 SDK
- Linting requires FSharpLint installed as a global .NET CLI tool
  - `dotnet tool install -g dotnet-fsharplint`

# Database
- SQL Server Express or Developer Edition.
- SQL code sticks to ANSI constructs as much as possible, but in some cases T-SQL constructs are used. This should be avoided so vendors can be changed if needed later.
- TSQL compatabilty level is set to T-SQL 2014.

# Environment variables
- When running apps locally, you shouldn't need to create any system environment variables. The NPM script and .NET Core `launchsettings.json` files will set these.

# Build script
- Written with [Fake](https://fake.build/)
- You can install Fake by itself using the [official instructions](http://fake.build/fake-gettingstarted.html), or if using VS Code, it comes with the [Ionide F#](http://ionide.io/) plugin.
- In repository root, use the command `fake build -t <SomeTarget>`.
- Use `fake --list` to get a list of available targets.

# SQL Server configuration
- See https://blogs.msdn.microsoft.com/walzenbach/2010/04/14/how-to-enable-remote-connections-in-sql-server-2008/
- In SSMS, right click server in Object Explorer, select _Properties_ > _Connections_, make sure _Allow remote connections to this server_ is checked.
- In Sql Server Configuration Manager 
    - In _SQL Server Network Configuration_ > _Protocols for SQLSERVER_, make sure _TCP/IP_ is enabled.
    - Right click _TCP/IP_ > Select _Properties_, make sure _TCP Port_ is set to _1433_.
- Add inbound Windows Firewall rule to allow TCP on port 1433 within the Domain.
- Restart SQL service.

# Recommended IDE
- Visual Studio 2017
- Workloads
  - ASP.NET and web development
  - .NET Core cross-platform development
- Components
  - SQL Server Data Tools
  - F# language support
  - F# langauge support for web projects
- Extensions
  - `Whack Whack Terminal` to add IDE terminal window for running build scripts
  - `Markdown Editor` for updating documentation