# ⚙️ Bloque 6: Transformación y Agrupación Avanzada

> **Dataset:** [Titanic Dataset - Kaggle](https://www.kaggle.com/datasets/yasserh/titanic-dataset)  
> **Temas:** Conversión de tipos, `apply` y `groupby`.

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")
```

---

## Ejercicio 27

**Convierte** la columna `Fare` (flotante) a tipo de datos entero (`int`).

<details>
<summary>💡 Ver solución</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")

print("Tipo original:", df["Fare"].dtype)
df["Fare"] = df["Fare"].astype(int)
print("Tipo nuevo:", df["Fare"].dtype)
print(df["Fare"].head())
```

**Salida esperada:**
```
Tipo original: float64
Tipo nuevo: int64
0     7
1    71
2     7
3    53
4     8
```

> ⚠️ La conversión a `int` **trunca** los decimales (no redondea). Si el dataset tuviera nulos en `Fare`, esto lanzaría un error; habría que rellenarlos antes.

</details>

---

## Ejercicio 28

Crea una función propia que devuelva `"VIP"` si el pasaje costó más de 50 dólares y `"Estándar"` si costó menos. Aplícala a la columna `Fare` usando `.apply()`.

<details>
<summary>💡 Ver solución</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")

def categorizar_billete(precio):
    if precio > 50:
        return "VIP"
    else:
        return "Estándar"

df["Categoria"] = df["Fare"].apply(categorizar_billete)
print(df[["Fare", "Categoria"]].head(10))
```

**Salida esperada:**
```
      Fare Categoria
0   7.2500  Estándar
1  71.2833       VIP
2   7.9250  Estándar
3  53.1000       VIP
4   8.0500  Estándar
...
```

> 💬 También puedes usar una **lambda** para escribirlo en una sola línea:  
> `df["Categoria"] = df["Fare"].apply(lambda x: "VIP" if x > 50 else "Estándar")`

</details>

---

## Ejercicio 29

**Agrupa** el dataset por `Pclass` (Clase) y calcula el **promedio de edad** de los pasajeros para cada clase.

<details>
<summary>💡 Ver solución</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")

promedio_edad = df.groupby("Pclass")["Age"].mean()
print(promedio_edad)
```

**Salida esperada:**
```
Pclass
1    38.233441
2    29.877630
3    25.140620
Name: Age, dtype: float64
```

> 💬 `groupby` divide el DataFrame en grupos, y luego aplicas una función de agregación (`mean`, `sum`, `count`, etc.) sobre la columna que te interesa.

</details>

---

## Ejercicio 30

Calcula el **total de supervivientes acumulados** agrupando simultáneamente por las columnas `Sex` y `Pclass`.

<details>
<summary>💡 Ver solución</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")

supervivientes = df.groupby(["Sex", "Pclass"])["Survived"].sum()
print(supervivientes)
```

**Salida esperada:**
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

> 💬 Al agrupar por varias columnas el resultado tiene un **MultiIndex**. Puedes convertirlo a tabla plana con `.reset_index()`:

```python
resultado = supervivientes.reset_index()
resultado.columns = ["Sexo", "Clase", "Total_Supervivientes"]
print(resultado)
```

**Salida con reset_index:**
```
      Sexo  Clase  Total_Supervivientes
0   female      1                    91
1   female      2                    70
2   female      3                    72
3     male      1                    45
4     male      2                    17
5     male      3                    47
```

</details>

---

*← [Bloque 5](./bloque5_limpieza_datos.md)*

---

## ✅ ¡Has completado todos los bloques!

| Bloque | Temas |
|--------|-------|
| [Bloque 1](./bloque1_primeros_pasos.md) | Series, DataFrames y estructuras base |
| [Bloque 2](./bloque2_importacion_datos.md) | CSV, delimitadores, head y tail |
| [Bloque 3](./bloque3_exploracion_columnas.md) | describe, añadir, eliminar y ordenar columnas |
| [Bloque 4](./bloque4_seleccion_filtros.md) | loc, iloc y filtros condicionales |
| [Bloque 5](./bloque5_limpieza_datos.md) | Nulos, duplicados, renombrar y ordenar |
| [Bloque 6](./bloque6_transformacion_agrupacion.md) | apply, conversión de tipos y groupby |
