# 🛠️ Block 3: Exploration and Basic Columns

> **Dataset:** [Titanic Dataset - Kaggle](https://www.kaggle.com/datasets/yasserh/titanic-dataset)  
> **Topics:** `describe`, operations, adding, dropping and reordering columns.

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")
```

---

## Exercise 9

Get the **data type** (`dtypes`) of each column and identify which ones are numeric and which are text.

<details>
<summary>💡 Show solution</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")
print(df.dtypes)
```

**Expected output:**
```
PassengerId      int64
Survived         int64
Pclass           int64
Name            object   ← text
Sex             object   ← text
Age            float64
SibSp            int64
Parch            int64
Ticket          object   ← text
Fare           float64
Cabin           object   ← text
Embarked        object   ← text
```

> 💬 Types `int64` and `float64` are numeric. The `object` type in Pandas usually means string data.

</details>

---

## Exercise 10

Generate the **statistical summary** (`describe()`) for the numeric column `Age` only.

<details>
<summary>💡 Show solution</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")
print(df["Age"].describe())
```

**Expected output:**
```
count    714.000000
mean      29.699118
std       14.526497
min        0.420000
25%       20.125000
50%       28.000000
75%       38.000000
max       80.000000
Name: Age, dtype: float64
```

> 💬 Notice `count` is 714, not 891 — there are **177 null values** in the Age column.

</details>

---

## Exercise 11

Calculate the **exact percentage** of passengers who survived using the `Survived` column.

<details>
<summary>💡 Show solution</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")

percentage = df["Survived"].mean() * 100
print(f"Survival rate: {percentage:.2f}%")
```

**Expected output:**
```
Survival rate: 38.38%
```

> 💬 Because `Survived` contains only 0s and 1s, the mean is directly equivalent to the proportion of survivors.

</details>

---

## Exercise 12

Create a new column called `Fare_Tax` that calculates the ticket price (`Fare`) multiplied by `1.21`.

<details>
<summary>💡 Show solution</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")

df["Fare_Tax"] = df["Fare"] * 1.21
print(df[["Fare", "Fare_Tax"]].head())
```

**Expected output:**
```
      Fare  Fare_Tax
0   7.2500    8.7725
1  71.2833   86.2527
2   7.9250    9.5893
3  53.1000   64.2510
4   8.0500    9.7405
```

</details>

---

## Exercise 13

Drop `PassengerId` and `Ticket` **simultaneously** without creating a new DataFrame (modify the original in place).

<details>
<summary>💡 Show solution</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")

df.drop(columns=["PassengerId", "Ticket"], inplace=True)
print(df.columns.tolist())
```

**Expected output:**
```
['Survived', 'Pclass', 'Name', 'Sex', 'Age', 'SibSp', 'Parch', 'Fare', 'Cabin', 'Embarked']
```

> 💬 `inplace=True` modifies the DataFrame directly instead of returning a copy.

</details>

---

## Exercise 14

**Reorder the columns** so that `Sex` appears immediately before `Name`.

<details>
<summary>💡 Show solution</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")

cols = df.columns.tolist()
cols.remove("Sex")
pos_name = cols.index("Name")
cols.insert(pos_name, "Sex")

df = df[cols]
print(df.columns.tolist())
```

**Expected output:**
```
['PassengerId', 'Survived', 'Pclass', 'Sex', 'Name', 'Age', 'SibSp', 'Parch', 'Ticket', 'Fare', 'Cabin', 'Embarked']
```

> 💬 You can also list the column order manually for full control:  
> `df = df[['PassengerId', 'Survived', 'Pclass', 'Sex', 'Name', ...]]`

</details>

---

## Exercise 15

**Export** the modified DataFrame to a CSV file named `titanic_processed.csv`, omitting the Pandas auto-index.

<details>
<summary>💡 Show solution</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")
# (Apply any previous modifications here...)

df.to_csv("titanic_processed.csv", index=False)
print("File exported successfully.")
```

> 💬 `index=False` prevents Pandas from writing the numeric row index (0, 1, 2...) as a column in the output CSV.

</details>

---

*← [Block 2](./block2_importing_data.md) · Next → [Block 4: Advanced Selection and Filters](./block4_selection_filters.md)*
