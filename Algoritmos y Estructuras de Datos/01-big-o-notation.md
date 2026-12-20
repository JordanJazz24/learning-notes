# Fase 1: Big O Notation

[← Volver al índice](README.md)

## 1. ¿Qué es Big O?

Una forma de medir **qué tan eficiente es un algoritmo**: cómo **crece su costo** (tiempo o memoria) cuando aumenta la cantidad de datos `n`. No importa solo que el código funcione, sino qué pasa con 10, 10.000 o 1 millón de elementos.

## 2. Las complejidades que hay que reconocer

| Big O | Nombre | Idea clave | Ejemplo |
|---|---|---|---|
| O(1) | Constante | El trabajo no depende de `n` | Acceder a `arr[0]` |
| O(log n) | Logarítmica | Se reduce el problema a la mitad en cada paso | Binary Search |
| O(n) | Lineal | Se recorre todo una vez | Un `for` sobre el array |
| O(n log n) | Linearítmica | Dividir (log n) y trabajar en cada nivel (n) | Merge Sort, Heap Sort, Quick Sort (promedio) |
| O(n²) | Cuadrática | Dos ciclos anidados sobre `n` | Bubble, Selection, Insertion Sort |
| O(2ⁿ) | Exponencial | El trabajo se duplica por cada elemento nuevo | Probar todas las combinaciones |

**Orden de más a menos eficiente:**

```
O(1) < O(log n) < O(n) < O(n log n) < O(n²) < O(2ⁿ)
```

Es una comparación de **crecimiento para entradas grandes**. No garantiza que un algoritmo sea más rápido en todas las situaciones.

## 3. Leer código y sacar el Big O

**O(1):** accesos fijos, aunque sean varios.

```csharp
Console.WriteLine(arr[5]);
Console.WriteLine(arr[10]);   // sigue siendo O(1)
```

**O(n):** un ciclo sobre `n`.

```csharp
for (int i = 0; i < n; i++) Console.WriteLine(i);
```

**O(n²):** ciclos **anidados**.

```csharp
for (int i = 0; i < n; i++)
    for (int j = 0; j < n; j++)
        Console.WriteLine(i + "," + j);
```

### Reglas

1. **Ciclos independientes se suman; anidados se multiplican.**
   - `n + n = 2n`, que queda en **O(n)**.
   - `n × n`, que queda en **O(n²)**.
2. **Se eliminan las constantes:** `2n` es O(n).
3. **Se conserva el término dominante:** `n + n²` es O(n²).

### Trampa en la que caí

```csharp
for (int i = 0; i < n; i++) { ... }        // O(n)
for (int j = 0; j < n * n; j++) { ... }    // O(n²)  <- ojo con el límite
```

Total: `O(n + n²)`, que es **O(n²)**.

### Checklist al leer código

- ¿Cuántos ciclos hay?
- ¿Están anidados o son independientes?
- ¿El límite es `n`, `n * n`, `n / 2`, otro?
- ¿Alguna operación depende del tamaño de los datos?
- **No apresurarse:** leer con calma es parte del problema.

## 4. Mejor, promedio y peor caso

Ejemplo buscando el `8` en `[8, 3, 5, 2, 9, 1]`:

- **Best case:** está en la primera posición.
- **Average case:** hay que revisar varios elementos.
- **Worst case:** está al final o no existe, así que se revisa todo.

Normalmente nos interesa el **peor caso**. Ejemplo con Insertion Sort: mejor O(n), promedio O(n²), peor O(n²).

## 5. Tiempo vs espacio

- **Time Complexity:** cuánto trabajo computacional requiere el algoritmo.
- **Space Complexity:** cuánta memoria **adicional** necesita.

```csharp
int Sum(int[] numbers)
{
    int total = 0;                 // una sola variable extra
    foreach (var n in numbers) total += n;
    return total;
}
// Tiempo: O(n)   Espacio adicional: O(1)
```

## 6. Preguntas rápidas de repaso

- `numbers[0]` en un array de 1.000 elementos: **O(1)**.
- Recorrer todo un array con un ciclo: **O(n)**.
- Dos ciclos anidados de `n`: **O(n²)**.
- ¿Qué ordenamiento tiene O(n log n) en el peor caso? **Heap Sort** (y Merge Sort).
- Worst case: **el escenario de mayor costo** para una entrada de tamaño `n`.
- O(1) **no** significa "tarda un segundo", significa que el trabajo no crece con la entrada.
- Reducir el espacio de búsqueda a la mitad en cada paso: **O(log n)**.

## Checklist de dominio

- [ ] Reconocer O(1), O(log n), O(n), O(n log n), O(n²) y O(2ⁿ)
- [ ] Identificar la complejidad de un ciclo
- [ ] Identificar la complejidad de ciclos anidados
- [ ] Diferenciar Time y Space Complexity
- [ ] Entender Best, Average y Worst Case
