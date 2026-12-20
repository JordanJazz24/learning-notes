# Preparación HackerRank: Estructuras de Datos y Algoritmos

Notas de repaso. Todo nació de una pregunta que no supe responder en una prueba de HackerRank:

> *Which of the following sorting algorithms has the best asymptotic runtime complexity? Bubble Sort, Heap Sort, Selection Sort, Insertion Sort.*
>
> **Respuesta: Heap Sort** (O(n log n) frente a O(n²) de los otros tres).

**Cómo razonarla:** "best asymptotic runtime complexity" significa buscar el algoritmo cuyo tiempo **crece más lento** al aumentar los datos. Se comparan las complejidades y se elige la menor.

## Índice por fase

| Fase | Tema | Estado | Archivo |
|---|---|---|---|
| 1 | Big O Notation | Completada | [01-big-o-notation.md](01-big-o-notation.md) |
| 2 | Sorting Algorithms | Completada (nivel conceptual) | [02-sorting-algorithms.md](02-sorting-algorithms.md) |
| 3 | Data Structures | Pendiente | - |
| 4 | Searching Algorithms | Pendiente | - |

## Mapa completo de estudio

1. **Big O Notation** (prioridad muy alta): qué mide, O(1) a O(2ⁿ), mejor/promedio/peor caso, tiempo vs espacio.
2. **Sorting Algorithms** (prioridad muy alta): Bubble, Selection, Insertion, Merge, Quick y Heap Sort.
3. **Data Structures** (prioridad muy alta): Array, String, Linked List, Stack, Queue, Hash Table, Set, Tree, Heap, Graph.
4. **Searching Algorithms**: Linear Search y Binary Search, diferencias y complejidad.
5. **Programming Fundamentals**: variables, loops, condicionales, funciones, recursión, manejo de errores.
6. **Problem Solving**: duplicados, mayor/menor, invertir string, contar caracteres, palíndromos, Two Sum.
7. **SQL**: SELECT/WHERE/ORDER BY, GROUP BY/HAVING, JOINs, agregaciones, subqueries, PK/FK.

## Plan sugerido de 4 semanas (1-2 h diarias)

- **Semana 1:** Big O, Arrays y Strings, Loops y Functions, Linear y Binary Search.
- **Semana 2:** Sorting (los seis), Stack y Queue, Hash Tables y Sets.
- **Semana 3:** Recursión, Linked Lists, Trees y Graphs, Two Pointers y Sliding Window, problem solving.
- **Semana 4:** SQL, ejercicios cronometrados, simulaciones de HackerRank, repaso de complejidad.

## Dónde practicar

- [HackerRank: Algorithms](https://www.hackerrank.com/domains/algorithms)
- [LeetCode](https://leetcode.com/problemset/)
- [GeeksforGeeks](https://www.geeksforgeeks.org/)

## Decisiones de estudio

- Los ejemplos de código van en **C#**.
- **No hace falta memorizar** las implementaciones de los algoritmos de ordenamiento. Basta con explicar **cómo funcionan**, **su complejidad** y **cuándo aplicarlos**. Sí hay que saber **leer** un código y reconocer qué algoritmo es.
- Método: concepto, ejemplo de código, análisis, práctica tipo HackerRank, revisión de errores. No se pregunta sobre lo que aún no se ha enseñado.
