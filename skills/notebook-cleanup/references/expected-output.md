# Expected Output Example

This example shows a "before" and "after" for notebook cleanup using Jupytext percent format.

---

## BEFORE: Messy Notebook (analysis.ipynb)

```python
# Notebook with various issues:
# - Scattered imports
# - Hardcoded values
# - Duplicate code
# - No structure
# - Poor naming

import pandas as pd
x = pd.read_csv('/Users/bob/desktop/data.csv')
print(x.shape)

import numpy as np
import matplotlib.pyplot as plt
x['new_col'] = x['value'] * 2
x['new_col2'] = x['value'] * 3

# Another cell
plt.figure(figsize=(10,6))
plt.hist(x['value'], bins=20)
plt.title('Distribution')
plt.show()

# Yet another cell
y = x[x['category']=='A']
y['processed'] = y['value'] * 2
result1 = y['processed'].mean()
print(result1)

# And another
z = x[x['category']=='B'] 
z['processed'] = z['value'] * 2
result2 = z['processed'].mean()
print(result2)

# Model stuff
from sklearn.linear_model import LinearRegression
model = LinearRegression()
model.fit(x[['value']], x['target'])
print(model.score(x[['value']], x['target']))
```

---

## AFTER: Cleaned Notebook (analysis.py)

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
# # Data Analysis Notebook
#
# **Purpose:** Analyze value distributions by category and build prediction model
#
# **Inputs:**
# - `data/input.csv` with columns: value, category, target
#
# **Outputs:**
# - Distribution plots
# - Category-specific statistics
# - Model performance metrics
#
# **Usage:** Run all cells from top to bottom

# %% [markdown]
# ## Setup

# %%
# Standard library imports
from pathlib import Path

# Third-party imports
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from sklearn.linear_model import LinearRegression

# %% [markdown]
# ## Configuration

# %%
# Configuration and constants
RANDOM_SEED = 42
DATA_PATH = Path("data/input.csv")
REQUIRED_COLUMNS = ['value', 'category', 'target']

# Set random seed
np.random.seed(RANDOM_SEED)

# %% [markdown]
# ## Load Data

# %%
def load_and_validate_data(filepath: Path) -> pd.DataFrame:
    """
    Load CSV data and validate required columns.
    
    Parameters
    ----------
    filepath : Path
        Path to input CSV file
        
    Returns
    -------
    pd.DataFrame
        Validated dataframe
    """
    df = pd.read_csv(filepath)
    
    # Validation
    assert not df.empty, "Dataset is empty"
    missing_cols = set(REQUIRED_COLUMNS) - set(df.columns)
    assert not missing_cols, f"Missing columns: {missing_cols}"
    
    return df

# %%
df = load_and_validate_data(DATA_PATH)
print(f"Loaded {df.shape[0]} rows, {df.shape[1]} columns")

# %% [markdown]
# ## Data Preprocessing

# %%
# Create derived features
df['value_doubled'] = df['value'] * 2
df['value_tripled'] = df['value'] * 3

# %% [markdown]
# ## Exploratory Data Analysis

# %%
# Visualize value distribution
plt.figure(figsize=(10, 6))
plt.hist(df['value'], bins=20)
plt.title('Distribution of Value')
plt.xlabel('Value')
plt.ylabel('Frequency')
plt.show()

# %% [markdown]
# ## Category Analysis

# %%
def calculate_category_stats(df: pd.DataFrame, category: str) -> float:
    """
    Calculate mean of processed values for a specific category.
    
    Parameters
    ----------
    df : pd.DataFrame
        Input dataframe
    category : str
        Category to filter for
        
    Returns
    -------
    float
        Mean of processed values
    """
    category_df = df[df['category'] == category].copy()
    category_df['processed'] = category_df['value'] * 2
    return category_df['processed'].mean()

# %%
# Calculate statistics by category
categories = ['A', 'B']
for cat in categories:
    mean_value = calculate_category_stats(df, cat)
    print(f"Category {cat} - Mean processed value: {mean_value:.2f}")

# %% [markdown]
# ## Modeling

# %%
# Train linear regression model
model = LinearRegression()
X = df[['value']]
y = df['target']

model.fit(X, y)
score = model.score(X, y)

print(f"Model R² score: {score:.4f}")

# %% [markdown]
# ## Results
#
# - Distribution visualized
# - Category statistics computed
# - Model trained with R² score shown above
```

---

## Key Improvements Made

1. **Structure**: Added clear markdown sections (Setup, Config, Load Data, EDA, etc.)
2. **Header documentation**: Purpose, inputs, outputs, usage
3. **Imports**: Organized by standard/third-party, all at top
4. **Configuration**: Centralized paths, seeds, and constants
5. **Functions**: Extracted duplicate code into `calculate_category_stats()` with type hints and docstrings
6. **Validation**: Added data validation with clear error messages
7. **Naming**: Changed `x`, `y`, `z` to descriptive names `df`, `category_df`
8. **Reproducibility**: Set random seed, made execution order-independent
9. **Comments**: Added helpful context without over-commenting
10. **Format**: Proper Jupytext percent format with YAML header