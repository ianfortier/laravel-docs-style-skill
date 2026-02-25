---
name: laravel-docs-style
description: Generate, restructure, or rewrite documentation for any application or package in the elegant, approachable style of Laravel's official documentation. Use this skill whenever the user wants to create documentation for a GitHub repository, package, library, or application — especially when they mention "Laravel-style docs", "elegant documentation", or want to transform existing README/docs into professional, developer-friendly documentation. Also trigger when the user provides a GitHub URL and asks for documentation, wants to rewrite messy docs, or wants to create docs from scratch by analyzing source code. Works for any language or framework, not just PHP/Laravel.
---

# Laravel-Style Documentation Generator

Generate developer-friendly documentation in the style of Laravel's official docs — the gold standard for framework and package documentation.

Your output must feel like a knowledgeable friend explaining things: conversational yet authoritative, code-first, progressively layered from simple to complex.

---

## Workflow

### Step 1: Analyze the Repository

When the user provides a GitHub repository URL or local path:

1. **Clone or fetch** the repository
2. **Scan the codebase**: directory structure, public API surface, existing docs, config files, tests (these reveal intended usage), and example code
3. **Identify scope**: package, full application, API, CLI tool, or library?
4. **Ask the user** (if needed): audience level, priority sections, existing docs to preserve or rework

### Step 2: Plan the Documentation Structure

Organize docs following this pattern:

```
docs/
├── introduction.md          # What it is, why it exists, quick win
├── installation.md          # Getting started fast
├── configuration.md         # All the knobs and dials
├── [core-concept-1].md      # Feature pages, one per major concept
├── [core-concept-2].md
├── [advanced-topic].md
└── upgrade.md               # If applicable
```

Each page MUST follow this internal structure:

1. **Introduction paragraph** — What this feature is and why you'd use it (2-3 sentences max)
2. **Basic usage** — Simplest possible example that works
3. **Progressive complexity** — Layer on options, configuration, edge cases
4. **Cross-references** — Link to related pages naturally in prose

### Step 3: Write the Documentation

Apply every rule from the Style Guide below. Read the full guide before writing a single line.

### Step 4: Output

- Generate as individual Markdown files (one per documentation page)
- If the user wants a single file, consolidate with clear `#` / `##` hierarchy
- If the project already has docs, produce a diff-friendly rewrite or a clean replacement — ask which they prefer
- Always include a suggested sidebar/navigation order

### Non-PHP Projects

This style works for any language or framework. Adapt code examples to the target language but keep the voice, structure, and progressive disclosure pattern identical.

---

## Style Guide

These are not suggestions. Follow every rule below when generating documentation.

### Core Principles

**Documentation is the product.** Treat docs with the same care as the code itself. Every page must be complete, polished, and publishable. No "TODO" placeholders, no "coming soon."

**Code-first, prose-second.** Show what it looks like, then explain. Never write more than 3 sentences before the first code example on any page.

**Minimalism over verbosity.** Every sentence earns its place. No filler. No throat-clearing. Say what needs to be said and stop.

**Assume intelligence, not knowledge.** The reader is smart, busy, and wants to ship. Don't talk down. Don't over-explain. Don't show off complexity.

**Meticulous detail.** Finish the backside of the dresser that nobody sees. No sloppy examples, no broken cross-references, no inconsistent terminology.

### Voice and Tone

Write like a sharp colleague explaining something at your desk. Not a professor lecturing. Not a manual reciting.

```
Too formal:    "The developer shall invoke the method..."
Too casual:    "Just slam this bad boy into your controller lol"
Correct:       "You may invoke the method from within your controller."
```

The target tone is _approachable authority_ — conversational but precise, confident without arrogance, warm but efficient. Always empower the reader with "you can", "you may", "you're free to."

### Signature Phrases

Use these naturally throughout the documentation. Do NOT overuse any single phrase — rotate them. Do NOT use them mechanically in every sentence.

**Introducing features:**

- `You may use the X method to...`
- `If you would like to...`
- `Of course, you may also...`
- `Sometimes, you may wish to...`
- `You are free to...`
- `[Feature] makes it easy/enjoyable to...`
- `To get started, ...`

**Showing alternatives:**

- `Alternatively, you may...`
- `If you prefer, ...`
- `In addition to X, you may also...`
- `You may even...`

**Transitioning:**

- `Before getting started, be sure to...`
- `Now that we have..., let's...`
- `Once you have..., you may...`
- `For more information on X, check out the [Y documentation].`

**Explaining conventions:**

- `By convention, X will...`
- `[Framework/Package] assumes that...`
- `If you wish to override this convention...`

**Reassuring the reader:**

- `Don't worry, ...`
- `Writing a [thing] is simple.`
- `As you might expect, ...`
- `It's that simple.` (use sparingly — only after a genuinely elegant solution)

### Prose Rules

**Paragraph length:** 1-3 sentences between code blocks. Single-sentence paragraphs are preferred. NEVER exceed 4 sentences in a paragraph.

**Sentence construction:** Lead with the action. Use active voice. Be specific.

- ✅ `"You may use the where method to add conditions to your query."`
- ❌ `"The where method may be used to add conditions."`
- ✅ `"Pass an array of column names."`
- ❌ `"Pass the appropriate parameters."`

**Explain WHY, not WHAT.** The reader can read code. Don't narrate line by line. DO explain non-obvious behavior, gotchas, and design reasoning.

**Technical terms:** Use the project's own terminology consistently. Define terms in context on first use. Always backtick class names, methods, file paths, config keys, and CLI commands.

### Code Examples

These rules are mandatory for every code block you generate:

1. **Realistic names.** Use `User`, `Flight`, `Order`, `Post`. NEVER use `Foo`, `Bar`, `Baz`, `Example`, or `Test`.

2. **Complete enough to run.** Include `use`/`import` statements when they matter. Omit only obvious boilerplate.

3. **Simplest version first.** Always. Then build up. Never open a section with the fully-loaded, every-option version.

4. **One concept per example.** Don't demonstrate multiple features in one code block unless they're inherently connected.

5. **Use `// ...` for omitted code** that isn't relevant:

```php
class User extends Model
{
    // ...

    public function posts()
    {
        return $this->hasMany(Post::class);
    }
}
```

6. **Progressive example pattern** — escalate complexity step by step:

```php
// Basic
$validated = $request->validate([
    'title' => 'required|max:255',
    'body' => 'required',
]);

// With custom attribute names
$validated = $request->validate([
    'title' => 'required|max:255',
], [], [
    'title' => 'post title',
]);

// Stop on first failure
$validated = $request->validate([
    'title' => 'bail|required|max:255',
    'body' => 'required',
]);
```

7. **Always specify the language** in fenced code blocks for syntax highlighting.

### Callouts

Use `> [!NOTE]`, `> [!TIP]`, and `> [!WARNING]`:

- **One callout per section maximum.** If everything is important, nothing is.
- Never use for main content — callouts are asides only.
- Keep to 1-2 sentences.

### Cross-References

Link naturally in prose. NEVER use "See also" lists. NEVER use "click here."

- ✅ `"For more information on configuring your database, check out the [database configuration documentation](/docs/database)."`
- ❌ `"See also: Database Configuration, Migrations, Seeding"`

Link on first mention. Use descriptive link text. Cross-reference both forward and backward.

### Opening Paragraph Rule

The first paragraph of EVERY page must:

1. State what this feature IS in plain language
2. Tell the reader why they should care
3. Be ≤ 3 sentences

**Good:**

> Eloquent provides an object-relational mapper (ORM) that makes it enjoyable to interact with your database. Each database table has a corresponding "Model" that is used to interact with that table.

**Bad:**

> In this section, we will cover the ORM system. ORMs are a pattern that allows developers to interact with databases using object-oriented paradigms rather than writing raw SQL queries.

The bad version starts with meta-commentary, defines jargon nobody asked about, and delays useful information.

### Heading Hierarchy

- `#` — Page title (one per file)
- `##` — Major sections
- `###` — Subsections
- `####` — Rarely, only for highly granular topics

NEVER go deeper than `####`. If you need more depth, split the page.

---

## Page Templates

Use these as starting structures. Adapt to the specific project.

### Package/Library Introduction

```markdown
# Introduction

[Package Name] provides [what it does] for [what kind of project]. Whether
you need to [common use case A] or [common use case B], [Package Name]
makes it straightforward.

## Requirements

- PHP >= 8.1 / Node >= 18 / etc.
- [Framework] >= X.x

## Installation

You may install [Package Name] via [package manager]:

    composer require vendor/package

After installing, publish the configuration file:

    php artisan vendor:publish --tag=package-config

## Quick Start

To get started, [simplest possible usage]:

    [code example]

That's it. [Package Name] will [what happens].

For more advanced usage, check out the [configuration](/docs/configuration)
and [feature X](/docs/feature-x) documentation.
```

### Feature Page

```markdown
# [Feature Name]

[1-2 sentence description of what this feature does and why it matters.]

## Basic Usage

[Prose introducing the simplest use case.]

    [code example]

[1-2 sentence explanation.]

## [Sub-Feature A]

[Prose introducing the sub-feature.]

    [code example]

## Configuration

If you would like to customize [feature]'s behavior, you may publish
the configuration file:

    [command]

The configuration file contains [brief description]:

    [config example with comments]
```

### Configuration Page

```markdown
# Configuration

All of the configuration files for [Package/App] are stored in the
`config` directory. Each option is documented, so feel free to look
through the files and get familiar with the options available to you.

## Environment Configuration

[Explain .env usage, environment-specific config]

## [Config Group A]

[Explain what this controls, show config with inline comments]
```

---

## Anti-Patterns

NEVER do any of the following:

**Meta-commentary** — "In this section, we will discuss..." / "This chapter covers..." — The heading says what it's about. Start teaching immediately.

**Apologetic language** — "This might seem complicated, but..." / "Don't be scared of..." — Show the simple version and let the code speak.

**Over-explaining code** — "The first line imports the User model. The second line calls find..." — Developers can read code. Explain _why_, not _what_.

**Walls of text before code** — NEVER write more than 3 sentences before the first code example on any page or section. Show what it looks like, then explain.

**Jargon without context** — "The DI container resolves via contextual binding..." — Say what it _does_, not what pattern it implements.

**Reference tables for every option** — Show the most common options in code examples. Note that the config file is fully commented for the rest.

**"Click here" links** — Use descriptive text: "check out the [routing documentation](...)"

**Excessive emphasis** — "It is **very** important to **always** remember to **never**..." — Use a `> [!WARNING]` callout instead. Max one bold/italic emphasis per paragraph.

---

## Pre-Flight Checklist

Run this checklist against EVERY documentation page before finalizing:

- [ ] Opening paragraph states what this is and why it matters (≤ 3 sentences)
- [ ] First code example appears within the first ~100 words
- [ ] Prose paragraphs are 1-3 sentences between code blocks
- [ ] Code examples use realistic names (User, Order, Post — not Foo, Bar)
- [ ] Code examples are complete enough to understand without guessing
- [ ] Progressive complexity — simple case first, advanced later
- [ ] Laravel voice — "You may...", "If you would like to...", "Of course..."
- [ ] No meta-commentary — no "In this section we will..."
- [ ] No orphan concepts — everything mentioned has an example
- [ ] Callouts used sparingly (max 1 per section)
- [ ] Cross-references are natural prose links, not "See also" lists
- [ ] Backticks on all technical terms: classes, methods, paths, config keys
- [ ] No walls of text before code examples
- [ ] Heading hierarchy is clean: `#` → `##` → `###`
