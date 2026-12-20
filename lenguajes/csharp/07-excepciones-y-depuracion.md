# C#: Excepciones y depuración

## 🛡️ Depuración, Pruebas y Manejo de Excepciones

Esta sección cubre el ciclo de estabilidad del software: cómo aseguramos que el código funcione (testing), cómo encontramos las fallas si no lo hace (debugging) y cómo gestionamos los errores inevitables en tiempo de ejecución (exception handling).

---

### 1. Conceptos Fundamentales: Errores vs. Excepciones

* **Build Errors (Errores de Compilación):** Errores de sintaxis o tipo (por ejemplo, falta un `;` o usar un tipo no válido). Ocurren *antes* de que el programa se ejecute y son detectados por el compilador.
* **Exceptions (Excepciones):** Errores que ocurren *mientras* la aplicación se está ejecutando (Runtime). Por ejemplo, intentar dividir por cero, falta de conexión a base de datos o intentar acceder a un archivo que no existe.

> 🧠 **Manejo de Excepciones (Exception Handling):** Es el proceso mediante el cual el desarrollador anticipa y gestiona estos problemas en tiempo de ejecución usando bloques `try-catch-finally`, evitando que la aplicación falle catastróficamente ("crash") ante el usuario final.

---

### 2. Clasificación del Software Testing

El testing valida que el software cumpla con sus requerimientos. Se divide en dos grandes categorías:

| Categóría | Descripción | Ejemplos |
| --- | --- | --- |
| **Pruebas Funcionales** | Verifican **QUÉ** hace el sistema (si cumple con las reglas de negocio y comportamiento esperado). | • **Unit Testing** (pruebas aisladas de un método/clase, responsabilidad típica del dev).<br>

<br>• **Integration Testing** (prueba interacción entre componentes).<br>

<br>• **System & Acceptance Testing** (E2E / Validación de negocio). |
| **Pruebas No Funcionales** | Verifican **CÓMO** lo hace (rendimiento, seguridad, comportamiento en carga). | • **Performance Testing**<br>

<br>• **Security Testing**<br>

<br>• **Usability & Compatibility Testing** |

> 💡 **Enfoque Moderno:** En metodologías como **TDD (Test-Driven Development)**, las pruebas unitarias se escriben *antes* de escribir el código de producción.

---

### 3. Depuración de Código (Debugging)

El **debugging** es el proceso de aislar, diagnosticar y corregir comportamientos inesperados o excepciones en tiempo de ejecución.

* **❌ Práctica a evitar:** Llenar el código de `Console.WriteLine()` para "adivinar" variables o releer el código 10 veces.
* **✅ Práctica profesional:** Utilizar el **Debugger** del IDE (Visual Studio / VS Code).
* **Breakpoints (Puntos de interrupción):** Pausan la ejecución en una línea exacta.
* **Step Over / Step Into / Step Out:** Permiten avanzar línea por línea o entrar dentro de funciones.
* **Watch / Immediate Window:** Permite inspeccionar el estado exacto de variables y memoria en tiempo real.



---

### 4. La Clase `Exception` en C# y .NET

Todas las excepciones en C# son objetos que heredan de la clase base `System.Exception`.

```csharp
try
{
    // Código potencialmente peligroso
    int result = int.Parse("ABC"); 
}
catch (FormatException ex)
{
    // Manejo específico del error
    Console.WriteLine($"Error de formato: {ex.Message}");
}
catch (Exception ex)
{
    // Captura genérica de cualquier otra excepción no prevista
    Console.WriteLine($"Error inesperado: {ex.Message}");
}
finally
{
    // Código que SIEMPRE se ejecuta (ideal para liberar recursos, cerrar archivos o conexiones)
    Console.WriteLine("Limpieza terminada.");
}

```

#### Propiedades clave de un objeto `Exception`:

* **`Message`:** Texto explicativo del error.
* **`StackTrace`:** La cadena de llamadas a métodos que provocaron el error (vital para saber la línea exacta de la falla).
* **`InnerException`:** La excepción original si fue capturada y re-envuelta en otra.

---

## 💡 Consejo de Arquitectura Senior:

1. **No uses excepciones para controlar el flujo normal:** Las excepciones son **costosas en rendimiento**. No uses `try-catch` para validar si un string es número; usa `int.TryParse()` en su lugar.
2. **Atrapa solo las excepciones que puedes manejar:** Si capturas una excepción solo para tragarla (`catch { }`) sin registrarla ni solucionarla, estás escondiendo bugs graves en producción (patrón conocido como *Exception Swallowing*).

## 🐞 Depuración (Debugging) en C# con VS Code

### 1. Integración con el .NET Runtime
El depurador de VS Code no lee código fuente línea por línea; se conecta dinámicamente al **.NET Runtime (CLR)** mediante APIs internas para controlar hilos, pausar la ejecución y evaluar la memoria en tiempo real.

---

### 2. Tipos de Breakpoints

| Tipo | Descripción | Uso Práctico |
| :--- | :--- | :--- |
| **Estándar** | Pausa la ejecución siempre que pasa por esa línea. | Inspección general. |
| **Conditional** | Se activa solo si se cumple una condición (`num > 5`). | Errores en casos borde o datos específicos. |
| **Hit Count** | Se activa tras ejecutarse N veces (`= 100`). | Bucles largos (`for`/`while`). |
| **Logpoint** | **No detiene** el programa; imprime un log en la consola. | Rastrear comportamiento sin pausar el flujo. |

---

### 3. Configuración Principal: `.vscode/launch.json`

Define cómo VS Code compila y ejecuta la aplicación antes de conectar el depurador.

* **`preLaunchTask`**: Ejecuta tareas antes de depurar (ej. `"build"` para correr `dotnet build`).
* **`program`**: Ruta a la DLL compilada (`${workspaceFolder}/bin/Debug/.../Proyecto.dll`).
* **`console`**: Define la salida/entrada de la aplicación.
  * **`internalConsole`** *(Default)*: Salida rápida a *Debug Console*. **No permite** `Console.ReadLine()`.
  * **`integratedTerminal`**: Usa la terminal integrada. **Requerido si la app lee datos del usuario**.
  * **`externalTerminal`**: Abre una ventana de comandos independiente del SO.
 

## 🛑 Patrones de Manejo de Excepciones y Desenredado de Pila (Stack Unwinding)

### 1. Patrones Principales de Manejo de Excepciones

* **`try-catch`**: Captura y maneja los errores que ocurren en el bloque `try`. Se pueden definir múltiples bloques `catch` para distintos tipos de excepción.
* **`try-finally`**: Garantiza la ejecución de código de limpieza (liberación de memoria, archivos, conexiones) sin importar si ocurre un error o no.
* **`try-catch-finally`**: El patrón completo. Adquiere recursos en `try`, gestiona los errores en `catch` y libera los recursos en `finally`.

---

### 2. Orden de Ejecución y Desenredado de Pila (Stack Unwinding)

Cuando se lanza una excepción en C#, el CLR de .NET busca la cláusula `catch` más cercana que pueda manejarla, comenzando desde el método actual y descendiendo por la **pila de llamadas (Call Stack)**.

> ⚠️ **Regla de Ejecución de `finally`:** Antes de ejecutar el código dentro de un bloque `catch`, el runtime ejecuta primero **todos los bloques `finally`** asociados en el camino de la pila, comenzando por el más cercano al lugar del error. Si no se encuentra ningún `catch` en toda la pila de llamadas, la aplicación se detiene abruptamente (crash).

---

### 3. Propiedades Clave de la Clase `Exception`

C# provee acceso a metadatos detallados a través del objeto de excepción:

| Propiedad | Descripción |
| :--- | :--- |
| **`Message`** | Explicación textual legible del motivo del error. |
| **`StackTrace`** | Rastreo de la cadena de llamadas a métodos y líneas exactas donde ocurrió el error. |
| **`InnerException`** | Excepción previa que desencadenó la excepción actual (preserva la cadena de errores). |
| **`Source`** | Nombre de la aplicación o del ensamblado que generó la falla. |
| **`TargetSite`** | El método exacto que lanzó la excepción. |
| **`Data`** | Diccionario de pares clave-valor con datos arbitrarios sobre el contexto del error. |
| **`HelpLink`** | URL hacia documentación con más detalles sobre la falla. |
| **`HResult`** | Código numérico estándar asignado al tipo específico de error. |

---

### 4. ¿Cuándo NO es deseable continuar tras una excepción?

No todos los errores deben ser silenciados para continuar la ejecución del programa. Si un proceso consta de dos partes dependientes (*Pasos A y B*), y el **Paso A falla**, **no se debe continuar con el Paso B**.

En estos escenarios, la mejor práctica es interrumpir el flujo, revertir cambios (*rollback*) si aplica y mostrar al usuario un mensaje explicativo, evitando operar sobre datos corruptos o incompletos.
