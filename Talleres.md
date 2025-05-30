# TALLER 1

![447464556-90e2ac91-9a83-4bc7-ba8d-e2d795b7ef00](https://github.com/user-attachments/assets/01fc59a7-8506-4280-a530-2221a154e301)

Proceso de Insertar

```java
para i ← 2 hasta n hacer
    x ← T[i]; j ← i - 1
    mientras j > 0 y x < T[j] hacer
        T[j + 1] ← T[j]
        j ← j - 1
    T[j + 1] ← x


```
Proceso de Seleccionar
```java
para i ← 1 hasta n - 1 hacer
    minj ← i; minx ← T[i]
    para j ← i + 1 hasta n hacer
        si T[j] < minx entonces
            minj ← j
            minx ← T[j]
    T[minj] ← T[i]
    T[i] ← minx
```

# TALLER 2

![447466048-88da33bd-bf51-428b-971c-5286b376ca09](https://github.com/user-attachments/assets/4e35bdf6-b9f3-4a1c-aef3-c1635b4542df)

![447466218-da8674ce-a6d6-4110-9d75-f06627fde032](https://github.com/user-attachments/assets/0f6bf6cd-d00f-4833-b42b-61e3f090afa3)

# Taller : Codificación de algoritmo

![447466530-63592516-de95-4e9a-83a1-a2503a20f581](https://github.com/user-attachments/assets/0c9cf8b6-c6e8-4e21-a7a3-38d622bfd431)

CODIFICADO
```java
// Algoritmo Merge Sort para ordenar un arreglo de números en Java
public class MergeSortExample {

    // Método que implementa el algoritmo Merge Sort
    public static void mergeSort(int[] A, int inicio, int fin) {
        // Si hay más de un elemento en el intervalo, se divide el problema
        if (inicio < fin) {
            int medio = (inicio + fin) / 2; // Calcular el punto medio
            mergeSort(A, inicio, medio); // Ordenar la primera mitad
            mergeSort(A, medio + 1, fin); // Ordenar la segunda mitad
            mezclar(A, inicio, medio, fin); // Combinar ambas partes ordenadas
        }
    }

    // Método que combina dos subarreglos ya ordenados
    public static void mezclar(int[] A, int inicio, int medio, int fin) {
        int nIzq = medio - inicio + 1; // Tamaño del subarreglo izquierdo
        int nDer = fin - medio; // Tamaño del subarreglo derecho

        // Crear arreglos temporales para almacenar los valores
        int[] Izq = new int[nIzq];
        int[] Der = new int[nDer];

        // Copiar elementos en los arreglos temporales
        for (int i = 0; i < nIzq; i++) {
            Izq[i] = A[inicio + i];
        }
        for (int j = 0; j < nDer; j++) {
            Der[j] = A[medio + 1 + j];
        }

        // Mezclar los elementos de forma ordenada
        int i = 0, j = 0, k = inicio;
        while (i < nIzq && j < nDer) {
            if (Izq[i] <= Der[j]) {
                A[k++] = Izq[i++];
            } else {
                A[k++] = Der[j++];
            }
        }

        // Agregar los elementos restantes de cada subarreglo
        while (i < nIzq) {
            A[k++] = Izq[i++];
        }
        while (j < nDer) {
            A[k++] = Der[j++];
        }
    }

    // Método principal para probar el algoritmo
    public static void main(String[] args) {
        int[] A = {5, 3, 8, 6, 2, 7, 4, 1}; // Arreglo desordenado

        System.out.println("Arreglo original:");
        imprimirArreglo(A);

        // Aplicar Merge Sort
        mergeSort(A, 0, A.length - 1);

        System.out.println("\nArreglo ordenado:");
        imprimirArreglo(A);
    }

    // Método para imprimir los elementos del arreglo
    public static void imprimirArreglo(int[] A) {
        for (int num : A) {
            System.out.print(num + " ");
        }
        System.out.println();
    }
}
```

# TALLER 4

![447469521-c76fdf1c-83ed-4acd-90df-6edbabd75a64](https://github.com/user-attachments/assets/e379f036-857e-467a-99f2-c8c8e33f70f3)
```JAVA
public class Solucion {
    public static void main(String[] args) {
        int resultado = calcularResultado(10); // Se ajustar el valor según sea necesario
        System.out.println("El resultado es: " + resultado);
    }

    public static int calcularResultado(int n) {
        if (n <= 1) {
            return 1;
        }
        return 2 * calcularResultado(n - 1) + 1;
    }
}
```

# TALLER 5

![447470453-ed4397f8-8073-4cf8-869a-b4b9abd48721](https://github.com/user-attachments/assets/36a01ab8-38ca-4a19-8478-c76902348fd7)



# Taller de recurrencias: Análisis del algoritmo de fibonacci

```JAVA
public class Fibonacci {
    public static int fibonacci(int n) {
        if (n <= 1) return n;
        int a = 0, b = 1, temp;
        for (int i = 2; i <= n; i++) {
            temp = a + b;
            a = b;
            b = temp;
        }
        return b;
    }

    public static void main(String[] args) {
        int n = 10;
        System.out.println("Fibonacci de " + n + " es: " + fibonacci(n));
    }
}
```
Identificar concurrencia
```java
f(n) = f(n - 1) + f(n - 2), f(0) = 0, f(1) = 1
```
Ecuacion general 

[ F(n) = F(n-1) + F(n-2) ]

# TALLER 7

![447474294-d79845db-8704-4c50-b642-9bbf13a433a7](https://github.com/user-attachments/assets/e666538c-ab48-41f2-b8f6-61a297292882)

![447480520-9b102b9f-ed17-427f-bf9a-682c96f1c23a](https://github.com/user-attachments/assets/8c45bc58-de10-4ad1-b4f0-43cfbdf3f0a1)


# Taller: Análisis de algoritmos - Regla del límite
![image](https://github.com/user-attachments/assets/5c3487d5-26fb-4602-86d3-b9bf1b266efa)

```java

Complejidad Asintótica
Parte 1

Sean:
f(n) = n^3 + 9n^2 log n    y    g(n) = n^2 log n

1. Comprobar si f(n) ∈ O(g(n))

f(n)/g(n) = (n^3 + 9n^2 log n)/(n^2 log n) = n/log n + 9

lim (n→∞) (n / log n + 9) = ∞ → f(n) ∉ O(g(n))

2. Comprobar si f(n) ∈ O(n^2)

f(n)/n^2 = (n^3 + 9n^2 log n)/n^2 = n + 9 log n

lim (n→∞) (n + 9 log n) = ∞ → f(n) ∉ O(n^2)

Parte 2

Sean:
f(n) = 2^n     y     g(n) = 2^{2n}

1. Comprobar si f(n) ∈ O(g(n))

f(n)/g(n) = 2^n / 2^{2n} = 2^{-n}

lim (n→∞) 2^{-n} = 0 → f(n) ∈ O(g(n))

2. Comprobar si g(n) ∈ O(f(n))

g(n)/f(n) = 2^{2n} / 2^n = 2^n

lim (n→∞) 2^n = ∞ → g(n) ∉ O(f(n))
```






