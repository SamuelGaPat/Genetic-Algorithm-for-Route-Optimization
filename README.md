# Genetic Algorithm Route Optimization

## Descripción

Este proyecto implementa un sistema de **generación y selección de rutas mediante un Algoritmo Genético (GA)** sobre una red vial obtenida de **OpenStreetMap**.

El notebook utiliza **OSMnx** y **NetworkX** para obtener y representar la red vial como un grafo. A partir de un punto de inicio y un punto de destino, genera diferentes rutas alternativas, calcula su longitud, asigna un tiempo de recorrido y utiliza un algoritmo genético para seleccionar la ruta que minimiza una función objetivo basada en la longitud y el tiempo.

Finalmente, el programa visualiza tanto la mejor ruta encontrada como las diferentes rutas alternativas generadas.

---

## Tecnologías utilizadas

El proyecto está desarrollado en **Python** y utiliza:

* **OSMnx** — Obtención y procesamiento de la red vial de OpenStreetMap.
* **NetworkX** — Representación de la red vial como grafo y búsqueda de caminos.
* **GeneticAlgorithm** — Implementación del algoritmo genético.
* **Pandas** — Manipulación de archivos CSV.
* **NumPy** — Generación y procesamiento de datos numéricos.
* **Matplotlib** — Visualización de las rutas.
* **Shapely** — Construcción del área geográfica utilizada para descargar la red vial.

---

## Instalación

El notebook está diseñado para ejecutarse en **Google Colab** o en un entorno Python compatible.

Las principales dependencias se instalan mediante:

```bash
pip install osmnx networkx
pip install geneticalgorithm
pip install pandas
```

## El archivo utiliza `geneticalgorithm` versión `1.0.2` durante la ejecución registrada.

# Funcionamiento

El sistema se divide en cinco etapas principales:

```text
        OpenStreetMap
              │
              ▼
       Red vial como grafo
              │
              ▼
      Definir origen/destino
              │
              ▼
       Generar rutas
              │
              ▼
     Calcular longitud
              │
              ▼
          rutas.csv
              │
              ▼
    Agregar tiempos aleatorios
              │
              ▼
   rutas_con_tiempo.csv
              │
              ▼
     Algoritmo genético
              │
              ▼
       Mejor ruta
          /       \
         ▼         ▼
      Graficar   Graficar
      mejor      todas las
       ruta        rutas
```

El flujo completo se encuentra implementado en el bloque principal del notebook.

---

# 1. Obtención de la red vial

El programa define una región geográfica mediante:

```python
north, south, east, west = 6.285, 6.230, -75.550, -75.595
```

Después construye un polígono utilizando Shapely:

```python
bbox_polygon = box(west, south, east, north)
```

y descarga la red de calles para vehículos:

```python
G = ox.graph_from_polygon(
    bbox_polygon,
    network_type="drive",
    simplify=True
)
```

La red obtenida se representa como un grafo dirigido que contiene nodos y conexiones correspondientes a la infraestructura vial.

---

# 2. Definición del origen y destino

El notebook utiliza como punto de inicio:

```python
lat_inicio = 6.2553991
lon_inicio = -75.5826083
```

y como destino:

```python
lat_destino = 6.273242
lon_destino = -75.588718
```

Posteriormente, OSMnx identifica los nodos de la red más cercanos a estas coordenadas:

```python
nodo_inicio = ox.distance.nearest_nodes(
    G,
    X=lon_inicio,
    Y=lat_inicio
)

nodo_destino = ox.distance.nearest_nodes(
    G,
    X=lon_destino,
    Y=lat_destino
)
```

Antes de continuar, se verifica que exista un camino entre ambos nodos.

---

# 3. Generación de rutas alternativas

La función:

```python
generar_rutas(G, inicio, destino, n=10)
```

intenta generar hasta **10 rutas diferentes**.

Se utilizan dos estrategias.

## 3.1 Variación aleatoria de los pesos

Primero se crea una copia del grafo:

```python
G_random = G.copy()
```

Después se modifica aleatoriamente la longitud de las conexiones:

```python
d["length"] *= random.uniform(0.7, 1.3)
```

Esto significa que cada segmento de carretera puede recibir temporalmente un peso entre el **70 % y el 130 % de su longitud original**.

Luego se calcula el camino de menor costo:

```python
ruta = nx.shortest_path(
    G_random,
    inicio,
    destino,
    weight="length"
)
```

Al modificar aleatoriamente los pesos, diferentes ejecuciones pueden producir diferentes rutas.

---

## 3.2 `shortest_simple_paths`

Como segunda estrategia se utiliza:

```python
nx.shortest_simple_paths(
    G,
    inicio,
    destino,
    weight="length"
)
```

Este método genera diferentes caminos simples ordenados de acuerdo con el peso utilizado, en este caso la longitud de las calles.

---

# 4. Cálculo de la longitud de las rutas

Para cada ruta se suman las longitudes de las conexiones que la componen:

```python
def calcular_longitud_ruta(G, ruta):
    return sum(
        G[u][v][0]["length"]
        for u, v in zip(ruta[:-1], ruta[1:])
    )
```

Por lo tanto, si una ruta contiene varios segmentos:

```text
Nodo A → Nodo B → Nodo C → Nodo D
```

su longitud total corresponde a:

```text
longitud(A-B)
+ longitud(B-C)
+ longitud(C-D)
```

## El resultado se almacena junto con la ruta y un color utilizado para su visualización.

# 5. Generación de `rutas.csv`

Las rutas generadas se almacenan en:

```text
rutas.csv
```

El archivo contiene las columnas:

```text
ruta
longitud
color
```

Los colores asignados son:

```python
['r','b','g','m','c','y','orange','purple','pink','lime']
```

Cada color sirve como representación visual de una ruta diferente.

### Nota

Actualmente, la columna `ruta` del CSV almacena el **color de la ruta**, no la secuencia completa de nodos:

```python
writer.writerow([
    info["color"],
    info["longitud"],
    info["color"]
])
```

La secuencia real de nodos se conserva en `rutas_info` durante la ejecución del programa.

---

# 6. Generación de tiempos

Posteriormente se crea:

```text
rutas_con_tiempo.csv
```

Para cada ruta se genera un tiempo aleatorio entre **20 y 40 minutos**:

```python
tiempos_aleatorios = np.random.uniform(
    20,
    40,
    size=num_rutas
)
```

Los valores se almacenan en una nueva columna:

```text
tiempo
```

El archivo final contiene:

```text
ruta
longitud
tiempo
color
```

> **Importante:** los tiempos utilizados actualmente son simulados aleatoriamente y no corresponden a datos reales de tráfico o navegación.

---

# 7. Algoritmo genético

La selección de la mejor ruta se realiza mediante la librería:

```python
from geneticalgorithm import geneticalgorithm as ga
```

El algoritmo genético trabaja con una sola variable:

```python
dimension = 1
```

Esta variable representa el **índice de la ruta** que se desea seleccionar.

Por ejemplo:

```text
0 → Ruta 0
1 → Ruta 1
2 → Ruta 2
...
```

El rango de búsqueda depende del número de rutas disponibles:

```python
varbound = np.array([
    [0.0, float(N - 1)]
])
```

Por lo tanto, el algoritmo genético **no construye una ruta desde cero**. En este proyecto, selecciona una de las rutas que fueron generadas previamente.

---

# 8. Función de Fitness

La función utilizada para evaluar cada ruta es:

```python
def fitness_index(genotype, stored_routes, alpha=1.0, beta=1.0):
```

La función objetivo se calcula como:

```python
return alpha * longitud + beta * tiempo
```

Matemáticamente:

[
F = \alpha L + \beta T
]

donde:

* `L` = longitud de la ruta.
* `T` = tiempo de recorrido.
* `α` = peso asignado a la longitud.
* `β` = peso asignado al tiempo.

En el notebook:

```python
alpha = 1.0
beta = 1.0
```

por lo que:

[
F = L + T
]

## El algoritmo genético busca minimizar esta función.

# 9. Parámetros del algoritmo genético

El algoritmo se configura con:

```python
algorithm_param = {
    'max_num_iteration': 100,
    'population_size': 20,
    'mutation_probability': 0.3,
    'elit_ratio': 0.1,
    'crossover_probability': 0.9,
    'parents_portion': 0.5,
    'crossover_type': 'one_point',
    'max_iteration_without_improv': 20,
}
```

### Parámetros

| Parámetro                      |       Valor | Descripción                                     |
| ------------------------------ | ----------: | ----------------------------------------------- |
| `max_num_iteration`            |         100 | Máximo número de generaciones                   |
| `population_size`              |          20 | Número de individuos por generación             |
| `mutation_probability`         |         0.3 | Probabilidad de mutación                        |
| `elit_ratio`                   |         0.1 | Porcentaje de individuos conservados como élite |
| `crossover_probability`        |         0.9 | Probabilidad de crossover                       |
| `parents_portion`              |         0.5 | Porción de individuos utilizados como padres    |
| `crossover_type`               | `one_point` | Tipo de crossover                               |
| `max_iteration_without_improv` |          20 | Máximo de generaciones sin mejora               |

Estos parámetros corresponden directamente a la configuración utilizada en el notebook.

---

# 10. Selección de la mejor ruta

Después de configurar el algoritmo, se ejecuta:

```python
model.run()
```

y se obtiene:

```python
best_genotype = model.best_variable
```

Posteriormente, el valor se redondea para obtener el índice de una ruta:

```python
best_index = int(round(best_genotype[0]))
```

Finalmente se recuperan los datos correspondientes a dicha ruta.

---

# 11. Visualización de la mejor ruta

La función:

```python
graficar_ruta_final()
```

recupera la secuencia de nodos correspondiente a la mejor ruta desde:

```python
rutas_info[best_index]["ruta"]
```

Después crea un subgrafo que contiene únicamente dicha ruta y copia la información de los nodos y conexiones correspondientes.

El resultado se muestra con:

```python
ox.plot_graph()
```

y se identifican:

* **Inicio** → marcador verde.
* **Destino** → marcador amarillo.
* **Ruta seleccionada** → color asociado a la ruta.

El gráfico tiene como título:

```text
Subgrafo de la Mejor Ruta del GA
```

---

# 12. Visualización de todas las rutas

El programa también muestra todas las rutas generadas sobre el mapa.

La red vial se muestra inicialmente en gris:

```python
ox.plot_graph(
    G_inicial,
    ax=ax,
    node_size=0,
    edge_color="lightgray",
    edge_alpha=0.5
)
```

Después cada ruta se dibuja con su color correspondiente:

```python
ox.plot_graph_route(
    G_inicial,
    ruta,
    ax=ax,
    route_color=color,
    route_linewidth=2
)
```

El gráfico tiene como título:

```text
Todas las Rutas Generadas
```

---

# Resultados de una ejecución

En la ejecución almacenada dentro del notebook se generaron **3 rutas**:

```text
Número de rutas cargadas: 3
```

El algoritmo genético inicialmente encontró un individuo aproximado:

```text
[1.94047789]
```

y una función objetivo:

```text
2390.342129133144
```

Posteriormente se obtuvo:

```text
Índice de la mejor ruta encontrada: 2
Color: g
Longitud: 2352.342129133144
Tiempo: 38.0
Función objetivo: 2390.342129133144
```

El algoritmo terminó debido a que alcanzó el máximo número de iteraciones sin encontrar una mejora:

```text
Warning: GA is terminated due to the maximum number of iterations without improvement was met!
```

---

# Archivos generados

Durante la ejecución se generan:

```text
Genetic_Algorithm_ruta.ipynb
│
├── rutas.csv
└── rutas_con_tiempo.csv
```

### `rutas.csv`

Contiene:

```text
ruta
longitud
color
```

### `rutas_con_tiempo.csv`

Contiene:

```text
ruta
longitud
tiempo
color
```

Los archivos CSV son generados automáticamente durante la ejecución.

---

# Estructura del algoritmo

El proyecto puede resumirse conceptualmente como:

```text
                 RED VIAL
              OpenStreetMap
                    │
                    ▼
             Grafo de calles
                    │
          ┌─────────┴─────────┐
          │                   │
       ORIGEN              DESTINO
          │                   │
          └─────────┬─────────┘
                    ▼
             Generación de
                rutas
                    │
          ┌─────────┴─────────┐
          ▼         ▼         ▼
        Ruta 1    Ruta 2    Ruta N
          │         │         │
          └─────────┬─────────┘
                    ▼
             Longitud + Tiempo
                    │
                    ▼
              FITNESS = L + T
                    │
                    ▼
           ALGORITMO GENÉTICO
                    │
                    ▼
              Mejor ruta
                    │
                    ▼
               Visualización
```

---

# Limitaciones actuales

## Tiempos simulados

Los tiempos de viaje se generan aleatoriamente entre 20 y 40 minutos. Por lo tanto, no representan condiciones reales de tráfico.

## Representación de las rutas

El archivo CSV almacena el color como representación de la ruta en la columna `ruta`, mientras que la secuencia real de nodos se mantiene en `rutas_info`.

## El GA selecciona rutas existentes

El algoritmo genético trabaja con una única variable que representa el índice de una ruta. Por lo tanto, el GA no genera nuevas secuencias de nodos; selecciona entre las rutas previamente generadas.

## Dependencia de datos aleatorios

Tanto la generación de algunas rutas como los tiempos utilizan valores aleatorios. Por ello, diferentes ejecuciones pueden producir resultados diferentes.

---

# Posibles mejoras

Para convertir el proyecto en un sistema de planificación de rutas más realista, se podrían implementar:

* Utilizar tiempos reales de desplazamiento.
* Incorporar información de tráfico.
* Guardar la secuencia completa de nodos en `rutas.csv`.
* Utilizar pesos diferentes para distancia y tiempo.
* Incorporar consumo energético como criterio de optimización.
* Incorporar restricciones propias de un robot móvil.
* Utilizar directamente velocidades de los segmentos de carretera.
* Comparar el resultado del algoritmo genético con el camino más corto tradicional.
* Utilizar el algoritmo genético para construir directamente la ruta en lugar de seleccionar entre rutas previamente generadas.
* Integrar la ruta resultante con un sistema de navegación robótica.

---

# Ejecución

En Google Colab:

1. Abrir `Genetic_Algorithm_ruta.ipynb`.
2. Ejecutar las celdas de instalación.
3. Ejecutar las celdas de definición de funciones.
4. Ejecutar el bloque principal.

El programa descargará la red vial, generará las rutas, creará los archivos CSV, ejecutará el algoritmo genético y finalmente mostrará las visualizaciones.

---

## Licencia

Este proyecto se proporciona con fines académicos y de experimentación en generación y optimización de rutas mediante algoritmos genéticos.
