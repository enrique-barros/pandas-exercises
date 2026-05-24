# 🛠️ Bloque 3: Exploración y Columnas Básicas

> **Dataset:** [Titanic Dataset - Kaggle](https://www.kaggle.com/datasets/yasserh/titanic-dataset)  
> **Temas:** `describe`, operaciones, añadir, eliminar y ordenar columnas.

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")
```

---

## Ejercicio 9

Obtén el **tipo de datos** (`dtypes`) de cada columna e identifica cuáles son numéricas y cuáles son de texto.

<details>
<summary>💡 Ver solución</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")
print(df.dtypes)
```

**Salida esperada:**
```
PassengerId      int64
Survived         int64
Pclass           int64
Name            object   ← texto
Sex             object   ← texto
Age            float64
SibSp            int64
Parch            int64
Ticket          object   ← texto
Fare           float64
Cabin           object   ← texto
Embarked        object   ← texto
```

> 💬 Los tipos `int64` y `float64` son numéricos. El tipo `object` generalmente indica cadenas de texto en Pandas.

</details>

---

## Ejercicio 10

Genera el **resumen estadístico** (`describe()`) únicamente para la columna numérica `Age`.

<details>
<summary>💡 Ver solución</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")
print(df["Age"].describe())
```

**Salida esperada:**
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

> 💬 Fíjate que `count` es 714, no 891: hay **177 valores nulos** en la columna Age.

</details>

---

## Ejercicio 11

Calcula el **porcentaje exacto** de pasajeros que sobrevivieron utilizando la columna `Survived`.

<details>
<summary>💡 Ver solución</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")

porcentaje = df["Survived"].mean() * 100
print(f"Porcentaje de supervivientes: {porcentaje:.2f}%")
```

**Salida esperada:**
```
Porcentaje de supervivientes: 38.38%
```

> 💬 Como `Survived` contiene 0 y 1, la media equivale directamente a la proporción de supervivientes.

</details>

---

## Ejercicio 12

Crea una nueva columna llamada `Fare_Iva` que calcule el precio del billete (`Fare`) multiplicando su valor por `1.21`.

<details>
<summary>💡 Ver solución</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")

df["Fare_Iva"] = df["Fare"] * 1.21
print(df[["Fare", "Fare_Iva"]].head())
```

**Salida esperada:**
```
      Fare  Fare_Iva
0   7.2500    8.7725
1  71.2833   86.2527
2   7.9250    9.5893
3  53.1000   64.2510
4   8.0500    9.7405
```

</details>

---

## Ejercicio 13

Elimina de forma simultánea las columnas `PassengerId` y `Ticket` **sin crear un DataFrame nuevo** (modificando el original).

<details>
<summary>💡 Ver solución</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")

df.drop(columns=["PassengerId", "Ticket"], inplace=True)
print(df.columns.tolist())
```

**Salida esperada:**
```
['Survived', 'Pclass', 'Name', 'Sex', 'Age', 'SibSp', 'Parch', 'Fare', 'Cabin', 'Embarked']
```

> 💬 El parámetro `inplace=True` modifica el DataFrame directamente en lugar de devolver una copia.

</details>

---

## Ejercicio 14

**Intercambia el orden de las columnas** para que la columna `Sex` aparezca justo antes de la columna `Name`.

<details>
<summary>💡 Ver solución</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")

# Construimos la lista de columnas con el nuevo orden
columnas = df.columns.tolist()
columnas.remove("Sex")
pos_name = columnas.index("Name")
columnas.insert(pos_name, "Sex")

df = df[columnas]
print(df.columns.tolist())
```

**Salida esperada:**
```
['PassengerId', 'Survived', 'Pclass', 'Sex', 'Name', 'Age', 'SibSp', 'Parch', 'Ticket', 'Fare', 'Cabin', 'Embarked']
```

> 💬 También puedes listar el orden manualmente si prefieres mayor control:  
> `df = df[['PassengerId', 'Survived', 'Pclass', 'Sex', 'Name', ...]]`

</details>

---

## Ejercicio 15

**Exporta** el DataFrame modificado a un archivo CSV llamado `titanic_procesado.csv` omitiendo el índice automático de Pandas.

<details>
<summary>💡 Ver solución</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")
# (Aquí aplicarías todas las modificaciones previas...)

df.to_csv("titanic_procesado.csv", index=False)
print("Archivo exportado correctamente.")
```

> 💬 `index=False` evita que Pandas escriba la columna de índice numérico (0, 1, 2...) en el CSV resultante.

</details>

---

*← [Bloque 2](./bloque2_importacion_datos.md) · Siguiente → [Bloque 4: Selección Avanzada y Filtros](./bloque4_seleccion_filtros.md)*
