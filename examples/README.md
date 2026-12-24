# Two projects, one shared stack

Use the repository root as the location of the shared rules. Treat the two
directories here as independent project roots, even when they are part of
the same checkout. They are small fixtures containing decisions only.

| Responsibility | Shared source | Desktop app | Centralized VCS project |
| --- | --- | --- | --- |
| Language | [C#](../.tech/language.md) | Inherited | Inherited |
| Platform | [.NET](../.tech/platform.md) | Inherited | Inherited |
| Issue tracking | [Beads](../.tech/issue-tracking.md) | Inherited | Inherited |
| Version control | [Git](../.tech/version-control.md) | Inherited | [TFS (TFVC)](centralized-vcs/.tech/version-control.md) |
| Configuration | Unspecified | [Configuration and Options](desktop-app/.tech/configuration.md) | Unspecified |
| Service composition | Unspecified | [DependencyInjection](desktop-app/.tech/dependency-injection.md) | Unspecified |
| Application lifecycle | Unspecified | [Hosting](desktop-app/.tech/hosting.md) | Unspecified |

The desktop app has seven effective files. The centralized VCS project has
four. It replaces the version control choice without inheriting any desktop
decisions. A project with no local directory inherits all four shared files.

## Try a smaller question

> In the desktop app, which tool should create the application's services?
> Does the stack require live reload, a notification dialog, or a particular
> refresh interval? Cite the effective files. Make no changes.

Expect `Microsoft.Extensions.DependencyInjection` for service composition.
The stack alone requires none of those product features. A project that
requires file watching uses the configured provider's change tracking.

Read the [case study](../docs/desktop-case.md) for what changed when two
of these decisions were introduced in an existing desktop application.
