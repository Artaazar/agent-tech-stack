# Installation

The convention needs a reader, a shared directory, and a project. A reader
can be a person or a coding agent that can read Markdown files. The convention
does not run code, load packages, install hooks, or enforce permissions.

## Try it in one session

Download and extract the repository, including hidden directories. Open its
root and give a file-reading agent the following task.

> Read TECH_STACK.md in this directory. Use the .tech directory beside it as
> the shared set. Treat examples/desktop-app and examples/centralized-vcs as
> separate project roots. For each, report the effective decisions and the
> source path of each decision. Identify the version control tool and who
> owns application startup. Do not edit files or install anything.

Check the result against the [example matrix](../examples/README.md).
No global instruction or .NET installation is needed for this trial.

## Use it across projects

1. Decide where the shared rules will live. Put [TECH_STACK.md](../TECH_STACK.md)
   and the adjacent [.tech directory](../.tech/) there. Preserve the dot in
   the directory name. Use a location the agent is permitted to read.
2. Review the four sample decisions before enabling them globally. Replace or
   remove choices that do not apply to your work. Leave the shared directory
   in place. If you have no shared decisions yet, you can keep a non-Markdown
   placeholder such as `.gitkeep` in it.
3. Copy the [instruction snippet](../templates/AGENTS.snippet.md) into your
   agent's effective instructions. Merge it with existing text. Replace the
   placeholder with the absolute path to the shared **file**, keeping the
   angle brackets around paths that contain spaces.
4. Add a `.tech/` directory at a project root only when that project needs
   a different choice or an additional responsibility.
5. Start a fresh session in the project. Ask the agent to list the exact files
   behind a decision before asking it to make changes.

For example, the link in the installed snippet might look like this on Windows.

```markdown
[stack rules](<C:/Engineering Standards/TECH_STACK.md>)
```

On macOS or Linux, use the actual absolute path on that machine.

```markdown
[stack rules](/opt/engineering-standards/TECH_STACK.md)
```

For a team with different checkout locations, keep machine-specific paths in
personal instructions. Version the common decisions together and the overrides
with their projects. Update the pointer whenever the shared checkout moves.

## Codex

Merge the snippet into the active global instruction file under `CODEX_HOME`
(default `~/.codex`). If a nonempty `AGENTS.override.md` exists there, Codex
uses it ahead of `AGENTS.md`. A project instruction can also provide the
pointer for a single project. Check which file Codex actually reads before
debugging the stack.

Codex discovers instruction files at session startup. The snippet tells it
how to find `.tech/`. The directory name alone has no special meaning to
Codex. See the [Codex instructions guide](https://developers.openai.com/codex/guides/agents-md/)
for discovery order, size limits, and project overrides.

## Other agents and restricted workspaces

Put the snippet in the tool's supported instruction source or supply it in
the task. If the agent can read only the target checkout, place a reviewed
copy of the shared pair under a subdirectory such as `standards/`. Point the
agent to `standards/TECH_STACK.md`. Its sibling `standards/.tech/` is the
shared set. The project root's `.tech/` still holds local decisions.

## Verify and remove

Ask for a read-only report with the current project root, selected tools,
source files, and any skipped sections. Try a second project to check for
leaks between roots. If the result is wrong, use the
[diagnostic cases](verification.md).

To disable this convention, remove just the snippet you installed and start
a fresh session. Keep project files if other users still rely on them.
Removing an override restores the shared decision on the next resolution.
Neither action changes installed dependencies.
