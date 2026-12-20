- [5. Técnicas de análisis y trucos (El Método del Analista)](#5-técnicas-de-análisis-y-trucos-el-método-del-analista)
  - [5.1. Análisis lingüístico profundo (La Gramática del Software)](#51-análisis-lingüístico-profundo-la-gramática-del-software)
  - [5.2. El diagnóstico de la herencia: ¿identidad o conveniencia?](#52-el-diagnóstico-de-la-herencia-identidad-o-conveniencia)
    - [A. la prueba de oro: el ejemplo del comercial](#a-la-prueba-de-oro-el-ejemplo-del-comercial)
    - [B. el contraejemplo (Herencia por "vagancia" de código): coche y motor](#b-el-contraejemplo-herencia-por-vagancia-de-código-coche-y-motor)
  - [5.3. Composición vs. agregación: el "vínculo vital"](#53-composición-vs-agregación-el-vínculo-vital)
  - [5.4. Rompiendo relaciones N:M (La Clase Relación)](#54-rompiendo-relaciones-nm-la-clase-relación)
    - [Caso A: inscripción en cursos (Atributos de la relación)](#caso-a-inscripción-en-cursos-atributos-de-la-relación)
    - [Caso B: venta, producto y el "precio congelado"](#caso-b-venta-producto-y-el-precio-congelado)
  - [5.5. Miembros estáticos y visibilidad](#55-miembros-estáticos-y-visibilidad)
  - [5.6. Caso final: el sistema de telemetría (Ejemplo de Examen)](#56-caso-final-el-sistema-de-telemetría-ejemplo-de-examen)


# 5. Técnicas de análisis y trucos (El Método del Analista)

> 💡 **Punto de partida:** Tienes el enunciado delante y no sabes por dónde empezar. ¿Se puede traducir un texto en lenguaje natural a un diagrama siguiendo alguna pista? Sí: **la gramática**. Sustantivo aquí, verbo allá, adjetivo acá... y el diagrama se va montando solo.

> 💡 **¿Por qué me importa?**
> En el examen y en la vida real el problema no es dibujar el rectángulo: es **saber qué dibujar**. Este punto es el taller del analista: trucos de diagnóstico, cómo romper las relaciones N:M y un caso de examen completo resuelto paso a paso.
> 
> 🔗 **Conexión con otros puntos:** Aquí aplicas todo lo visto en los **Puntos 01 a 04**: clases, relaciones, herencia y composición. El **Punto 06** te mostrará con qué herramientas se pasa esto a un documento, y el **Punto 09** es el caso de estudio completo.

El éxito de un modelo no depende de la herramienta de dibujo, sino de la capacidad del analista para "traducir" el lenguaje humano a una arquitectura técnica sólida.

**Objetivos de aprendizaje:**

- Traducir las categorías gramaticales del enunciado a clases, atributos, métodos y relaciones
- Aplicar la «prueba de oro» para decidir si toca herencia o composición
- Distinguir composición de agregación por el ciclo de vida de las partes
- Romper las relaciones de muchos a muchos con una clase intermedia
- Usar miembros estáticos y visibilidad cuando el enunciado lo pide
- Resolver un caso de examen completo (el sistema de telemetría) (CCEE d)

## 5.1. Análisis lingüístico profundo (La Gramática del Software)

La gramática del enunciado es el mapa del software. Debemos categorizar cada palabra para saber dónde colocarla en Rider y cómo representarla en UML.

| Categoría Gramatical       | Traducción Técnica        | Implementación en C# / UML                                                      |
| -------------------------- | ------------------------- | ------------------------------------------------------------------------------- |
| **Sustantivo Común**       | **Clase**                 | `public class Libro { ... }`                                                    |
| **Sustantivo Propio**      | **Instancia (Objeto)**    | `var miLibro = new Libro();` (No se dibuja en el diagrama).                     |
| **Adjetivo / Pertenencia** | **Propiedades o Campos**  | `private string _color;` (Campo) / `public int Edad { get; set; }` (Propiedad). |
| **Adjetivo de Estado**     | **Enumeraciones (Enums)** | `public enum Estado { Pendiente, Pagado }`. Etiqueta `«enumeration»`.           |
| **Verbo de acción**        | **Método (Operación)**    | `public void CalcularIva() { ... }`.                                            |
| **Verbo de estado/unión**  | **Relación**              | Indica una línea de unión (Asociación, Agregación o Composición).               |


## 5.2. El diagnóstico de la herencia: ¿identidad o conveniencia?

La herencia es la relación más rígida. Un error aquí genera "código espagueti" imposible de mantener.

### A. la prueba de oro: el ejemplo del comercial

Para saber si la herencia es correcta, aplicamos la lógica: **"Un B es siempre un A"**.

* **Ejemplo Correcto:** `Empleado` (Padre)  `Comercial` (Hijo).
* **Razonamiento:** Un comercial **es un** empleado. Si la empresa decide que ya no existen los empleados, el concepto de "comercial" desaparece. El comercial hereda el sueldo base y añade la propiedad `Comision`.


### B. el contraejemplo (Herencia por "vagancia" de código): coche y motor

* **❌ Mala Decisión:** Heredar `Coche` de `Motor`.
* **Error:** El alumno piensa: "Como el motor tiene el método `Arrancar()`, si el coche hereda de motor, el coche ya sabe arrancar".
* **Por qué falla:** Un coche **no es** un motor. Si heredas, el coche adquiere métodos internos del motor (como `InyectarCombustible()`) que no deberían ser accesibles desde el coche. Además, si quieres cambiar a un motor eléctrico, la herencia te obliga a reescribir toda la clase `Coche`.
* **✅ Solución:** El `Coche` **tiene** un `Motor` (Composición).


## 5.3. Composición vs. agregación: el "vínculo vital"

1. **Composición (`*--` Rombo Lleno):** Relación de "Propiedad Total".
* **Pista:** "Las partes no tienen sentido sin el todo". Si el contenedor muere, el contenido muere.
* **Ejemplo:** `Casa` y `Habitacion`. Si derribas la casa, las habitaciones dejan de existir.


2. **Agregación (`o--` Rombo Vacío):** Relación de "Colección o Pertenencia".
* **Pista:** "Las partes pueden existir fuera del contenedor".
* **Ejemplo:** `Equipo` y `Jugador`. Si el equipo desaparece, el jugador sigue existiendo y puede irse a otro.


## 5.4. Rompiendo relaciones N:M (La Clase Relación)

Las relaciones de muchos a muchos deben "romperse" en dos relaciones de uno a muchos usando una **Clase Intermedia**.

### Caso A: inscripción en cursos (Atributos de la relación)

Un `Alumno` tiene muchos `Cursos` y un `Curso` muchos `Alumnos`. ¿Dónde guardamos la **Nota Final**? No pertenece al alumno solo, ni al curso solo, sino a la **unión** de ambos.

**Código C# (Clase asociación):**

```csharp
public class Alumno
{
    public int Id { get; set; }
    public string Nombre { get; set; }
    // La Inscripción se crea para vincular Alumno con Curso
    public List<Inscripcion> Inscripciones { get; set; } = new();
}

public class Curso
{
    public int Id { get; set; }
    public string Nombre { get; set; }
    public List<Inscripcion> Inscripciones { get; set; } = new();
}

// CLASE ASOCIACIÓN: Representa la relación con atributos propios
public class Inscripcion
{
    public Alumno Alumno { get; set; }
    public Curso Curso { get; set; }
    public double Nota { get; set; }
    public DateTime Fecha { get; set; }
}

// Uso:
var alumno = new Alumno { Nombre = "Ana" };
var curso = new Curso { Nombre = "Programación" };
var inscripcion = new Inscripcion 
{ 
    Alumno = alumno, 
    Curso = curso, 
    Nota = 9.5, 
    Fecha = DateTime.Now 
};
```

**Diagrama en Mermaid:**

```mermaid
classDiagram
    Alumno "1" -- "*" Inscripcion
    Curso "1" -- "*" Inscripcion
    class Inscripcion {
        -double nota
        -DateTime fecha
    }

```

### Caso B: venta, producto y el "precio congelado"

Un `Producto` puede cambiar de precio con el tiempo. Para que las facturas antiguas no cambien su valor legal, la `LineaVenta` debe "congelar" el precio.

**Código C# (Precio congelado):**

```csharp
public class Producto
{
    public string Nombre { get; set; }
    private decimal _precio;  // El precio ACTUAL puede cambiar
    
    public decimal Precio
    {
        get => _precio;
        set { _precio = value; Console.WriteLine($"Nuevo precio: {value}"); }
    }
}

public class LineaVenta
{
    public Producto Producto { get; set; }
    public int Cantidad { get; set; }
    public decimal PrecioVenta { get; set; }  // ¡PRECIO CONGELADO!
    public decimal Subtotal => Cantidad * PrecioVenta;
}

public class Venta
{
    public DateTime Fecha { get; set; } = DateTime.Now;
    public List<LineaVenta> Lineas { get; set; } = new();
    public decimal Total => Lineas.Sum(l => l.Subtotal);
}

// Uso:
var producto = new Producto { Nombre = "Laptop", Precio = 999 };
var linea = new LineaVenta 
{ 
    Producto = producto, 
    Cantidad = 1,
    PrecioVenta = producto.Precio  // Se congela el precio actual
};

producto.Precio = 899;  // Bajamos el precio
// La línea de venta sigue valiendo 999 (precio congelado)
Console.WriteLine(linea.Subtotal);  // 999
```

**Diagrama en Mermaid:**

```mermaid
classDiagram
    Venta "1" *-- "*" LineaVenta
    Producto "1" -- "*" LineaVenta
    class LineaVenta {
        -int cantidad
        -double precioVenta
    }
    note for LineaVenta "Aquí se guarda el precio del momento \npara que no cambie si el producto sube"

```


## 5.5. Miembros estáticos y visibilidad

Basándonos en tus documentos sobre **Atributos de Clase**:

* **Pista de ID Autoincremental:** *"Contar cuántos objetos se han creado"*. El objeto no sabe el total, la **Clase** sí. Usamos `static int contador` (**Subrayado** en UML).
* **Visibilidad:**
* **Privado (-):** Campos donde guardamos el dato (encapsulamiento).
* **Público (+):** Propiedades y métodos de servicio.
* **Protegido (#):** Solo para que las clases hijas vean el dato.


## 5.6. Caso final: el sistema de telemetría (Ejemplo de Examen)

**Enunciado:** *"Un Satélite tiene varios Instrumentos. El Sensor Térmico es un tipo de instrumento que permite Calibrar. El Satélite cuenta cuántas fotos ha hecho en total. Recibe un Protocolo de Transmisión al construirse. El Satélite pertenece a una Misión, pero si el satélite falla, la misión continúa."*


**Representación en Mermaid:**

```mermaid
classDiagram
    class Satelite {
        -int totalFotos$
    }
    class IProtocolo {
        <<interface>>
        +Transmitir()
    }
    class Instrumento {
        <<abstract>>
        +Capturar()
    }
    class SensorTermico {
        +Calibrar()
    }
    class Mision {
        +string nombre
    }
    Satelite "*" *-- "*" Instrumento
    Instrumento <|-- SensorTermico
    Satelite o-- Mision
    Satelite ..> IProtocolo : DI

```


**Código C# (Sistema de Satélites):**

```csharp
// CONTRATO: Protocolo de transmisión (inyectado en constructor)
public interface IProtocolo
{
    void Transmitir(string datos);
}

public class SateliteProtocolo : IProtocolo
{
    public void Transmitir(string datos) => Console.WriteLine($"Transmitiendo: {datos}");
}

// AGREGACIÓN: Satélite tiene una Misión, pero ambos pueden existir independientemente
public class Mision
{
    public string Nombre { get; set; }
}

// CLASE ABSTRACT Instrumento: clase base para todos los instrumentos
public abstract class Instrumento
{
    public abstract void Capturar();
}

// Herencia: SensorTermico ES-UN Instrumento
public class SensorTermico : Instrumento
{
    public override void Capturar() => Console.WriteLine("Capturando temperatura");
    
    public void Calibrar() => Console.WriteLine("Calibrando sensor");
}

// COMPOSICIÓN: Instrumentos no tienen sentido sin Satélite
public class Satelite
{
    // Atributo estático: pertenece a la CLASE, no a la instancia
    private static int _totalFotos;
    
    public Mision Mision { get; set; }  // Agregación (referencia)
    private List<Instrumento> _instrumentos = new();  // Composición (posee)
    
    private readonly IProtocolo _protocolo;  // DI por constructor
    
    public Satelite(IProtocolo protocolo, Mision mision)
    {
        _protocolo = protocolo;
        Mision = mision;
    }
    
    public void AgregarInstrumento(Instrumento inst)
    {
        _instrumentos.Add(inst);
    }
    
    public void HacerFoto()
    {
        _totalFotos++;
        Console.WriteLine($"Foto #{_totalFotos}");
    }
}

// Uso:
var protocolo = new SateliteProtocolo();
var mision = new Mision { Nombre = "Exploración Marte" };
var satelite = new Satelite(protocolo, mision);

var sensor = new SensorTermico();
satelite.AgregarInstrumento(sensor);

satelite.HacerFoto();  // Foto #1
sensor.Calibrar();      // Calibrando sensor
```

📌 **Ejemplo real:** Este patrón de «clase que cuenta cosas» es el de siempre: si en un servidor web quieres saber cuántas peticiones has atendido, ese contador no vive en cada petición, sino en la clase `ContadorPeticiones` como campo `static`. Y el protocolo de transmisión inyectado por constructor es el mismo esquema que usas con `IEmailService` en ASP.NET.

> 💡 **Buenas prácticas del analista:**
> - **Subraya el enunciado antes de dibujar.** Un color para sustantivos (clases), otro para verbos (métodos) y otro para adjetivos (atributos).
> - **Si el enunciado dice «cuántos», piensa en `static`.** Ese es el tic que delata un miembro de clase.
> - **Rompe las N:M siempre.** Una relación de muchos a muchos sin clase intermedia no puede guardar nota, fecha ni precio.
> - **Congela lo que no debe cambiar.** Si el dato es histórico (precio de una factura), guárdalo en el momento, no lo leas después.

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Análisis lingüístico** | Sustantivo → clase · sustantivo propio → objeto · adjetivo → atributo · verbo → método |
| **Prueba de oro de la herencia** | «¿B es **siempre** un A?» Si no, no hay herencia |
| **Composición vs. agregación** | Rombo lleno: la parte muere con el todo · rombo hueco: la parte sigue viva |
| **Clase intermedia** | Rompe la relación N:M y guarda los datos de la unión (nota, fecha) |
| **Precio congelado** | Copia el valor histórico en el momento de usarlo, no lo leas del producto |
| **Miembro estático** | Contadores e IDs de clase: se piden con «cuántos se han creado» |
| **Caso de examen** | Enunciado → gramática → diagrama → código, en ese orden |

> 💡 **¿Qué viene después?** En el **Punto 06: Herramientas de representación** veremos cómo pasar de este análisis a un documento real: Mermaid, plantillas y cómo presentar un diagrama que se pueda leer sin preguntas.
