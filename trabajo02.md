# Lista de ciudades del Perú: vectores de coordenadas

Material de apoyo · Actividad: Heurística vecino más cercano con vectores · Introducción a las Ciencias de la Computación · Unidad 3

Estas son 30 ciudades del Perú con sus coordenadas aproximadas de latitud y longitud, en formato `(latitud, longitud)`. Pueden usar esta lista tal cual, o reemplazar algunas ciudades por otras de su elección (siempre que mantengan el formato de coordenadas).

## Tabla de ciudades

| # | Ciudad | Latitud | Longitud |
|---|--------|---------|----------|
| 1 | Lima | -12.0464 | -77.0428 |
| 2 | Callao | -12.0566 | -77.1181 |
| 3 | Trujillo | -8.1116 | -79.0288 |
| 4 | Chiclayo | -6.7714 | -79.8409 |
| 5 | Piura | -5.1945 | -80.6328 |
| 6 | Tumbes | -3.5669 | -80.4515 |
| 7 | Sullana | -4.9036 | -80.6857 |
| 8 | Cajamarca | -7.1638 | -78.5003 |
| 9 | Chimbote | -9.0853 | -78.5783 |
| 10 | Huaraz | -9.5277 | -77.5278 |
| 11 | Iquitos | -3.7491 | -73.2538 |
| 12 | Tarapoto | -6.4886 | -76.3683 |
| 13 | Pucallpa | -8.3791 | -74.5539 |
| 14 | Huanuco | -9.9306 | -76.2422 |
| 15 | Huancayo | -12.0651 | -75.2049 |
| 16 | Ayacucho | -13.1588 | -74.2232 |
| 17 | Ica | -14.0678 | -75.7286 |
| 18 | Pisco | -13.7104 | -76.2003 |
| 19 | Nazca | -14.8333 | -74.9333 |
| 20 | Arequipa | -16.4090 | -71.5375 |
| 21 | Camana | -16.6225 | -72.7117 |
| 22 | Mollendo | -17.0231 | -72.0144 |
| 23 | Tacna | -18.0066 | -70.2463 |
| 24 | Moquegua | -17.1956 | -70.9353 |
| 25 | Puno | -15.8402 | -70.0219 |
| 26 | Juliaca | -15.5003 | -70.1342 |
| 27 | Desaguadero | -16.5667 | -69.0333 |
| 28 | Cusco | -13.5320 | -71.9675 |
| 29 | Abancay | -13.6339 | -72.8814 |
| 30 | Puerto Maldonado | -12.5933 | -69.1891 |

## Formato en Python (diccionario de vectores)

Pueden copiar esta estructura como punto de partida para su diccionario `ciudades`:

```python
ciudades = {
    "Lima": (-12.0464, -77.0428),
    "Callao": (-12.0566, -77.1181),
    "Trujillo": (-8.1116, -79.0288),
    "Chiclayo": (-6.7714, -79.8409),
    "Piura": (-5.1945, -80.6328),
    "Tumbes": (-3.5669, -80.4515),
    "Sullana": (-4.9036, -80.6857),
    "Cajamarca": (-7.1638, -78.5003),
    "Chimbote": (-9.0853, -78.5783),
    "Huaraz": (-9.5277, -77.5278),
    "Iquitos": (-3.7491, -73.2538),
    "Tarapoto": (-6.4886, -76.3683),
    "Pucallpa": (-8.3791, -74.5539),
    "Huanuco": (-9.9306, -76.2422),
    "Huancayo": (-12.0651, -75.2049),
    "Ayacucho": (-13.1588, -74.2232),
    "Ica": (-14.0678, -75.7286),
    "Pisco": (-13.7104, -76.2003),
    "Nazca": (-14.8333, -74.9333),
    "Arequipa": (-16.4090, -71.5375),
    "Camana": (-16.6225, -72.7117),
    "Mollendo": (-17.0231, -72.0144),
    "Tacna": (-18.0066, -70.2463),
    "Moquegua": (-17.1956, -70.9353),
    "Puno": (-15.8402, -70.0219),
    "Juliaca": (-15.5003, -70.1342),
    "Desaguadero": (-16.5667, -69.0333),
    "Cusco": (-13.5320, -71.9675),
    "Abancay": (-13.6339, -72.8814),
    "Puerto Maldonado": (-12.5933, -69.1891),
}
```

---

# Algoritmo: heurística vecino más cercano

Esta es la guía para construir, paso a paso, su propio notebook de Colab. El código de cada paso ya está completo y funcional — pueden copiarlo, ejecutarlo y entender qué hace antes de avanzar al siguiente paso.

## Paso 1 — Función de distancia euclidiana

Recibe dos vectores (tuplas) `(lat, lon)` y devuelve la distancia entre ellos, usando el teorema de Pitágoras:

```
distancia = raíz_cuadrada( (lat_a - lat_b)^2 + (lon_a - lon_b)^2 )
```

```python
import math

def distancia_euclidiana(vector_a, vector_b):
    lat_a, lon_a = vector_a
    lat_b, lon_b = vector_b

    diferencia_lat = lat_a - lat_b
    diferencia_lon = lon_a - lon_b

    return math.sqrt(diferencia_lat ** 2 + diferencia_lon ** 2)
```

## Paso 2 — Matriz de distancias

Construye un diccionario de diccionarios `matriz_distancias` donde `matriz_distancias["CiudadA"]["CiudadB"]` es la distancia entre ambas. Esto construye un grafo completo: todas las ciudades quedan conectadas con todas, sin tener que decidir manualmente qué conexiones existen.

```python
nombres = list(ciudades.keys())

matriz_distancias = {}

for origen in nombres:
    matriz_distancias[origen] = {}
    for destino in nombres:
        if origen == destino:
            continue
        matriz_distancias[origen][destino] = distancia_euclidiana(
            ciudades[origen], ciudades[destino]
        )
```

## Paso 3 — Heurística vecino más cercano

En cada paso, la función se mueve hacia la ciudad NO VISITADA con menor distancia desde la ciudad actual. Es una decisión local: solo mira el siguiente paso, sin importar si acerca o aleja del destino final.

```python
def vecino_mas_cercano(matriz, origen, destino):
    actual = origen
    visitados = {actual}
    ruta = [actual]
    distancia_total = 0.0

    while actual != destino:

        # Candidatos: ciudades no visitadas y su distancia desde 'actual'
        candidatos = [
            (ciudad, dist)
            for ciudad, dist in matriz[actual].items()
            if ciudad not in visitados
        ]

        if not candidatos:
            print(f"Sin salida desde '{actual}'")
            return ruta, distancia_total

        # Decision local: la opcion mas barata disponible AHORA
        siguiente, dist = min(candidatos, key=lambda par: par[1])

        distancia_total += dist
        ruta.append(siguiente)
        visitados.add(siguiente)
        actual = siguiente

    return ruta, distancia_total
```

## Paso 4 — Ejecución y resultados

Elijan un `origen` y un `destino` de su lista de ciudades. Ejecuten su función y muestren: la ruta completa (usando `" -> ".join(ruta)`), la distancia total acumulada, y el número de ciudades visitadas.

```python
origen = "Lima"
destino = "Puerto Maldonado"

ruta, distancia_total = vecino_mas_cercano(matriz_distancias, origen, destino)

print(f"Ruta encontrada ({len(ruta)} ciudades): {' -> '.join(ruta)}")
print(f"Distancia total acumulada: {distancia_total:.4f}")
```

## Preguntas de análisis (responder en una celda de texto)

1. ¿La ruta resultante "salta" entre regiones (costa, sierra, selva) de forma poco lógica? ¿Por qué creen que pasa esto con una heurística que solo mira el siguiente paso?

2. Intercambien su par origen-destino con otro grupo. ¿Obtienen la misma ruta? ¿Por qué la heurística es determinística?

3. ¿Puede esta heurística quedarse "sin salida" sobre una matriz de distancias completa? Expliquen por qué sí o por qué no.

4. Elijan 3 ciudades distintas al origen. Calculen a mano, con la función de distancia, cuál está más cerca del origen. Verifiquen si su función eligió esa misma ciudad como primer paso.
