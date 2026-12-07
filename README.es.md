# toyCurvesWithCluster: K-means sobre una curva en movimiento con ruido

**[English version](README.md)**

> **Archivado.** Una práctica de la materia de Machine Learning de diciembre de 2020, conservada tal como se escribió. Los scripts todavía funcionan, pero los valores del criterio de Fisher se calculan mal (ver [Problemas conocidos](#problemas-conocidos)), así que la tabla y la gráfica de J no deben leerse como resultados.

Se genera una curva 2-D que sube en arco cuadro a cuadro (la *curva en movimiento*), se juntan todos los cuadros en una sola matriz de datos y K-means la divide en K clusters. La práctica pedía ver cómo cambian los clusters con el ruido sobre la coordenada Y y con el número de clusters, y medirlo con el criterio de Fisher J. El enunciado completo está en [`PracticalsML_Moving_curve_toy_example.pdf`](PracticalsML_Moving_curve_toy_example.pdf).

![Curva en movimiento dividida en clusters](images/wiithoutNormalize/clustering.png)

## Los scripts

| Archivo | Qué hace |
|---|---|
| [`toy_data_generation.m`](toy_data_generation.m) | Pregunta 1: construye la matriz X con `Nf` cuadros de `N` muestras y dibuja los cuadros uno a uno. Sin ruido y sin clustering |
| [`toy_data_generation_1.m`](toy_data_generation_1.m) | Preguntas 2 y 3: la misma curva más ruido `v` en Y, normalización de X, K-means con `K` clusters, criterio de Fisher J y gráfica de los clusters |
| [`newkmeans.m`](newkmeans.m) | K-means con centros iniciales aleatorios y distancia euclídea, adaptado de [un gist de eminaksehirli](https://gist.github.com/eminaksehirli/2fb6346b24ea16b6c121) |
| [`seed.m`](seed.m) | Fija la semilla de `rand` y `randn` (sintaxis de Octave) |

## Cómo ejecutarlo

La práctica se hizo con Octave 5.2 en Arch Linux y MATLAB R2020a en Windows 10. Desde esta carpeta, en Octave:

```matlab
X = toy_data_generation(5, 300);       % Nf = 5 cuadros, N = 300 muestras por cuadro
X = toy_data_generation_1(5, 300, 3);  % lo mismo, dividido en K = 3 clusters
```

El nivel de ruido no es un argumento: es la variable `v` dentro de `toy_data_generation_1.m` (vale 0 en el repositorio). J se calcula pero no se imprime ni se devuelve; para verlo hay que quitar el `;` después de `J = J_n / J_d`.

## Resultados de 2020

Los nombres de archivo indican el número de cuadros Nf, el nivel de ruido ν y, en el experimento 2, el número de clusters K (`experiment1_8_0.5_5c` es Nf = 8, ν = 0,5, K = 5). En todos, N = 300.

**Experimento 1, la curva sin clustering.** Filas: Nf = 5, 8, 13. Columnas: ν = 0, 0,1, 0,5.

| ν = 0 | ν = 0,1 | ν = 0,5 |
|---|---|---|
| ![](images/wiithoutNormalize/experiment_1/experiment1_5_0.jpg) | ![](images/wiithoutNormalize/experiment_1/experiment1_5_01.jpg) | ![](images/wiithoutNormalize/experiment_1/experiment1_5_05.jpg) |
| ![](images/wiithoutNormalize/experiment_1/experiment1_8_0.jpg) | ![](images/wiithoutNormalize/experiment_1/experiment1_8_01.jpg) | ![](images/wiithoutNormalize/experiment_1/experiment1_8_05.jpg) |
| ![](images/wiithoutNormalize/experiment_1/experiment1_13_0.jpg) | ![](images/wiithoutNormalize/experiment_1/experiment1_13_01.jpg) | ![](images/wiithoutNormalize/experiment_1/experiment1_13_05.jpg) |

**Experimento 2, K-means.** Con poco ruido los clusters son franjas del arco bien separadas; con ν = 0,5 se solapan más.

| Nf | ν = 0 | ν = 0,1 | ν = 0,5 |
|---|---|---|---|
| 5 | ![](images/wiithoutNormalize/experiment2/experiment1_5_0_3c.png) K = 3 | ![](images/wiithoutNormalize/experiment2/experiment1_5_0.1_3c.png) K = 3 | ![](images/wiithoutNormalize/experiment2/experiment1_5_0.5_3c.png) K = 3 |
| 8 | (no se guardó) | ![](images/wiithoutNormalize/experiment2/experiment1_8_0.1_5c.png) K = 5 | ![](images/wiithoutNormalize/experiment2/experiment1_8_0.5_5c.png) K = 5 |
| 13 | ![](images/wiithoutNormalize/experiment2/experiment1_13_0_5c.png) K = 5 | ![](images/wiithoutNormalize/experiment2/experiment1_13_0.1_7c.png) K = 7 | ![](images/wiithoutNormalize/experiment2/experiment1_13_0.5_7c.png) K = 7 |

También está [Nf = 8, ν = 0,5, K = 3](images/wiithoutNormalize/experiment2/experiment1_8_0.5_3c.png).

**Experimento 3, criterio de Fisher.** La tabla y la gráfica son la salida de 2020. Por el primer problema de la lista de abajo no miden la separación entre clusters, y en la gráfica los nombres de los ejes están intercambiados (K está en el eje horizontal).

<img src="images/tableJ.png" width="420" alt="Tabla de J para K = 3, 5, 7 y tres niveles de ruido"> <img src="images/plottingJ.jpg" width="420" alt="J frente a K para tres niveles de ruido">

## Problemas conocidos

Encontrados al revisar el repositorio en 2026. El código y las imágenes se dejaron como estaban.

- **El criterio de Fisher se calcula mal.** El enunciado define J = tr(Σₖ (x̄ₖ − x̄)(x̄ₖ − x̄)ᵀ) / tr(Σₖ Sₖ), con x̄ₖ la media del cluster k y x̄ la media de todos los datos. El código tiene dos errores:
  - `X(idx==i)` aplica un vector lógico a una matriz de N × 2, así que MATLAB y Octave la indexan de forma lineal y devuelven solo la primera columna (la coordenada X). Nunca se usa Y, que es donde se añade el ruido.
  - El numerador suma cada punto menos la media global, no la media de cada cluster menos la media global. Crece con el número de puntos, lo que explica valores de J cercanos a 10⁴.
- **Los resultados no se pueden repetir.** Las llamadas a `seed` están comentadas en los dos scripts, así que K-means parte de centros aleatorios distintos en cada ejecución. El ruido, que el enunciado define como gaussiano, usa `rand` (uniforme entre 0 y ν).
- **Los scripts, tal como están, no vuelven a generar las figuras.** El ruido y la normalización se activaban editando el código: `toy_data_generation.m` no añade ruido, y `toy_data_generation_1.m` siempre normaliza X, mientras que las imágenes de `wiithoutNormalize/` no están normalizadas.

## Autores

Desarrollado por **Stalyn Chancay** y **Franklin Tenesaca** para la materia de Machine Learning dictada por el **Prof. Diego Peluffo** en la Universidad Yachay Tech ([página de la materia](https://sites.google.com/site/yachaycoursesdp/machine-learning)), en 2020.

## Material de terceros

| Archivo | Origen | Licencia |
|---|---|---|
| `PracticalsML_Moving_curve_toy_example.pdf` | Enunciado escrito por el Prof. Diego Peluffo (septiembre de 2019) | No indicada |
| `newkmeans.m` | [Gist de eminaksehirli](https://gist.github.com/eminaksehirli/2fb6346b24ea16b6c121), modificado por los autores | No indicada |

Como parte del material no indica licencia, este repositorio no añade ninguna.
