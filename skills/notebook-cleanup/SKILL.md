---
name: notebook-cleanup
description: |
  Comprehensive Jupyter notebook cleanup and refactoring for Python notebooks (.ipynb files).
  
  Use this skill when users want to:
  - Clean up or refactor a Jupyter notebook
  - Standardize notebook structure and formatting
  - Improve code organization and readability
  - Make notebooks reproducible (top-to-bottom execution)
  - Convert notebooks to Jupytext percent format (.py)
  - Apply PEP8-style conventions to notebook code
  - Eliminate code duplication in notebooks
  - Add proper documentation and structure to notebooks
  
  The skill focuses on preserving behavior and outputs while improving code quality,
  structure, and maintainability. Outputs cleaned notebooks in Jupytext percent format.
  
  Do NOT use for general Python scripts unless explicitly identified as notebooks or .ipynb files.
argument-hint: <ipynb-file>
metadata:
  author: "Aschwin Schilperoort"
  version: "0.0.1"

---

# Notebook cleanup skill (Jupyter)

## Goal
Refactor a Jupyter notebook to follow common Python best practices and conventions **without changing its logic or outputs** (unless fixing a clear bug).

Primary outcomes:
- More readable notebook (clear sections, naming, comments)
- Reproducible run from top to bottom (minimal hidden state)
- Less duplication (small functions)
- Consistent config (paths, seeds, parameters)
- Cleaner imports and formatting

## Hard constraints
- Do not add new dependencies.
- Do not remove analysis steps, only reorganize/clean them.
- Keep outputs the same where possible (plots, tables, metrics).
- If you must make a non-trivial change, explain it briefly in comments and in the changelog.

## Default workflow
1) **Scan the notebook**
   - Identify the notebook purpose, inputs, outputs, and the main stages (data load, EDA, features, model, eval).
   - Note any stateful hazards (cells that depend on execution order, hidden globals, mutated dataframes).

2) **Create structure**
   - Add a short top markdown cell:
     - Purpose (1–3 lines)
     - Inputs (files/DB/tables)
     - Outputs (artifacts/metrics/plots)
     - How to run (run all)
   - Add section headings as markdown:
     - Setup
     - Configuration
     - Load data
     - EDA
     - Feature engineering
     - Modeling
     - Evaluation
     - Results / Export

3) **Imports**
   - Reorder imports: standard library, third-party, local.
   - Remove unused imports.
   - Avoid importing inside many cells unless needed for speed or optional features.

4) **Configuration**
   - Add a single config/constants cell near the top:
     - random seed(s)
     - paths
     - key parameters
     - column name constants if helpful
   - Remove hardcoded paths and magic numbers from later cells.

5) **Refactor repeated code**
   - Convert repeated blocks into small functions:
     - type hints
     - docstrings explaining inputs/outputs
   - Keep functions simple and notebook-friendly.
   - Prefer pure functions where reasonable (avoid hidden mutation).

6) **Reproducibility + safety**
   - Set seeds (random, numpy; framework-specific if used).
   - Add basic checks with clear messages:
     - missing columns
     - empty datasets
     - unexpected dtypes
   - Make cell execution idempotent where practical (re-running a cell should not break later cells).

7) **Style + clarity**
   - Consistent naming: snake_case, clear variable names.
   - Remove dead code, commented-out blocks that are no longer needed.
   - Keep comments short and helpful.
   - Keep plotting consistent (titles/labels; avoid scattered style tweaks).

## Mandatory Output Format: Jupytext (.py, percent format)

The cleaned notebook MUST be returned as a Jupytext-compatible Python file
using the "percent" format.

This means:

1) The file must start with a YAML header like this:

# ---
# jupyter:
#   jupytext:
#     text_representation:
#       extension: .py
#       format_name: percent
#       format_version: '1.3'
#       jupytext_version: 1.19.1
#   kernelspec:
#     display_name: <keep original or infer>
#     language: python
#     name: python3
# ---

2) Markdown cells must use:
   # %% [markdown]

3) Code cells must use:
   # %%

4) No JSON .ipynb output.
5) No "## [Markdown Cell]" separators.
6) The output must be a single continuous .py file.

7) Preserve kernel metadata if available. If unknown:
   display_name: python3
   name: python3

8) Keep all markdown content, but improve structure and clarity.

9) Keep commented-out install instructions if relevant,
   but clean and structure them.

## If the notebook is large
Work in passes:
- Pass 1: structure + imports + config
- Pass 2: refactor duplication into functions
- Pass 3: checks + reproducibility + final polish

If content is too long to rewrite fully in one response, prioritize:
- top-of-notebook structure + config + imports
- the most duplicated parts
- any state/order bugs
and clearly list what remains.

## Supporting References

For detailed examples and templates:

- **references/TEMPLATE.md**: Shows the mandatory Jupytext percent format structure with key formatting rules
- **references/expected-output.md**: Provides a complete before/after example demonstrating all cleanup improvements

Read these files when you need:
- Clarification on the exact output format
- Examples of how to structure the YAML header
- Reference for how to organize markdown and code cells
- Examples of typical cleanup transformations
