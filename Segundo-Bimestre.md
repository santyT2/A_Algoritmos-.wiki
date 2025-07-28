# ALGORITMOS VORACES

### Descripcion
Los algoritmos voraces resuelven problemas tomando decisiones **localmente óptimas** en cada paso, con la esperanza de que estas conduzcan a una solución global óptima. No reconsideran decisiones anteriores.

### Caracteristicas
- **Selección local óptima**: Elige la mejor opción disponible en cada etapa.
- **No retroceso**: Una vez tomada una decisión, no se modifica.
- **Eficiencia computacional**: Suelen ser rápidos y fáciles de implementar.
- **Aplicación limitada**: No garantizan siempre la solución óptima.

```pyton
ORDENAR items POR valor/peso DECRECIENTE

INICIALIZAR total ← 0

PARA CADA item EN items
    SI capacidad ≥ item.peso
        RESTAR item.peso DE capacidad
        SUMAR item.valor A total
    SINO
        total ← total + (item.valor * capacidad/item.peso)
        TERMINAR CICLO

RETORNAR total

```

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
```pyton
FUNCIÓN dijkstra(grafo, origen)
    INICIALIZAR distancias como infinito
    dist[origen] ← 0
    INICIALIZAR conjuntoVisitado vacío

    REPETIR n veces:
        u ← nodo no visitado con menor distancia
        MARCAR u como visitado
        PARA CADA vecino v DE u
            SI existe arista u→v Y dist[u] + peso(u,v) < dist[v]
                dist[v] ← dist[u] + peso(u,v)
```

## KUSKAL  

### Descripción
Algoritmo voraz que construye un **árbol de expansión mínima** en un grafo ponderado y conexo, seleccionando aristas de menor peso sin formar ciclos.

### Características
- **Ordenación de aristas por peso**.
- **Uso de estructuras disjuntas (Union-Find)**.
- **Evita ciclos**.
- **Complejidad**: O(E log E), donde E es el número de aristas.

```pyton
ORDENAR aristas por peso ASCENDENTE

INICIALIZAR conjuntosDisjuntos para cada nodo

PARA CADA arista (u, v) EN orden
    SI find(u) ≠ find(v)
        AGREGAR arista al árbol
        UNION(u, v)

FUNCIÓN find(x)
    SI padre[x] ≠ x
        padre[x] ← find(padre[x])
    RETORNAR padre[x]

FUNCIÓN union(x, y)
    padre[find(x)] ← find(y)
```


# BUSQUEDA BINARIA 

### Propósito:  
Buscar eficientemente un elemento en un arreglo ordenado.

### Algoritmo:
1. Calcular el índice medio.
2. Comparar el valor buscado con el elemento medio.
3. Reducir el espacio de búsqueda a la mitad.

```pyton
FUNCIÓN busquedaBinaria(arr, objetivo)
    izq ← 0
    der ← longitud(arr) - 1

    MIENTRAS izq ≤ der
        medio ← (izq + der) / 2
        SI arr[medio] == objetivo
            RETORNAR medio
        SI arr[medio] < objetivo
            izq ← medio + 1
        SINO
            der ← medio - 1

RETORNAR -1 (no encontrado)

```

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
```pyton
FUNCIÓN quickSort(arr, izq, der)
    SI izq < der
        pivote ← arr[der]
        i ← izq - 1
        PARA j DESDE izq HASTA der - 1
            SI arr[j] ≤ pivote
                i ← i + 1
                INTERCAMBIAR arr[i] con arr[j]
        INTERCAMBIAR arr[i+1] con arr[der]
        quickSort(arr, izq, i)
        quickSort(arr, i+2, der)
```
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

# TALLERES 
ALGORIRMO VORAZ (greedy)

```java
función devolver cambio(n): conjunto de monedas
    ""
    ¡Da el cambío de n unidades utilizando el menor número posible de monedas. La constante C especifica las monedas disponibles)
    ""
    const C = (100, 25, 10, 5, 1)
    S = [] (es un conjunto que contendrá la solución)
    s = 0(s es la suma de los elementos de S)
    mientras s != n hacer
        x <- el mayor elemento de C tal que s + x <= n 
        Si al no existe ese elemento entonces
            devolver «no encuentro la solución»
        S <- S + [moneda de valor x]
        s <- s + x
    devolver S
```

```java
public class CambioMonedas {

    public static List<Integer> devolverCambio(int n) {
        int[] C = {100, 25, 10, 5, 1}; // monedas disponibles
        List<Integer> S = new ArrayList<>(); // solución
        int suma = 0;

        while (suma != n) {
            boolean encontrada = false;
            for (int moneda : C) {
                if (suma + moneda <= n) {
                    S.add(moneda);
                    suma += moneda;
                    encontrada = true;
                    break; // usamos la primera moneda válida (la más grande)
                }
            }
            if (!encontrada) {
                System.out.println("No encuentro la solución");
                return null;
            }
        }

        return S;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.print("Ingrese una cantidad entera a cambiar: ");
        int n = sc.nextInt();

        List<Integer> resultado = devolverCambio(n);

        if (resultado != null) {
            System.out.println("Cambio devuelto con menor número de monedas:");
            for (int moneda : resultado) {
                System.out.print(moneda + " ");
            }
            System.out.println("\nTotal de monedas usadas: " + resultado.size());
        }
    }
}
```

<img width="551" height="303" alt="image" src="https://github.com/user-attachments/assets/bd20c89e-aef3-4084-918f-f42e71a3af48" />

# MARGE-SORT
<img width="1066" height="213" alt="image" src="https://github.com/user-attachments/assets/5cfc46c4-a4cb-4a83-b2ad-acf4e4180da9" />

<img width="656" height="389" alt="image" src="https://github.com/user-attachments/assets/d4d641eb-4a88-4a42-9a31-b4af0f18565b" />



# MULTIPLICACION DE MATRICES 
 
<img width="1328" height="347" alt="image" src="https://github.com/user-attachments/assets/79428fb6-21a2-45cc-98ca-cb190cac2002" />




