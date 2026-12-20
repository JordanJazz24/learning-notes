# C#: Métodos, buenas prácticas y parámetros

## 🛠️ Trabajando con Métodos y Objetos

Los métodos son bloques de código reutilizables. Los objetos son instancias de clases que agrupan datos y comportamiento.

  * **Métodos Estáticos vs. Métodos de Instancia:**
      * **Estáticos (Stateless):** No dependen de un objeto específico. Se llaman directamente desde la clase. `Console.WriteLine()` es estático porque no necesitas crear un "objeto consola" para usarlo. Son como herramientas de uso general.
      * **De Instancia (Stateful):** Pertenecen a un objeto específico (una instancia) y a menudo trabajan con los datos de ese objeto. Necesitas crear un objeto con `new` antes de poder llamarlos.
  * **El Operador `new`:** Cuando usas `new`, estás haciendo tres cosas:
    1.  Pides memoria para un nuevo objeto.
    2.  Creas el objeto en esa dirección de memoria.
    3.  Devuelves la "dirección" (la referencia) a ese objeto para que puedas guardarla en una variable.
    <!-- end list -->
    ```csharp
    // 'Random' es la clase (el plano).
    // 'randomGenerator' es la variable que guardará la referencia al objeto.
    // 'new Random()' es la creación del objeto (la instancia).
    Random randomGenerator = new Random();
    int randomNumber = randomGenerator.Next(1, 11); // .Next() es un método de instancia.
    ```
  * **Parámetros vs. Argumentos:**
      * **Parámetro:** Es la variable que se define en la **declaración del método**. Es el "espacio" que espera un valor.
      * **Argumento:** Es el **valor real** que le pasas al método cuando lo llamas.
  * **Métodos Sobrecargados (Overloaded):** Un mismo método puede tener varias "versiones" que se diferencian por el número y/o tipo de sus parámetros. `Console.WriteLine()` es un gran ejemplo: puedes llamarlo sin argumentos, con un string, con un número, etc.

-----

## ✒️ Buenas Prácticas y Convenciones de Código

Escribir código que funcione es solo la mitad del trabajo. La otra mitad es escribir código que otros (y tu "yo" del futuro) puedan entender.

  * **Nomenclatura de Variables:**
      * Usa nombres descriptivos en **camelCase** (ej: `firstName`, `totalAmount`).
      * Deben empezar con una letra o un guion bajo `_` (el `_` se reserva para casos especiales).
      * No pueden ser palabras clave de C\# (como `string` o `if`).
  * **Comentarios:** Usa comentarios para explicar el **"porqué"** de tu código, no el "qué". El código bien escrito ya explica qué hace; el comentario debe aclarar la intención o la razón de una decisión compleja.

-----




## 🎛️ Parámetros Opcionales y Argumentos Nombrados

---

### Parámetros Opcionales

Un parámetro es **opcional** cuando tiene un valor por defecto. Los parámetros **requeridos deben venir primero**.

```csharp
void RSVP(string name, int partySize = 1, string allergies = "none", bool inviteOnly = true)
{
    Console.WriteLine($"Guest: {name}, Party: {partySize}, Allergies: {allergies}");
}

RSVP("Alice");                           // Usa todos los valores por defecto
RSVP("Bob", 3);                          // Omite allergies e inviteOnly
RSVP("Charlie", 2, "gluten");            // Omite inviteOnly
RSVP("Diana", 4, "nuts", false);         // Especifica todos
```

---

### Argumentos Nombrados

Los **argumentos nombrados** mejoran la legibilidad al especificar explícitamente qué parámetro recibe cada valor.

```csharp
// ❌ Confuso
RSVP("Linh", 2, "none", false);

// ✅ Claro
RSVP(name: "Linh", partySize: 2, allergies: "none", inviteOnly: false);
```

---

### Combinando Argumentos Posicionales y Nombrados

| Válido ✅ | Inválido ❌ |
|---------|----------|
| `RSVP("Linh", 2, allergies: "none")` | `RSVP(name: "Linh", 2)` |
| `RSVP("Linh", inviteOnly: false)` | `RSVP(2, "Linh")` |
| `RSVP(name: "Linh", allergies: "nuts")` | Posicionales **NO** pueden seguir a nombrados |

**Regla:** Los argumentos **posicionales deben venir primero** y respetando el orden de los parámetros.
