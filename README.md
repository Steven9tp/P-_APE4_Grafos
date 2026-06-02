# APE4: Modelamiento de Grafos y Algoritmos de Búsqueda

Este proyecto implementa una estructura de datos de **Grafo No Dirigido y Ponderado** en Java, junto con dos de los algoritmos de búsqueda y optimización de rutas más importantes:
*   **Búsqueda en Anchura (BFS - Breadth-First Search):** Utilizado para encontrar la ruta con el menor número de paradas (menor cantidad de aristas), ignorando los pesos.
*   **Algoritmo de Dijkstra:** Utilizado para encontrar la ruta más corta en base a la suma acumulada de los pesos de las aristas.

## Estructura del Código

El proyecto está autocontenido en la clase principal `APE4_Grafos.java` e incluye los siguientes componentes:

1.  **`Nodo`**: Representa un vértice en el grafo. Contiene un identificador único (`id`) y un nombre descriptivo (`nombre`).
2.  **`Arista`**: Representa una conexión dirigida con peso hacia un nodo destino.
3.  **`Grafo`**: Clase contenedora de la lógica del grafo que incluye:
    *   Un mapa de nodos (`Map<String, Nodo>`).
    *   Una lista de adyacencia (`Map<String, List<Arista>>`).
    *   Métodos para agregar nodos (`agregarNodo`) y aristas no dirigidas (`agregarArista`).
    *   Implementación de **BFS** para menor número de paradas.
    *   Implementación de **Dijkstra** para menor distancia/peso total.
    *   Método auxiliar para imprimir la ruta resultante (`mostrarRuta`).

---

## Algoritmos Implementados

### 1. Búsqueda en Anchura (BFS)
Explora el grafo por niveles utilizando una cola (`Queue`). Encuentra la ruta óptima en términos de saltos (paradas) desde el nodo inicial hasta el nodo destino. Es óptimo para grafos sin ponderación.

### 2. Algoritmo de Dijkstra
Utiliza una cola de prioridad (`PriorityQueue`) para explorar siempre el nodo con la distancia mínima acumulada actual. Modifica las distancias tentativas de los vecinos a medida que avanza, permitiendo encontrar la ruta con la mínima distancia real.

---

## Ejecución del Proyecto

### Prerrequisitos
*   Tener instalado Java Development Kit (JDK 8 o superior).

### Compilación y Ejecución
Abre una terminal o consola de comandos en el directorio del proyecto y ejecuta:

1.  **Compilar el archivo:**
    ```bash
    javac APE4_Grafos.java
    ```

2.  **Ejecutar la clase principal:**
    ```bash
    java APE4_Grafos
    ```

---

## Caso de Prueba en el Código

El método `main` configura una red de campus universitario con los siguientes nodos y conexiones:

*   **Nodos:**
    *   `uta` (Universidad)
    *   `fisei` (FISEI)
    *   `idiomas` (Idiomas)
    *   `biblioteca` (Biblioteca)
    *   `estadio` (Estadio)
    *   `comedor` (Comedor)

*   **Aristas (Conexiones bidireccionales):**
    *   Universidad $\leftrightarrow$ FISEI (Peso: 50)
    *   FISEI $\leftrightarrow$ Idiomas (Peso: 40)
    *   Idiomas $\leftrightarrow$ Biblioteca (Peso: 30)
    *   Biblioteca $\leftrightarrow$ Estadio (Peso: 70)
    *   Universidad $\leftrightarrow$ Comedor (Peso: 20)
    *   Comedor $\leftrightarrow$ Estadio (Peso: 200)

### Resultados Esperados en Consola

Al ejecutar el programa, se imprimen los caminos obtenidos por ambos algoritmos:

```text
===== BFS =====
Universidad (uta) -> Comedor (comedor) -> Estadio (estadio)

===== DIJKSTRA =====
Universidad (uta) -> FISEI (fisei) -> Idiomas (idiomas) -> Biblioteca (biblioteca) -> Estadio (estadio)
```

> [!NOTE]
> *   **BFS** elige ir a través de `comedor` porque solo toma **2 saltos**, a pesar de tener una distancia acumulada de $20 + 200 = 220$.
> *   **Dijkstra** elige la ruta más larga en saltos (`uta -> fisei -> idiomas -> biblioteca -> estadio`) porque la distancia total acumulada es menor ($50 + 40 + 30 + 70 = 190$).
