# Notebook Cleanup Output Template

This template shows the mandatory Jupytext percent format for cleaned notebooks.

## Structure

```python
# ---
# jupyter:
#   jupytext:
#     text_representation:
#       extension: .py
#       format_name: percent
#       format_version: '1.3'
#       jupytext_version: 1.19.1
#   kernelspec:
#     display_name: Python 3
#     language: python
#     name: python3
# ---

# %% [markdown]
# # Notebook Title
# 
# **Purpose:** Brief description of what this notebook does
# 
# **Inputs:** 
# - List data sources
# - Files, databases, APIs
# 
# **Outputs:**
# - Artifacts produced
# - Plots, models, reports
# 
# **Usage:** Run all cells from top to bottom

# %% [markdown]
# ## Setup

# %%
# Standard library imports
import os
from pathlib import Path

# Third-party imports
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

# %% [markdown]
# ## Configuration

# %%
# Configuration and constants
RANDOM_SEED = 42
DATA_PATH = Path("data/input.csv")
OUTPUT_PATH = Path("output/")

# Set random seeds for reproducibility
np.random.seed(RANDOM_SEED)

# %% [markdown]
# ## Load Data

# %%
# Load and validate data
df = pd.read_csv(DATA_PATH)

# Basic validation
assert not df.empty, "Dataset is empty"
assert "target_column" in df.columns, "Missing required column"

print(f"Loaded {len(df)} rows")

# %% [markdown]
# ## Analysis Section

# %%
# Analysis code here
result = df.describe()
result

# %% [markdown]
# ## Results

# %%
# Final results and exports
print("Analysis complete")
```

## Key Format Rules

1. **YAML header** at top with jupyter metadata
2. **Markdown cells** use `# %% [markdown]`
3. **Code cells** use `# %%`
4. **All content** must be in a single .py file
5. **Comments** should be clear and concise
6. **Structure** should have clear sections with markdown headers
