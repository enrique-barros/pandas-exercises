# 🧹 Block 5: Data Cleaning and Formatting

> **Dataset:** [Titanic Dataset - Kaggle](https://www.kaggle.com/datasets/yasserh/titanic-dataset)  
> **Topics:** Nulls, duplicates, renaming and sorting.

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")
```

---

## Exercise 21

Identify the **total number of null values** in each column of the dataset.

<details>
<summary>💡 Show solution</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")
print(df.isnull().sum())
```

**Expected output:**
```
PassengerId      0
Survived         0
Pclass           0
Name             0
Sex              0
Age            177   ← 177 nulls
SibSp            0
Parch            0
Ticket           0
Fare             0
Cabin          687   ← 687 nulls
Embarked         2   ← 2 nulls
dtype: int64
```

> 💬 `isnull()` generates a boolean DataFrame and `sum()` counts the `True` values column by column (True = 1, False = 0).

</details>

---

## Exercise 22

Drop all rows where the `Embarked` column contains a **null value**.

<details>
<summary>💡 Show solution</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")

print("Rows before:", len(df))
df.dropna(subset=["Embarked"], inplace=True)
print("Rows after:", len(df))
```

**Expected output:**
```
Rows before: 891
Rows after: 889
```

> 💬 The `subset` parameter restricts the drop to rows that have nulls **only in that column**, leaving the rest untouched.

</details>

---

## Exercise 23

Fill all null values in the `Age` column with the **mean age** of all passengers.

<details>
<summary>💡 Show solution</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")

mean_age = df["Age"].mean()
df["Age"].fillna(mean_age, inplace=True)

print(f"Mean used: {mean_age:.2f}")
print(f"Remaining nulls in Age: {df['Age'].isnull().sum()}")
```

**Expected output:**
```
Mean used: 29.70
Remaining nulls in Age: 0
```

> 💬 Filling with the mean is a basic **imputation** technique. For more accurate analysis, methods like KNN Imputer can be used.

</details>

---

## Exercise 24

Check whether there are any **duplicate rows** in the dataset based on the `Name` column.

<details>
<summary>💡 Show solution</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")

duplicates = df[df.duplicated(subset=["Name"], keep=False)]
print(f"Duplicate rows found: {len(duplicates)}")
print(duplicates[["Name", "Age", "Fare"]])
```

> 💬 `keep=False` marks **all** occurrences of a duplicate (not just the second one). Using `keep='first'` would only flag the repeated entries.

</details>

---

## Exercise 25

Rename the columns `Fare` and `Pclass` to `Ticket_Price` and `Passenger_Class` respectively.

<details>
<summary>💡 Show solution</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")

df.rename(columns={
    "Fare": "Ticket_Price",
    "Pclass": "Passenger_Class"
}, inplace=True)

print(df[["Passenger_Class", "Ticket_Price"]].head())
```

> 💬 The dictionary passed to `rename` maps `{old_name: new_name}`. You can rename as many columns as needed in a single call.

</details>

---

## Exercise 26

**Sort** the DataFrame from highest to lowest by passenger `Age`.

<details>
<summary>💡 Show solution</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")

df_sorted = df.sort_values(by="Age", ascending=False)
print(df_sorted[["Name", "Age"]].head(10))
```

**Expected output (first rows):**
```
                              Name   Age
630    Barkworth, Mr. Algernon H   80.0
851    Svensson, Mr. Johan         74.0
96     Goldschmidt, Mr. George B   71.0
...
```

> 💬 `ascending=False` sorts in **descending** order (highest to lowest). To sort by multiple columns use a list: `by=["Pclass", "Age"]`.

</details>

---

*← [Block 4](./block4_selection_filters.md) · Next → [Block 6: Transformation and Grouping](./block6_transformation_grouping.md)*
