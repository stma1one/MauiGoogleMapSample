# MAUI Teaching Docs & PDF Learning Book — Quality Standards Reference

Consolidated battle-tested standards and quality gates for authoring Hebrew RTL `.NET MAUI` teaching guides, visual diagrams, standalone stage PDFs, and unified `MAUI-Learning-Book.pdf` artifacts.

---

## 1. Pedagogical Structure & Content Rules (Hebrew RTL + English Identifiers)

1. **Hebrew prose with English code identifiers** — keep all C#/XAML types, properties, methods, and filenames in inline code (`` `ViewModel` ``, `` `IChatClient` ``). Never mention internal workflow/skill names (`baton`, `skill`) in student-facing guides.
2. **Layer/Block diagram directly under every section heading** — before diving into code, anchor the reader visually in the architecture layer being built.
3. **Why-before-How (`מטרת המחלקה / הפעולה`) before tables and code** — explicitly answer non-obvious design/DI questions students and teachers ask:
   - Why a service receives configuration/settings in addition to factories or clients.
   - Why helper/tool classes are non-`static` DI instances rather than `static`.
   - Why a validation screen exists when the real API key comes from `Secrets.props` → `AndroidManifest.xml`.
   - Why async send/query methods do not fail on the first invocation (state ordering in the ViewModel).
4. **Dedicated Class Member Tables ALWAYS BEFORE Code:**
   - Every class gets its own separate table (`### שדות, תכונות ופעולות ב-<ClassName>`) placed **above** its code block — never after code, and never combine multiple classes into one merged table.
5. **Diff Highlighting for Edits to Existing Files (`AppShell.xaml`, `MauiProgram.cs`, `MauiBuilderExtensions.cs`):**
   - Omit unchanged code with `// ... הושמט לצורך בהירות` and highlight ONLY the newly added lines (either `<mark>` inside a print-safe `<pre>` or `// [+]` / `<!-- [+] -->` green `+` highlight bands).
   - **CRITICAL:** Both single-doc (`Convert-Docs-To-Pdf.py` / `Generate-Course-Doc-Pdf.py`) and full-book (`Generate-Learning-Book-Pdf.py`) scripts MUST strip `// [+]` and `<!-- [+] -->` *before* Pygments and render green `+` bands — never leak raw `[+]` comments into any PDF.
6. **Verified External Links & Control Questions:**
   - Include a **`קריאה נוספת`** box with verified official documentation links (Microsoft Learn, Google AI Studio, Google Cloud Maps, JSON Schema).
   - End every stage with **2–3 short control questions (`שאלות בקרה`)** for classroom discussion.
7. **Avoid Hardcoding Volatile Vendor Conventions:**
   - Example: Google API keys no longer always start with `AIza` (newer keys use `AQ.` and other prefixes). Never hardcode `StartsWith("AIza")` in validators or student assignments; validate meaningful invariants instead (non-empty, not placeholder, minimum length, no internal whitespace/control characters).

---

## 2. Visual Diagrams, Sequence Flows & Screenshots

1. **3-Lane Color-Coded Sequence Flow Diagrams for Every Core Feature:**
   - Structure: **Right (Purple)** = `UI & Data`, **Middle (Indigo)** = `Service / ViewModel / Helpers` (with **Yellow** for local C# execution, OS `FilePicker`, `Task.Delay`, or physics), **Left (Green)** = `External AI / Engine / IDrawable`.
   - On every cross-lane transition, use a **2-color split bridge** with a center directional badge.
2. **RTL Arrow Safety (CRITICAL):**
   - In `dir="rtl"` HTML, arrow glyphs (`◀━━━`, `━━━▶`, `◀━━▶`) and English transition labels (`AI ← Service`, `Service → UI`) flip backwards unless isolated.
   - **Always** apply `direction: ltr; unicode-bidi: isolate;` on `.arr` and `<span dir="ltr">...</span>` on the label so the left word matches the left column and the arrowhead points in the true data direction.
3. **High-Contrast Light Theme Only:**
   - Never use dark `#0f172a` backgrounds inside diagram code panels — light `#f8fafc` backgrounds with dark high-contrast syntax colors and warm yellow `#fef08a` highlights are far more readable in PDF and print.
4. **Live Android Screenshots Preferred Over Screen Mockups:**
   - Use real live Android emulator screenshots (`*-live.png`) for *"מה המשתמש מקבל בסוף השלב?"* and screen previews. Reserve HTML mockups for architecture diagrams, sequence flows, and UI block breakdowns.
5. **Wide-Viewport Capture & Mandatory Visual Inspection:**
   - Always pass `--viewport-width 1120` (or wider than the diagram root) when capturing HTML diagrams so wide 3-lane diagrams are never clipped by a mobile default viewport (`412px`).
   - **Always visually inspect every newly captured PNG and rendered PDF page** (`read_file` on PNG / PyMuPDF preview) before committing.

---

## 3. PDF Generation, Pagination & Anti-Clipping Rules

1. **Zero Table Splits Across Pages:**
   ```css
   table, .table-wrap, tr {
     break-inside: avoid;
     page-break-inside: avoid;
   }
   ```
2. **Zero Image Splits Across Pages:**
   ```css
   .embedded-img {
     max-width: 100%;
     max-height: 200mm;
     width: auto;
     height: auto;
     object-fit: contain;
     display: block;
     margin: 14px auto;
     break-inside: avoid;
     page-break-inside: avoid;
   }
   ```
3. **Standalone Diagram HTML Print CSS (`@media print`):**
   - Any HTML diagram printed directly to PDF must include `@page { size: A4 portrait; margin: 12mm; }` (or `A4 landscape` for wide architecture diagrams) and `@media print { body { padding: 0; background: #ffffff; } [data-guide-overview] { width: 100%; max-width: 100%; } }` so wide fixed-width (`780px+`) layouts never clip on A4.
4. **Custom `<pre>` Horizontal Overflow Prevention:**
   - Always style custom `<pre>` blocks (e.g., `<mark>` highlight blocks) with `white-space: pre-wrap; overflow-wrap: anywhere;`.
5. **Zero Raw Mermaid Code & Zero AI Prompts in PDFs:**
   - Strip fenced Mermaid blocks **before** `markdown-it` renders:
     ```python
     combined_md = re.sub(r"```mermaid\b.*?```", "", combined_md, flags=re.DOTALL | re.IGNORECASE)
     ```
     *(Never rely on returning `""` from `highlight()`, because `markdown-it-py` treats an empty return value as a fallback and renders the raw escaped code!)*
   - Never auto-append `Architecture-Diagram-Prompts.md` into the PDF — keep AI prompts strictly in `.md` files and embed only the clean visual PNG diagrams.
   - Never bake raw Mermaid text into PNGs.
6. **Zero Diagram Duplication & Zero Mid-Class UML Splits:**
   - Do not embed `Architecture-Overview.png`, `Screen-Flow.png`, and `Architecture-UML.png` in both `MAUI-Learning-Book.md` and `00-Architecture-Overview.md` — include them **once**.
   - Exclude unit-test classes from architecture UML diagrams. Split large UML diagrams into 1–2 clean A4-fitting panels (e.g., Part 1: Models & Services; Part 2: ViewModels, Drawables/Controls & Views) so no class box ever splits across a page break.
7. **Unified Author Watermark & Accurate Cover Page Metadata:**
   - Apply a subtle repeating fixed diagonal watermark (`position: fixed; top: 50%; left: 50%; transform: translate(-50%, -50%) rotate(-32deg); color: rgba(15, 23, 42, 0.065); pointer-events: none; z-index: 9999;`) + `@bottom-left` footer + cover-page author line in **every** PDF generator script.
   - **Never leave boilerplate cover metadata** (such as `SQLite-net-pcl` or `MVVM`) on projects that use Code-Behind, `Microsoft.Maui.Graphics`, `Google Maps`, or `Google.GenAI`.

---

## 4. Docs Folder Organization, Full Book Union & Relative PDF Links

1. **PDFs-Only `Docs/` Inside the MAUI App Project:**
   - Place all compiled PDFs (standalone stage guides, `Assignments/*.pdf`, and `MAUI-Learning-Book.pdf`) inside `<AppName>/Docs/` (PDFs only — no `.html`, no stray `.md`).
   - When moving `Docs/` from the repo root into `<AppName>/Docs/`, remove the old root `Docs/` and update all links in root `README.md`.
2. **Full Learning Book = True Union of ALL Chapters:**
   - `Generate-Learning-Book-Pdf.py` must discover and merge **all** course chapters in exact pedagogical order:
     1. Core book intro (`Learning/MAUI-Learning-Book.md`)
     2. Visual diagrams only (`Architecture-Overview.png`, `Screen-Flow.png`, `Architecture-UML*.png`)
     3. All full stage chapters (`Learning/Docs/*.md` if present, otherwise `Learning/Guides/*.md`)
     4. All screen breakdown guides (`Learning/Guides/*.md`) ordered by stage progression.
3. **Clickable Relative Cross-PDF Links (`LINK_URI`, NOT `LINK_GOTOR`):**
   - Headless Chrome converts relative `href="01-Setup.pdf"` into absolute `file:///C:/Users/...` paths, and `LINK_GOTOR` (`kind=5`) is **not clickable** in Edge, Chrome, or VS Code PDF viewers.
   - Post-process every generated PDF with PyMuPDF (`pymupdf`) to:
     1. Convert any local `LINK_LAUNCH` / `LINK_GOTOR` / `file://` `.pdf` annotation into **`LINK_URI` (`kind=2`)** with a relative path (`./01-Setup.pdf`, `./Assignments/01-Assignment.pdf`, `../00-Tests.pdf`).
     2. Scan visible page text for plain-text `*.pdf` filenames matching real files in `Docs/` and attach clickable relative `LINK_URI` annotations.
     3. Verify that **every** relative target exists on disk relative to the source PDF.

---

## 5. Multi-Branch Git Sync & Windows Reliability

1. **Never `git checkout` in a workspace with a local/uncommitted work branch** (e.g., `MyWork`) — always sync public branches via a temporary `git worktree` in a scratch folder, then remove it (`cmd /c rmdir /s /q "\\?\..."` + `git worktree prune`).
2. **Handle Windows PDF Locks (`PermissionError` / `WinError 32` / `WinError 1224`):**
   - Render PDFs to a scratch directory first, then copy to local `Docs/`. If a PDF is open in the user's viewer, catch `PermissionError`, push cleanly via a detached worktree, and inform the user which local file was locked.
3. **Check `git diff --cached --quiet` before `git commit`** so CRLF-only no-op diffs don't abort a multi-branch sync loop.
4. **Never push private/local branches** — explicitly list only the public target branches in `git push origin <branch1> <branch2> ...`.

---

## 6. Mandatory Verification Gate (Run Before Declaring Done)

Before reporting `COMPLETE`, verify all of the following programmatically:

- [ ] `Validate-Learning-Book.ps1` / `.py` returns **`PASS`** (zero horizontal overflow, zero missing images, zero oversized/splitting images, zero wrapped table identifiers).
- [ ] PyMuPDF audit on `MAUI-Learning-Book.pdf` and updated standalone PDFs confirms:
  - `has_watermark == True`
  - `bad_mermaid == []` (no `classDiagram`, `flowchart TD`, ```` ```mermaid ````)
  - `bad_plus_markers == []` (no raw `[+]` comments)
  - `absolute_or_md_links == []` (all cross-PDF links are verified relative `LINK_URI` targets inside `Docs/`)
  - `cover_metadata_matches_project == True`
- [ ] Visual inspection (`read_file`) performed on every newly created/updated PNG diagram and standalone diagram PDF.
- [ ] `dotnet build` / `dotnet test` passes with `0 Errors` / `0 Failed` whenever code or tests were touched.
