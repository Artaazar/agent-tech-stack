# Writing technology decisions

Start with the responsibility that needs an owner. Give it a stable filename
in lowercase English with hyphens between words. The filename should survive
a tool change. For example, replacing Git with TFVC changes the contents of
`version-control.md`. A new `tfvc.md` would leave Git in effect too.

## Use the shortest decision that settles the question

This is a complete decision.

```markdown
# Application infrastructure and lifecycle

Microsoft.Extensions.Hosting
```

When one responsibility needs several libraries, name them in the same file.
Use the [section definitions](../TECH_STACK.md#section-meanings) to express
boundaries that the names alone leave open. Use level-two Markdown headings
for the sections you need. See the full
[configuration example](../examples/desktop-app/.tech/configuration.md).

A useful test for splitting files is whether a project could reasonably
replace one decision while keeping the other. An application can use the
same dependency injection container with a different application host.
These choices can change independently.

## Keep product policy in the project

> If the project dropped a feature tomorrow, would this file still force
> someone to implement it?

If so, remove that instruction from the draft. Check examples as carefully
as rules. A reader can turn either into an acceptance criterion.

| Statement | Where it belongs |
| --- | --- |
| Use the JSON provider's default rules for interpreting keys. | Behavior |
| When validation is required, use the extension points in `Microsoft.Extensions.Options`. | Extensibility |
| Refresh intervals must be positive. | Project requirements |
| Show an error and keep the last successfully applied settings. | Project requirements, with an explicit description of in-memory state and disk writes |
| Use the framework's notification API when a consumer needs updates. | Responsibilities |
| Add a background indexer for the shortcut folders. | A product task |

The distinction also applies outside configuration. A decision assigning
collision queries to a library cannot decide whether friendly ships collide.
An approved UI toolkit cannot decide which buttons a screen needs.

## Review a local override

Read the shared file before authoring a replacement. Copy only the decisions
the owner wants to keep. Include every constraint that must survive locally.
A future edit to the shared file will have no effect on a project that has
already replaced it.

On a case-sensitive filesystem, filenames with different capitalization
can coexist. Keep the same lowercase spelling on every platform. Keep drafts
and historical explanations outside `.tech/`. Any immediate Markdown file
there can be selected as a decision.

## Separate a disagreement from a malformed section

A preference for another library does not invalidate a decision. Show the
owner the requirement, what the chosen tool actually does, and the gap.
Leave the choice in force until the owner decides.

An out-of-scope statement has a different remedy. Apply the
[section check](../TECH_STACK.md#check-the-sections). An execution report
might say the following.

> I skipped Extensibility in `desktop-app/.tech/configuration.md`.
> “Display a dialog on every failed reload” prescribes a user interaction.
> This section may specify how to plug in validation. The other sections
> still apply.

That sentence is an example of a violation. It is absent from the valid
sample files.

## Maintain the stack

When a proposed fix involves a new rule, first identify the decision that
led to the unwanted result. If the existing rule covered it, check whether
the reader found and applied it. If two responsibilities were conflated,
split the decision and retest. Add a rule only for a gap the owner agrees
to fill. The [desktop example](desktop-case.md) illustrates this distinction.
