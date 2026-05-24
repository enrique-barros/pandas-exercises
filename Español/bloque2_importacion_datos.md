# 📥 Bloque 2: Importación y Carga de Datos

> **Dataset:** [Titanic Dataset - Kaggle](https://www.kaggle.com/datasets/yasserh/titanic-dataset)  
> **Temas:** CSV, delimitadores, Excel, `head` y `tail`.

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")
```

---

## Ejercicio 5

Importa el dataset del Titanic y muestra las **10 primeras filas** en pantalla.

<details>
<summary>💡 Ver solución</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")
print(df.head(10))
```

> 💬 Sin argumento, `head()` muestra 5 filas por defecto. Pasando `10` obtenemos las primeras diez.

</details>

---

## Ejercicio 6

Usa el método adecuado para visualizar únicamente las **últimas 8 filas** del dataset.

<details>
<summary>💡 Ver solución</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv")
print(df.tail(8))
```

> 💬 `tail()` recorre el DataFrame desde el final. Sin argumento muestra 5; aquí pedimos 8.

</details>

---

## Ejercicio 7

Importa el dataset forzando a Pandas a leer **únicamente las primeras 50 filas** del archivo.

<details>
<summary>💡 Ver solución</summary>

```python
import pandas as pd

df = pd.read_csv("Titanic-Dataset.csv", nrows=50)
print(df.shape)   # Debe mostrar (50, número_de_columnas)
```

> 💬 El parámetro `nrows` limita la lectura del archivo en disco, útil para ficheros muy grandes.

</details>

---

## Ejercicio 8

Simula un **error común de delimitador** intentando cargar el archivo especificando `sep='|'` y observa cómo reacciona Pandas.

<details>
<summary>💡 Ver solución</summary>

```python
import pandas as pd

df_error = pd.read_csv("Titanic-Dataset.csv", sep="|")
print(df_error.head(3))
print("Número de columnas:", len(df_error.columns))
```

**¿Qué ocurre?**  
Pandas no lanza un error, pero **trata toda la fila como una sola columna** porque el delimitador `|` no existe en el archivo. El resultado es un DataFrame con una única columna que contiene el texto completo de cada fila.

**Salida aproximada:**
```
                                              PassengerId,Survived,...
0    1,0,3,"Braund, Mr. Owen Harris",male,22,1,0,A/...
1    2,1,1,"Cumings, Mrs. John Bradley (Florence Br...
...
Número de columnas: 1
```

> 💬 Esto ocurre porque el CSV real usa comas como separador. Siempre verifica el delimitador abriendo el archivo en un editor de texto antes de importarlo.

</details>

---

*← [Bloque 1](./bloque1_primeros_pasos.md) · Siguiente → [Bloque 3: Exploración y Columnas](./bloque3_exploracion_columnas.md)*
