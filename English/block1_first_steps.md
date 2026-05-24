# 🎯 Block 1: First Steps and Structures

> **Dataset:** [Titanic Dataset - Kaggle](https://www.kaggle.com/datasets/yasserh/titanic-dataset)  
> **Topics:** Series, DataFrames and core concepts.

---

## Exercise 1

Create a **Pandas Series** manually containing the names of 5 Titanic passengers.

<details>
<summary>💡 Show solution</summary>

```python
import pandas as pd

names = pd.Series([
    "Jack Dawson",
    "Rose DeWitt Bukater",
    "Cal Hockley",
    "Thomas Andrews",
    "Captain Smith"
])

print(names)
```

**Expected output:**
```
0            Jack Dawson
1    Rose DeWitt Bukater
2            Cal Hockley
3         Thomas Andrews
4          Captain Smith
dtype: object
```

</details>

---

## Exercise 2

Create a **DataFrame manually** with 3 columns: `Passenger`, `Age` and `Survived` (with boolean values `True`/`False`).

<details>
<summary>💡 Show solution</summary>

```python
import pandas as pd

df = pd.DataFrame({
    "Passenger": ["Jack Dawson", "Rose DeWitt", "Cal Hockley"],
    "Age": [20, 17, 30],
    "Survived": [False, True, True]
})

print(df)
```

**Expected output:**
```
     Passenger  Age  Survived
0   Jack Dawson   20     False
1   Rose DeWitt   17      True
2   Cal Hockley   30      True
```

</details>

---

## Exercise 3

**Convert a Python dictionary** containing data about 3 cities into a Pandas DataFrame.

<details>
<summary>💡 Show solution</summary>

```python
import pandas as pd

cities = {
    "City": ["Madrid", "Barcelona", "Seville"],
    "Population": [3_300_000, 1_600_000, 690_000],
    "Country": ["Spain", "Spain", "Spain"]
}

df = pd.DataFrame(cities)
print(df)
```

**Expected output:**
```
        City  Population Country
0     Madrid     3300000   Spain
1  Barcelona     1600000   Spain
2    Seville      690000   Spain
```

</details>

---

## Exercise 4

Retrieve the **index** and the **values** of a Series in isolation using its native attributes.

<details>
<summary>💡 Show solution</summary>

```python
import pandas as pd

series = pd.Series([10, 20, 30, 40], index=["a", "b", "c", "d"])

# Index attribute
print("Index:", series.index)

# Values attribute
print("Values:", series.values)
```

**Expected output:**
```
Index: Index(['a', 'b', 'c', 'd'], dtype='object')
Values: [10 20 30 40]
```

> 💬 `.index` returns the index labels and `.values` returns a NumPy array with the data.

</details>

---

*Next → [Block 2: Importing and Loading Data](./block2_importing_data.md)*
