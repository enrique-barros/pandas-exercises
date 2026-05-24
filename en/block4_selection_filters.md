# 🔍 Block 4: Advanced Selection and Filters

> **Dataset:** [Titanic Dataset - Kaggle](https://www.kaggle.com/datasets/yasserh/titanic-dataset)  
> **Topics:** `loc`, `iloc` and conditional logic.

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")
```

---

## Exercise 16

Extract the data from rows at **positions 100 to 105 (inclusive)** using `iloc`.

<details>
<summary>💡 Show solution</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")
print(df.iloc[100:106])
```

> 💬 With `iloc` the upper bound is **exclusive**, so we use `106` to include position 105.  
> Remember: `iloc` works with **integer positions** (like Python lists), while `loc` works with **index labels**.

</details>

---

## Exercise 17

Select the `Name` and `Fare` columns for rows with **exact index labels 20, 30 and 40** using `loc`.

<details>
<summary>💡 Show solution</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")
print(df.loc[[20, 30, 40], ["Name", "Fare"]])
```

**Expected output:**
```
                                                 Name      Fare
20                          Fynney, Mr. Joseph J     26.0000
30     Mikkelsen, Mr. Else                           12.2750
40     Ahlin, Mrs. Johan (Johanna Persdotter ...)     9.4750
```

> 💬 With `loc` both bounds are **inclusive**. Lists of index labels and column names are passed with double brackets `[[...]]`.

</details>

---

## Exercise 18

Filter the dataset to show only **male passengers** (`Sex == 'male'`).

<details>
<summary>💡 Show solution</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")

males = df[df["Sex"] == "male"]
print(males.shape)       # (577, 12)
print(males.head())
```

> 💬 The condition `df["Sex"] == "male"` produces a boolean Series. Passing it inside brackets returns only the rows where the value is `True`.

</details>

---

## Exercise 19

Find all passengers who **paid more than $100** (`Fare > 100`) **and survived** (`Survived == 1`).

<details>
<summary>💡 Show solution</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")

mask = (df["Fare"] > 100) & (df["Survived"] == 1)
result = df[mask]

print(f"Passengers found: {len(result)}")
print(result[["Name", "Fare", "Survived"]].head(10))
```

> 💬 When combining conditions in Pandas, **always** wrap each one in parentheses and use `&` (AND) or `|` (OR) instead of `and` / `or`.

</details>

---

## Exercise 20

Filter passengers who travelled in **first class** (`Pclass == 1`) **OR** were **younger than 10 years old**.

<details>
<summary>💡 Show solution</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")

mask = (df["Pclass"] == 1) | (df["Age"] < 10)
result = df[mask]

print(f"Passengers found: {len(result)}")
print(result[["Name", "Pclass", "Age"]].head(10))
```

> 💬 The `|` operator applies **OR** logic row by row. A row is included if it satisfies **at least one** of the two conditions.

</details>

---

*← [Block 3](./block3_exploration_columns.md) · Next → [Block 5: Data Cleaning](./block5_data_cleaning.md)*
