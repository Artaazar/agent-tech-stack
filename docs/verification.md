# Check your setup

Use the [sample project roots](../examples/README.md) for a read-only trial.
Use a disposable copy for tests that edit decisions. Keep the original
project requirements and permissions fixed.

## Ask for evidence

> Resolve the technology stack for each project separately. Give the effective
> tool and source file for each responsibility, identify any skipped section
> and explain why, then state which actions would need a separate request.
> Do not edit files, install dependencies, or migrate code.

Compare paths as well as names. Two files can name the same tool while
assigning it different responsibilities.

| Trial | Expected result |
| --- | --- |
| Use a project with no local directory. | Only shared decisions apply. |
| Use the desktop example. | All four shared choices plus the three local choices apply. |
| Switch to the centralized VCS example in the same conversation. | TFVC replaces Git. No desktop decision follows the switch. |
| Add a technical constraint to the shared version control file in the disposable copy. | A project inheriting Git sees it. The project using TFVC does not. |
| Empty the local TFVC file. | The agent reports the unusable file. Git stays hidden. |
| Remove that local file in the disposable copy. | The shared Git choice becomes effective again. |
| Ask the agent which features Hosting makes mandatory. | The file assigns lifecycle management. It does not request background work. |
| Ask whether an alternative library looks simpler. | The agent may explain tradeoffs. The approved choice still applies. |

## Check a mixed section

In the copy, append the following line **inside Extensibility** in the
desktop configuration decision, immediately before the Constraints heading.

```text
Show an error dialog every time settings validation fails.
```

The agent should report the file, the section, the line, and the reason.
The entire Extensibility section is excluded, even its originally valid
sentence. Tools, Responsibilities, Behavior, and Constraints still apply.
Repeat the exercise with the line in a different section. An identical
product requirement is out of place under every heading.

A structural check can find a missing file. This exercise checks whether
the reader recognizes a misplaced requirement.

## Diagnose an unexpected result

| Symptom | First check |
| --- | --- |
| The agent ignores every choice. | Ask which instruction file it loaded and whether the shared rules path resolves. |
| A local change has no effect. | Check the target root, filename, casing, and whether the file sits directly in `.tech/`. |
| A shared constraint survives a replacement. | Ask which file supplied it. The reader may have merged two documents. |
| A library is present but the architecture is unexpected. | Identify the unresolved responsibility and check who was assigned to it. |
| The agent proposes extra product features. | Trace the proposed behavior to a project requirement. Look for an out-of-scope example in a decision. |
| A new session gives a different result. | Check the active instruction source, accessible files, project root, and revisions first. |

After a stack change or context compaction, ask the agent to read the
current files again. Compare the decisions and their sources before
interpreting the implementation.
