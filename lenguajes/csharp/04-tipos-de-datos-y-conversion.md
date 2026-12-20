# C#: Tipos de datos y conversión

## 💾 Tipos de Datos en Profundidad

Entender cómo C\# maneja los datos "bajo el capó" es lo que diferencia a un programador de un buen ingeniero de software.

### ¿Qué son los Datos?

En su nivel más bajo, toda la información en un programa es solo una serie de **bits** (interruptores binarios en estado 0 o 1, "apagado" o "encendido"). Cuando agrupas 8 bits, formas un **byte**. Con un solo byte, puedes representar 256 combinaciones diferentes. C\# abstrae toda esta complejidad, permitiéndote trabajar con tipos de datos como `int`, `string`, etc., en lugar de manipular bits directamente.

### Tipos por Valor vs. Tipos por Referencia (¡Concepto Clave\!)

Esta es una de las distinciones más importantes en C\# y .NET. Entenderla te ahorrará incontables horas de depuración en el futuro.

  * **Tipos por Valor (Value Types):** Las variables de este tipo **contienen el dato directamente**. Piensa en ellas como una caja que tiene el valor *dentro* de ella. Ejemplos comunes son `int`, `double`, `decimal`, `bool`, y `char`.
      * Cuando copias una variable de tipo valor, creas una **copia independiente** del dato.
  * **Tipos por Referencia (Reference Types):** Estas variables no contienen el dato, sino una **"dirección" o referencia a la ubicación en memoria donde está el dato**. Piensa en ellas como una nota adhesiva con la dirección de una casa. El dato real (el objeto) está en la casa. Ejemplos son `string`, `arrays`, y cualquier clase que tú crees.
      * Cuando copias una variable de tipo referencia, solo estás copiando la dirección. **Ambas variables apuntan al mismo objeto original**. Si modificas el objeto a través de una variable, el cambio será visible a través de la otra.

### Cómo Elegir el Tipo de Dato Correcto

  * **Precisión ante todo:** No elijas un tipo de dato solo porque ocupa menos memoria (eso es "optimización prematura"). Elige el tipo que **mejor representa la naturaleza de tus datos**.
  * **Usa `decimal` para Dinero y Finanzas:** Aunque ocupa más memoria que `double` o `float`, el tipo `decimal` está diseñado para cálculos financieros y matemáticos donde la precisión es crítica y los errores de redondeo son inaceptables.
  * **Evita la Optimización Prematura:** No asumas que usar tipos de datos más pequeños (como `byte` en lugar de `int`) hará tu aplicación más rápida. La prioridad es la **corrección y la legibilidad**. Más adelante, si el rendimiento es un problema, se usan herramientas especiales (profilers) para medir y encontrar los cuellos de botella reales.

-----

## 🔄 Conversión de Tipos de Datos

Es muy común necesitar convertir un dato de un tipo a otro. C\# ofrece varias formas de hacerlo, cada una con sus reglas.

### Conversión Implícita vs. Explícita

  * **Conversión Ampliadora (Widening Conversion):** Ocurre cuando conviertes de un tipo que almacena menos información a uno que puede almacenar más (ej: de `int` a `decimal`). No hay riesgo de perder datos, por lo que el compilador la realiza **automáticamente (implícitamente)** por ti.
  * **Conversión Reductora (Narrowing Conversion):** Ocurre cuando conviertes de un tipo que almacena más información a uno que almacena menos (ej: de `decimal` a `int`). Aquí **existe el riesgo de perder datos**, por lo que el compilador te exige que seas **explícito** y le digas que sabes lo que estás haciendo.

### Técnicas de Conversión

1.  **Casting (Conversión Explícita):** Es la forma más directa. Le dices al compilador "confía en mí, quiero forzar esta conversión". Se usa para conversiones reductoras.
    ```csharp
    decimal myDecimal = 3.14m;
    int myInt = (int)myDecimal; // myInt será 3. ¡Se pierden los decimales!
    ```
2.  **Métodos de Ayuda:** Muchos tipos de datos tienen métodos incorporados para ayudar con las conversiones.
      * `variable.ToString()`: Casi cualquier variable puede convertirse a un `string`.
      * `tipo.Parse()`: Convierte un `string` al tipo de dato especificado. **¡Cuidado\!** Si el string no tiene un formato válido, tu programa se detendrá con una excepción (error).
        ```csharp
        string numberStr = "123";
        int parsedNumber = int.Parse(numberStr);
        ```
3.  **La Clase `Convert`:** Proporciona un conjunto de métodos para convertir entre una amplia gama de tipos. Es más robusta que el casting en algunos casos.
    ```csharp
    string value = "456";
    int convertedValue = Convert.ToInt32(value);
    ```

### Diferencia Clave: Casting Trunca, `Convert` Redondea

  * **Casting `(int)`:** Simplemente **corta (trunca)** la parte decimal. `(int)1.999m` resulta en `1`.
  * **`Convert.ToInt32()`:** Intenta **redondear** al número entero más cercano (usando redondeo bancario o "al par más cercano" por defecto). `Convert.ToInt32(1.999m)` resulta en `2`.

### Conversión Segura con `TryParse()`

¿Qué pasa si intentas convertir un texto como `"hola"` a un número? `int.Parse()` fallará y romperá tu programa. La forma profesional de manejar esto es con `TryParse()`.

  * El método `int.TryParse()` intenta la conversión.
      * Si tiene éxito, devuelve `true` y guarda el resultado en una variable que le pasas con la palabra clave `out`.
      * Si falla, devuelve `false` y no lanza una excepción.
  * La palabra clave `out` significa que el método puede "devolver" un valor a través de ese parámetro, además de su valor de retorno normal (`true`/`false`).

<!-- end list -->

```csharp
string value = "123a";
int numericValue;

// Intenta convertir 'value'. Si funciona, 'success' será true y 'numericValue' tendrá el número.
bool success = int.TryParse(value, out numericValue);

if (success)
{
    Console.WriteLine($"Conversión exitosa: {numericValue}");
}
else
{
    Console.WriteLine("La conversión falló. El valor no es un número válido.");
}
```
