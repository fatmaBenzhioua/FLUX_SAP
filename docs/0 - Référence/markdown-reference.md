# Markdown Writer's Reference

This document lists every markdown feature supported by **flux-cx** when converting
Markdown to Confluence Storage Format (CSF). Use it as a reference when writing
markdown pages.

---

## 1. Page Structure

### Frontmatter

Every page starts with an optional YAML frontmatter block:

```yaml
---
page_id: "123456789"
title: My Page Title
---
```

| Field     | Required | Description                                                    |
|-----------|----------|----------------------------------------------------------------|
| `page_id` | No       | Confluence page ID. Assigned automatically on first upload.    |
| `title`   | No       | Page title. Falls back to the filename slug if omitted.        |

The body content starts immediately after the closing `---`.

### File Naming

- The root page of a workspace must be named `index.md`.
- Subpages use any filename — the slug (filename without `.md`) becomes the default title.
- Subdirectories create child pages. A directory with children should contain an `index.md` for its own content.

---

## 2. Text Formatting

| Syntax                   | Renders as        | Confluence element      |
|--------------------------|-------------------|-------------------------|
| `**bold**`               | **bold**          | `<strong>`              |
| `*italic*`               | *italic*          | `<em>`                  |
| `***bold italic***`      | ***bold italic*** | `<em><strong>`          |
| `~~strikethrough~~`      | ~~strikethrough~~ | `<del>`                 |
| `` `inline code` ``      | `inline code`     | `<code>`                |
| `==highlighted==`        | highlighted       | yellow background span  |
| `~subscript~`            | subscript         | `<sub>`                 |
| `^superscript^`          | superscript       | `<sup>`                 |
| `<ins>underline</ins>`   | underline         | `<u>`                   |

**Notes:**
- `==highlight==` uses a preprocessing pass. It does not work inside code blocks.
- `~subscript~` uses single tildes. Double tildes `~~` are strikethrough (GFM).
- `^superscript^` must not contain spaces.

---

## 3. Headings

```markdown
# Heading 1
## Heading 2
### Heading 3
#### Heading 4
##### Heading 5
###### Heading 6
```

All six levels are supported. They render as `<h1>` through `<h6>`.

---

## 4. Paragraphs & Line Breaks

Paragraphs are separated by blank lines.

A **soft line break** (single newline) renders as a space — the text continues on
the same line.

A **hard line break** (two trailing spaces + newline) renders as `<br />`.

---

## 5. Lists

### Unordered List

```markdown
- Item one
- Item two
  - Nested item
- Item three
```

### Ordered List

```markdown
1. First item
2. Second item
3. Third item
```

The starting number is preserved: `3. Start here` produces `<ol start="3">`.

### Task List (Checkboxes)

```markdown
- [ ] Incomplete task
- [x] Completed task
- [ ] Another pending task
```

Renders as a Confluence task list with status indicators. Task body supports inline
formatting (bold, italic, code, etc.).

> **Limitation:** A list is either entirely a task list or entirely a regular list,
> based on the first item.

---

## 6. Links

### External Link

```markdown
[Link text](https://example.com)
[Link text](https://example.com "Optional title")
```

### Autolink

```markdown
<https://example.com>
<user@example.com>
```

### Reference Link

```markdown
[Link text][ref-id]

[ref-id]: https://example.com
```

### Relative Page Link

```markdown
[Sibling page](./sibling-page.md)
[Parent page](../other/page.md)
[With anchor](./page.md#section-heading)
```

Relative `.md` paths are resolved to full Confluence page URLs during upload.
If the target page is not found in the workspace catalog, the raw path is preserved.

### Anchor Link

```markdown
[Jump to section](#heading-text)
```

Rendered as a standard `<a href="#heading-text">` link.

### Attachment Link

```markdown
[Download spec](./docs/specification.pdf)
[See data](./data/export.xlsx)
```

Non-`.md` relative paths are resolved as Confluence attachment links
(`<ac:link><ri:attachment>`).

---

## 7. Images

### External Image (URL)

```markdown
![Alt text](https://example.com/image.png)
![Alt text](https://example.com/image.png "Optional title")
```

Renders as `<ac:image>` with `<ri:url>`. The alt text becomes a caption.

### Relative Image (Attachment)

```markdown
![Architecture diagram](./images/architecture.png)
```

Resolved as a Confluence attachment image (`<ri:attachment>`).

### Draw.io Image Link

```markdown
![Diagram description](./figures/my-diagram.drawio)
```

Automatically detected by the `.drawio` extension and rendered as a Confluence
draw.io macro (macro mode) or an image (image mode), depending on workspace config.

---

## 8. Tables

```markdown
| Column A | Column B | Column C |
|----------|----------|----------|
| Cell 1   | Cell 2   | Cell 3   |
| Cell 4   | Cell 5   | Cell 6   |
```

- GFM table syntax is fully supported.
- Cells can contain inline formatting (bold, italic, code, etc.).
- Column alignment markers (`:---`, `:---:`, `---:`) are accepted but not rendered
  in Confluence.

---

## 9. Code Blocks

### Fenced Code Block

````markdown
```python
def hello():
    print("Hello, world!")
```
````

The language is mapped to Confluence's supported code macro languages. See the
[language mapping table](#supported-code-languages) below.

### Indented Code Block

```markdown
    // Indented by 4 spaces
    var x = 42;
```

Rendered as a code macro with no language.

### Raw CSF Passthrough

Use the `csf` or `confluence` language to inject raw Confluence Storage Format:

````markdown
```csf
<ac:structured-macro ac:name="info" ac:schema-version="1">
  <ac:rich-text-body><p>This is a Confluence info panel.</p></ac:rich-text-body>
</ac:structured-macro>
```
````

The content is emitted verbatim — no escaping, no wrapping.

### Supported Code Languages

| Markdown identifier(s)                | Confluence language |
|---------------------------------------|---------------------|
| `bash`, `sh`, `shell`, `zsh`, `dockerfile`, `makefile` | `bash` |
| `c`                                   | `c`                 |
| `c#`, `csharp`                        | `c#`                |
| `c++`, `cpp`                          | `cpp`               |
| `css`                                 | `css`               |
| `dart`                                | `dart`              |
| `diff`                                | `diff`              |
| `elixir`                              | `elixir`            |
| `erl`, `erlang`                       | `erl`               |
| `go`, `golang`                        | `go`                |
| `groovy`                              | `groovy`            |
| `haskell`                             | `haskell`           |
| `html`                                | `html`              |
| `java`                                | `java`              |
| `javascript`, `js`, `jsx`             | `js`                |
| `json`                                | `json`              |
| `kotlin`                              | `kotlin`            |
| `lua`                                 | `lua`               |
| `objective-c`, `objectivec`           | `objc`              |
| `perl`                                | `perl`              |
| `php`                                 | `php`               |
| `powershell`                          | `powershell`        |
| `py`, `python`                        | `py`                |
| `r`                                   | `r`                 |
| `ruby`                                | `ruby`              |
| `rust`                                | `rust`              |
| `sass`                                | `sass`              |
| `scala`                               | `scala`             |
| `scss`                                | `scss`              |
| `sql`                                 | `sql`               |
| `swift`                               | `swift`             |
| `ts`, `tsx`, `typescript`             | `typescript`        |
| `vb`, `vbnet`                         | `vb`                |
| `xml`                                 | `xml`               |
| `yaml`, `yml`                         | `yaml`              |
| `markdown`, `none`, `plain`, `plaintext`, `toml` | `none`   |
| `text`, `txt`, `http`                 | `text`              |

Unknown languages are passed through as-is (Confluence ignores unsupported names).

---

## 10. Blockquotes

```markdown
> This is a blockquote.
>
> It can span multiple paragraphs.
>
> > Nested blockquotes are supported.
```

> **Note:** Blockquotes starting with `> [!NOTE]` are treated as GitHub Alerts
> (see [Admonitions](#11-admonitions--panels)).

---

## 11. Horizontal Rules

```markdown
---
```

Also `***` or `___`. Renders as `<hr />`.

---

## 12. Admonitions / Panels

Admonitions render as Confluence panel macros (info, note, warning, tip).

### MkDocs-style Admonitions

```markdown
!!! note "Optional Title"
    Body content goes here. Must be indented by 4 spaces or a tab.

    Supports full markdown: **bold**, `code`, lists, etc.
```

Available types:

| Type      | Confluence macro |
|-----------|------------------|
| `note`    | `note`           |
| `info`    | `info`           |
| `warning` | `warning`        |
| `tip`     | `tip`            |

If a title is provided, it appears as a bold paragraph at the top of the panel.

### Collapsible Admonitions

```markdown
??? note "Click to expand"
    This content is hidden until the user clicks.
```

Uses the `???` prefix instead of `!!!`. Renders as a Confluence `expand` macro
with the title as the expand label.

### GitHub Alerts

```markdown
> [!NOTE]
> This is an informational note.

> [!TIP]
> A helpful tip for the reader.

> [!IMPORTANT]
> Critical information to pay attention to.

> [!WARNING]
> Something that could cause problems.

> [!CAUTION]
> Irreversible or dangerous action.
```

Mapping:

| Alert        | Confluence macro |
|--------------|------------------|
| `[!NOTE]`    | `info`           |
| `[!TIP]`     | `tip`            |
| `[!IMPORTANT]`| `note`          |
| `[!WARNING]` | `warning`        |
| `[!CAUTION]` | `warning`        |

---

## 13. Collapsible Sections

### Using HTML `<details>`

```html
<details>
<summary>Click to expand</summary>

Hidden content here. Supports full markdown.

- List items
- **Bold text**

</details>
```

Renders as a Confluence `expand` macro. The `<summary>` text becomes the expand
label. If no `<summary>` is present, no label is shown.

### Using Collapsible Admonitions

See `???` syntax in [Admonitions](#11-admonitions--panels) above.

---

## 14. Diagrams

### Overview

Diagrams can be defined in two ways:
1. **Fenced code blocks** — diagram source inline in the markdown
2. **Image links** — reference to an external diagram file (`.drawio`, `.mmd`, `.puml`)

### Rendering Modes

Each diagram language can be configured to one of three modes:

| Mode    | Description                                                   |
|---------|---------------------------------------------------------------|
| `code`  | Renders as a code block (source visible, no diagram)          |
| `macro` | Emits a Confluence marketplace plugin macro (requires plugin) |
| `image` | Renders to an image via Kroki and uploads as attachment        |

The mode is configured per-language in `workspace.yaml` (see [Workspace Configuration](#20-workspace-configuration)).

### Fenced Code Block Diagrams

#### Mermaid

````markdown
```mermaid
graph TD
    A[Start] --> B{Decision}
    B -->|Yes| C[Action]
    B -->|No| D[End]
```
````

#### PlantUML

````markdown
```plantuml
@startuml
Alice -> Bob: Hello
Bob --> Alice: Hi!
@enduml
```
````

#### Other Diagram Languages

Any of the 29+ supported languages can be used as the code fence language.
See the [full language table](#supported-diagram-languages) below.

### Per-Block Directives

Override the default mode, name, or format for a single diagram using an HTML
comment before the code fence:

````markdown
<!-- yaml:
name: my-architecture
mode: image
format: png
width: 800px
-->
```mermaid
graph TD
    A --> B
```
````

Available directive fields:

| Field    | Description                                            |
|----------|--------------------------------------------------------|
| `name`   | Attachment filename (without extension). Auto-generated if omitted. |
| `mode`   | `code`, `macro`/`plugin`, or `image`                   |
| `format` | `svg` or `png` (image mode only)                       |
| `width`  | Display width, e.g. `800px`                            |

> **Tip:** Always use HTML comments for directives. They are invisible in GitHub
> preview and don't break diagram preview tools.

### File-Based Diagrams

Reference diagram files as images:

```markdown
![Description](./figures/my-diagram.drawio)
![Flow chart](./diagrams/flow.mmd)
![Sequence](./diagrams/sequence.puml)
```

Supported file extensions:

| Extension       | Type     |
|-----------------|----------|
| `.drawio`       | Draw.io  |
| `.drawio.xml`   | Draw.io  |
| `.drawio.png`   | Draw.io (embedded XML extracted in macro mode) |
| `.drawio.svg`   | Draw.io (embedded XML extracted in macro mode) |
| `.mmd`, `.mermaid` | Mermaid |
| `.puml`, `.plantuml` | PlantUML |

### Supported Diagram Languages

#### Marketplace plugins (macro mode available)

| Language   | File ext  | Macro name      | Default format |
|------------|-----------|-----------------|----------------|
| `mermaid`  | `.mmd`    | `mermaid-cloud` | svg            |
| `plantuml` | `.puml`   | `plantumlcloud` | svg            |
| `drawio`   | `.drawio` | `drawio`        | png            |

#### Kroki-rendered languages (image mode only)

| Language      | File ext       | Default format | Notes                  |
|---------------|----------------|----------------|------------------------|
| `blockdiag`   | `.blockdiag`   | svg            |                        |
| `seqdiag`     | `.seqdiag`     | svg            |                        |
| `actdiag`     | `.actdiag`     | svg            |                        |
| `nwdiag`      | `.nwdiag`      | svg            |                        |
| `packetdiag`  | `.packetdiag`  | svg            |                        |
| `rackdiag`    | `.rackdiag`    | svg            |                        |
| `bpmn`        | `.bpmn`        | svg            |                        |
| `bytefield`   | `.bytefield`   | svg            |                        |
| `c4`          | `.c4puml`      | svg            | C4 architecture model  |
| `d2`          | `.d2`          | svg            |                        |
| `dbml`        | `.dbml`        | svg            | Database diagrams      |
| `ditaa`       | `.ditaa`       | png            | ASCII art diagrams     |
| `erd`         | `.erd`         | svg            | Entity-relationship    |
| `excalidraw`  | `.excalidraw`  | svg            |                        |
| `graphviz`    | `.dot`         | svg            | Also aliased as `dot`  |
| `nomnoml`     | `.nomnoml`     | svg            |                        |
| `pikchr`      | `.pikchr`      | svg            |                        |
| `structurizr` | `.dsl`         | svg            |                        |
| `svgbob`      | `.svgbob`      | svg            | ASCII art to SVG       |
| `symbolator`  | `.sym`         | svg            | HDL symbol diagrams    |
| `tikz`        | `.tikz`        | svg            | LaTeX diagrams         |
| `umlet`       | `.uxf`         | svg            |                        |
| `vega`        | `.vg.json`     | svg            | Data visualizations    |
| `vega-lite`   | `.vl.json`     | svg            | Simplified Vega        |
| `wavedrom`    | `.json`        | svg            | Digital waveforms      |
| `wireviz`     | `.yml`         | svg            | Wiring harness         |

---

## 15. Special Macros

### Status Badges

```markdown
![IN PROGRESS][status-blue]
![DONE][status-green]
![BLOCKED][status-red]
![REVIEW][status-yellow]
![DEPRECATED][status-purple]
![ON HOLD][status-grey]
```

Available colors: `blue`, `green`, `yellow`, `red`, `purple`, `grey` (or `gray`).

Renders as a Confluence status lozenge macro.

### Emoji / Emoticons

```markdown
:thumbsup:  :smile:  :warning:  :bulb:  :star:
```

Supported shortcodes:

| Shortcode(s)                                  | Emoji |
|-----------------------------------------------|-------|
| `:smile:`                                     | 😊    |
| `:sad:`                                       | 😢    |
| `:tongue:`                                    | 😛    |
| `:grin:`                                      | 😀    |
| `:wink:`                                      | 😉    |
| `:thumbsup:`, `:thumbs_up:`, `:+1:`          | 👍    |
| `:thumbsdown:`, `:thumbs_down:`, `:-1:`      | 👎    |
| `:information_source:`, `:info:`              | ℹ️    |
| `:white_check_mark:`, `:check_mark:`, `:heavy_check_mark:` | ✅ |
| `:x:`, `:cross_mark:`                         | ❌    |
| `:warning:`                                   | ⚠️    |
| `:heavy_plus_sign:`                           | ➕    |
| `:heavy_minus_sign:`                          | ➖    |
| `:question:`                                  | ❓    |
| `:bulb:`                                      | 💡    |
| `:star:`                                      | ⭐    |
| `:heart:`                                     | ❤️    |
| `:broken_heart:`                              | 💔    |

Unknown shortcodes are left as-is.

### Table of Contents

```markdown
[[_TOC_]]
```

Renders a Confluence TOC macro. Must appear on its own line.

### Children Listing

```markdown
[[_LISTING_]]
```

Renders a Confluence children macro showing all child pages.

### Date Widget

```html
<input type="date" value="2024-01-15">
```

Renders as a Confluence date element: `<time datetime="2024-01-15" />`.

---

## 16. Footnotes

```markdown
This statement needs a reference[^1].

Another claim[^note].

[^1]: First footnote text.
[^note]: Named footnote.
```

Footnote references appear as superscript numbers in the text. Definitions are
collected at the bottom of the page in a numbered list.

---

## 17. HTML Passthrough

### Inline HTML

```markdown
This has <em>inline HTML</em> and a <br/> tag.
```

Inline HTML tags are passed through to Confluence verbatim.

### Block HTML

```html
<div>
  <p>Block-level HTML is also passed through.</p>
</div>
```

### Markdown Inside HTML

```html
<div markdown="1">

**This markdown** is processed normally despite being inside a div.

- Lists work
- Code `works`

</div>
```

The `<div markdown="1">` wrapper is stripped and the inner content is processed as
regular markdown.

---

## 18. Skip Sections

```markdown
<!-- confluence-skip-start -->

This content is only visible on GitHub.
It will be completely removed from the Confluence output.

<!-- confluence-skip-end -->
```

Everything between the markers (inclusive) is removed during preprocessing.
Useful for GitHub-specific badges, CI status, or content that shouldn't appear
on Confluence.

---

## 19. Workspace Configuration

### Diagram Modes

Configure diagram rendering modes per-language in `.confluence/workspace.yaml`:

```yaml
diagrams:
  drawio:
    mode: macro        # Use Confluence draw.io plugin (requires marketplace plugin)
  mermaid:
    mode: image        # Render to image via Kroki
  plantuml:
    mode: image        # Render to image via Kroki
```

Available mode values:

| Mode    | Requires                     | Best for                              |
|---------|------------------------------|---------------------------------------|
| `macro` | Confluence marketplace plugin | draw.io, mermaid, plantuml (interactive diagrams) |
| `image` | Kroki server                 | Any diagram type (static images)       |
| `code`  | Nothing                      | Showing source code only               |

If no mode is specified, the default depends on the language:
- **draw.io**: defaults to `macro`
- **mermaid / plantuml**: defaults to `image` if Kroki is available, `macro` otherwise
- **All others**: `image` mode via Kroki

### CLI Flags

| Flag          | Description                           |
|---------------|---------------------------------------|
| `--no-kroki`  | Disable Kroki rendering, force macro mode for mermaid/plantuml |
| `--no-cache`  | Clear the diagram cache before rendering |
