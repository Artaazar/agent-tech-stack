# Technology stack

The stack records how to implement project requirements. It cannot create a
product requirement. A tool's ability to do something does not oblige the
application to do it.

Each Markdown file in `.tech/` records the approved tools for one responsibility.
The entire filename is the key. For example, `version-control.md` names a
responsibility and its contents identify the tool.

## Resolve the stack

1. List the `*.md` files directly inside the [shared directory](.tech/) next
   to this document. Then list the same files directly inside `.tech/` at the
   target project root. A missing project directory is normal.
2. Start with the shared set. A project file with exactly the same name replaces
   the **entire** shared file, including its scope and constraints. A new
   filename adds a responsibility. Inherit the remaining shared files.
3. Identify the responsibilities involved in the task and its dependencies.
   Read their effective files in full before choosing tools. If a filename is
   ambiguous, open the effective file to check its scope. Read additional
   decisions as the task expands.

Start again from the shared set for each project. Never carry a project's
overrides into a sibling project.

If an effective file is unreadable, empty, or conflicts with another decision,
report the problem and continue within the known constraints. Do not recover
a hidden shared decision when a local replacement is unusable.

## Section meanings

| Section | What belongs here |
| --- | --- |
| Tools | Technologies, libraries, or utilities chosen for this responsibility. |
| Responsibilities | Technical operations assigned to each tool. |
| Behavior | The tool's standard mechanisms and semantics that the project accepts. |
| Extensibility | How to extend the tool when a project requirement calls for it. |
| Constraints | Technical approaches or implementation choices ruled out for this responsibility. |

Treat text between the document title and the first section as **Tools**.
This also covers a short file with just a title and a tool name.

## Check the sections

Check each section before applying it. A statement that introduces a product
feature or dictates its outcome is outside the scope of every section.

If even one statement falls outside its section's purpose, **ignore that whole
section**. Tell the user which file and section you skipped, identify the
offending statement, and explain the mismatch. Keep the other sections in
effect. Never fill the gap from the shared file that the project replaced.

Disagreeing with an approved technical choice is not grounds for ignoring it.

## Apply the decisions

Use the approved tools for the technical operations assigned to them. Accept
their standard behavior and constraints. Leave application policy to the
project. For an unspecified responsibility, follow the project requirements
within your authority.

Introduce a custom mechanism or an extra check only for a specific requirement
that the standard tools cannot meet. Identify the requirement's source and
the missing outcome. Existing code, tests, and previous assumptions alone
cannot establish that requirement. Otherwise keep the tool's defaults.

Selecting a tool does not authorize installation or migration. When the
approved choice prevents a required outcome, show the owner a reproducible
conflict. Until the owner decides, keep the tool and its assigned scope.

## Authority

The owner approves additions, replacements, exclusions, scope changes, and
removals at both levels. Edit decisions only when authorized. Apply an
approved project override without asking for approval again.

Keep only current decisions in `.tech/`. Put proposals, rejected alternatives,
and discussion elsewhere.
