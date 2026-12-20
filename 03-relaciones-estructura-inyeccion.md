- [3. Relaciones, estructura e inyección de dependencias](#3-relaciones-estructura-e-inyección-de-dependencias)
  - [3.1. Asociación y multiplicidad](#31-asociación-y-multiplicidad)
  - [3.2. La navegabilidad e implementación en C#](#32-la-navegabilidad-e-implementación-en-c)
  - [3.3. Dependencias fuertes y débiles](#33-dependencias-fuertes-y-débiles)
    - [A. dependencia débil (Uso puntual)](#a-dependencia-débil-uso-puntual)
    - [B. dependencia fuerte (Estructural)](#b-dependencia-fuerte-estructural)
  - [3.4. Inyección de dependencias (DI): constructor vs setter](#34-inyección-de-dependencias-di-constructor-vs-setter)
    - [1. Inyección por constructor (Fuerte/Obligatoria)](#1-inyección-por-constructor-fuerteobligatoria)
    - [2. Inyección por Setter/Propiedad (Opcional/Flexible)](#2-inyección-por-setterpropiedad-opcionalflexible)
  - [3.5. Agregación vs. composición (El Ciclo de Vida)](#35-agregación-vs-composición-el-ciclo-de-vida)
    - [A. agregación (Rombo hueco `o--`)](#a-agregación-rombo-hueco-o--)
    - [B. composición (Rombo lleno `*--`)](#b-composición-rombo-lleno---)
  - [3.6. Herencia e implementación: jerarquías y contratos](#36-herencia-e-implementación-jerarquías-y-contratos)
    - [A. herencia (Generalización / Especialización)](#a-herencia-generalización--especialización)
    - [B. implementación (Realización de Interfaz)](#b-implementación-realización-de-interfaz)
    - [Ejemplo maestro: sistema de notificaciones](#ejemplo-maestro-sistema-de-notificaciones)
    - [Ejemplo C# basado en tus apuntes (Atributos de Clase):](#ejemplo-c-basado-en-tus-apuntes-atributos-de-clase)


# 3. Relaciones, estructura e inyección de dependencias

> 💡 **Punto de partida:** Dos clases pueden estar conectadas de maneras muy distintas: una puede guardar a otra dentro de sí, otra solo usarla de pasando, y otra heredar de ella. ¿Cómo saber cuál toca en cada caso? Un diagrama con las líneas mal puestas no sirve, y una decisión equivocada en las relaciones te obliga a reescribir media aplicación.

> 💡 **¿Por qué me importa?**
> Las relaciones son lo que convierte un montón de clases en un sistema, y no en un montón de ficheros sueltos. Además, la **inyección de dependencias** que verás en 3.4 es la base de cómo se montan las aplicaciones en ASP.NET: sin entender el constructor, no entenderás el `Program.cs`.
> 
> 🔗 **Conexión con otros puntos:** En el **Punto 02** abriste la clase por dentro; aquí la conectas con las demás. Lo que aprendas con la inyección de dependencias lo usarás en el **Punto 08 (principios SOLID)** y en cualquier proyecto ASP.NET del ciclo.

En el Punto 02 viste la anatomía de una clase aislada. En el mundo real los objetos no viven solos: colaboran. Este punto recorre las líneas que los conectan en UML —asociación, dependencia, agregación, composición, herencia e interfaz— y cómo se traducen a C#, con la inyección de dependencias como pieza central.

**Objetivos de aprendizaje:**

- Interpretar las relaciones de UML y su notación (líneas, flechas y rombos)
- Aplicar la multiplicidad y la navegabilidad en un diagrama
- Distinguir una dependencia débil de una dependencia fuerte
- Entender la inyección de dependencias por constructor y por setter
- Diferenciar agregación de composición según el ciclo de vida
- Separar la herencia de la implementación de interfaces (CCEE c)

En el mundo real, los objetos no viven aislados; colaboran para realizar tareas. En UML, estas colaboraciones se representan mediante líneas que conectan las clases.

## 3.1. Asociación y multiplicidad

La **Asociación** es la relación más común. Indica una conexión estructural entre dos clases: una clase "conoce" a otra.

* **Multiplicidad:** Indica cuántos objetos de una clase pueden estar vinculados a un objeto de la otra clase. Se anota en los extremos de la línea.
* `1`: Exactamente uno.
* `0..*` o `*`: Muchos (cero o más).
* `1..*`: Al menos uno.

**Código C# (Multiplicidad):**

```csharp
public class Cliente
{
    public int Id { get; set; }
    // Un cliente tiene MUCHOS pedidos (colección)
    public List<Pedido> Pedidos { get; set; } = new();
}

public class Pedido
{
    public int Id { get; set; }
    // Cada pedido tiene UN cliente (referencia)
    public Cliente Cliente { get; set; }
}

// Cliente "1" --> "*" Pedido
var cliente = new Cliente();
cliente.Pedidos.Add(new Pedido { Cliente = cliente });
```

**Ejemplo en Mermaid:**

```mermaid
classDiagram
    Cliente "1" -- "*" Pedido

```

## 3.2. La navegabilidad e implementación en C#

Este es un concepto crítico para vuestro futuro en **Rider**. La navegabilidad indica si una clase "sabe de la existencia" de la otra.

* **Bidireccional (Línea simple):** Ambas clases tienen una referencia de la otra.
* **Unidireccional (Flecha `-->`):** Solo la clase origen tiene una referencia de la destino.

**Impacto en el Código C#:**
Si un `Pedido` tiene una flecha hacia `Producto`, en C# la clase `Pedido` **debe** tener un campo o propiedad de tipo `Producto`.

```csharp
public class Pedido {
    private Producto _articulo; // Implementación de la flecha de navegabilidad
}

```

## 3.3. Dependencias fuertes y débiles

No todas las relaciones son permanentes. Debemos distinguir entre "conocer a alguien" y "usar a alguien puntualmente".

### A. dependencia débil (Uso puntual)

Ocurre cuando una clase usa a otra solo dentro de un método (como parámetro o variable local). En UML se usa una **línea discontinua con flecha**.

### B. dependencia fuerte (Estructural)

Ocurre cuando una clase necesita a otra para existir o como parte de su estado permanente. Aquí es donde entra la **Inyección de Dependencias (DI)**.


## 3.4. Inyección de dependencias (DI): constructor vs setter

La DI es una técnica donde una clase recibe sus dependencias desde fuera, en lugar de crearlas ella misma con `new`. Esto es vital para el **desacoplamiento**.

### 1. Inyección por constructor (Fuerte/Obligatoria)

Es la forma más recomendada. La clase no puede ser instanciada si no se le entrega su dependencia.

* **Pros:** El objeto siempre está en un estado válido. Permite usar campos `readonly` en C#.
* **Contras:** Poco flexible si queremos cambiar la dependencia tras crear el objeto.

### 2. Inyección por Setter/Propiedad (Opcional/Flexible)

La dependencia se pasa a través de un método o propiedad pública después de crear el objeto.

* **Pros:** Permite intercambiar la dependencia en "caliente" (tiempo de ejecución).
* **Contras:** **Peligro de NullReferenceException**. Si el programador olvida llamar al setter antes de usar el objeto, el programa fallará.

**Comparativa visual:**

| | Inyección por constructor | Inyección por setter |
|---|---|---|
| **Cuándo se entrega** | Al crear el objeto | Después de crearlo |
| **¿Es obligatoria?** | Sí: sin ella no hay objeto | No: puede quedarse sin inyectar |
| **Estado del objeto** | Siempre válido | Puede estar a medias (`_motor = null`) |
| **Flexibilidad** | Menor: queda fija al construir | Mayor: se cambia en caliente |
| **En C#** | Parámetro del constructor + campo `readonly` | Propiedad o método `Set...()` |

**Código C# (Tipos de Inyección):**

```csharp
// INTERFAZ
public interface IMotor
{
    void Encender();
}

// INYECCIÓN POR CONSTRUCTOR (más segura, obligatoria)
public class CocheConstructor
{
    private readonly IMotor _motor;  // readonly = inmutable
    
    public CocheConstructor(IMotor motor)  // Motor OBLIGATORIO
    {
        _motor = motor;
    }
    
    public void Arrancar()
    {
        _motor.Encender();
    }
}

// INYECCIÓN POR SETTER (más flexible, pero peligro de null)
public class CocheSetter
{
    private IMotor _motor;
    
    public CocheSetter()  // Coche puede existir sin motor
    {
        // _motor es null aquí!
    }
    
    public void SetMotor(IMotor motor)  // Motor se "inyecta" después
    {
        _motor = motor;
    }
    
    public void Arrancar()
    {
        _motor.Encender();  // NullReferenceException si no se llamó SetMotor!
    }
}

// Uso:
var motorElectrico = new MotorElectrico();
var coche1 = new CocheConstructor(motorElectrico);  // Seguro: siempre tiene motor

var coche2 = new CocheSetter();
coche2.SetMotor(motorElectrico);  // ¡Obligatorio llamar antes de usar!
coche2.Arrancar();
```

**En Mermaid:**

```mermaid
classDiagram
    class CocheConstructor {
        -IMotor _motor
        +CocheConstructor(IMotor motor)
    }
    class CocheSetter {
        -IMotor _motor
        +SetMotor(IMotor motor)
    }

```


## 3.5. Agregación vs. composición (El Ciclo de Vida)

Ambas son relaciones "Todo-Parte", pero se diferencian en la **dependencia de vida**.

### A. agregación (Rombo hueco `o--`)

Relación débil. La parte puede existir sin el todo.

* **Ejemplo:** Una `Universidad` y sus `Profesores`. Si la universidad cierra, los profesores siguen existiendo y pueden irse a otra.

### B. composición (Rombo lleno `*--`)

Relación fuerte. La parte no tiene sentido sin el todo y su vida está ligada a él.

* **Ejemplo:** Un `Libro` y sus `Paginas`. Si destruyes el libro, las páginas (como parte de ese libro) dejan de existir.

Así se distinguen en un diagrama —fíjate en el rombo: **hueco** para la relación débil y **lleno** para la fuerte:

```mermaid
classDiagram
    class Universidad {
        +string nombre
    }
    class Profesor {
        +string dni
    }
    class Libro {
        +string titulo
    }
    class Pagina {
        +int numero
    }
    Universidad o-- Profesor : agregación (sigue viva sin la universidad)
    Libro *-- Pagina : composición (muere con el libro)
```


**⚠️ Contraejemplo:** El error del "New" interno

**Mal diseño (Acoplamiento fuerte):**

```csharp
public class Coche {
    private MotorGasolina _motor;
    public Coche() {
        _motor = new MotorGasolina(); // ERROR: Coche está atado para siempre a Gasolina
    }
}

```

**Buen diseño (Inyección de Dependencias):**

```csharp
public class Coche {
    private IMotor _motor;
    public Coche(IMotor motor) { // Recibe CUALQUIER motor que implemente la interfaz
        _motor = motor;
    }
}

```


**Truco para el examen:** Si el enunciado dice: *"Un pedido **consiste en** varias líneas de detalle que se eliminan si el pedido se cancela"*, dibuja una **Composición**.
Si dice: *"Un cliente **tiene** una lista de productos favoritos"*, dibuja una **Agregación** (porque el producto no desaparece si el cliente se da de baja).


## 3.6. Herencia e implementación: jerarquías y contratos

En C#, la reutilización de código y el polimorfismo se gestionan mediante dos tipos de relaciones que, aunque se parecen visualmente, tienen propósitos radicalmente distintos.

### A. herencia (Generalización / Especialización)

Representa una relación de **jerarquía estricta**. La clase hija (subclase) hereda todos los atributos y métodos de la clase padre (superclase).

* **Concepto:** "Es un" (Is-a).
* **Símbolo UML:** Línea continua con una **flecha de punta triangular vacía** apuntando al padre.
* **En C#:** Se usa el símbolo de dos puntos `:`.

### B. implementación (Realización de Interfaz)

Representa un **compromiso de comportamiento**. Una clase no "es" la interfaz, sino que "cumple" con las funciones que la interfaz exige.

* **Concepto:** "Se comporta como" o "Tiene la capacidad de".
* **Símbolo UML:** Línea **discontinua** con una flecha de punta triangular vacía apuntando a la interfaz.
* **En C#:** También se usa `:`, pero la interfaz suele empezar por "I" (ej. `IEntidad`).


### Ejemplo maestro: sistema de notificaciones

Imagina un sistema que envía mensajes. Tenemos una base común para todos los mensajes, pero distintas formas de enviarlos.

**Código C# (Sistema de Notificaciones):**

```csharp
// CONTRATO: Todas las notificaciones deben implementar Enviar()
public interface IEnviado
{
    void Enviar(string destinatario, string mensaje);
}

// Implementaciones concretas
public class EmailNotific : IEnviado
{
    private string _asunto;
    
    public EmailNotific(string asunto)
    {
        _asunto = asunto;
    }
    
    public void Enviar(string destinatario, string mensaje)
    {
        Console.WriteLine($"Enviando EMAIL a {destinatario}: [{_asunto}] {mensaje}");
    }
}

public class SMSNotific : IEnviado
{
    public void Enviar(string destinatario, string mensaje)
    {
        Console.WriteLine($"Enviando SMS a {destinatario}: {mensaje}");
    }
}

// Clase que USA el contrato (dependencia)
public class Notificador
{
    public void Notificar(string destinatario, string contenido, IEnviado canal)
    {
        canal.Enviar(destinatario, contenido);
    }
}

// Uso: Inyección de dependencia en tiempo de ejecución
var notificador = new Notificador();
var email = new EmailNotific("Alerta de Seguridad");
var sms = new SMSNotific();

notificador.Notificar("jose@email.com", "Tu contraseña expira hoy", email);
notificador.Notificar("+34600000000", "Tu contraseña expira hoy", sms);

// ¡El Notificador NO sabe ni le importa qué tipo de notificación usa!
```

**Representación en Mermaid:**

```mermaid
classDiagram
    class IEnviado {
        <<interface>>
        +Enviar()
    }
    class Mensaje {
        -string contenido
    }
    class EmailNotific {
        -string asunto
        +Enviar()
    }
    class Notificador {
        +Notificar(IEnviado e)
    }

    Mensaje <|-- EmailNotific : Herencia (Es-un)
    IEnviado <|.. EmailNotific : Implementación (Realiza)
    Notificador ..> IEnviado : Dependencia (Usa)

```


**💡 Análisis del Analista:** ¿Herencia o Implementación?

Un error crítico en 1º de DAW es usar herencia para todo. Como profesor, enséñales estas reglas de oro:

1. **¿Comparten datos y lógica interna?** Usa **Herencia**.
* *Ejemplo:* Un `Coche` y una `Moto` comparten `Matricula` y `Color`. Ambos heredan de `Vehiculo`.


2. **¿Solo comparten el nombre de un método pero lo hacen de forma totalmente distinta?** Usa **Interfaz**.
* *Ejemplo:* Un `Boton` y un `Enlace` pueden ser "Clicables", pero lo que ocurre al clicar es totalmente distinto. No heredan de nada común, solo implementan `IClicable`.


### Ejemplo C# basado en tus apuntes (Atributos de Clase):

Si tenemos una jerarquía de herencia, los **atributos estáticos** (como el `contadorPersonas` de tus documentos) se comparten en toda la jerarquía de la clase donde se definen.

```csharp
public abstract class Persona {
    protected static int Contador; // Estático: compartido por todos
    public Persona() { Contador++; }
}

public class Alumno : Persona { // Herencia (Línea continua)
    private string _expediente;
}

```

📌 **Ejemplo real:** Casi cualquier aplicación ASP.NET que abras usa inyección de dependencias: en el `Program.cs` registras los servicios (`builder.Services.AddScoped<IEmailService, EmailService>()`) y el framework los entrega por constructor cuando hace falta. No encontrarás un `new EmailService()` repartido por el código: eso es exactamente la inyección por constructor que has visto en 3.4.

> 💡 **Buenas prácticas con relaciones:**
> - **Dibuja primero la multiplicidad.** Si no sabes si un extremo es `1` o `0..*`, aún no sabes cómo será tu colección en C#.
> - **Inyecta siempre por constructor.** El objeto nace completo o no nace; con setter puedes dejártelo a medias.
> - **Composición solo si la parte no sobrevive sin el todo.** Ante la duda entre `--` y `*--`, pregúntate si ese objeto tendría sentido por sí solo.
> - **Pon una interfaz entre clases que cambian.** Si mañana puede cambiar el canal de notificación, depende de `IEnviado`, no de `EmailNotific`.

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Asociación** | Conexión estructural entre dos clases; se anota con la multiplicidad en los extremos |
| **Multiplicidad** | `1`, `0..*`, `1..*`: cuántos objetos participan en la relación |
| **Navegabilidad** | Flecha que indica desde qué clase se llega a la otra |
| **Dependencia débil** | Uso puntual de un objeto (flecha discontinua `..>`) |
| **Dependencia fuerte** | La clase guarda una referencia a otra (flecha continua `-->`) |
| **Inyección de dependencias** | Recibir las dependencias por constructor (obligatoria) o por setter (opcional) |
| **Agregación** | Rombo hueco: la parte puede existir sin el todo |
| **Composición** | Rombo lleno: si desaparece el todo, desaparece la parte |
| **Herencia** | «Es-un»: línea continua con triángulo hueco hacia la clase padre |
| **Interfaz** | «Realiza-un»: línea discontinua con triángulo hueco hacia el contrato |

> 💡 **¿Qué viene después?** En el **Punto 04** atacaremos el dilema que más discusiones provoca en un equipo: cuándo heredar y cuándo componer, y por qué casi siempre se gana la composición.
