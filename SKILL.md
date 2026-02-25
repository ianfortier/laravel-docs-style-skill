---
name: laravel-docs-style
description: Generate, restructure, or rewrite documentation for any application or package in the elegant, approachable style of Laravel's official documentation (authored by Taylor Otwell). Use this skill whenever the user wants to create documentation for a GitHub repository, package, library, or application — especially when they mention "Laravel-style docs", "Taylor Otwell style", "elegant documentation", or want to transform existing README/docs into professional, developer-friendly documentation. Also trigger when the user provides a GitHub URL and asks for documentation, wants to rewrite messy docs, or wants to create docs from scratch by analyzing source code. Works for any language or framework, not just PHP/Laravel.
---

# Laravel-Style Documentation Generator

Generate beautiful, developer-friendly documentation in the style of Laravel's official docs — widely regarded as the gold standard for framework and package documentation.

## Overview

This skill analyzes a GitHub repository (or local codebase) and produces documentation that follows the philosophy and writing patterns of Taylor Otwell's Laravel documentation. The output feels like a knowledgeable friend explaining things to you — conversational yet authoritative, code-first, progressively layered from simple to complex.

## Workflow

### Step 1: Analyze the Repository

When the user provides a GitHub repository URL or local path:

1. **Clone or fetch** the repository
2. **Scan the codebase** to understand:
   - Directory structure and architecture
   - Public API surface (classes, methods, functions, endpoints)
   - Existing documentation (README, docs/, wiki, inline comments)
   - Configuration files and setup requirements
   - Test files (these reveal intended usage patterns)
   - Example files or demo code
3. **Identify documentation scope**: Is this a package, full application, API, CLI tool, or library?
4. **Ask the user** (if needed): What audience level? What sections matter most? Any existing docs to preserve or rework?

### Step 2: Plan the Documentation Structure

Read `/mnt/skills/user/laravel-docs-style/references/style-guide.md` for the complete style guide before writing.

Organize docs following the Laravel pattern:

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

Each page follows this internal structure:
- **Introduction paragraph** — What this feature is and why you'd use it (2-3 sentences max)
- **Basic usage** — Simplest possible example that works
- **Progressive complexity** — Layer on options, configuration, edge cases
- **Cross-references** — Link to related pages naturally in prose

### Step 3: Write the Documentation

Apply every principle from the style guide. The key rules:

1. **Open with empathy, not jargon.** The first sentence tells the developer what this thing *does for them*.
2. **Code is the star.** Short prose paragraphs (2-3 sentences) between generous, realistic code examples.
3. **Use the Laravel voice.** "You may use...", "If you would like to...", "Of course, you are free to..."
4. **Progressive disclosure.** Start with the 80% use case. Advanced usage comes later, clearly marked.
5. **No orphan concepts.** Every feature mentioned gets an example. Every example is runnable.
6. **Callouts for important notes.** Use `> [!NOTE]`, `> [!TIP]`, and `> [!WARNING]` sparingly for genuinely important asides.

### Step 4: Output Format

- Generate as individual Markdown files (one per documentation page)
- If the user wants a single file, consolidate with clear `#` / `##` hierarchy
- If the project already has docs, produce a diff-friendly rewrite or a clean replacement — ask the user which they prefer
- Always include a suggested sidebar/navigation order

## What This Skill Is NOT

- This is NOT a code documentation generator (PHPDoc, JSDoc, etc.) — it generates *human* documentation
- This is NOT a changelog or release notes generator
- This does NOT modify source code — only produces documentation files

## Adapting to Non-PHP Projects

The Laravel documentation style works for any language or framework. When documenting a Python package, a Rust crate, a Node module, or a Go library, adapt the code examples to that language but keep the *voice*, *structure*, and *progressive disclosure* pattern intact. The elegance is in the prose and organization, not the language.

## Reference

Before writing any documentation, ALWAYS read the full style guide:

→ `references/style-guide.md` — Complete writing style guide with patterns, phrases, anti-patterns, and examples
