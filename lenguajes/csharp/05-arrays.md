# C#: Arrays

## ⛓️ Operaciones con Arrays y Strings

Tanto los arrays como los strings tienen una gran cantidad de métodos de ayuda muy potentes para manipularlos.

### Métodos de Ayuda de la Clase `Array`

  * `Array.Sort()`: Ordena los elementos del array (alfabéticamente para strings, numéricamente para números).
  * `Array.Reverse()`: Invierte el orden de los elementos del array.
  * `Array.Clear()`: "Limpia" los elementos de un array, estableciéndolos a su valor por defecto (`0` para números, `null` para tipos de referencia).
  * `Array.Resize()`: Cambia el número de elementos que puede contener un array.

#### Ejemplos

```csharp
int[] numbers = { 4, 1, 3, 2 };

Array.Sort(numbers);
Console.WriteLine(string.Join(", ", numbers)); // 1, 2, 3, 4

Array.Reverse(numbers);
Console.WriteLine(string.Join(", ", numbers)); // 4, 3, 2, 1

Array.Clear(numbers, 1, 2);
Console.WriteLine(string.Join(", ", numbers)); // 4, 0, 0, 1

Array.Resize(ref numbers, 6);
Console.WriteLine(string.Join(", ", numbers)); // 4, 0, 0, 1, 0, 0
```

#### Búsqueda, consulta y transformación

  * `Array.IndexOf()` y `Array.LastIndexOf()` devuelven la primera o última posición de un valor, o `-1` si no se encuentra.
  * `Array.Find()` devuelve el primer elemento que cumple una condición (o el valor predeterminado del tipo si no encuentra ninguno); `Array.FindAll()` devuelve todos los que la cumplen y `Array.FindIndex()` devuelve la posición del primero.
  * `Array.Exists()` comprueba si algún elemento cumple una condición; `Array.TrueForAll()` comprueba si la cumplen todos.
  * `Array.BinarySearch()` busca en un array ordenado. Si no encuentra el valor, devuelve un número negativo.

```csharp
int[] scores = { 72, 95, 60, 88, 95 };

int firstNinetyFive = Array.IndexOf(scores, 95); // 1
int lastNinetyFive = Array.LastIndexOf(scores, 95); // 4
int firstPassingScore = Array.Find(scores, score => score >= 90); // 95
int[] highScores = Array.FindAll(scores, score => score >= 90); // { 95, 95 }
int firstHighScoreIndex = Array.FindIndex(scores, score => score >= 90); // 1
bool hasFailingScore = Array.Exists(scores, score => score < 70); // true
bool allScoresArePositive = Array.TrueForAll(scores, score => score > 0); // true

int[] sortedScores = { 60, 72, 88, 95, 95 };
int scoreIndex = Array.BinarySearch(sortedScores, 88); // 2; el array debe estar ordenado
```

#### Rellenar, copiar y recorrer

  * `Array.Fill()` asigna el mismo valor a todos los elementos (o a un rango).
  * `Array.Copy()` copia elementos a otro array ya creado. `Clone()` crea una copia superficial del array y devuelve un `object`, por lo que normalmente se convierte al tipo de array correspondiente.
  * `Array.ConvertAll()` transforma cada elemento y devuelve un array nuevo; `Array.ForEach()` ejecuta una acción para cada elemento.

```csharp
int[] values = new int[3];
Array.Fill(values, 7); // { 7, 7, 7 }

int[] copiedValues = new int[values.Length];
Array.Copy(values, copiedValues, values.Length);
int[] clonedValues = (int[])values.Clone();

string[] labels = Array.ConvertAll(values, value => $"Valor: {value}");
Array.ForEach(values, value => Console.WriteLine(value));
```

#### Consultas con LINQ

Con `using System.Linq;`, los arrays también pueden consultarse con métodos como `Where`, `Select`, `Any`, `All`, `Sum` y `OrderBy`. Estas operaciones no cambian el array original; `ToArray()` materializa el resultado como un array nuevo.

```csharp
int[] numbersForQuery = { -2, 0, 3, 5 };

int[] positiveNumbers = numbersForQuery.Where(number => number > 0).ToArray(); // { 3, 5 }
int[] doubledNumbers = numbersForQuery.Select(number => number * 2).ToArray(); // { -4, 0, 6, 10 }
bool hasNegativeNumbers = numbersForQuery.Any(number => number < 0); // true
bool allAreBelowTen = numbersForQuery.All(number => number < 10); // true
int total = numbersForQuery.Sum(); // 6
int[] orderedNumbers = numbersForQuery.OrderBy(number => number).ToArray(); // { -2, 0, 3, 5 }
```

Si necesitas agregar o quitar elementos con frecuencia, considera `List<T>`: los arrays tienen un tamaño fijo.

### `null` vs. Cadena Vacía (`""`)

Al usar `Array.Clear()` en un array de strings, los elementos se establecen a `null`.

  * **`null`:** Significa que la variable **no apunta a ningún objeto en memoria**. Es la ausencia de una referencia.
  * **Cadena Vacía (`""`)**: Es un objeto `string` real que existe en memoria, pero que simplemente **no tiene caracteres**.

### Métodos de `String` que Interactúan con Arrays

  * `string.ToCharArray()`: Convierte un string en un array de caracteres (`char[]`).
  * `string.Split(delimitador)`: Divide un string en un array de strings (`string[]`) usando un carácter o cadena como separador.
    ```csharp
    string csvData = "Juan,Perez,30";
    string[] items = csvData.Split(','); // items será un array con ["Juan", "Perez", "30"]
    ```
  * `string.Join(delimitador, array)`: Es la operación inversa a `Split`. Une los elementos de un array en un solo string, poniendo un delimitador entre ellos.
    ```csharp
    string[] names = { "Ana", "Luis", "Eva" };
    string result = string.Join(" | ", names); // result será "Ana | Luis | Eva"
    ```
