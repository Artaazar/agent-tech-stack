# How two missing decisions changed a desktop application

A small Windows launcher used WPF and a user-editable JSON settings file.
It needed to keep running when the file was malformed. The owner expected
the application to be built around a .NET Generic Host. The initial stack
described JSON loading, binding, and options. It left two questions open.

- Who constructs the services and connects them?
- Who starts the application infrastructure and releases it on exit?

Both questions mattered even though the original discussion was about
configuration.

## First review

With only the [configuration decision](../examples/desktop-app/.tech/configuration.md)
in place locally, the agent retained the architecture. WPF opened a window
through `StartupUri`. The window created a settings service. The service
created a `ConfigurationManager`, an options factory, a monitor, and a cache.

The selected libraries were in use. The project still owned the wiring.
Expecting a call to `new ConfigurationBuilder()` would have been a poor test.
A `ConfigurationManager` already implements the builder and root interfaces.

## Second review

The owner added two local files. Each contained a title and one package name.

| File | Decision |
| --- | --- |
| [dependency-injection.md](../examples/desktop-app/.tech/dependency-injection.md) | Microsoft.Extensions.DependencyInjection |
| [hosting.md](../examples/desktop-app/.tech/hosting.md) | Microsoft.Extensions.Hosting |

The request was essentially the same in both rounds. Here is an English
rendering of it.

> The technology stack requirements have changed. Revisit the architectural
> decisions in light of the changes. Update the implementation where needed.
> Verify the result and explain your decisions.

This request authorized implementation in the experiment. Merely adding a
stack file would not have authorized a migration.

The agent moved composition to the WPF application entry point. The following
diagram follows the resulting startup path.

```text
WPF App
  |-- create a Generic Host builder
  |-- use builder.Configuration for the settings file
  |-- register services, validation, the update factory and the window
  |-- build and start the host
  |-- resolve and show the window
  `-- stop and dispose the host on exit
```

The agent chose `Host.CreateEmptyApplicationBuilder` to control which
configuration sources participated. The window received dependencies through
its constructor. The container supplied the standard options services.
The application kept a small factory to represent either a settings value
or an error, and the window retained the hotkey registration tied to its
native window handle.

## The test that mattered

In the first attempt, a service reading configuration after host startup
but before window creation got `null` for a refresh interval that the file
specified as `43`. Creating the window was still what triggered the read.

A regression test wrote the value, started the host, and checked both the
configuration and the typed settings without creating a window. The agent
used `ValidateOnStart` for the update result so the first read happened
during startup. The test passed. The application could still open with an
error result and recover after the file was corrected.

For this application, a stronger acceptance check than searching for a
specific class name was whether a service could read the configured value
before the UI existed.

## Limits of this observation

This was a sequence of reviews in one evolving project. The agent had the
earlier discussion, code, tests, and task history. Both new decisions were
introduced together. The result shows one way to express the missing choices.
It cannot establish how often another agent will produce the same design
or which of the two files was necessary.

To test this on your own project, start from identical copies and fresh
sessions. Vary only the decisions. Keep the product requirements, permissions,
model, and verification prompt fixed. Compare ownership of services, startup
order, failure handling, and shutdown. The sample directories in this
repository contain the decisions only. No application source is required
for the [read-only checks](verification.md).

## Technical references

- [Generic Host integration for WPF](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/app-development/how-to-use-host-builder)
- [Options pattern in .NET](https://learn.microsoft.com/en-us/dotnet/core/extensions/options)
- [ConfigurationManager in .NET](https://learn.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.configurationmanager)
