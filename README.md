# ism2411-lab13"""
ISM2411 Lab 13 — First DataFrame — Retail Sales Explorer
Name: Roberto Santo

Self-Assessment

1. A boolean filter selects only the rows that meet a condition.
   For example, df[df["region"] == "South"] returns only rows
   where the region is South.

2. df["revenue"] returns a Series (one column).
   df[["revenue"]] returns a DataFrame (still one column, but in
   DataFrame format). The distinction matters when methods require
   a DataFrame instead of a Series.

3. The biggest advantage of pandas over Excel is automation.
   Pandas can analyze thousands of rows with reusable code, making
   large datasets faster and easier to process consistently.
"""

import pandas as pd

# Exercise 1 - Load it
df = pd.read_csv("data/retail_sales.csv")

print("HEAD")
print(df.head())

print("\nSHAPE")
print(df.shape)

print("\nCOLUMNS")
print(df.columns.tolist())

print("\nDTYPES")
print(df.dtypes)

# Exercise 2 - Filter by region
south = df[df["region"] == "South"]

print("\nSOUTH ROW COUNT")
print(len(south))

print("\nSOUTH HEAD")
print(south.head())

# Exercise 3 - Top 5 by revenue
print("\nTOP 5 REVENUE")
print(df.sort_values("revenue", ascending=False).head(5))

# Exercise 4 - Two-condition filter
big_south = df[(df["region"] == "South") & (df["revenue"] > 1000)]

print("\nBIG SOUTH COUNT")
print(len(big_south))

print("\nBIG SOUTH HEAD")
print(big_south.head())

# Exercise 5 - New column
df["per_unit"] = df["revenue"] / df["quantity"]

print("\nHEAD WITH PER_UNIT")
print(df.head())

print("\nMEAN PER UNIT")
print(df["per_unit"].mean())

# Exercise 6 - Unique values
print("\nUNIQUE REGIONS")
print(df["region"].unique())

print("\nREGION COUNTS")
print(df["region"].value_counts())

# Exercise 7 - Select columns
subset = df[["region", "product", "revenue"]]

print("\nSUBSET SHAPE")
print(subset.shape)

# Exercise 8 - Save
df.to_csv("data/explored.csv", index=False)

print("\nSaved: data/explored.csv")
