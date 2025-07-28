# ALGPRITMOS VORACES

### DESCRIPCION
Los algoritmos voraces resuelven problemas tomando decisiones **localmente óptimas** en cada paso, con la esperanza de que estas conduzcan a una solución global óptima. No reconsideran decisiones anteriores.

### CARACTERISTICAS
- **Selección local óptima**: Elige la mejor opción disponible en cada etapa.
- **No retroceso**: Una vez tomada una decisión, no se modifica.
- **Eficiencia computacional**: Suelen ser rápidos y fáciles de implementar.
- **Aplicación limitada**: No garantizan siempre la solución óptima.



# GRAFOS NO DIRIJIDOS 

### Descripción
Un grafo no dirigido es una estructura compuesta por vértices conectados por aristas **sin orientación**. La relación entre nodos es **bidireccional**.

### Características
- **Simetría**: Si existe una arista entre A y B, también existe entre B y A.
- **Matriz de adyacencia simétrica**.
- **Aplicaciones**: Redes sociales, mapas de carreteras, conectividad física.

# Grafos Dirigidos

### Descripción
Un grafo dirigido (o dígrafo) tiene aristas con **orientación definida**, representando relaciones **asimétricas** entre nodos.

### Características
- **Direccionalidad**: Cada arista va de un nodo origen a uno destino.
- **Matriz de adyacencia asimétrica**.
- **Aplicaciones**: Flujos de trabajo, redes de dependencia, rutas aéreas.



# DIVIDE Y VENCERAS 
### Descripción
Un grafo dirigido (o dígrafo) tiene aristas con **orientación definida**, representando relaciones **asimétricas** entre nodos.

### Características
- **Direccionalidad**: Cada arista va de un nodo origen a uno destino.
- **Matriz de adyacencia asimétrica**.
- **Aplicaciones**: Flujos de trabajo, redes de dependencia, rutas aéreas.

## DIJSKTRA : Algoritmo de Caminos Mínimos

### Propósito: 
Encuentra la ruta más corta desde un nodo origen a todos los demás en un grafo ponderado con pesos no negativos.

### Pasos clave:
1. Inicializa la distancia del nodo origen en 0 y el resto en ∞.
2. Usa una cola de prioridad para seleccionar el nodo con menor distancia.
3. Relaja las aristas adyacentes si se encuentra un camino más corto.
4. Repite hasta visitar todos los nodos.

### Ejemplo aplicado:
```sql
-- Simulación de rutas mínimas en una red de ciudades
-- Nodo origen: 'Quito'
-- Tabla: rutas(ciudad_origen, ciudad_destino, distancia)
```

### Complejidad: 
O((V + E) log V) usando heap binario.


## ALGORITMO DIVIDE Y VENCERAS
### Estructura:
1. **Dividir:** Separar el problema en subproblemas más pequeños.
2. **Vencer:** Resolver cada subproblema (recursivamente o directamente).
3. **Combinar:** Unir las soluciones parciales.

**Ejemplos clásicos:**
- Ordenamiento por mezcla (Merge Sort)
- Multiplicación de enteros grandes (Karatsuba)
- Búsqueda binaria

## KUSKAL  

### Descripción
Algoritmo voraz que construye un **árbol de expansión mínima** en un grafo ponderado y conexo, seleccionando aristas de menor peso sin formar ciclos.

### Características
- **Ordenación de aristas por peso**.
- **Uso de estructuras disjuntas (Union-Find)**.
- **Evita ciclos**.
- **Complejidad**: O(E log E), donde E es el número de aristas.


# BUSQUEDA VINARIA 

### Propósito:  
Buscar eficientemente un elemento en un arreglo ordenado.

### Algoritmo:
1. Calcular el índice medio.
2. Comparar el valor buscado con el elemento medio.
3. Reducir el espacio de búsqueda a la mitad.

### Ejemplo en SQL (simulado):
```sql
-- Buscar un código territorial en una tabla ordenada
-- SELECT * FROM territorios WHERE codigo = 12345;
-- Optimizado si hay índice sobre 'codigo'
```



# DIVIDE Y VENCERAS - ordenacion
### Algoritmos destacados:
- **Merge Sort:** Divide el arreglo, ordena cada mitad y las fusiona.
- **Quick Sort:** Elige un pivote, particiona y ordena recursivamente.

**Ejemplo aplicado:**
```sql
-- Ordenar registros por fecha de reporte
-- SELECT * FROM covid_data ORDER BY fecha_reporte;
```

**Ventajas:**  
Eficiencia, estabilidad (en Merge Sort), y paralelización.

# MULTIPLICACION DE MATRICES 

### Propósito:
Calcular el producto de dos matrices A (m×n) y B (n×p).

###Algoritmo clásico:
```python
for i in range(m):
    for j in range(p):
        C[i][j] = sum(A[i][k] * B[k][j] for k in range(n))
```

# Divide y Vencerás aplicado:
- **Strassen:** Reduce el número de multiplicaciones de 8 a 7.
- **Complejidad:** O(n^2.81) vs O(n^3) del método clásico.

### Uso en SQL (conceptual):
```sql
-- No se realiza directamente en SQL, pero puede simularse con JOINs y SUMs
-- para modelos de datos matriciales.
```

