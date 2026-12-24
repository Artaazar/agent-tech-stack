# Agent Tech Stack

Give coding agents a shared set of technology decisions and let each project
override just the choices it owns. The entire convention fits in
[one rules file](TECH_STACK.md), a directory of Markdown decisions, and a
[short instruction](templates/AGENTS.snippet.md).

## A small example

Imagine asking an agent to use the standard .NET configuration libraries.
It does. It also constructs the options factory, monitor, and cache by hand.
You expected a Generic Host to manage the application. Where did you tell
the agent who owns service composition and startup?

In one WPF project, these two local files made those choices explicit.

**[`.tech/dependency-injection.md`](examples/desktop-app/.tech/dependency-injection.md)**

```markdown
# Dependency injection and service composition

Microsoft.Extensions.DependencyInjection
```

**[`.tech/hosting.md`](examples/desktop-app/.tech/hosting.md)**

```markdown
# Application infrastructure and lifecycle

Microsoft.Extensions.Hosting
```

On the next review, the agent introduced a Generic Host, moved service
registration to the application entry point, and found a startup bug. The
[case study](docs/desktop-case.md) covers the test that caught it and the
limits of the experiment.

## Try it now

Open this repository in a coding agent that can read local files. Paste this
prompt without changing any global settings.

> Read TECH_STACK.md. Treat examples/desktop-app and examples/centralized-vcs
> as separate project roots. For each project, identify the version control
> tool and the tool responsible for application startup. Cite the file behind
> each decision. Keep this read-only.

Expect Git and Hosting in the desktop app. The second project uses TFVC and
leaves startup unspecified. Check the [full answer](examples/README.md).

## How it works

```text
shared/                         project/
  TECH_STACK.md                  .tech/
  .tech/                           version-control.md   replaces Git
    language.md                    hosting.md           adds a decision
    platform.md
    version-control.md
    issue-tracking.md
```

The filename is the key. Start with the shared files, replace matching
files in full, and add project-only files. Read only the effective decisions
relevant to the task. Recompute the set when switching projects.

**The stack decides how to implement a requirement.** Selecting a file
watcher does not require live reload. Selecting a host does not authorize
a migration. A section that introduces product behavior must be skipped
and reported. The remaining sections stay in force.

## Adopt it

1. Copy [TECH_STACK.md](TECH_STACK.md) and the [shared decisions](.tech/)
   to a location your agent can read. Review the included C#, .NET, Git,
   and Beads choices before using them as defaults.
2. Merge the [instruction snippet](templates/AGENTS.snippet.md) into your
   agent instructions and set the absolute path to the rules file.
3. Put additional or replacement decisions in the project's `.tech/`.
   Start a fresh session and verify which files the agent uses.

This is a Markdown convention. It requires no runtime, service, or package
installation. Enforcement depends on the reader. Use your existing tests
and review process to check outcomes.

| Guide | What it covers |
| --- | --- |
| [Installation](docs/installation.md) | Codex, other agents, team setups, restricted workspaces, removal |
| [Rules for agents](TECH_STACK.md) | File selection, section boundaries, authority, conflicts |
| [Writing decisions](docs/authoring.md) | Short and detailed files, product requirements, local overrides |
| [Examples](examples/README.md) | Shared defaults, project additions, complete replacements |
| [Verification](docs/verification.md) | Read-only checks, invalid sections, troubleshooting |
| [Desktop case study](docs/desktop-case.md) | The architecture change and its regression test |

## License

[MIT + NO CLAUDE License (MITNC-1.0)](LICENSE).
This is a source-available project. The [license text](LICENSE) defines the
excluded parties and the conditions for use and redistribution.
