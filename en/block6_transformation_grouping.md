# ⚙️ Block 6: Transformation and Advanced Grouping

> **Dataset:** [Titanic Dataset - Kaggle](https://www.kaggle.com/datasets/yasserh/titanic-dataset)  
> **Topics:** Type conversion, `apply` and `groupby`.

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")
```

---

## Exercise 27

**Convert** the `Fare` column (float) to integer (`int`) data type.

<details>
<summary>💡 Show solution</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")

print("Original type:", df["Fare"].dtype)
df["Fare"] = df["Fare"].astype(int)
print("New type:", df["Fare"].dtype)
print(df["Fare"].head())
```

**Expected output:**
```
Original type: float64
New type: int64
0     7
1    71
2     7
3    53
4     8
```

> ⚠️ Converting to `int` **truncates** decimals (does not round). If `Fare` had null values, this would raise an error — fill them first.

</details>

---

## Exercise 28

Write a custom function that returns `"VIP"` if the fare was more than $50 and `"Standard"` otherwise. Apply it to the `Fare` column using `.apply()`.

<details>
<summary>💡 Show solution</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")

def categorise_ticket(price):
    if price > 50:
        return "VIP"
    else:
        return "Standard"

df["Category"] = df["Fare"].apply(categorise_ticket)
print(df[["Fare", "Category"]].head(10))
```

**Expected output:**
```
      Fare  Category
0   7.2500  Standard
1  71.2833       VIP
2   7.9250  Standard
3  53.1000       VIP
4   8.0500  Standard
...
```

> 💬 You can also use a **lambda** to write it in one line:  
> `df["Category"] = df["Fare"].apply(lambda x: "VIP" if x > 50 else "Standard")`

</details>

---

## Exercise 29

**Group** the dataset by `Pclass` and calculate the **average age** of passengers in each class.

<details>
<summary>💡 Show solution</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")

avg_age = df.groupby("Pclass")["Age"].mean()
print(avg_age)
```

**Expected output:**
```
Pclass
1    38.233441
2    29.877630
3    25.140620
Name: Age, dtype: float64
```

> 💬 `groupby` splits the DataFrame into groups, then you apply an aggregation function (`mean`, `sum`, `count`, etc.) on the target column.

</details>

---

## Exercise 30

Calculate the **total number of survivors** by grouping simultaneously on `Sex` and `Pclass`.

<details>
<summary>💡 Show solution</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")

survivors = df.groupby(["Sex", "Pclass"])["Survived"].sum()
print(survivors)
```

**Expected output:**
```
Sex     Pclass
female  1         91
        2         70
        3         72
male    1         45
        2         17
        3         47
Name: Survived, dtype: int64
```

> 💬 Grouping by multiple columns produces a **MultiIndex**. You can flatten it with `.reset_index()`:

```python
result = survivors.reset_index()
result.columns = ["Sex", "Class", "Total_Survivors"]
print(result)
```

**Output with reset_index:**
```
      Sex  Class  Total_Survivors
0  female      1               91
1  female      2               70
2  female      3               72
3    male      1               45
4    male      2               17
5    male      3               47
```

</details>

---

*← [Block 5](./block5_data_cleaning.md)*

---

## ✅ All blocks completed!

| Block | Topics |
|-------|--------|
| [Block 1](./block1_first_steps.md) | Series, DataFrames and base structures |
| [Block 2](./block2_importing_data.md) | CSV, delimiters, head and tail |
| [Block 3](./block3_exploration_columns.md) | describe, adding, dropping and reordering columns |
| [Block 4](./block4_selection_filters.md) | loc, iloc and conditional filters |
| [Block 5](./block5_data_cleaning.md) | Nulls, duplicates, renaming and sorting |
| [Block 6](./block6_transformation_grouping.md) | apply, type conversion and groupby |
