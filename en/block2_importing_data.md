# 📥 Block 2: Importing and Loading Data

> **Dataset:** [Titanic Dataset - Kaggle](https://www.kaggle.com/datasets/yasserh/titanic-dataset)  
> **Topics:** CSV, delimiters, Excel, `head` and `tail`.

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")
```

---

## Exercise 5

Import the Titanic dataset and display the **first 10 rows**.

<details>
<summary>💡 Show solution</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")
print(df.head(10))
```

> 💬 Without an argument, `head()` shows 5 rows by default. Passing `10` returns the first ten.

</details>

---

## Exercise 6

Use the appropriate method to display only the **last 8 rows** of the dataset.

<details>
<summary>💡 Show solution</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")
print(df.tail(8))
```

> 💬 `tail()` reads from the end of the DataFrame. Without an argument it shows 5 rows; here we request 8.

</details>

---

## Exercise 7

Import the dataset forcing Pandas to read **only the first 50 rows** of the file.

<details>
<summary>💡 Show solution</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv", nrows=50)
print(df.shape)   # Should print (50, number_of_columns)
```

> 💬 The `nrows` parameter limits how much of the file is read from disk — very useful for large files.

</details>

---

## Exercise 8

Simulate a **common delimiter mistake** by loading the file with `sep='|'` and observe how Pandas reacts.

<details>
<summary>💡 Show solution</summary>

```python
import pandas as pd

df_error = pd.read_csv("Titanic-Dataset.csv", sep="|")
print(df_error.head(3))
print("Number of columns:", len(df_error.columns))
```

**What happens?**  
Pandas does not raise an error, but **treats each entire row as a single column** because `|` does not exist as a separator in this file. The result is a DataFrame with one column containing the full raw text of each row.

**Approximate output:**
```
                                   PassengerId,Survived,...
0    1,0,3,"Braund, Mr. Owen Harris",male,22,1,0,A/...
1    2,1,1,"Cumings, Mrs. John Bradley...
...
Number of columns: 1
```

> 💬 The real CSV uses commas as its separator. Always check the delimiter by opening the file in a text editor before importing.

</details>

---

*← [Block 1](./block1_first_steps.md) · Next → [Block 3: Exploration and Columns](./block3_exploration_columns.md)*
