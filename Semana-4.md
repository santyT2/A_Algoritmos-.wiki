# **Estructuras de Datos: Conceptos Fundamentales**

Las **estructuras de datos** son la base de la informática, ya que permiten organizar y manipular información de manera eficiente. Cada estructura tiene características específicas que la hacen adecuada para distintos tipos de problemas.

## **1. Matrices (Arrays)**
Las **matrices** son estructuras que almacenan un conjunto fijo de elementos del mismo tipo en posiciones contiguas de memoria. Se accede a cada elemento mediante un índice, lo que permite operaciones rápidas de lectura y escritura en **O(1)**.

Ejemplo:
Si una matriz de enteros comienza en la dirección **5000** y cada entero ocupa **4 bytes**, la dirección de **tab[k]** se calcula como:

> **Dirección = 5000 + 4k**

Las operaciones que recorren toda la matriz, como buscar el máximo o inicializar valores, tienen una complejidad **O(n)**.

## **2. Pilas (Stacks)**
Las **pilas** siguen el principio **LIFO** (Last In, First Out), lo que significa que el último elemento agregado es el primero en salir.

### **Operaciones básicas:**
- **Push**: Agrega un elemento a la pila.
- **Pop**: Elimina el elemento superior.
- **Peek**: Consulta el elemento en la cima sin eliminarlo.

Las pilas pueden implementarse con **arrays** y un contador que rastrea la posición del último elemento. Es importante manejar errores como **desbordamiento** (cuando la pila está llena) y **subdesbordamiento** (cuando se intenta sacar un elemento de una pila vacía).

## **3. Colas (Queues)**
Las **colas** siguen el principio **FIFO** (First In, First Out), donde el primer elemento en entrar es el primero en salir.

### **Operaciones básicas:**
- **Enqueue**: Agrega un elemento al final de la cola.
- **Dequeue**: Elimina el elemento del frente.
- **Front**: Consulta el primer elemento sin eliminarlo.

Las colas pueden implementarse con **arrays** y punteros para el inicio y el final. Un desafío es definir un tamaño máximo, lo que puede generar desperdicio de espacio o restricciones innecesarias.

## **4. Árboles**
Los **árboles** son estructuras jerárquicas que organizan datos de manera eficiente. Se pueden definir como **grafos no dirigidos, conexos y sin ciclos**, lo que significa que entre cualquier par de nodos hay un único camino.

### **Propiedades clave:**
- Un árbol con **n** nodos tiene **n - 1** aristas.
- Si se añade una arista, se forma un ciclo.
- Si se elimina una arista, el árbol se desconecta.
- En un **árbol con raíz**, un nodo especial (la raíz) organiza la estructura jerárquicamente.

Los árboles son fundamentales en algoritmos de búsqueda, estructuras de bases de datos y representación de relaciones jerárquicas.

## **5. Montículos (Heaps)**
Un **montículo** es un tipo especial de árbol binario que se puede almacenar en un **array**, sin necesidad de punteros.

### **Características clave:**
- Se usa en **ordenación por montículos (Heapsort)** y en **colas de prioridad**.
- Es un **árbol binario esencialmente completo**, donde todos los niveles están llenos excepto el último.
- La altura de un montículo con **n** nodos es aproximadamente **⌊log₂ n⌋**, lo que permite operaciones eficientes en **O(log n)**.

### **Ejemplo de estructura de un montículo:**
- Nivel **0**: 1 nodo (la raíz).
- Nivel **1**: 2 nodos.
- Nivel **2**: 4 nodos.
- Nivel **3**: 8 nodos, etc.

Los montículos son esenciales en algoritmos de planificación, gestión de memoria y optimización de procesos.

### **Conclusión**

Las **estructuras de datos** son fundamentales para la programación y el diseño de algoritmos eficientes. Cada una tiene características únicas que la hacen ideal para diferentes problemas:

- Las **matrices (arrays)** permiten acceso rápido a elementos individuales, lo que las hace perfectas para datos estructurados en secuencias.
- Las **pilas (stacks)** siguen la lógica **LIFO**, útiles en procesamiento de expresiones y control de llamadas en lenguajes de programación.
- Las **colas (queues)** emplean el principio **FIFO**, esenciales para la gestión de tareas y procesamiento en paralelo.
- Los **árboles** ofrecen una organización jerárquica eficiente y son base de estructuras como bases de datos y sistemas de archivos.
- Los **montículos (heaps)** optimizan operaciones de prioridad, como planificación de procesos y algoritmos de ordenación rápida.

Comprender estas estructuras permite desarrollar software más eficiente y escalable, optimizando tanto **tiempo de ejecución** como **uso de memoria**. Al elegir la estructura adecuada para cada problema, los programadores pueden mejorar el rendimiento de sus aplicaciones y soluciones.

