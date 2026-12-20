- [1. Introducción al modelado con UML](#1-introducción-al-modelado-con-uml)
  - [1.1. Del enunciado al código: el papel del analista/programador](#11-del-enunciado-al-código-el-papel-del-analistaprogramador)
  - [1.2. El lenguaje unificado de modelado (UML) como estándar](#12-el-lenguaje-unificado-de-modelado-uml-como-estándar)
  - [1.3. Conceptos clave de POO: abstracción, encapsulamiento y ocultación (CCEE a)](#13-conceptos-clave-de-poo-abstracción-encapsulamiento-y-ocultación-ccee-a)
    - [A. abstracción y clasificación](#a-abstracción-y-clasificación)
    - [B. encapsulamiento y ocultación de datos](#b-encapsulamiento-y-ocultación-de-datos)
  - [Ejemplo práctico: el analista frente al caso de la biblioteca](#ejemplo-práctico-el-analista-frente-al-caso-de-la-biblioteca)
    - [Análisis del error común (contraejemplo)](#análisis-del-error-común-contraejemplo)
    - [Diseño correcto (buenas prácticas)](#diseño-correcto-buenas-prácticas)


# 1. Introducción al modelado con UML

> 💡 **Punto de partida:** ¿Por qué un equipo de desarrollo dedica días a dibujar antes de escribir una sola línea de código? Si abres cualquier proyecto profesional —una banca, una clínica, un videojuego— verás que antes del primer `class` hay un plano: el **diagrama de clases**. ¿Y si te dijera que ese plano es la traducción exacta de lo que el cliente te pidió?

> 💡 **¿Por qué me importa?**
> En el curso es habitual escribir código «a ver qué sale» y acabar reescribiéndolo tres veces porque el cliente quería otra cosa. El modelado te obliga a entender el problema **antes** de atacarlo: es la diferencia entre construir con plano y construir a ojo.
> 
> 🔗 **Conexión con otros puntos:** En la **UD03** ya dominas Git y GitHub: sabes versionar y compartir tu código. Este tema da un paso atrás en el ciclo de vida: **primero se diseña, después se programa**. En este punto verás qué es UML, cuál es el papel del analista y los conceptos de POO que sostienen todos los puntos siguientes.

En la UD03 versionaste y compartiste tu código con Git y GitHub. Ahora damos un paso atrás en el ciclo de desarrollo: **antes de programar se diseña**. En este punto verás qué es UML, qué papel juega el analista y los conceptos de POO que usarás en todo el tema.

**Objetivos de aprendizaje:**

- Entender para qué sirve el modelado y cuál es el papel del analista/programador
- Conocer UML como estándar de modelado y el papel del diagrama de clases
- Distinguir el modelo de dominio del modelo de diseño
- Dominar los conceptos clave de POO: abstracción, encapsulamiento y ocultación de datos
- Interpretar la visibilidad de los miembros en UML y su traducción a C#
- Identificar clases, atributos y métodos a partir de un enunciado

El desarrollo de software moderno no comienza escribiendo código. Al igual que un ingeniero civil no coloca ladrillos sin un plano estructural, un desarrollador de software utiliza el **modelado** para comprender, documentar y comunicar la arquitectura del sistema antes de su implementación.

> 📝 **Nota del Profesor:** Muchos estudiantes quieren "ir al grano" y empezar a escribir código inmediatamente. Es normal, es lo más divertido. Pero sin un diseño previo, terminas reescribiendo el código tres o cuatro veces. El modelado parece lento al principio, pero es la forma más rápida de llegar a una solución estable.

> 💡 **Dato histórico:** UML (Unified Modeling Language) surgió en los años 90 como unificación de varios métodos de modelado. Fue creado por Grady Booch, Ivar Jacobson y James Rumbaugh (los "tres amigos"). Hoy es el estándar ISO/IEC 19505 para modelado de software.

## 1.1. Del enunciado al código: el papel del analista/programador

A menudo, el mayor desafío de un programador no es la sintaxis del lenguaje, sino la **traducción** de un problema del mundo real (expresado en lenguaje natural por un cliente) a una estructura lógica ejecutable. Aquí es donde entra en juego el **Analista**, cuya misión es extraer las abstracciones adecuadas del "Dominio del Problema".

* **El Dominio del Problema:** Es el entorno real donde ocurre el proceso que queremos automatizar (ej: un banco, un hospital, un sistema de gestión de motores).
  
* **La Tarea del Analista:** Identificar qué conceptos del dominio son relevantes (Clases) y cómo interactúan (Relaciones).

> **Reflexión de Diseño:** Un buen modelo de diseño no debe intentar copiar la realidad de forma exacta, sino representarla de la manera más eficiente para resolver el problema. No modelamos "una persona" en su totalidad, sino solo los atributos que nuestro software necesita (su DNI y su saldo, pero quizá no su color de ojos).

> 💡 **Analogía del Arquitecto:** Piensa en un arquitecto que diseña una casa. No necesita modelar el color de las paredes ni el tipo de cuadros que habrá en el salón. Solo necesita modelar lo esencial: dónde están las paredes, las puertas, las tuberías y el cableado eléctrico. Lo demás es decoración que se añade después.

## 1.2. El lenguaje unificado de modelado (UML) como estándar

**UML (Unified Modeling Language)** no es un lenguaje de programación, sino un lenguaje visual estándar para especificar, visualizar y documentar sistemas de software.

El **Diagrama de Clases** es el corazón de UML. Su propósito es representar la **estructura estática** del sistema: los objetos fundamentales que el usuario percibe y cómo se organizan internamente. Es "independiente del tiempo", lo que significa que muestra lo que el sistema *es*, no lo que el sistema *hace* paso a paso (eso lo harían los diagramas de secuencia).

> 📝 **Nota del Profesor:** El diagrama de clases es como el plano de una casa. Muestra las habitaciones y cómo se conectan, pero no muestra cómo te mueves por ella a lo largo del día. Para eso estarían los diagramas de secuencia o los flujos de usuario.

**Diferencias clave que debes conocer:**

* **Modelo de Dominio:** Un diagrama conceptual, cercano al lenguaje del usuario, sin detalles técnicos.

* **Modelo de Diseño:** Un diagrama técnico, listo para ser traducido a C# u otro lenguaje, que incluye tipos de datos, modificadores de acceso y métodos.

> 💡 **Tipos de Diagramas UML:** Existen 14 tipos de diagramas UML. Para este curso nos centraremos en el **Diagrama de Clases**, pero es bueno conocer que también existen: Diagramas de Casos de Uso, Secuencia, Estados, Actividades, Componentes, Despliegue, etc.

## 1.3. Conceptos clave de POO: abstracción, encapsulamiento y ocultación (CCEE a)

Para diseñar diagramas de clases profesionales, debemos dominar tres pilares de la Programación Orientada a Objetos que se reflejan directamente en UML:

### A. abstracción y clasificación

La **Abstracción** consiste en aislar los elementos esenciales de un objeto para definir su "molde". Ese molde es la **Clase**.

* **Clase:** Definición estructural y de comportamiento compartida por un conjunto de objetos.

* **Objeto / Instancia:** Cada uno de los elementos concretos creados a partir de esa clase.

**Visualización de la relación Clase vs Objeto:**

**En Mermaid:**

```mermaid
classDiagram
    class Persona {
        -string nombre
        -int edad
        +Caminar()
    }
    note for Persona "La CLASE es el molde"
    
    class Pedro {
        nombre: "Pedro"
        edad: 30
    }
    class Andrea {
        nombre: "Andrea"
        edad: 25
    }
    
    Pedro --|> Persona : es instancia de
    Andrea --|> Persona : es instancia de
```

> 📝 **Truco para el examen:** En el diagrama UML solo se dibujan las CLASES. Los OBJETOS (instancias concretas) no se representan. Si ves un rectángulo en UML, siempre es una clase.

**Código C# (Clase vs Objeto):**

```csharp
// CLASE: La plantilla o molde
public class Persona
{
    private string _nombre;  // Atributo privado
    private int _edad;        // Atributo privado
    
    public Persona(string nombre, int edad)  // Constructor
    {
        _nombre = nombre;
        _edad = edad;
    }
    
    public void Caminar()  // Método
    {
        Console.WriteLine($"{_nombre} está caminando");
    }
}

// OBJETOS: Instancias concretas de la clase
var pedro = new Persona("Pedro", 30);  // Objeto p1
var andrea = new Persona("Andrea", 25); // Objeto p2

pedro.Caminar();  // Salida: Pedro está caminando
andrea.Caminar(); // Salida: Andrea está caminando
```

### B. encapsulamiento y ocultación de datos

El **Encapsulamiento** es el proceso de agrupar datos (atributos) y comportamientos (métodos) en una sola unidad, protegiendo el estado interno del objeto.

> 💡 **Analogía del cajero automático:** El usuario solo ve la pantalla y los botones (interfaz pública). No ve los mecanismos internos ni cómo se procesa el dinero (implementación privada). Esto protege el sistema de usos indebidos.

**Visibilidad en UML:**

| Símbolo | Modificador C# | Significado                              | Ejemplo en C#               |
| ------- | -------------- | ---------------------------------------- | --------------------------- |
| `+`     | `public`       | Accessible desde cualquier clase         | `public string Nombre;`     |
| `-`     | `private`      | Solo accesible dentro de la clase        | `private int _edad;`        |
| `#`     | `protected`    | Accesible desde la clase y sus subclases | `protected decimal _saldo;` |
| `~`     | `internal`     | Accesible dentro del mismo ensamblado    | `internal bool _activo;`    |

> 📝 **Nota del Profesor:** La visibilidad privada (`-`) es la más importante para el encapsulamiento. En diseño profesional, los atributos SIEMPRE deben ser privados o protegidos, nunca públicos.

**En Mermaid:**

```mermaid
classDiagram
    class CuentaBancaria {
        -double saldo
        +string titular
        #int pin
        +Depositar(cantidad)
        +Retirar(cantidad)
    }
    note for CuentaBancaria "- privado<br/>+ público<br/># protegido"
```

**¿Por qué es vital el encapsulamiento?**

1. **Protección:** Evita que otros objetos pongan valores inválidos (ej: una edad negativa).
2. **Mantenimiento:** Si cambiamos cómo se guarda el dato internamente, el resto del sistema no se entera.
3. **Desacoplamiento:** Reduce la dependencia entre clases.


## Ejemplo práctico: el analista frente al caso de la biblioteca

**Enunciado del cliente:** *"Necesitamos un sistema donde los usuarios puedan tomar prestados libros. De cada libro queremos saber el título y si está disponible. El bibliotecario debe poder registrar nuevas adquisiciones."*

### Análisis del error común (contraejemplo)

Muchos alumnos intentan modelar la "acción" de prestar como una clase.

* **Error:** Clase `PrestarLibro`.
* **Por qué falla:** "Prestar" es una acción (método), no un objeto con identidad propia en este contexto.

### Diseño correcto (buenas prácticas)

El analista identifica sustantivos (Libro, Usuario) y verbos (Prestar, Registrar).

**Diseño en Mermaid:**

```mermaid
classDiagram
    class Libro {
        -string titulo
        -bool disponible
        +MarcarPrestado()
        +MarcarDevuelto()
    }
    class Bibliotecario {
        +RegistrarLibro(Libro nuevo)
    }
    class Usuario {
        +string nombre
        +string email
    }
    
    Bibliotecario --> Libro : registra
    Usuario --> Libro : toma_prestado
```

> 💡 **Regla del pulgar del analista:** Si es un SUSTANTIVO importante → Clase. Si es una ACCIÓN que algo hace → Método. Si es una CARACTERÍSTICA de algo → Atributo.

**Código C# (Análisis Lingüístico):**

```csharp
// SUSTANTIVOS → Clases
public class Libro
{
    public string Titulo { get; set; }
    public bool Disponible { get; set; }
    
    public void MarcarPrestado() => Disponible = false;
    public void MarcarDevuelto() => Disponible = true;
}

public class Bibliotecario
{
    public void RegistrarLibro(Libro nuevo) { /* ... */ }
}

public class Usuario
{
    public string Nombre { get; set; }
    public string Email { get; set; }
}

// VERBOS → Métodos
// "El bibliotecario registra un libro" → Bibliotecario.RegistrarLibro(Libro)
// "El usuario toma prestado un libro" → relación Usuario → Libro
```

> 📝 **Ejercicio para casa:** Identifica las clases en este enunciado: *"Una empresa tiene empleados. Cada empleado tiene un nombre, un salario y un departamento. Los empleados pueden trabajar en proyectos. Cada proyecto tiene un nombre y una fecha de límite."*

**En Mermaid:**

```mermaid
classDiagram
    class Persona {
        -string nombre
        -int edad
        +Caminar()
    }
    note for Persona "Clase: Define la estructura"
    
    %% Representación conceptual de instancias
    Persona <|-- Pedro
    Persona <|-- Andrea
    class Pedro {
        nombre: "Pedro"
        edad: 30
    }
    class Andrea {
        nombre: "Andrea"
        edad: 25
    }

```

> 💡 **Buenas prácticas de modelado:**
> - **Lee el enunciado dos veces antes de dibujar.** Subraya sustantivos y verbos: de ahí salen las clases y los métodos.
> - **No modeles lo que el software no usa.** Si el sistema nunca preguntará por el color de ojos, esa columna no existe en tu clase.
> - **Una clase, una responsabilidad.** Si una clase acumula demasiados métodos, casi seguro son varias clases disfrazadas de una.
> - **Atributos privados, métodos públicos.** Es la regla de oro del encapsulamiento que has visto en este punto.

📌 **Ejemplo real:** En cualquier framework que uses —Entity Framework, por ejemplo—, las clases que escribes (`Cliente`, `Producto`, `Pedido`) son exactamente eso: la traducción a C# de un modelo de dominio que alguien redactó **antes que tú** en un diagrama de clases. El diagrama no es burocracia: es el contrato entre quien pide y quien programa.

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Modelado** | Representar el sistema antes de codificar para no tener que reescribir el código |
| **UML** | Lenguaje visual estándar para modelar software (ISO/IEC 19505) |
| **Diagrama de clases** | Representa la estructura estática: qué objetos hay y cómo se relacionan entre sí |
| **Modelo de dominio** | Visión cercana al usuario, sin detalles técnicos |
| **Modelo de diseño** | Visión técnica, lista para traducirse a C# u otro lenguaje |
| **Clase / Objeto** | El molde / cada ejemplo concreto creado a partir de ese molde |
| **Abstracción** | Aislar lo esencial de un objeto para definir su clase |
| **Encapsulamiento** | Agrupar datos y comportamiento protegiendo el estado interno |
| **Visibilidad** | `+` public · `-` private · `#` protected · `~` internal |

> 💡 **¿Qué viene después?** En el **Punto 02: Anatomía de una Clase y Elementos Especiales** abriremos el rectángulo de una clase: sus tres compartimentos, los elementos especiales (propiedades, constantes, estáticos) y cómo se traduce todo a C#.
