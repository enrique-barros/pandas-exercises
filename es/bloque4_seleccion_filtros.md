# 🔍 Bloque 4: Selección Avanzada y Filtros

> **Dataset:** [Titanic Dataset - Kaggle](https://www.kaggle.com/datasets/yasserh/titanic-dataset)  
> **Temas:** `loc`, `iloc` y lógica condicional.

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")
```

---

## Ejercicio 16

Extrae los datos de las filas que ocupan las **posiciones de la 100 a la 105** (inclusive) usando `iloc`.

<details>
<summary>💡 Ver solución</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")
print(df.iloc[100:106])
```

> 💬 Con `iloc` el límite superior es **exclusivo**, por eso usamos `106` para incluir la posición 105.  
> Recuerda: `iloc` trabaja con **posiciones enteras** (como Python lists), mientras que `loc` trabaja con **etiquetas de índice**.

</details>

---

## Ejercicio 17

Selecciona las columnas `Name` y `Fare` correspondientes a las filas con **índice exacto 20, 30 y 40** usando `loc`.

<details>
<summary>💡 Ver solución</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")
print(df.loc[[20, 30, 40], ["Name", "Fare"]])
```

**Salida esperada:**
```
                                           Name     Fare
20                 Fynney, Mr. Joseph J         26.0000
30    Mikkelsen, Mr. Else              12.2750
40    Ahlin, Mrs. Johan (Johanna Persdotter ...   9.4750
```

> 💬 Con `loc` los dos límites son **inclusivos**. Las listas de índices y columnas se pasan entre corchetes dobles `[[...]]`.

</details>

---

## Ejercicio 18

Filtra el dataset para mostrar solo a los **pasajeros masculinos** (`Sex == 'male'`).

<details>
<summary>💡 Ver solución</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")

hombres = df[df["Sex"] == "male"]
print(hombres.shape)       # (577, 12)
print(hombres.head())
```

> 💬 La condición `df["Sex"] == "male"` genera una Serie booleana. Al pasarla entre corchetes, Pandas devuelve solo las filas donde el valor es `True`.

</details>

---

## Ejercicio 19

Encuentra todos los pasajeros que **pagaron un billete superior a 100 dólares** (`Fare > 100`) **y sobrevivieron** (`Survived == 1`).

<details>
<summary>💡 Ver solución</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")

filtro = (df["Fare"] > 100) & (df["Survived"] == 1)
resultado = df[filtro]

print(f"Pasajeros encontrados: {len(resultado)}")
print(resultado[["Name", "Fare", "Survived"]].head(10))
```

> 💬 Cuando combinas condiciones en Pandas **siempre** envuelve cada una en paréntesis y usa `&` (AND) o `|` (OR) en lugar de `and` / `or`.

</details>

---

## Ejercicio 20

Filtra los pasajeros que viajaban en **primera clase** (`Pclass == 1`) **O** que tenían **menos de 10 años**.

<details>
<summary>💡 Ver solución</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")

filtro = (df["Pclass"] == 1) | (df["Age"] < 10)
resultado = df[filtro]

print(f"Pasajeros encontrados: {len(resultado)}")
print(resultado[["Name", "Pclass", "Age"]].head(10))
```

> 💬 El operador `|` aplica la lógica **OR** fila a fila. Una fila se incluye si cumple **al menos una** de las dos condiciones.

</details>

---

*← [Bloque 3](./bloque3_exploracion_columnas.md) · Siguiente → [Bloque 5: Limpieza de Datos](./bloque5_limpieza_datos.md)*
