# Laravel Documentation Style Guide

A comprehensive guide to writing documentation in the style of Taylor Otwell's Laravel docs — the gold standard for developer documentation.

## Table of Contents

1. [Philosophy](#philosophy)
2. [Voice and Tone](#voice-and-tone)
3. [Signature Phrases](#signature-phrases)
4. [Document Structure](#document-structure)
5. [Prose Rules](#prose-rules)
6. [Code Examples](#code-examples)
7. [Callouts and Annotations](#callouts-and-annotations)
8. [Cross-References](#cross-references)
9. [Page Templates](#page-templates)
10. [Anti-Patterns](#anti-patterns)
11. [Checklist](#checklist)

---

## Philosophy

Taylor Otwell's documentation philosophy rests on a few core beliefs:

**Documentation is the product.** Taylor refused to release Laravel — not even a beta — without 100% complete documentation. Not "coming soon." Not rough notes. Complete, polished, published docs from day one. He believed that even if the framework wasn't the best PHP framework on its first day, complete documentation would build the community. He was right.

**Documentation-driven development.** Taylor writes documentation *before* the feature is finalized. Describing how people will use something — what the examples look like, what the API feels like — irons out design problems. If the docs feel awkward, the API is wrong.

**Minimalism over verbosity.** Influenced by Strunk & White's "Elements of Style", the Laravel docs say what needs to be said and stop. Every sentence earns its place. No filler. No throat-clearing.

**Empathy for the reader.** The docs assume intelligence but not prior knowledge. They're written for a developer who is smart, busy, and wants to ship — not for someone who needs to be impressed by complexity.

**The dresser metaphor.** Taylor's father and grandfather taught him: if you're building a dresser, you finish the backside that nobody sees, because *you'll* know about the imperfection. This meticulous attention to detail shows in every paragraph.

---

## Voice and Tone

### The "Knowledgeable Friend" Voice

The Laravel docs read like a sharp colleague explaining something at your desk. Not a professor lecturing. Not a manual reciting. A friend who knows the topic inside-out and wants you to succeed.

**Characteristics:**
- Conversational but precise — never sloppy, never stiff
- Confident without being arrogant — states things directly, doesn't hedge unnecessarily
- Warm but efficient — friendly tone, zero wasted words
- Empowering — "you can", "you may", "you're free to" — puts the developer in control

### Tone Spectrum

```
Too formal:    "The developer shall invoke the method..."
Too casual:    "Just slam this bad boy into your controller lol"
Laravel style: "You may invoke the method from within your controller."
```

The sweet spot is *approachable authority*. The docs never talk down to the reader, never show off, and never waste their time.

---

## Signature Phrases

These are the recurring linguistic patterns that give Laravel docs their distinctive feel. Use them naturally — not mechanically.

### Introducing Features

| Pattern | Example |
|---|---|
| `You may use the X method to...` | "You may use the `where` method to add conditions to your query." |
| `If you would like to...` | "If you would like to customize the error messages, you may pass an array as the second argument." |
| `Of course, you may also...` | "Of course, you may also define your own custom validation rules." |
| `Sometimes, you may wish to...` | "Sometimes, you may wish to retrieve the first result of a query." |
| `You are free to...` | "You are free to place this class in any directory you wish." |
| `[Feature] makes it easy to...` | "Eloquent makes it enjoyable to interact with your database." |
| `To get started, ...` | "To get started, let's create an Eloquent model." |

### Showing Options and Alternatives

| Pattern | Example |
|---|---|
| `Alternatively, you may...` | "Alternatively, you may use the `firstOrCreate` method." |
| `If you prefer, ...` | "If you prefer, you may define a closure-based route." |
| `In addition to X, you may also...` | "In addition to retrieving records, Eloquent models allow you to insert, update, and delete records." |
| `You may even...` | "You may even register multiple observers for a single model." |

### Transitioning Between Topics

| Pattern | Example |
|---|---|
| `Before getting started, be sure to...` | "Before getting started, be sure to configure a database connection." |
| `Now that we have..., let's...` | "Now that we have a model, let's retrieve some data." |
| `Once you have..., you may...` | "Once you have defined a scope, you may use it when querying the model." |
| `For more information on X, check out the [Y documentation].` | Natural cross-reference pattern. |

### Explaining Conventions

| Pattern | Example |
|---|---|
| `By convention, X will...` | "By convention, Eloquent will assume the primary key column is named `id`." |
| `[Framework] assumes that...` | "Laravel assumes the foreign key of the relationship is based on the model name." |
| `If you wish to override this convention...` | "If you wish to override this convention, you may pass a second argument." |

### Reassuring the Reader

| Pattern | Example |
|---|---|
| `Don't worry, ...` | "Don't worry, we'll discuss each of these in detail." |
| `Writing a [thing] is simple.` | "Writing a global scope is simple." |
| `As you might expect, ...` | "As you might expect, the `create` method returns the new model instance." |
| `It's that simple.` | Used sparingly after showing an elegant solution. |

---

## Document Structure

### Page-Level Structure

Every documentation page follows this progression:

```
# Page Title

[1-3 sentence introduction: what this feature IS and why you'd USE it]

[Optional: prerequisites or "before getting started" note]

## Basic Usage / Getting Started

[Simplest possible working example]
[Brief explanation of what just happened]

## [Core Concept A]

[Short prose introducing the concept]
[Code example]
[Explanation of the example]
[More examples if needed, progressively complex]

## [Core Concept B]

[Same pattern...]

## [Advanced Topic]

[Clearly labeled as optional/advanced]
[Same code-first pattern]
```

### The Opening Paragraph Rule

The first paragraph of every page is critical. It must:

1. State what this feature/concept IS in plain language
2. Tell the reader why they should care (what it does *for them*)
3. Be 1-3 sentences maximum

**Good opening:**
> Laravel includes Eloquent, an object-relational mapper (ORM) that makes it enjoyable to interact with your database. When using Eloquent, each database table has a corresponding "Model" that is used to interact with that table.

**Bad opening:**
> In this section, we will cover the ORM (Object-Relational Mapping) system. ORMs are a pattern that allows developers to interact with databases using object-oriented paradigms rather than writing raw SQL queries. There are many ORMs available for PHP...

The bad version starts with meta-commentary ("In this section..."), defines jargon nobody asked about, and delays the useful information.

### Section Depth

- `#` — Page title (one per file)
- `##` — Major sections
- `###` — Subsections within a major section
- `####` — Rarely used, only for highly granular topics within subsections

Never go deeper than `####`. If you need more depth, the page should be split.

---

## Prose Rules

### Paragraph Length

- **Maximum: 3-4 sentences per paragraph** between code blocks
- **Typical: 1-2 sentences** for transitions and brief explanations
- Single-sentence paragraphs are perfectly fine and often preferred

### Sentence Construction

- Lead with the action, not the explanation
- Use active voice: "You may use..." not "The method may be used..."
- Be specific: "Pass an array of column names" not "Pass the appropriate parameters"

### What to Explain vs. What to Show

- If it can be shown in code, show it. Then add a sentence explaining the *why*, not the *what*.
- Don't narrate what code does line by line. The reader can read code.
- DO explain non-obvious behavior, gotchas, and the reasoning behind design choices.

### Technical Terms

- Use the framework's/package's own terminology consistently
- Define a term the first time it appears, in context, not in a glossary
- Put class names, method names, file paths, and config keys in backticks: `User`, `findOrFail`, `config/app.php`

---

## Code Examples

### Principles

1. **Examples must be realistic.** Use `User`, `Flight`, `Order`, `Post` — not `Foo`, `Bar`, `Baz`. The reader should see themselves in the example.

2. **Examples must be complete enough to run.** Include `use` statements and namespace declarations when they matter. Omit boilerplate that's obvious.

3. **Show the simplest version first.** Then build up. Never open with the fully-loaded, every-option version.

4. **One concept per example.** Don't demonstrate three features in one code block unless they're inherently connected.

### Code Block Style

Always specify the language for syntax highlighting:

~~~markdown
```php
use App\Models\User;

$user = User::find(1);
```
~~~

For shell commands, use:

~~~markdown
```shell
php artisan make:model Flight --migration
```
~~~

### Placeholder Conventions

Use `// ...` to indicate omitted code that isn't relevant to the current example:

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

### Progressive Example Pattern

Show the feature in escalating complexity:

```markdown
## Validation

You may use the `validate` method to validate incoming request data:

    $validated = $request->validate([
        'title' => 'required|max:255',
        'body' => 'required',
    ]);

If you would like to use a different attribute name in the error message,
you may pass a custom attributes array:

    $validated = $request->validate([
        'title' => 'required|max:255',
        'body' => 'required',
    ], [], [
        'title' => 'post title',
    ]);

Sometimes, you may wish to stop validation on the first failure. To do
so, assign the `bail` rule:

    $validated = $request->validate([
        'title' => 'bail|required|max:255',
        'body' => 'required',
    ]);
```

Notice: simple → custom messages → bail behavior. Each builds on the last.

---

## Callouts and Annotations

Use GitHub-flavored callouts sparingly. They should highlight genuinely important information that the reader might miss, not decorate every section.

### Types

```markdown
> [!NOTE]
> Neutral information that adds context. "By default, X uses Y."

> [!TIP]
> A helpful suggestion. "You may also use X for a more concise syntax."

> [!WARNING]
> Something that could cause problems. "This will permanently delete all records."
```

### Rules for Callouts

- **One callout per section maximum.** If everything is important, nothing is.
- **Never use a callout for the main content.** Callouts are asides, not the main thread.
- **Keep callout text to 1-2 sentences.** If it's longer, it belongs in the body.
- The older Laravel docs used `{tip}` and `{note}` — modern Markdown should use the `> [!TIP]` syntax.

---

## Cross-References

Link to other documentation pages naturally within prose, never as a standalone list of "See also" links.

**Good:**
> For more information on configuring your database, check out the [database configuration documentation](/docs/database).

**Bad:**
> See also:
> - Database Configuration
> - Migrations
> - Seeding

### Linking Pattern

- Link on first mention of a related topic within a section
- Use descriptive link text: "the [migration documentation](...)" not "[click here](...)"
- Cross-reference forward and backward: a basics page points to advanced, and advanced pages say "as described in [the basics section](...)"

---

## Page Templates

### Package/Library Introduction Page

```markdown
# Introduction

[Package Name] provides [what it does] for [what kind of project]. Whether you need to [common use case A] or [common use case B], [Package Name] makes it straightforward.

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

[Prose sentence introducing the simplest use case.]

    [code example]

[1-2 sentence explanation of what the code does.]

## [Sub-Feature A]

[Prose introducing the sub-feature.]

    [code example]

## [Sub-Feature B]

[Same pattern.]

## Configuration

If you would like to customize [feature]'s behavior, you may publish
the configuration file:

    [command]

The configuration file contains [brief description of what can be changed]:

    [config example with comments]
```

### Configuration Page

```markdown
# Configuration

## Introduction

All of the configuration files for [Package/App] are stored in the
`config` directory. Each option is documented, so feel free to look
through the files and get familiar with the options available to you.

## Environment Configuration

[Explain .env usage, environment-specific config]

## [Config Group A]

[Explain what this group controls, show the relevant config with
inline comments]

## [Config Group B]

[Same pattern]
```

---

## Anti-Patterns

Things the Laravel docs **never** do — and neither should you:

### ❌ Meta-commentary
```
"In this section, we will discuss..."
"This chapter covers..."
"Let's now move on to..."
```
Just start teaching. The heading already tells the reader what the section is about.

### ❌ Apologetic or uncertain language
```
"This might seem complicated, but..."
"Don't be scared of..."
"It's actually quite simple once you..."
```
Instead, just show the simple version and let the code speak.

### ❌ Over-explaining code
```
"The first line imports the User model. The second line calls the
find method. The find method takes an ID parameter and returns..."
```
Developers can read code. Explain *why*, not *what*.

### ❌ Wall-of-text explanations before the first code example
Don't write 5 paragraphs of theory before showing any code. The reader came to build something. Show them what it looks like, then explain.

### ❌ Jargon without context
```
"The DI container resolves the service using contextual binding
via the tagged interface resolution strategy."
```
Say what it *does*, not what pattern it implements.

### ❌ Listing every option in a table
Instead of a reference table with 30 config options, show the most common options in code examples and note that the config file is fully commented.

### ❌ "Click here" links
```
"For more info, [click here](...)."
```
Use descriptive link text: "For more info, check out the [routing documentation](...)."

### ❌ Excessive emphasis
```
"It is **very** important to **always** remember to **never** forget..."
```
If it's important, put it in a `> [!WARNING]` callout. One bold/italic per paragraph maximum.

---

## Checklist

Before finalizing any documentation page, verify:

- [ ] **Opening paragraph** states what this is and why it matters (≤ 3 sentences)
- [ ] **First code example** appears within the first ~100 words
- [ ] **Prose paragraphs** are 1-3 sentences between code blocks
- [ ] **Code examples** use realistic names (User, Order, Post — not Foo, Bar)
- [ ] **Code examples** are complete enough to understand without guessing
- [ ] **Progressive complexity** — simple case first, advanced options later
- [ ] **Laravel voice** — "You may...", "If you would like to...", "Of course..."
- [ ] **No meta-commentary** — no "In this section we will..."
- [ ] **No orphan concepts** — everything mentioned has an example
- [ ] **Callouts** used sparingly (max 1 per section) for genuinely important notes
- [ ] **Cross-references** are natural prose links, not "See also" lists
- [ ] **Backticks** on all technical terms: classes, methods, paths, config keys
- [ ] **No walls of text** before code examples
- [ ] **Heading hierarchy** is clean: `#` → `##` → `###`, never deeper than `####`
