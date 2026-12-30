# CLAUDE.md

A .NET library (`net8.0` and `net10.0`) that builds a self-contained HTML report through a fluent API.
`README.md` covers use. Read `RELEASE.md` before releasing.

## Commands

```bash
dotnet build
dotnet test
dotnet test --filter "FullyQualifiedName~GeneratorTests.AddParagraph"
dotnet test --filter "TestCategory=Chart"
dotnet run --project ConsoleTest         # writes sample reports to check by eye
```

## Rules

- Encode every string from the caller with `HtmlHelpers.Enc()` before it goes into the HTML, to prevent XSS. Add a test
  for it with each new method.
- Reports stay self-contained: embedded CSS, inline SVG charts, no JavaScript. The library has no runtime dependencies.
- `Generator` is the only way in for callers. The renderers stay `internal`, and every `Add*` method returns `this`.
- Prefer overloads to default parameters in new public methods. XML docs on all public members.
- Tests use MSTest with AwesomeAssertions, not FluentAssertions, and a `[TestCategory]` for the feature area.
- British English in comments and docs.
