# 🧹 Bloque 5: Limpieza de Datos y Formato

> **Dataset:** [Titanic Dataset - Kaggle](https://www.kaggle.com/datasets/yasserh/titanic-dataset)  
> **Temas:** Nulos, duplicados, renombrar y ordenar.

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")
```

---

## Ejercicio 21

Identifica el **número total de valores nulos** que tiene cada columna del dataset.

<details>
<summary>💡 Ver solución</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")
print(df.isnull().sum())
```

**Salida esperada:**
```
PassengerId      0
Survived         0
Pclass           0
Name             0
Sex              0
Age            177   ← 177 nulos
SibSp            0
Parch            0
Ticket           0
Fare             0
Cabin          687   ← 687 nulos
Embarked         2   ← 2 nulos
dtype: int64
```

> 💬 `isnull()` genera un DataFrame de booleanos y `sum()` los suma columna a columna (True = 1, False = 0).

</details>

---

## Ejercicio 22

Elimina todas las filas donde la columna `Embarked` contenga un **valor nulo**.

<details>
<summary>💡 Ver solución</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")

print("Filas antes:", len(df))
df.dropna(subset=["Embarked"], inplace=True)
print("Filas después:", len(df))
```

**Salida esperada:**
```
Filas antes: 891
Filas después: 889
```

> 💬 El parámetro `subset` limita la eliminación a las filas que tienen nulos **solo en esa columna**, sin afectar al resto.

</details>

---

## Ejercicio 23

Rellena todos los valores nulos de la columna `Age` utilizando la **media de edad** de todos los pasajeros.

<details>
<summary>💡 Ver solución</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")

media_edad = df["Age"].mean()
df["Age"].fillna(media_edad, inplace=True)

print(f"Media usada: {media_edad:.2f}")
print(f"Nulos restantes en Age: {df['Age'].isnull().sum()}")
```

**Salida esperada:**
```
Media usada: 29.70
Nulos restantes en Age: 0
```

> 💬 Rellenar con la media es una técnica de **imputación** sencilla. Para análisis más precisos se pueden usar técnicas como KNN Imputer.

</details>

---

## Ejercicio 24

Busca si existen **filas duplicadas** en el dataset basándote en la columna `Name`.

<details>
<summary>💡 Ver solución</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")

duplicados = df[df.duplicated(subset=["Name"], keep=False)]
print(f"Filas duplicadas encontradas: {len(duplicados)}")
print(duplicados[["Name", "Age", "Fare"]])
```

> 💬 `keep=False` marca **todas** las ocurrencias del duplicado (no solo la segunda). Con `keep='first'` solo marcaría las repeticiones.

</details>

---

## Ejercicio 25

Cambia el nombre de las columnas `Fare` y `Pclass` a `Precio_Billete` y `Clase_Pasajero` respectivamente.

<details>
<summary>💡 Ver solución</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")

df.rename(columns={
    "Fare": "Precio_Billete",
    "Pclass": "Clase_Pasajero"
}, inplace=True)

print(df[["Clase_Pasajero", "Precio_Billete"]].head())
```

> 💬 El diccionario pasado a `rename` mapea `{nombre_antiguo: nombre_nuevo}`. Puedes renombrar tantas columnas como quieras en una sola llamada.

</details>

---

## Ejercicio 26

**Ordena** el DataFrame de mayor a menor según la edad (`Age`) de los pasajeros.

<details>
<summary>💡 Ver solución</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")

df_ordenado = df.sort_values(by="Age", ascending=False)
print(df_ordenado[["Name", "Age"]].head(10))
```

**Salida esperada (primeras filas):**
```
                            Name   Age
630    Barkworth, Mr. Algernon H  80.0
851    Svensson, Mr. Johan        74.0
96     Goldschmidt, Mr. George B  71.0
...
```

> 💬 Con `ascending=False` el orden es **descendente** (mayor a menor). Para ordenar por varias columnas usa una lista: `by=["Pclass", "Age"]`.

</details>

---

*← [Bloque 4](./bloque4_seleccion_filtros.md) · Siguiente → [Bloque 6: Transformación y Agrupación](./bloque6_transformacion_agrupacion.md)*
