# Fase 2: Sorting Algorithms

[← Volver al índice](README.md)

Ordenar es organizar elementos de menor a mayor (o al revés): `[5, 3, 8, 1, 2]` pasa a `[1, 2, 3, 5, 8]`.

> **Qué hay que dominar:** no memorizar el código. Hay que poder explicar **cómo funciona**, **su Big O** y **cuándo usarlo**, y poder **leer** una implementación en C# para reconocer cuál es.

## Tabla resumen (la que hay que recordar)

| Algoritmo | Mejor | Promedio | Peor | Espacio extra | Estable |
|---|---|---|---|---|---|
| Bubble Sort (optimizado) | O(n) | O(n²) | O(n²) | O(1) | Sí |
| Selection Sort | O(n²) | O(n²) | O(n²) | O(1) | No |
| Insertion Sort | O(n) | O(n²) | O(n²) | O(1) | Sí |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) | Sí |
| Quick Sort | O(n log n) | O(n log n) | **O(n²)** | O(log n) promedio | No |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) | O(1) | No |

- **Estable** significa que los elementos iguales conservan su orden relativo.
- Los tres primeros son O(n²) y los tres últimos son O(n log n).
- **Garantizan O(n log n) en el peor caso:** Merge Sort y Heap Sort. Quick Sort **no**.

---

## Los seis algoritmos

### 1. Bubble Sort

**¿Cómo funciona?**
- Compara **elementos vecinos** (`arr[j]` y `arr[j+1]`).
- Si están en orden incorrecto, los **intercambia**.
- Repite pasadas hasta que no quede nada por intercambiar.
- El mayor va "burbujeando" hacia el final en cada pasada.

**¿Big O?**
- Mejor caso: **O(n)**, solo si se optimiza con una bandera que detecta "no hubo intercambios". Sin esa optimización es O(n²) siempre.
- Promedio: **O(n²)**
- Peor: **O(n²)**
- Espacio extra: **O(1)**

**¿Cuándo usarlo?**
- Para **aprender** o en listas **muy pequeñas**.
- Casi ordenadas, solo si está optimizado.
- Evitarlo con datos grandes: hace muchas comparaciones e intercambios.

**Pista para reconocerlo en código:** dos `for` anidados, comparación `arr[j] > arr[j + 1]`, intercambio con `temp` y el límite interno `Length - 1 - i`.

---

### 2. Selection Sort

**¿Cómo funciona?**
- Busca el **elemento mínimo** de la parte aún sin ordenar.
- Lo **intercambia** con la primera posición disponible.
- Repite con el resto del array.
- Hace **como máximo un intercambio por pasada**.

**¿Big O?**
- Mejor: **O(n²)**
- Promedio: **O(n²)**
- Peor: **O(n²)**
- Espacio extra: **O(1)**
- Siempre es O(n²) porque, aunque el array ya esté ordenado, sigue buscando el mínimo.

**¿Cuándo usarlo?**
- Cuando interesa **reducir el número de intercambios** (escrituras costosas).
- Listas pequeñas.
- No aprovecha que los datos ya estén ordenados.

**Pista para reconocerlo:** una variable `minIndex`, un ciclo interno que busca el menor desde `i + 1`, y un intercambio al final de cada pasada.

---

### 3. Insertion Sort

**¿Cómo funciona?**
- Como **ordenar cartas en la mano**.
- Mantiene una parte izquierda ya ordenada.
- Toma el siguiente elemento (`key`) y **desplaza a la derecha** los mayores.
- Inserta `key` en su posición correcta.

**¿Big O?**
- Mejor: **O(n)**, cuando ya está ordenado, porque el `while` no desplaza nada.
- Promedio: **O(n²)**
- Peor: **O(n²)**, por ejemplo con el array ordenado al revés.
- Espacio extra: **O(1)**

**¿Cuándo usarlo?**
- Arrays **pequeños** o **casi ordenados**.
- Cuando se necesita un algoritmo **estable** y con poca memoria.
- Evitarlo con arrays grandes y desordenados.

**Pista para reconocerlo:** `key = arr[i]`, un `while (j >= 0 && arr[j] > key)` que corre elementos a la derecha, y luego `arr[j + 1] = key`.

---

### 4. Merge Sort

**¿Cómo funciona?**
- **Divide y vencerás.**
- **Divide** el array por la mitad, recursivamente, hasta tener partes de 1 elemento.
- **Combina** (merge) las partes comparando sus elementos para mantener el orden.
- Caso base: un array de 0 o 1 elemento ya está ordenado.

**¿Big O?**
- Mejor: **O(n log n)**
- Promedio: **O(n log n)**
- Peor: **O(n log n)**
- Espacio extra: **O(n)**, por los arrays auxiliares al combinar.
- Por qué: `log n` niveles de división, y en cada nivel se trabaja `n` al combinar.

**¿Cuándo usarlo?**
- Cuando se necesita **O(n log n) garantizado**.
- Cuando se necesita **estabilidad**.
- Colecciones grandes.
- Inconveniente: usa memoria adicional O(n).

**Pista para reconocerlo:** `mid = Length / 2`, copia a `left` y `right`, dos llamadas recursivas y una función `Merge`.

---

### 5. Quick Sort

**¿Cómo funciona?**
- También **divide y vencerás**, pero con un **pivote**.
- Elige un pivote y **particiona**: menores a la izquierda, mayores a la derecha.
- El pivote queda en su **posición definitiva**.
- Repite recursivamente en cada lado.
- La partición no ordena todo de golpe: solo coloca cada elemento del lado correcto.

**¿Big O?**
- Mejor: **O(n log n)**
- Promedio: **O(n log n)**
- Peor: **O(n²)**
- Espacio extra: **O(log n)** promedio (pila recursiva), O(n) en el peor caso.
- El peor caso ocurre cuando el pivote es siempre el mayor o el menor, por ejemplo un array ya ordenado con el último elemento como pivote.

**¿Cuándo usarlo?**
- **Ordenamiento de propósito general**: muy rápido en promedio.
- Arrays grandes, con poca memoria extra.
- Evitarlo si se necesita garantía de peor caso o estabilidad.

**Pista para reconocerlo:** una función `Partition`, `pivot = arr[high]`, y llamadas recursivas a `pivotIndex - 1` y `pivotIndex + 1`.

---

### 6. Heap Sort

**¿Cómo funciona?**
- Usa un **Max Heap**: árbol binario donde cada padre es mayor o igual que sus hijos.
- Pasos:
  1. Construir el Max Heap.
  2. Intercambiar la raíz (el mayor) con el último elemento.
  3. Reducir el tamaño del heap.
  4. Restaurar la propiedad con `Heapify`.
  5. Repetir hasta terminar.
- En un array, los índices se calculan así:
  - Hijo izquierdo: `2 * i + 1`
  - Hijo derecho: `2 * i + 2`
  - Padre: `(i - 1) / 2`

**¿Big O?**
- Mejor: **O(n log n)**
- Promedio: **O(n log n)**
- Peor: **O(n log n)**
- Espacio extra: **O(1)**. El `Heapify` recursivo usa pila O(log n), pero se puede escribir iterativo.

**¿Cuándo usarlo?**
- Cuando se necesita **O(n log n) garantizado y poca memoria** (O(1)).
- No depende de elegir un buen pivote.
- Inconvenientes: **no es estable**, es más complejo y en la práctica suele ser más lento que Quick Sort.

**Pista para reconocerlo:** una función `Heapify` con `left = 2 * i + 1`, `right = 2 * i + 2` y `largest`.

---

## Preguntas clave de entrevista

- **¿Cuál tiene mejor complejidad asintótica entre Bubble, Heap, Selection e Insertion?** Heap Sort, con O(n log n) frente a O(n²).
- **¿Cuáles garantizan O(n log n) en el peor caso?** Merge Sort y Heap Sort. Quick Sort no, porque su peor caso es O(n²).
- **¿Cuál necesita O(n) de espacio adicional?** Merge Sort.
- **¿Cuáles son O(n) en el mejor caso?** Insertion Sort y Bubble Sort optimizado.
- **¿Cuál siempre es O(n²), incluso si el array ya está ordenado?** Selection Sort.
- **¿Cuál se usa para datos pequeños o casi ordenados?** Insertion Sort.

## Frases para memorizar

- **Bubble:** compara vecinos.
- **Selection:** busca el mínimo.
- **Insertion:** inserta en su posición.
- **Merge:** divide y combina.
- **Quick:** divide con un pivote.
- **Heap:** árbol Max Heap.

## Checklist de dominio

- [ ] Explicar con mis palabras cómo funciona cada uno
- [ ] Saber de memoria la tabla de complejidades
- [ ] Reconocer cada algoritmo leyendo código en C#
- [ ] Saber cuándo conviene cada uno
- [ ] Justificar por qué Quick Sort puede llegar a O(n²)
