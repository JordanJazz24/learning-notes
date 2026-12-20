# C#: Operadores y control de flujo

## 🧮 Operadores y Expresiones

Entender cómo C\# evalúa las operaciones matemáticas y lógicas es fundamental para evitar bugs.

  * **Orden de Operaciones (PEMDAS):** C\# respeta el orden matemático estándar.
    1.  **P**aréntesis `()`
    2.  **E**xponentes
    3.  **M**ultiplicación `*` y **D**ivisión `/` (de izquierda a derecha)
    4.  **A**dición `+` y **S**ustracción `-` (de izquierda a derecha)
    <!-- end list -->
      * **Pro-tip:** No te fíes de tu memoria. Si una expresión es compleja, **usa paréntesis `()`** para dejar claro el orden que quieres. El código claro siempre es mejor que el código "inteligente".
  * **Operador Condicional Ternario `?:`**: Es una forma compacta de escribir un `if-else`. Su estructura es: `condicion ? valor_si_es_verdadero : valor_si_es_falso`.
    ```csharp
    int temperature = 25;
    string state = temperature > 20 ? "Caliente" : "Frio";
    // 'state' será "Caliente"
    ```

-----

## 🧠 Lógica de Control de Flujo

Esto te permite dirigir el "flujo" de tu programa, tomando decisiones y repitiendo tareas.

### Estructuras de Decisión (`if`/`else`)

  * **Expresión Booleana:** Es cualquier cosa que se evalúe como `true` o `false`. Puede ser una variable (`bool isReady = true;`), el resultado de una comparación (`age > 18`), o el valor que devuelve un método.
  * **Bloques de Código `{}`:** Un bloque de código agrupa una o más líneas que se ejecutarán juntas. En un `if`, si la condición es verdadera, se ejecuta el bloque de código que le sigue.
  * **Estructura `if`, `else if`, `else`:** Te permite evaluar múltiples condiciones en secuencia.
  * **Convenciones de Estilo para `if`:**
      * **Siempre usa llaves `{}`**, incluso para una sola línea. Esto evita errores si en el futuro agregas más código al bloque y te olvidas de poner las llaves. Es una práctica recomendada por Microsoft y te salvará de muchos dolores de cabeza.
        ```csharp
        // Recomendado 👍
        if (condition)
        {
            DoSomething();
        }

        // Evitar 👎 (aunque sea válido)
        if (condition) DoSomething();
        ```

### Estructuras de Iteración (Bucles)

  * **Arrays:** Son colecciones de tamaño fijo que guardan elementos del mismo tipo de dato. Se accede a cada elemento a través de un **índice numérico que empieza en 0**.
    ```csharp
    // Declara un array de strings que puede contener 3 elementos.
    string[] names = new string[3];
    names[0] = "Alice";
    names[1] = "Bob";
    names[2] = "Charlie";
    ```
  * **Bucle `foreach`:** Es la forma más simple y segura de **recorrer todos los elementos** de una colección (como un array). En cada iteración, te da una copia del elemento actual.
    ```csharp
    foreach (string name in names)
    {
        Console.WriteLine($"Hello, {name}!");
    }
    ```
  * **`foreach` vs. `for`:**
      * Usa `foreach` cuando solo necesites **leer** cada elemento de la colección, de principio a fin. Es más simple y menos propenso a errores.
      * Usa `for` cuando necesites más control: si necesitas modificar el elemento en el array, acceder al índice, recorrer la colección en orden inverso, o saltarte elementos.
