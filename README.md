# Tree: Preorder Traversal

## 1. Información general

- **Plataforma:** HackerRank
- **Ejercicio:** Tree: Preorder Traversal
- **Categoría:** Trees
- **Lenguaje de programación:** C++
- **Estructura de datos:** Árbol binario
- **Técnica utilizada:** Recursividad

**Enlace del ejercicio:**  
https://www.hackerrank.com/challenges/tree-preorder-traversal/problem

## 2. Descripción del problema

El problema consiste en implementar una función que reciba un puntero a la raíz de un árbol binario e imprima los valores de sus nodos siguiendo el recorrido en preorden.

El recorrido en preorden visita los nodos siguiendo este orden:

1. Raíz.
2. Subárbol izquierdo.
3. Subárbol derecho.

Los valores deben imprimirse en una sola línea y separados por espacios.

## 3. Solución propuesta

Para resolver el problema se utiliza un algoritmo recursivo.

La función recibe un puntero al nodo actual. Primero comprueba si el nodo es nulo. Si lo es, termina la llamada recursiva. De lo contrario, imprime el valor del nodo y realiza dos llamadas recursivas: una para recorrer el subárbol izquierdo y otra para recorrer el subárbol derecho.

### Código fuente

```cpp
void preOrder(Node *root) {
    if (root == NULL) {
        return;
    }

    cout << root->data << " ";

    preOrder(root->left);
    preOrder(root->right);
}
```

## 4. Ejemplo de funcionamiento

Árbol de entrada:

```text
       1
        \
         2
          \
           5
          / \
         3   6
          \
           4
```

Orden de visita:

```text
1 → 2 → 5 → 3 → 4 → 6
```

Salida esperada:

```text
1 2 5 3 4 6
```

## 5. Análisis de complejidad

- **Complejidad temporal: O(n).** Cada nodo del árbol se visita exactamente una vez.
- **Complejidad espacial auxiliar: O(h).** La recursividad utiliza una pila de llamadas cuya profundidad máxima depende de la altura del árbol.

Donde:

- `n` representa la cantidad de nodos.
- `h` representa la altura del árbol.

En el peor caso, cuando el árbol está completamente inclinado, la altura puede ser O(n). Si el árbol está balanceado, la altura es O(log n).

## 6. Ejecución

La solución se desarrolló utilizando el editor de HackerRank.

Para ejecutarla:

1. Ingresar al enlace del ejercicio.
2. Seleccionar C++ como lenguaje de programación.
3. Completar la función `preOrder()` en el espacio proporcionado.
4. Ejecutar la solución con el botón **Run Code**.
5. Comprobar que la salida coincida con la esperada.
6. Enviar la solución mediante **Submit Code** para verificarla con los casos de prueba de la plataforma.

HackerRank proporciona la estructura del nodo, la función de inserción y el código encargado de construir el árbol. Por esta razón, únicamente es necesario implementar la función solicitada.

## 7. Archivos del proyecto

```text
Preorder-Traversal/
├── Solution.cpp
├── README.md
├── Informe-Complejidad.pdf
└── Video-Sustentacion.mp4
```

## 8. Conclusión

El ejercicio permitió aplicar el recorrido en preorden de un árbol binario mediante recursividad. La solución visita cada nodo una sola vez y utiliza una condición de parada para finalizar correctamente las llamadas recursivas.

Se obtuvo una complejidad temporal de O(n) y una complejidad espacial auxiliar de O(h).