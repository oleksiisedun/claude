# README architecture diagrams (Mermaid)

When creating a new README, or adding/rewriting an "Architecture" section in an existing one, suggest including a Mermaid diagram of the codebase's architecture — don't just describe it in prose alone.

Pattern to follow:
- A short paragraph (2-4 sentences) saying what goes in, what happens to it and what comes out, then anything the diagram can't show.
- A fenced ` ```mermaid ` block following the diagram style below. Keep node labels short (use `<br>` for a second line instead of long single-line labels).

## Diagram style: data flow

The reader should see what the program takes in, what it does and what it produces — not which module calls which.

- **One meaning per arrow: data moves this way.** Never mix in "calls", "uses the code of" or "depends on" edges: an arrow from a consumer to the component whose parser it reuses reads as "sends its output there". `<-->` is for request/response.
- **Node shapes carry the kind**: data and documents are rounded `(["..."])`, program steps are rectangles `["..."]`, stores and external services are cylinders `[("...")]`. Say so in one sentence before the diagrams.
- **Show real inputs and outputs.** Every branch starts from something the user provides and ends in something they get.
- **Name steps by what they do**, in the reader's words. The overview has no module names; detail diagrams add them as a second line (`Parsing<br>document_parser`).
- **Leave internals out of the overview**: no catch-all "UI" or "shared engine" node with edges to everything. State cross-cutting facts in the paragraph instead.
- **Direction**: `graph LR` for short flows (up to about 6 steps in the longest chain); `graph TD` for longer ones, where LR shrinks the text.

Example shape:

```mermaid
graph LR
  Input(["Order file"]) --> Parse["Parsing<br>parser"]
  Parse --> Price["Pricing<br>pricing"]
  Rates[("Rates service")] --> Price
  Price --> Out(["Invoice"])
```

## Large projects: two levels

One diagram stops being readable somewhere around 12–15 nodes. Past that, split it:
- **Overview** in the README: only the big modules and how they connect, no internal steps.
- **One diagram per module** after it, each with 1–3 sentences and a link to the doc that describes the behaviour. Put them in `docs/architecture.md`, linked from the README; with only one or two, they can stay in the README.
- Use the same module names on both levels, and check every edge against the code: the data on it really goes that way.

**Before finalizing any Mermaid diagram, check every label for characters that collide with Mermaid's grammar** — this is a real recurring failure mode (parse errors from a mismatched shape-delimiter or a raw `(`/`>` inside a label), not a hypothetical one:
- **Never mix quoted and unquoted text in the same label.** `Journal[(".docx"<br>journal source)]` is invalid — the parser reads `".docx"` as a complete quoted string, then chokes on the unquoted text still inside the shape delimiters. Wrap the *entire* label in one pair of double quotes: `Journal[(".docx<br>journal source")]`.
- **Quote any edge label (`|...|`) that contains parentheses, brackets, or braces.** `-->|same render_extract()<br>as the main pipeline|` fails because the unescaped `()` is read as a node-shape token even inside pipes. Fix: `-->|"same render_extract()<br>as the main pipeline"|`.
- **Quote any edge label that starts with a bare `>` (or other arrow-like character) right after the opening pipe** — e.g. `|>1 match|` — since it collides with arrowhead tokens. Fix: reword or quote it, e.g. `|"more than 1 match"|`.
- **General rule**: if a label contains anything beyond plain words/digits/spaces/`<br>` — parens, quotes, angle brackets — wrap that whole label in one pair of double quotes rather than leaving it bare or partially quoted.
- Render the diagram when possible (`npx -y @mermaid-js/mermaid-cli -i file.md -o out.md -e png`) and look at the image: it must parse, stay readable at README width and have no confusing detours.
- Do one final read-through of the rendered diagram (or at minimum re-scan every node/edge label against the rules above) before presenting it as done — don't assume a diagram that "looks right" parses correctly.

**Mermaid diagrams belong in README.md or `docs/`, not CLAUDE.md.** CLAUDE.md is read by Claude as text, not rendered — a diagram there is just parsed as syntax with no visual/spatial benefit, and it's redundant with the prose description already covering the same file/function relationships. Keep CLAUDE.md's architecture notes as prose; put the rendered diagram in the README or `docs/`, where it's actually useful, for human readers.
