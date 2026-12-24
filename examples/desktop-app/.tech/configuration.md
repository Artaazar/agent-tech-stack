# Application configuration

## Tools

- `Microsoft.Extensions.Configuration`
- `Microsoft.Extensions.Options`

## Responsibilities

Use `Microsoft.Extensions.Configuration` to read JSON and bind values to
typed settings. Use `Microsoft.Extensions.Options` to obtain current settings.

If the project requires watching the file, use the built-in change tracking
in `Microsoft.Extensions.Configuration`. If consumers need change notifications,
use `Microsoft.Extensions.Options`.

## Behavior

Accept the standard .NET JSON provider and binder rules for keys and values.

## Extensibility

When the project requires settings validation, use the extension points in
`Microsoft.Extensions.Options`.

## Constraints

Do not parse JSON a second time. Without a separate project requirement,
do not impose an extra schema or tighten the .NET rules for key casing
and value representation.
