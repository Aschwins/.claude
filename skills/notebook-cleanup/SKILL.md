---
name: notebook-cleanup
description: |
  Use this skill when the user wants to clean up, refactor, or standardize a Python Jupyter notebook
  (PEP8-ish style, clearer structure, reproducible top-to-bottom run) while preserving behavior and outputs.
  Do NOT use for general Python scripts unless the user explicitly says it is a notebook or provides an .ipynb.
argument-hint: "[path-to-notebook.ipynb] (optional)"
disable-model-invocation: false
allowed-tools: Read, Grep, Edit, Bash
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

## Use supporting files
- Use TEMPLATE.md to keep output consistent.
- Use examples/expected-output.md to match formatting.
