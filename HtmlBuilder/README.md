# HtmlBuilder API & Usage Guide

## Overview
HtmlBuilder is a small C# helper library for programmatically composing HTML snippets or full documents. It exposes strongly-typed element classes that share a common interface, allowing you to nest elements, add table rows, and set attributes such as `class`, `style`, `href`, and raw text content.

* **Namespace:** `HtmlBuilder`
* **Entry point:** `HtmlBuilder.HtmlBuilder`
* **Output:** `override string ToString()` returns ready-to-serve HTML markup (including `<!DOCTYPE html>` and `<html>` boilerplate).

## Quick Start
```csharp
var builder = new HtmlBuilder.HtmlBuilder("Weekly Report");

builder.Body.Add(new H2Element { Text = "Summary" });
builder.Body.Add(new PElement { Text = "All systems operational." });

var table = new TableElement();
table.Add(new THeadElement("Metric", "Value"));

table.Add(new TBodyElement()
    .AddRow("Incidents", "0")
    .AddRow("Deployments", "3"));

builder.Body.Add(table);

// Render the final document
var html = builder.ToString();
```

## Core Building Blocks
### `HtmlBuilder.HtmlBuilder`
| Member | Description |
| --- | --- |
| `HtmlBuilder(string title)` | Creates a builder with a `<head>` block containing the provided title, UTF-8 meta tag, and a simple table style. |
| `Body` (`Body`) | The root body element. Add child elements to `Body` to populate the document. |
| `override string ToString()` | Returns the full HTML document (`<!DOCTYPE html>`, `<head>`, `<body>`, closing `</html>`). |

### `Body : HtmlBaseElement`
Represents the `<body>` element. Inherits all functionality of `HtmlBaseElement` and mainly serves as the root container for other elements.

### `HtmlBaseElement : IHtmlElement`
All concrete elements derive from this class.

| Member | Description |
| --- | --- |
| `string? Text` | Optional raw text inserted between the opening and closing tags. |
| `string? Class` | Optional CSS class attribute. |
| `string? Href` | Optional hyperlink attribute (useful for anchors). |
| `string? Style` | Inline styles appended to the opening tag. |
| `void Add(IHtmlElement element)` | Nests another element inside the current one. Calls can be chained fluently through the returned element reference. |
| `override string ToString()` | Recursively renders the element, its text, and its children.

> **Note:** `HtmlBaseElement` automatically injects `href`, `class`, and `style` attributes when their corresponding properties are non-empty.

### `IHtmlElement`
A single-method interface (`string ToString()`) implemented by all concrete elements. Implement this interface (or inherit from `HtmlBaseElement`) to add custom tags.

## Content Elements
All classes live in the `HtmlBuilder` namespace.

| Class | Tag | Notes |
| --- | --- | --- |
| `H2Element` | `<h2>` | Section headline. |
| `H4Element` | `<h4>` | Sub-headline. |
| `PElement` | `<p>` | Paragraph container. |
| `SpanElement` | `<span>` | Inline text span. |
| `StrongElement` | `<strong>` | Bold emphasis. |
| `PreElement` | `<pre>` | Preserves whitespace/monospaced text. |
| `AElement` | `<a>` | Set `Href` to target URL and `Text` for the link label. |
| `FigureElement` | `<figure>` | Defaults `Class = "table"` and `Style = "float:left;"` for quick table layouts. |

**Usage example:**
```csharp
builder.Body.Add(new PElement
{
    Text = "Visit the status page:",
    Class = "lead"
});

builder.Body.Add(new AElement
{
    Text = "Open dashboard",
    Href = "https://status.example.com",
    Style = "color:#0b5ed7;"
});
```

## Table Helpers
These components make it straightforward to build semantic tables.

| Class | Tag | Key API |
| --- | --- | --- |
| `TableElement` | `<table>` | Defaults `Style = "border-style:solid;width:110%"`. Add `THeadElement` and `TBodyElement` as children. |
| `THeadElement` | `<thead>` | Constructor accepts `params string[] heads` and automatically builds a header row of `<th>` cells. |
| `TBodyElement` | `<tbody>` | Provides `TBodyElement AddRow(params string[] values)` to append `<tr>` rows filled with `<td>` cells. Returns `this` for chaining. |
| `TrElement` | `<tr>` | Generic row container; typically created internally, but can be instantiated manually for advanced layouts. |
| `ThElement` | `<th>` | Column header cell. Set `Text` for the label. |
| `TdElement` | `<td>` | Data cell. Set `Text` or add nested elements. |

**Table example with custom rows:**
```csharp
var table = new TableElement();

table.Add(new THeadElement("Service", "Status", "Notes"));

table.Add(new TBodyElement()
    .AddRow("API", "OK", "No incidents")
    .AddRow("Worker", "Degraded", "Retries increased"));

var figure = new FigureElement
{
    // Wrap the table for optional floating layout
    Class = "metrics"
};

figure.Add(table);
builder.Body.Add(figure);
```
> Add any supporting captions or notes to the `FigureElement` before calling `figure.Add(table);` if you need additional context alongside the table.

## Composition Patterns
* **Chaining:** `Add` returns `void`, so keep references to elements you need to configure further.
* **Inline content:** Use `Text` for simple strings. For richer content, nest elements (`p.Add(new StrongElement { Text = "Important:" });`).
* **Attributes:** Set `Class`, `Style`, or `Href` before rendering. Attributes are skipped when null or empty.
* **Reusability:** Store configured elements in variables and add them to multiple parents if needed (remember each call adds another rendered copy).

## Extending the Library
Create new elements by inheriting `HtmlBaseElement` and supplying the desired tags.
```csharp
public class CodeBlockElement : HtmlBaseElement
{
    public CodeBlockElement() : base("<code>", "</code>") {}
}
```
You can compose more advanced helpers the same way `THeadElement` and `TBodyElement` do (e.g., constructors that pre-populate child nodes).

## Rendering & Output
Once all elements are assembled, call `HtmlBuilder.ToString()` to retrieve the full HTML document. You can write this string directly to disk, return it from an API, or embed it in emails.

```csharp
File.WriteAllText("report.html", builder.ToString());
```

That’s it—use these building blocks to declaratively compose any HTML structure your application needs.
