- [2. Anatomía de una clase y elementos especiales](#2-anatomía-de-una-clase-y-elementos-especiales)
  - [2.1. Representación de clases: nombre, atributos y métodos](#21-representación-de-clases-nombre-atributos-y-métodos)
    - [Sintaxis de los atributos y métodos](#sintaxis-de-los-atributos-y-métodos)
  - [2.2. Visibilidad y modificadores de acceso](#22-visibilidad-y-modificadores-de-acceso)
    - [El "contraejemplo" del mal encapsulamiento](#el-contraejemplo-del-mal-encapsulamiento)
  - [2.3. Elementos avanzados: estáticos, abstractos e interfaces](#23-elementos-avanzados-estáticos-abstractos-e-interfaces)
    - [A. atributos y métodos estáticos (static)](#a-atributos-y-métodos-estáticos-static)
    - [B. clases abstractas e interfaces](#b-clases-abstractas-e-interfaces)
  - [Práctica en Rider: ingeniería inversa](#práctica-en-rider-ingeniería-inversa)


# 2. Anatomía de una clase y elementos especiales

> 💡 **Punto de partida:** Si el diagrama de clases es el plano de una casa, ¿cuántos tipos de ladrillo necesitas? En el Punto 01 dibujaste tus primeras clases; ahora vamos a abrir ese rectángulo por dentro: tres compartimentos, cuatro símbolos de visibilidad y unos elementos que parecen trucos de magia hasta que los entiendes.

> 💡 **¿Por qué me importa?**
> Un diagrama mal anotado se lee mal: si pones `+` donde debía ir `-`, quien lo implemente expondrá datos que deberían estar protegidos. La sintaxis de UML no es decoración: es la especificación exacta que llegará al código.
> 
> 🔗 **Conexión con otros puntos:** En el **Punto 01** viste qué es una clase y por qué se modela antes de programar. Aquí la abremos por dentro: sus tres compartimentos, la visibilidad de sus miembros y los elementos estáticos, abstractos e interfaces. En el **Punto 07** usarás Rider para comprobar que el código y el diagrama dicen lo mismo.

En el Punto 01 aprendiste a identificar clases, atributos y métodos a partir de un enunciado. Ahora vamos a dibujarlas bien: la anatomía exacta de una clase en UML, la sintaxis que espera quien la va a programar y los elementos que se salen de lo básico.

**Objetivos de aprendizaje:**

- Representar una clase en UML con sus tres compartimentos
- Aplicar la sintaxis correcta de atributos y métodos para quien programe en C#
- Distinguir los cuatro niveles de visibilidad y sus símbolos en UML
- Identificar atributos y métodos estáticos y saber cuándo usarlos
- Diferenciar una clase abstracta de una interfaz
- Interpretar el significado de un diagrama de clases completo (CCEE c)

Si el diagrama de clases es el plano estructural, la **clase** es el ladrillo fundamental. En este nivel de diseño, dejamos atrás las generalidades y empezamos a definir tipos de datos, niveles de seguridad y comportamientos específicos.

## 2.1. Representación de clases: nombre, atributos y métodos

En UML, una clase se representa como un rectángulo dividido en tres compartimentos claramente diferenciados. El orden es inalterable:

1. **Superior:** Nombre de la clase (en PascalCase, siguiendo las convenciones de C#).
2. **Medio:** Atributos (el "estado" o datos del objeto).
3. **Inferior:** Operaciones o Métodos (el "comportamiento").

### Sintaxis de los atributos y métodos

Para que un programador de C# pueda implementar tu diagrama, la sintaxis debe ser precisa:

* **Atributos:** `visibilidad nombreAtributo : tipoDato [= valorInicial]`
* **Métodos:** `visibilidad nombreMetodo(parámetro : tipo) : tipoRetorno`

**Código C# (Anatomía de una Clase):**

```csharp
public class Producto
{
    // Atributos privados (encapsulados)
    private int _id;
    private string _descripcion;
    private double _precio = 0.0;
    
    // Métodos públicos
    public double CalcularIVA()
    {
        return _precio * 1.21;  // IVA del 21%
    }
    
    public void AplicarDescuento(int porcentaje)
    {
        _precio -= _precio * porcentaje / 100.0;
    }
}
```

**Representación en Mermaid:**

```mermaid
classDiagram
    class Producto {
        -int id
        -string descripcion
        -double precio
        +CalcularIVA() double
        +AplicarDescuento(int porcentaje)
    }
    note for Producto "1. Nombre (arriba, negrita)<br/>2. Atributos (medio)<br/>3. Métodos (abajo)"
```


## 2.2. Visibilidad y modificadores de acceso

La visibilidad es la aplicación práctica del **encapsulamiento**. En C#, esto determina si una variable o método es accesible desde otras clases del proyecto o si permanece oculto.

| Símbolo UML | Modificador C# | Alcance (Visibilidad)                                                     |
| ----------- | -------------- | ------------------------------------------------------------------------- |
| **`+`**     | `public`       | Universal. Cualquier clase puede acceder.                                 |
| **`-`**     | `private`      | Solo accesible dentro de la **misma clase**.                              |
| **`#`**     | `protected`    | Accesible por la clase y sus **clases hijas** (herencia).                 |
| **`~`**     | `internal`     | Accesible por cualquier clase dentro del **mismo ensamblado** (proyecto). |

### El "contraejemplo" del mal encapsulamiento

**Error:** Declarar todos los atributos como públicos (`+`).

* **Consecuencia:** Cualquier parte del código podría poner un `precio = -500` a un producto, rompiendo la lógica de negocio.
* **Solución:** Atributos privados (`-`) y métodos públicos (`+`) para manipularlos de forma controlada.


## 2.3. Elementos avanzados: estáticos, abstractos e interfaces

Para sistemas complejos, C# nos ofrece herramientas que cambian la forma en que los objetos se comportan.

### A. atributos y métodos estáticos (static)

Representan datos o acciones que pertenecen a la **clase en sí**, no a ningún objeto concreto: si borras todos los objetos creados, el miembro estático sigue ahí.

* **En UML:** se **subraya** el elemento. En los diagramas de mermaid se marca con `$` al final del nombre.
* **En C#:** se declara con la palabra clave `static`.
* **Usos habituales:** contar cuántas instancias existen (un contador), constantes compartidas (`Math.PI`) y métodos de utilidad (`Math.Sqrt`).
* **Cuidado:** un campo estático es **memoria compartida por todos los objetos**. Si varios lo modifican a la vez, obtienes efectos secundarios difíciles de rastrear.

> ⚠️ **Advertencia:** Los miembros estáticos no pertenecen a ningún objeto concreto. Si un ejercicio pregunta «¿cuántas facturas se han creado?», la respuesta es un contador `static` en la clase `Factura`, no una propiedad de cada factura.

### B. clases abstractas e interfaces

* **Clase Abstracta:** Una clase "a medio hacer" que no puede instanciar objetos. Se escribe en *cursiva*.
* **Interfaz:** Un contrato puro. Solo define "qué" debe hacer un objeto, no "cómo". Se etiqueta con `«interface»`.

**Código C# (Elementos Especiales):**

```csharp
// INTERFAZ: Contrato puro (solo firmas)
public interface IControlable
{
    void Encender();
    void Apagar();
}

// CLASE ABSTRATA: No se puede instanciar directamente
public abstract class Animal
{
    public abstract void Sonido();  // Debe implementarse en subclasses
    
    public void Comer() { /* comportamiento común */ }
    public void Dormir() { /* comportamiento común */ }
}

// Implementación de interfaz
public class Coche : IControlable
{
    private string _modelo;
    
    public void Encender() { /* ... */ }
    public void Apagar() { /* ... */ }
}

// Herencia de clase abstracta
public class Perro : Animal
{
    public override void Sonido() => Console.WriteLine("Guau!");
}

// Miembro estático (pertenece a la clase, no a la instancia)
public class Calculadora
{
    public static double PI { get; } = 3.14159;
    
    public static int Sumar(int a, int b) => a + b;
}

// Uso:
Calculadora.PI;        // Acceso sin instancia
Calculadora.Sumar(2, 3); // 5

// var animal = new Animal();  // ERROR: no se puede instanciar
var perro = new Perro();   // OK
perro.Sonar();            // Guau!
```

**Comparativa en Mermaid:**

```mermaid
classDiagram
    class IControlable {
        <<interface>>
        +Encender()
        +Apagar()
    }
    class Animal {
        <<abstract>>
        +Comer()
        +Dormir()
        +Sonido()*
    }
    class Calculadora {
        +double PI$
        +Sumar(int a, int b)$
    }

```


**💡 El Truco del Analista:** Cómo detectar visibilidad en el enunciado

Para tus ejercicios, fíjate en estas frases clave:

* *"Los datos de la cuenta son estrictamente confidenciales"*  Atributos **Privados (-)**.
* *"Cualquier clase del sistema puede consultar el catálogo"*  Método **Público (+)**.
* *"Solo las subclases de Vehículo pueden acceder al número de chasis"*  Atributo **Protegido (#)**.
* *"Queremos saber en todo momento cuántas instancias se han creado de la clase Factura"*  Atributo **Estático subrayado**.


## Práctica en Rider: ingeniería inversa
¿Tienes código C# y quieres ver su diagrama UML automáticamente? ¡Rider lo hace por ti!

1. En **JetBrains Rider**, abre tu proyecto de C#.
2. Haz clic derecho sobre una clase o una carpeta.
3. Selecciona **Diagrams > Show Diagram**.
4. Rider generará un diagrama donde verás los candados (privado), llaves (protegido) y puntos (público) que coinciden con estos símbolos UML.

>💡 **El truco del analista:** Cómo detectar la visibilidad en el enunciado. Para tus ejercicios, fíjate en estas frases clave:
>
> - *"Los datos de la cuenta son estrictamente confidenciales"* → atributos **privados (`-`)**
> - *"Cualquier clase del sistema puede consultar el catálogo"* → método **público (`+`)**
> - *"Solo las subclases de `Vehículo` pueden acceder al número de chasis"* → atributo **protegido (`#`)**
> - *"Queremos saber cuántas instancias se han creado de la clase `Factura`"* → atributo **estático** (subrayado en UML)

📌 **Ejemplo real:** Cuando en un videojuego llevas la cuenta de cuántos enemigos has derrotado en una partida, esa cifra no pertenece a cada enemigo, sino a la partida: es un campo `static`. Lo mismo ocurre con un contador de facturas o con el número de usuarios conectados a un servicio.

> 💡 **Buenas prácticas con clases y visibilidad:**
> - **Atributos siempre privados.** Expón lo mínimo: métodos públicos que validen el dato antes de tocarlo.
> - **Un campo estático solo si es de todos.** Si dudas, no lo pongas estático: comparte memoria y complica el mantenimiento.
> - **Interfaz para el «qué», clase abstracta para el «cómo».** Si solo importa qué debe hacer, interfaz; si hay implementación compartida, clase abstracta.
> - **Las interfaces llevan `I` inicial** (`IControlable`): es la convención de C# y se reconocen de un vistazo.

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Rectángulo de clase** | Tres compartimentos en orden fijo: nombre, atributos y métodos |
| **PascalCase** | Convención para el nombre de la clase en C# |
| **Sintaxis de atributo** | `visibilidad nombre : tipo [= valorInicial]` |
| **Sintaxis de método** | `visibilidad nombre(parámetro : tipo) : tipoRetorno` |
| **Visibilidad** | `+` público · `-` privado · `#` protegido · `~` interno |
| **Estático (`static`)** | Subrayado en UML y `$` en Rider; pertenece a la clase, no a cada objeto |
| **Clase abstracta** | No se instancia y obliga a sus subclases a implementar métodos (`*`) |
| **Interfaz** | Contrato puro de comportamiento (`<<interface>>`), sin implementación |
| **Ingeniería inversa** | Generar el diagrama desde el código: clic derecho → *Diagrams > Show Diagram* |

> 💡 **¿Qué viene después?** En el **Punto 03: Relaciones, Estructura e Inyección de Dependencias** veremos cómo se conectan las clases que ya sabes dibujar: asociación, multiplicidad, dependencias, herencia y composición.
