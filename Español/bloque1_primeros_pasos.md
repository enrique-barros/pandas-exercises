# 🎯 Bloque 1: Primeros Pasos y Estructuras

> **Dataset:** [Titanic Dataset - Kaggle](https://www.kaggle.com/datasets/yasserh/titanic-dataset)  
> **Temas:** Series, DataFrames y conceptos base.

---

## Ejercicio 1

Crea una **Serie de Pandas** de forma manual que contenga los nombres de 5 pasajeros del Titanic.

<details>
<summary>💡 Ver solución</summary>

```python
import pandas as pd

nombres = pd.Series([
    "Jack Dawson",
    "Rose DeWitt Bukater",
    "Cal Hockley",
    "Thomas Andrews",
    "Captain Smith"
])

print(nombres)
```

**Salida esperada:**
```
0         Jack Dawson
1    Rose DeWitt Bukater
2         Cal Hockley
3      Thomas Andrews
4      Captain Smith
dtype: object
```

</details>

---

## Ejercicio 2

Crea un **DataFrame manualmente** con 3 columnas: `Pasajero`, `Edad` y `Sobrevivió` (con valores booleanos `True`/`False`).

<details>
<summary>💡 Ver solución</summary>

```python
import pandas as pd

df = pd.DataFrame({
    "Pasajero": ["Jack Dawson", "Rose DeWitt", "Cal Hockley"],
    "Edad": [20, 17, 30],
    "Sobrevivió": [False, True, True]
})

print(df)
```

**Salida esperada:**
```
      Pasajero  Edad  Sobrevivió
0    Jack Dawson    20       False
1    Rose DeWitt    17        True
2    Cal Hockley    30        True
```

</details>

---

## Ejercicio 3

**Convierte un diccionario** de Python que contenga datos de 3 ciudades en un DataFrame de Pandas.

<details>
<summary>💡 Ver solución</summary>

```python
import pandas as pd

ciudades = {
    "Ciudad": ["Madrid", "Barcelona", "Sevilla"],
    "Población": [3_300_000, 1_600_000, 690_000],
    "País": ["España", "España", "España"]
}

df = pd.DataFrame(ciudades)
print(df)
```

**Salida esperada:**
```
      Ciudad  Población    País
0     Madrid    3300000  España
1  Barcelona    1600000  España
2    Sevilla     690000  España
```

</details>

---

## Ejercicio 4

Selecciona el **índice** y los **valores** de una Serie de forma aislada utilizando sus atributos nativos.

<details>
<summary>💡 Ver solución</summary>

```python
import pandas as pd

serie = pd.Series([10, 20, 30, 40], index=["a", "b", "c", "d"])

# Atributo para el índice
print("Índice:", serie.index)

# Atributo para los valores
print("Valores:", serie.values)
```

**Salida esperada:**
```
Índice: Index(['a', 'b', 'c', 'd'], dtype='object')
Valores: [10 20 30 40]
```

> 💬 `.index` devuelve el índice y `.values` devuelve un array de NumPy con los datos.

</details>

---

*Siguiente bloque → [Bloque 2: Importación y Carga de Datos](./bloque2_importacion_datos.md)*
