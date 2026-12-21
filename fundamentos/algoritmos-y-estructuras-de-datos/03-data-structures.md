# Fase 3: Data Structures (Estructuras de datos)

Una estructura de datos es una forma de organizar y almacenar información para acceder, buscar, agregar o eliminar datos de manera eficiente. En una prueba técnica no basta con programar: hay que **elegir la estructura adecuada**. Ejemplos en C#.

## Tabla resumen

| Estructura | Idea | Operación estrella |
|---|---|---|
| Array | Elementos contiguos, tamaño fijo | Acceso por índice: O(1) |
| `List<T>` | Array dinámico | Agregar al final: O(1) amortizado |
| `Dictionary<K,V>` | Pares clave-valor | Buscar por clave: O(1) promedio |
| `HashSet<T>` | Valores únicos | Comprobar existencia: O(1) promedio |
| `Stack<T>` | LIFO | Push/Pop: O(1) |
| `Queue<T>` | FIFO | Enqueue/Dequeue: O(1) |
| Linked List | Nodos con referencias | Insertar al inicio: O(1) |

---

## 1. Array

- Colección de elementos del **mismo tipo** en posiciones **consecutivas** de memoria.
- Índices desde 0. **Tamaño fijo** una vez creado.

```csharp
int[] numbers = { 10, 20, 30, 40, 50 };
Console.WriteLine(numbers[2]);   // 30
```

| Operación | Big O | Por qué |
|---|---|---|
| Acceder por índice | O(1) | Acceso directo |
| Modificar por índice | O(1) | Acceso directo |
| Buscar un valor | O(n) | Puede recorrer todo |
| Insertar en medio | O(n) | Hay que desplazar elementos |
| Eliminar en medio | O(n) | Hay que desplazar elementos |

**Cuándo usarlo:** tamaño conocido y acceso rápido por índice.

## 2. `List<T>`

- Parecido a un array, pero **crece y se reduce dinámicamente**.
- Por dentro usa un array que se reemplaza por uno más grande cuando se llena.

```csharp
List<int> numbers = new List<int>();
numbers.Add(10);
numbers.Add(20);
numbers.Remove(20);
```

| Operación | Array | List |
|---|---|---|
| Acceder por índice | O(1) | O(1) |
| Buscar un valor | O(n) | O(n) |
| Agregar al final | No puede crecer | O(1) amortizado |
| Insertar en medio | O(n) | O(n) |
| Eliminar en medio | O(n) | O(n) |

**¿Por qué "O(1) amortizado"?** Casi siempre agregar es rápido. Cuando se queda sin capacidad, crea un array más grande y copia todo (O(n)), pero ese costo se reparte entre muchas inserciones.

**Regla práctica:** array si el tamaño es fijo; `List<T>` si hay que agregar o eliminar dinámicamente.

## 3. Dictionary

- Guarda **pares clave-valor**. Busca por clave sin recorrer todo.

```csharp
Dictionary<string, int> ages = new Dictionary<string, int>();
ages["Carlos"] = 30;                 // agregar o modificar
int age = ages["Carlos"];            // buscar
bool exists = ages.ContainsKey("Maria");
ages.Remove("Carlos");

if (ages.TryGetValue("Carlos", out int found))   // búsqueda segura
    Console.WriteLine(found);
```

| Operación | Big O (promedio) |
|---|---|
| Agregar | O(1) |
| Buscar por clave | O(1) |
| Eliminar | O(1) |
| Verificar clave | O(1) |
| Recorrer todo | O(n) |

O(1) es el caso **promedio**. Con muchas colisiones puede degradarse hasta O(n).

**Cuándo usarlo:** contar frecuencias, encontrar duplicados, relacionar dos datos, buscar rápido por clave.

**Patrón clásico: contar frecuencias**

```csharp
int[] numbers = { 1, 2, 2, 3, 3, 3, 4 };
Dictionary<int, int> frequency = new Dictionary<int, int>();

foreach (int number in numbers)
{
    if (frequency.ContainsKey(number))
        frequency[number]++;
    else
        frequency[number] = 1;
}
// 1: 1, 2: 2, 3: 3, 4: 1
```

## 4. HashSet

- Guarda **valores únicos**; no permite duplicados.

```csharp
HashSet<int> numbers = new HashSet<int>();
numbers.Add(10);
numbers.Add(20);
numbers.Add(10);                      // ignorado: ya existe
Console.WriteLine(numbers.Count);     // 2
```

| Operación | Big O (promedio) |
|---|---|
| Agregar | O(1) |
| Buscar si existe | O(1) |
| Eliminar | O(1) |

**Dictionary vs HashSet:**
- Dictionary: pares clave-valor. Úsalo para **contar** cuántas veces aparece algo.
- HashSet: solo valores únicos. Úsalo para saber **si ya apareció**.

## 5. Stack (pila)

- **LIFO** (Last In, First Out): el último en entrar es el primero en salir. Como una pila de platos.

```csharp
Stack<int> stack = new Stack<int>();
stack.Push(10);
stack.Push(20);
stack.Push(30);               // tope: 30

int top = stack.Peek();       // consulta el tope (30)
int removed = stack.Pop();    // elimina y devuelve el tope (30)
```

| Operación | Big O |
|---|---|
| Push | O(1) amortizado |
| Pop | O(1) |
| Peek | O(1) |
| Contains | O(n) |

**Cuándo usarlo:** validar paréntesis, invertir elementos, deshacer (Undo), evaluar expresiones, DFS.

**Ejemplo: validar paréntesis** (O(n) tiempo, O(n) espacio)

```csharp
static bool IsBalanced(string input)
{
    Stack<char> stack = new Stack<char>();

    foreach (char c in input)
    {
        if (c == '(' || c == '{' || c == '[')
        {
            stack.Push(c);
        }
        else
        {
            if (stack.Count == 0) return false;

            char top = stack.Pop();

            if ((c == ')' && top != '(') ||
                (c == '}' && top != '{') ||
                (c == ']' && top != '['))
                return false;
        }
    }

    return stack.Count == 0;
}
```

Idea: guardar los símbolos de apertura y comprobar que cada cierre coincida con el último que se abrió.

## 6. Queue (cola)

- **FIFO** (First In, First Out): el primero en entrar es el primero en salir. Como una fila en un banco.

```csharp
Queue<int> queue = new Queue<int>();
queue.Enqueue(10);
queue.Enqueue(20);
queue.Enqueue(30);            // frente: 10

int first = queue.Peek();     // consulta el primero (10)
int removed = queue.Dequeue();// elimina y devuelve el primero (10)
```

| Operación | Big O |
|---|---|
| Enqueue | O(1) amortizado |
| Dequeue | O(1) |
| Peek | O(1) |
| Contains | O(n) |

**Cuándo usarla:** procesar en orden de llegada, simular filas o turnos, tareas pendientes, recorridos BFS, distancias mínimas en grafos no ponderados.

### Stack vs Queue

| Característica | Stack | Queue |
|---|---|---|
| Orden | LIFO | FIFO |
| Agregar | `Push` | `Enqueue` |
| Eliminar | `Pop` | `Dequeue` |
| Consultar siguiente | `Peek` | `Peek` |

**Atajos para el examen:**
- Procesar primero el **último** agregado: **Stack**.
- Procesar primero el **más antiguo**: **Queue**.
- Paréntesis, expresiones o deshacer: **Stack**.
- Filas, turnos, niveles o BFS: **Queue**.

## 7. Linked List (lista enlazada)

- Colección de **nodos**. Cada nodo guarda un **valor** y una **referencia al siguiente**.
- Los nodos **no** están en posiciones consecutivas de memoria.
- El primero es el **Head**; el último apunta a `null`.

```
HEAD
  |
  v
[10 | Next] -> [20 | Next] -> [30 | Next] -> null
```

```csharp
class Node
{
    public int Value;
    public Node Next;

    public Node(int value)
    {
        Value = value;
        Next = null;
    }
}

Node first = new Node(10);
first.Next = new Node(20);
first.Next.Next = new Node(30);     // 10 -> 20 -> 30 -> null
```

**Recorrer:** no hay índices, hay que ir nodo por nodo (O(n)).

```csharp
Node current = first;
while (current != null)
{
    Console.WriteLine(current.Value);
    current = current.Next;
}
```

**Insertar al inicio (O(1)):** solo se cambian referencias, nadie se desplaza.

```csharp
Node newNode = new Node(5);
newNode.Next = first;
first = newNode;                    // 5 -> 10 -> 20 -> 30 -> null
```

### Operaciones (lista simple)

| Operación | Big O |
|---|---|
| Acceder por índice | O(n) |
| Buscar un valor | O(n) |
| Insertar al principio | O(1) |
| Eliminar al principio | O(1) |
| Insertar al final | O(n), o O(1) si hay referencia al último nodo (Tail) |
| Eliminar al final | O(n) |

### Tipos

- **Singly Linked List:** cada nodo apunta al siguiente. `10 → 20 → 30 → null`. Es la que más importa en HackerRank.
- **Doubly Linked List:** cada nodo apunta al siguiente y al anterior. `null ← 10 ⇄ 20 ⇄ 30 → null`.
- **Circular Linked List:** el último nodo apunta de nuevo al primero.

En C#, `LinkedList<T>` es **doblemente enlazada**. `List<T>` **no** es una lista enlazada: es un array dinámico.

---

## Comparación: Array vs List vs Linked List

| Característica | Array | `List<T>` | Linked List |
|---|---|---|---|
| Tamaño | Fijo | Dinámico | Dinámico |
| Acceso por índice | **O(1)** | **O(1)** | O(n) |
| Buscar un valor | O(n) | O(n) | O(n) |
| Insertar al inicio | O(n) | O(n) | **O(1)** |
| Insertar al final | No crece | **O(1)** amortizado | O(n) sin Tail, O(1) con Tail |
| Insertar en medio | O(n) | O(n) | O(1) si ya tienes el nodo; O(n) para llegar a él |
| Eliminar al inicio | O(n) | O(n) | **O(1)** |
| Eliminar al final | No encoge | **O(1)** | O(n) simple; O(1) si es doble con Tail |
| Memoria | Contigua | Contigua (array interno) | Nodos dispersos |
| Memoria extra | Ninguna | Capacidad sobrante | Una referencia por nodo (dos si es doble) |

**Por qué:**
- El array calcula la posición directo, por eso el acceso es O(1). La Linked List debe seguir los `Next` desde el Head.
- Insertar o eliminar al inicio en un array desplaza todos los elementos; en una Linked List solo cambian dos referencias.
- En una lista simple, eliminar el último requiere llegar al penúltimo nodo: O(n).
- La memoria contigua es muy rápida para el procesador (cache). Por eso, en la práctica, `List<T>` suele ganar a una Linked List aunque la teoría empate.

## ¿Cuándo usar cada una?

| Situación | Elige |
|---|---|
| Tamaño fijo y acceso rápido por índice | Array |
| Colección dinámica con acceso por índice (opción por defecto) | `List<T>` |
| Buscar por clave | Dictionary |
| Elementos únicos o comprobar existencia | HashSet |
| LIFO | Stack |
| FIFO | Queue |
| Inserciones/eliminaciones frecuentes al inicio, o con el nodo ya en mano | Linked List |

**Regla para HackerRank:** si dudas, usa `List<T>`. Usa Linked List solo si el problema habla de nodos o punteros, o pide inserciones constantes al inicio.

## Preguntas típicas de entrevista

- **¿Qué estructura da acceso por índice en O(1)?** Array y `List<T>`.
- **¿Cuál inserta al inicio en O(1)?** Linked List.
- **¿Por qué agregar a una `List<T>` es O(1) amortizado?** Casi siempre hay espacio; cuando se llena, copia a un array más grande (O(n)) y ese costo se reparte.
- **¿`List<T>` es una lista enlazada?** No, es un array dinámico.
- **¿Qué tipo de lista es `LinkedList<T>` en C#?** Doblemente enlazada.
- **¿Dictionary o HashSet?** Dictionary para contar o relacionar; HashSet para saber si ya apareció.
- **¿Stack o Queue?** Stack si importa el último que entró; Queue si importa el primero.

## Checklist de dominio

- [ ] Dar el Big O de las operaciones principales de cada estructura
- [ ] Explicar por qué `List<T>` agrega en O(1) amortizado
- [ ] Elegir entre Dictionary y HashSet según el problema
- [ ] Reconocer cuándo usar Stack y cuándo Queue
- [ ] Recorrer e insertar al inicio en una Linked List
- [ ] Justificar cuándo una Linked List supera a un array y cuándo no
