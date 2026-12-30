# Moving a textbook from `memoir` to `book`, with accessibility

This guide explains what changed in *Who Should I Be? What Should I Do?* and how
to do the same to another book, such as *Questions We Have* or *forall x: R³*.
Steps 1 to 5 move the book to the `book` class. Steps 6 to 11 make the PDF
accessible in LaTeX itself, without Adobe Acrobat.

## The idea

`memoir` has its own commands for margins, headings, headers and the table of
contents. The `book` class has none of them. So that the book keeps its look, a
new file, `ethics-layout.sty`, rebuilds that design with ordinary packages
(`geometry`, `fancyhdr`, `tocloft`). The chapter files (`mod1.tex` and so on)
stayed the same, except for descriptions added to the three diagrams in
`mod1.tex`.

## Before you start

1. Work on a copy of the book's folder.
2. Build the memoir version once and keep the PDF. You will compare against it.
3. Update LaTeX **and all its packages**. This book was tested with LaTeX dated
   2026-11-01 (MiKTeX 26.5), so use that or newer. The date is near the top of the
   `.log` file, on the line starting `LaTeX2e`.
   In MiKTeX, open MiKTeX Console and choose Updates. In TeX Live or MacTeX, run
   `tlmgr update --all`; an older year's edition must be replaced with the current
   one.
4. Use LuaLaTeX. With accessibility on, pdfLaTeX runs out of memory on a book this
   long (`TeX capacity exceeded`). It still works with `tagging=off` (Step 6).
5. Keep LaTeX's own files out of the book's folder: for example, files starting with
   `l3backend` or `pdfmanagement`, and `expl3.ltx`. LaTeX uses those copies instead of
   its updated ones, which causes errors.

## Step 1: The main file

Delete the `\documentclass` line and all the memoir page-size lines under it:

```latex
\documentclass[openany,oneside,17pt]{memoir}
\setstocksize{11in}{8.5in}
\settrimmedsize{\stockheight}{\stockwidth}{*}
\settrims{0pt}{0pt}
\settypeblocksize{*}{440pt}{1.62}
\setlrmargins{*}{3cm}{1}
\setulmargins{0.6in}{*}{*}
\setheaderspaces{*}{*}{3}
\checkandfixthelayout
```

Put this in their place:

```latex
\documentclass[openany,oneside]{book}
\usepackage{ethics-layout}
\usepackage{hyperref}
```

Delete the line that loads `pdfx`. Step 6 replaces it. Then move the
`\usepackage{xcolor}` line and your colour definitions above
`\usepackage{ethics}`.

Copy `ethics-layout.sty` into the book's folder. It must be loaded **before**
`hyperref`. Do not write `17pt` in the options: `book` ignores it, and
`ethics-layout.sty` sets the size instead.

If the other book has different page settings, change the numbers in the "PAGE AND
MARGINS" section of `ethics-layout.sty`. You can find them in the memoir version's
`.log` file: search for `Stock height and width`. Use them like this:

| In memoir's log | In `ethics-layout.sty` |
|---|---|
| Text height and width | `textheight`, `textwidth` |
| Spine margin | `left` |
| Upper margin | `top` |
| Headheight and headsep | `headheight`, `headsep` |
| Footskip | `footskip` |

## Step 2: The style file

In `ethics-style.sty` (your other books will have a similar file):

1. Delete everything from `% Chapter style` down to the end of the
   `\makeevenhead` command. That covers `\makechapterstyle`, `\chapterstyle`, the
   `\part...font` lines, `\copypagestyle` and `\makeoddhead`.
2. Rename the table of contents commands:

| memoir | book, with `tocloft` |
|---|---|
| `\cftchapternumwidth` | `\cftchapnumwidth` |
| `\cftsectionnumwidth` | `\cftsecnumwidth` |
| `\cftbeforechapterskip` | `\cftbeforechapskip` |
| `\renewcommand{\cftchapterfont}{\textrm}` | `\renewcommand{\cftchapfont}{\normalfont}` |
| `\renewcommand{\cftchapterpagefont}{\textrm}` | `\renewcommand{\cftchappagefont}{\normalfont}` |

3. Delete `\usepackage{tabu}` if the book has no `tabu` tables. This book had none.
4. After the `glossaries` package, add this line so the glossary's page header
   matches the others:

```latex
\renewcommand*{\glsglossarymark}[1]{\markright{\MakeUppercase{#1}}}
```

## Step 3: The content file

| memoir | book |
|---|---|
| `\tableofcontents*` | `\tableofcontents` |
| `\setsecnumdepth{part}` | `\setcounter{secnumdepth}{-1}` |

If the other book numbers its chapters or sections, use `0` (chapters) or `1`
(chapters and sections) in place of `-1`. `ethics-layout.sty` prints chapter
titles without numbers, so you would also need to add `\thechapter` to its
chapter heading.

## Step 4: Wrong page numbers in the contents

An `\addcontentsline` records the page it is on. Placed *after* a long
bibliography, it records the bibliography's **last** page. Put it with the heading:

```latex
\defbibheading{bibliography}{\chapter*{Bibliography}%
  \addcontentsline{toc}{chapter}{Bibliography}\chaptermark{Bibliography}}
```

For the appendices, use this command from `ethics-layout.sty` in place of `\part*`
and its `\addcontentsline`:

```latex
\unnumberedpart{Appendices}
```

## Step 5: Build

1. Delete the old `.aux`, `.toc`, `.bbl`, `.glsdefs` and `.gls` files. Old memoir
   ones can cause errors during the first build.
2. Run, in this order: LuaLaTeX, Biber, LuaLaTeX, MakeGlossaries (or MakeIndex,
   as you do now), LuaLaTeX, LuaLaTeX. If you switch between LuaLaTeX and
   pdfLaTeX, delete the old files again.

## Step 6: Turn on accessibility

Put this at the very top of the main file, before `\documentclass`:

```latex
\DocumentMetadata{lang=en-US, pdfversion=1.7,
  pdfstandard=ua-1, pdfstandard=a-3a, tagging=on}
\ifdefined\pdfspacefont \pdfspacefont{dummy-space}\fi
```

The last line is only needed by pdfLaTeX. LuaLaTeX skips it.

LaTeX then adds the tags that screen readers use: headings, paragraphs, lists,
links, tables, footnotes and the table of contents. `memoir` does not work well
with this: the memoir version of this book gave 141 footnote errors.

Tagging makes each run take up to a minute. While you are writing, change
`tagging=on` to `tagging=off`. **Change it back for the final PDF**, and run
LuaLaTeX three times.

**Fonts in LuaLaTeX.** Do not load `\usepackage[T1]{fontenc}` when you use
LuaLaTeX. It makes curly quotes, apostrophes and dashes disappear from the PDF
without an error. `ethics-layout.sty` already loads the right fonts for each
program. To check, search the `.log` file for `Missing character`.

Set the title and author that screen readers announce, in `\hypersetup` in
`ethics-style.sty`. This book still had the title of *forall x* there.

```latex
\hypersetup{pdftitle={Who Should I Be? What Should I Do?},
  pdfauthor={Davis A. Smith}}
```

## Step 7: Describe the pictures

Screen readers read out a description of each picture. In `\thoughtex`, the
description is the fourth and last part, after the picture's file name:

```latex
\thoughtex{The Dip}{In some Inuit cultures, ...}{thedip.jpg}{A person in a
  fur parka kneels on the ice beside a hole, holding a baby.}
```

For another book, copy the `\thoughtex` command from this book's `ethics.sty`, and
copy `ethics-alttext.sty` into the book's folder.

Elsewhere, put the description with the picture or diagram:

```latex
\includegraphics[alt={Pierce College logo}]{logo.png}
\begin{tikzpicture}[modal, alt={Decision tree starting from ...}]
```

Say what the picture shows and why it matters, in a sentence or two. For a
diagram, describe how its parts connect.

## Step 8: Headings

Screen-reader users move around by headings, so do not skip a level: a
`\section` comes before a `\subsection`, and so on. Choose a heading for its
level, not its size.

- In front matter, use `\frontheading*{...}` from `ethics-layout.sty`. It looks
  like `\subsubsection*` but counts as a main heading.
- Do not use `\paragraph` for a title inside a coloured box. Use bold text.
- Three skips are left in this book. Each is a `\subsection` directly under a
  chapter. Making it a `\section` fixes it, and also makes it larger:
  "Choosing Between Virtues" (`mod7.tex`), "Is it morally permissible to have an
  abortion?" (`mod8.tex`) and "Issue 1: The scope of the moral community"
  (`mod9.tex`; Issues 2 and up should then match it).

## Step 9: Tables and links

- **Tables:** `ethics-alttext.sty` marks the first row of every table as its
  header row. Start each table with a row of column titles.
- **Lines:** if you draw a line with `\rule`, write `\ethicsdecoration{\rule{...}{...}}`,
  so that it counts as decoration. The lines in tables, footnotes and the contents
  are already done.
- **Coloured boxes:** `ethics-alttext.sty` also keeps the text in `tcolorbox` boxes
  readable. Without it, a screen reader may skip that text.
- **Links:** use words that say where the link goes, not "click here".

## Step 10: Check

- Compare the contents pages with the old PDF.
- Look at one module page, one chapter opening, one page with a long chapter title
  in the header, the glossary and the bibliography.
- If you see `Undefined control sequence`, the command it names is probably from
  memoir. Look it up in the memoir manual, which often names the package it came
  from.
- If the command it names is `\pdf_pagesize_gset:nn`, there is an old LaTeX system
  file in the book's folder, such as `l3backend-luatex.def`. Move those files out
  (see "Before you start"), delete the `.aux` and `.toc` files, and build again. If
  that does not help, update LaTeX.

## Step 11: Test the accessibility with veraPDF

veraPDF is a free program that tests a PDF against the official rules. It runs on
your computer, and the PDF is not uploaded anywhere.

**Set it up (once)**

1. veraPDF needs Java. If you do not have it, get the free Windows installer (JRE,
   `.msi`) from `adoptium.net`, and run it.
2. Download the veraPDF installer from `software.verapdf.org`, and unzip it.
3. Double-click `verapdf-install.bat` and follow the steps.

**Test the PDF**

1. Build the final PDF with `tagging=on`.
2. In the folder where you installed veraPDF, double-click `verapdf-gui.bat`.
3. Click **Choose PDF** and pick your PDF.
4. In the profile list, choose the **PDF/UA-1** validation profile (accessibility),
   and click **Execute**. A book this size takes about a minute.
5. Do the same with the **PDF/A-3a** validation profile (long-term storage).
6. If the PDF fails, save the HTML report. It lists each rule that failed and how
   many times.

**What the messages mean**

| Message | What to do |
|---|---|
| Heading level is skipped | Fix the heading order (Step 8). |
| Content is neither marked as Artifact nor tagged | Often a drawn line. Use `\ethicsdecoration` (Step 9). |
| Tagged content is present inside content marked as Artifact | Text inside a drawing or box. Check that `ethics-alttext.sty` is loaded. |
| Glyph width is not consistent | Check that the `\pdfspacefont` line is there (Step 6). |
| An embedded file does not comply | Use `a-3a`, not `a-2a` (Step 6). |
| Hundreds of errors at once | Run LuaLaTeX again. The tags were not up to date. |

**Result for this book.** Built with LuaLaTeX, the PDF passes PDF/A-3a. For PDF/UA-1,
one kind of problem is left: the three skipped headings in Step 8.

**What it cannot test.** A program cannot tell whether a picture description is
right, or whether the book makes sense when read aloud. Read the descriptions
yourself, and listen to a few pages with NVDA, a free screen reader for Windows.
