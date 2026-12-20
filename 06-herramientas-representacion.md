- [6. Herramientas de representación: del dibujo al código](#6-herramientas-de-representación-del-dibujo-al-código)
  - [6.1. Mermaid: el estándar de «diagram as code»](#61-mermaid-el-estándar-de-diagram-as-code)
  - [6.2. Sintaxis detallada de mermaid (Class Diagram)](#62-sintaxis-detallada-de-mermaid-class-diagram)
    - [A. declaración de clases y miembros](#a-declaración-de-clases-y-miembros)
    - [B. tipos de relaciones (Flechas)](#b-tipos-de-relaciones-flechas)
      - [B.1. navegabilidad: unidireccional vs bidireccional](#b1-navegabilidad-unidireccional-vs-bidireccional)
      - [B.2. multiplicidad](#b2-multiplicidad)
      - [B.3. ejemplos combinados (Relación + Multiplicidad)](#b3-ejemplos-combinados-relación--multiplicidad)
    - [C. multiplicidad y etiquetas](#c-multiplicidad-y-etiquetas)
  - [6.3. Anotaciones y estereotipos (Metadata)](#63-anotaciones-y-estereotipos-metadata)
  - [6.4. Tipos genéricos (Templates)](#64-tipos-genéricos-templates)
  - [6.5. Potencia máxima: ejemplo de aplicación total](#65-potencia-máxima-ejemplo-de-aplicación-total)
  - [6.6. Herramientas y extensiones profesionales](#66-herramientas-y-extensiones-profesionales)
    - [Para Visual Studio Code:](#para-visual-studio-code)
    - [Herramientas visuales (No Code):](#herramientas-visuales-no-code)
  - [6.7. Ejemplo corregido: sistema de telemetría SmartCity](#67-ejemplo-corregido-sistema-de-telemetría-smartcity)
    - [El enunciado](#el-enunciado)
    - [Diagrama de clases (Mermaid)](#diagrama-de-clases-mermaid)
    - [Cambios clave realizados:](#cambios-clave-realizados)
    - [Código C# correspondiente](#código-c-correspondiente)


# 6. Herramientas de representación: del dibujo al código

> 💡 **Punto de partida:** Si el diagrama es el plano de una casa, ¿con qué lápiz se dibuja? Y más importante: ¿qué pasa si dos programadores dibujan el mismo plano de formas distintas? Sin un estándar, el plano no sirve. Este punto es el manual de dibujo técnico del tema.

> 💡 **¿Por qué me importa?**
> Mermaid no es un capricho: al ser texto, se versiona con Git, se revisa en una pull request y no se rompe al pasarlo por correo. Saber su sintaxis es la diferencia entre entregar un diagrama y entregar un dibujo que nadie puede modificar.
> 
> 🔗 **Conexión con otros puntos:** Lo que dibujes aquí es lo que usarás en el **Punto 07** para contrastarlo con el código de Rider, y lo que necesitas en el **Punto 09** para el caso completo. Los tipos de flecha son los mismos que viste en el **Punto 03**.

En los puntos anteriores aprendiste a analizar y a decidir qué relación toca. Ahora pasamos a la herramienta: la sintaxis de Mermaid para representar clases y las herramientas profesionales que acompañan a un diagrama bien hecho.

**Objetivos de aprendizaje:**

- Entender el principio «diagram as code» y por qué se versionan los diagramas
- Dominar la sintaxis de clases, miembros y visibilidad en Mermaid
- Escribir las seis relaciones con su notación correcta
- Aplicar multiplicidad, etiquetas y estereotipos
- Usar genéricos y anotaciones en diagramas reales
- Completar un caso completo de principio a fin (CCEE b)

## 6.1. Mermaid: el estándar de «diagram as code»

[Mermaid](https://mermaid.js.org/syntax/classDiagram.html) no es solo una herramienta de dibujo, es un motor de renderizado que sigue el principio de **Diagram as Code**.

* **Por qué es estándar:** Al ser texto plano, se puede versionar en Git. Si dos desarrolladores cambian el diagrama, Git puede hacer un "merge". Con una imagen o un binario (como Photoshop), esto es imposible.
* **Flujo de trabajo:** El analista escribe el esquema en Markdown, el sistema lo renderiza y el desarrollador lo implementa en Rider.


## 6.2. Sintaxis detallada de mermaid (Class Diagram)

Para usar Mermaid con éxito, hay que conocer sus reglas de declaración y anotación.

### A. declaración de clases y miembros

Existen dos formas de definir una clase:

1. **Explícita:** Usando la palabra clave `class`.
2. **Implícita:** Mermaid crea la clase automáticamente al detectar una relación.

**Definición de Miembros (Atributos y Métodos):**
Para definir el contenido, usamos llaves `{}` o el símbolo `:` seguido del nombre.

* **Visibilidad:**
* `+` Público
* `-` Privado
* `#` Protegido
* `~` Package/Internal


* **Miembros Estáticos y Abstractos:**
* `$`: Se añade al final para **Métodos o Atributos Estáticos** (aparecerán subrayados).
* `*`: Se añade al final para **Métodos Abstractos** (aparecerán en cursiva).


```mermaid
classDiagram
    class CuentaBancaria {
        -double saldo
        +string titular
        #int pin
        ~string oficina
        +Depositar(cantidad) void
        +CalcularInteres()* void
        +GetContadorSaldos()$ int
    }

```

### B. tipos de relaciones (Flechas)

Mermaid utiliza una sintaxis de "guiones" para definir la fuerza, el tipo y la navegabilidad de la conexión:

- **`Herencia`**: `` `<|--` `` → Una clase hereda de otra (B ES-UN A).
- **`Composición`**: `` `*--` `` → "Todo-Parte" fuerte. El parte no existe sin el todo.
- **`Agregación`**: `` `o--` `` → "Todo-Parte" débil. El parte puede existir sin el todo.
- **`Asociación`**: `` `-->` `` o `` `<-->` `` → Conexión simple. Puede ser unidireccional o bidireccional.
- **`Dependencia`**: `` `..>` `` → Uso puntual (normalmente en un método).
- **`Realización`**: `` `<|..` `` → Implementación de interfaz.

> 💡 **Navegabilidad:** Una flecha `--> ` significa que la clase origen conoce a la destino. Si usas `<-->` ambas clases se conocen mutuamente. En diseño profesional, prefiere relaciones unidireccionales para reducir acoplamiento.

#### B.1. navegabilidad: unidireccional vs bidireccional

```mermaid
classDiagram
    class Cliente {
        +string Nombre
    }
    class Pedido {
        +DateTime Fecha
    }
    Cliente "1" --> "*" Pedido : realiza (unidireccional)
    note for Cliente "Cliente conoce a sus Pedidos\nPedido NO conoce a su Cliente"
```

```mermaid
classDiagram
    class Cliente {
        +string Nombre
    }
    class Pedido {
        +DateTime Fecha
    }
    Cliente "1" <--> "*" Pedido : registra
    note for Cliente "Relación bidireccional\n(mayor acoplamiento)"
```

#### B.2. multiplicidad

La multiplicidad indica cuántas instancias (cardinalidad mínima y máxima) participan en la relación:

- **`1`**: Exactamente uno. Ejemplo: `` Coche "1" *-- "4" Rueda ``
- **`0..1`**: Cero o uno (opcional). Ejemplo: `` Persona "0..1" -- "1" Permiso : tiene ``
- **`*`**: Cero o más (muchos). Ejemplo: `` Cliente "*" --> "*" Pedido : realiza ``
- **`1..*`**: Uno o más (al menos uno). Ejemplo: `` Equipo "1" o-- "1..*" Jugador : tiene ``
- **`0..*`**: Cero o más (igual que `*`, más explícito). Ejemplo: `` Cliente "0..*" --> "*" Direccion : tiene ``

> 📝 **Cardinalidad mínima y máxima:** El formato `m..n` permite definir ambos extremos:
> - Mínima: cuántas relaciones debe haber como mínimo (0 = opcional, 1 = obligatorio)
> - Máxima: cuántas relaciones puede haber como máximo (* = ilimitado)

#### B.3. ejemplos combinados (Relación + Multiplicidad)

```mermaid
classDiagram
    class Universidad {
        +string Nombre
    }
    class Departamento {
        +string Nombre
    }
    Universidad "1" *-- "*" Departamento : tiene
    note for Universidad "Una Universidad tiene uno o más Departamentos\nSi se borra la Universidad, se borran sus Departamentos"
```

```mermaid
classDiagram
    class Empleado {
        +string Nombre
    }
    class Proyecto {
        +string Nombre
    }
    Empleado "*" --> "1..*" Proyecto : trabaja_en
    note for Empleado "Un Empleado puede trabajar en muchos Proyectos\nCada Proyecto tiene al menos un Empleado"
```

```mermaid
classDiagram
    class Persona {
        +string Nombre
    }
    class Coche {
        +string Modelo
    }
    Persona "0..1" --> "0..*" Coche : conduce
    note for Persona "Una Persona puede tener 0 o más Coches\nUn Coche tiene exactamente 1 propietario"
```

```mermaid
classDiagram
    class Cliente {
        +string Nombre
    }
    class Pedido {
        +DateTime Fecha
    }
    class LineaPedido {
        +int Cantidad
    }
    Cliente "1" --> "*" Pedido : realiza
    Pedido "1" *-- "*" LineaPedido : contiene
    LineaPedido "*" --> "1" Producto : referencia
    note for Pedido "Composiciones anidadas:\nUn Pedido contiene Lineas\nLas Lineas referencian Productos"
```

### C. multiplicidad y etiquetas

Se colocan entre comillas dobles al principio y al final de la relación:

```
ClaseA "1" *-- "many" ClaseB : etiqueta
```

**Ejemplo completo con etiquetas:**

```mermaid
classDiagram
    class Biblioteca {
        +string Nombre
    }
    class Socio {
        +string Nombre
    }
    class Prestamo {
        +DateTime FechaPrestamo
    }
    Biblioteca "1" o-- "*" Socio : tiene
    Socio "1" --> "*" Prestamo : solicita
    Prestamo "*" --> "1" Libro : sobre
    note for Prestamo "Multiplicidades con etiquetas:\n- Una Biblioteca tiene Socios\n- Un Socio solicita Préstamos\n- Un Préstamo es sobre un Libro"
```

> 📝 **Regla nemotécnica:** "El número va donde miras". Si pones `"1"` en el origen y `"*"` en el destino, significa "1 origen puede tener muchos destinos".

> 💡 **Consejo del Examinador:** En el examen, dibuja primero las multiplicidades más restrictivas (los `1`) y luego las opcionales (`0..1`). Si una relación es "posee" o "contiene", piensa en composición (`*--`). Si es "agrupa" o "reúne", piensa en agregación (`o--`). Si es "usa" o "necesita temporalmente", piensa en dependencia (`..>`).


## 6.3. Anotaciones y estereotipos (Metadata)

Para indicar que algo no es una clase normal (sino una interfaz o un enum), usamos los **Labels**:

* `<<interface>>`: Para contratos de métodos.
* `<<abstract>>`: Para clases que no se pueden instanciar.
* `<<enumeration>>`: Para listas de constantes.

```mermaid
classDiagram
    class IVolador {
        <<interface>>
        +Volar()
    }
    class TipoCombustible {
        <<enumeration>>
        GASOLINA
        DIESEL
        ELECTRICO
    }

```


## 6.4. Tipos genéricos (Templates)

En C#, usamos mucho las listas genéricas `List<T>`. Mermaid las representa usando tildes `~`:
`List~Alumno~ alumnos` se renderizará como `List<Alumno>`.


## 6.5. Potencia máxima: ejemplo de aplicación total

Este diagrama incluye **Direccionalidad**, **Genéricos**, **Navegabilidad** y **Clases Relación**.

```mermaid
classDiagram
    direction TR
    
    class IEntidad { <<interface>> +int Id }

    class Persona {
        <<abstract>>
        -int _id
        +string nombre
        +Identificar()* void
    }

    class Alumno {
        -List~Nota~ calificaciones
        +Matricularse(Curso c)
    }

    class Curso {
        +string nombre
        +static int totalInscritos$
    }

    class Inscripcion {
        +DateTime fecha
        +double promedio
    }

    %% Relaciones complejas
    IEntidad <|.. Persona : Implementa
    Persona <|-- Alumno : Herencia
    Alumno "1" -- "*" Inscripcion : Tiene
    Curso "1" -- "*" Inscripcion : Registra
    
    note for Inscripcion "Clase Intermedia para romper \nla relación Muchos a Muchos"

```


## 6.6. Herramientas y extensiones profesionales

### Para Visual Studio Code:

1. **Mermaid Chart:** La extensión oficial. Permite editar visualmente y sincronizar con su plataforma. Puedes exportar a PNG, SVG, PDF.
2. **Markdown Preview Mermaid Support:** Imprescindible para ver los diagramas dentro de tus apuntes `.md`.
3. **Draw.io Integration:** Permite usar el motor de Draw.io (manual) dentro de VS Code.
4. **PlantUML:** Extensión para el lenguaje competidor (usa archivos `.puml`).

### Herramientas visuales (No Code):

* **Draw.io (diagrams.net):** Herramienta gratuita perfecta para bocetos rápidos. Permite exportar en XML. Puedes integrarla en VS Code, GitHub y otras plataformas. https://app.diagrams.net/
* **StarUML.io:** Herramienta **CASE** (Computer Aided Software Engineering). No solo dibuja, genera código C# real a partir de tus diagramas. Es la herramienta que se usa cuando el diseño debe ser 100% riguroso. https://staruml.io/


> 📝 **Nota del profesor:** Este caso nace de un diseño con un fallo real: se usaba una interfaz `ISensor` para conectar el `CentroControl`, pero luego se decía que el centro gestiona `NodosRed`, y el `SensorContaminacion` no heredaba de `NodoRed`, así que no podría hablar con el centro. Unificamos el modelo en torno a `NodoRed` y este es el resultado:

## 6.7. Ejemplo corregido: sistema de telemetría SmartCity

### El enunciado

Diseña un sistema de telemetría para una ciudad inteligente donde diferentes dispositivos urbanos reportan datos a una central.

1. **Interfaz `ISensor`**: Define el contrato `LeerDatos()`, que devuelve un string con la información capturada.
2. **Clase abstracta `NodoRed`**: Posee un atributo `ip` y un método `EnviarDatos()`. Esta clase es la base de todo dispositivo conectado.
3. **Clase `SensorContaminacion`**: Hereda de `NodoRed` e implementa `ISensor`. Mide niveles de partículas.
4. **Clase `SemaforoInteligente`**: Hereda de `NodoRed`. Tiene un estado (`ROJO`, `AMBAR`, `VERDE`) y, además, **contiene un sensor de tráfico** (composición) para decidir cuándo cambiar de fase.
5. **Clase `CentroControl`**: Recibe y gestiona una lista de objetos `NodoRed`. Utiliza el polimorfismo para invocar `EnviarDatos()` de cada nodo sin importar si es un semáforo o un sensor ambiental.

### Diagrama de clases (Mermaid)

```mermaid
classDiagram
    class ISensor {
        <<interface>>
        +LeerDatos() string
    }

    class EstadoSemaforo {
        <<enumeration>>
        ROJO
        AMBAR
        VERDE
    }

    class NodoRed {
        <<abstract>>
        #string ip
        +EnviarDatos() void*
    }

    class SensorContaminacion {
        -double nivelParticulas
        +LeerDatos() string
        +EnviarDatos() void
    }

    class SemaforoInteligente {
        -EstadoSemaforo estadoActual
        -ISensor sensorTrafico
        +CambiarFase()
        +EnviarDatos() void
    }

    class CentroControl {
        -List~NodoRed~ dispositivos
        +RegistrarNodo(NodoRed n)
        +ProcesarTelemetria()
    }

    NodoRed <|-- SensorContaminacion : Herencia
    NodoRed <|-- SemaforoInteligente : Herencia
    ISensor <|.. SensorContaminacion : Implementa
    SemaforoInteligente *-- ISensor : Composición (Tiene un sensor)
    SemaforoInteligente ..> EstadoSemaforo : Usa
    CentroControl o-- NodoRed : Agregación (Gestiona nodos)

```


### Cambios clave realizados:

* **Jerarquía Lógica**: Ahora tanto el `SemaforoInteligente` como el `SensorContaminacion` son `NodoRed`. Esto permite que el `CentroControl` los trate de forma uniforme.
* **Interfaz `ISensor**`: Se ha movido a donde corresponde. El `SensorContaminacion` **es** un sensor, mientras que el `SemaforoInteligente` **tiene** un sensor internamente para su lógica de tráfico.
* **Inyección de Dependencias**: El `CentroControl` ahora depende de la abstracción `NodoRed`, permitiendo añadir nuevos tipos de dispositivos (cámaras, sensores de parking) sin modificar el código del centro.

### Código C# correspondiente

Y así se ve ese mismo diseño ya escrito en C#:

```csharp
using System;
using System.Collections.Generic;

// --- TOP-LEVEL STATEMENTS ---

var centro = new CentroControl();

var sensorAmbiental = new SensorContaminacion("192.168.1.50", 42.5);
var sensorTrafico = new SensorTraficoSimple();
var semaforoA1 = new SemaforoInteligente("192.168.1.100", sensorTrafico);

centro.RegistrarNodo(sensorAmbiental);
centro.RegistrarNodo(semaforoA1);

semaforoA1.CambiarFase(EstadoSemaforo.VERDE);
centro.ProcesarTelemetria();

// --- DEFINICIÓN DE CLASES ---

public interface ISensor
{
    string LeerDatos();
}

public enum EstadoSemaforo { ROJO, AMBAR, VERDE }

public abstract class NodoRed(string ip)
{
    public string Ip { get; } = ip;
    public abstract void EnviarDatos();
}

public class SensorContaminacion(string ip, double nivelParticulas) : NodoRed(ip), ISensor
{
    public string LeerDatos() => $"Nivel de partículas: {nivelParticulas} µg/m3";

    public override void EnviarDatos() 
        => Console.WriteLine($"[IP: {Ip}] Enviando telemetría ambiental: {LeerDatos()}");
}

public class SemaforoInteligente(string ip, ISensor sensorTrafico) : NodoRed(ip)
{
    public EstadoSemaforo EstadoActual { get; private set; } = EstadoSemaforo.ROJO;

    public void CambiarFase(EstadoSemaforo nuevoEstado)
    {
        EstadoActual = nuevoEstado;
        Console.WriteLine($"Semáforo en {Ip} cambió a {EstadoActual}");
    }

    public override void EnviarDatos() 
        => Console.WriteLine($"[IP: {Ip}] Estado: {EstadoActual}. Tráfico: {sensorTrafico.LeerDatos()}");
}

public class CentroControl
{
    private readonly List<NodoRed> _nodos = [];

    public void RegistrarNodo(NodoRed nodo) => _nodos.Add(nodo);

    public void ProcesarTelemetria()
    {
        Console.WriteLine("\n--- Reporte de SmartCity ---");
        
        // Bucle for clásico con índice
        for (int i = 0; i < _nodos.Count; i++)
        {
            _nodos[i].EnviarDatos();
        }
    }
}

public class SensorTraficoSimple : ISensor
{
    public string LeerDatos() => "Fluido (15 vehículos/min)";
}
```

📌 **Ejemplo real:** Cuando dos desarrolladores modifican el mismo repositorio, el diagrama en Mermaid sobrevive al `git merge`; una captura de pantalla de Visio, no. Por eso los proyectos open source documentan su arquitectura en bloques `.md`: se versiona, se revisa en la PR y se actualiza con el código.

> 💡 **Buenas prácticas de representación:**
> - **Empieza por las clases y después por las flechas.** Primero el «qué», después el «cómo se conecta».
> - **Usa etiquetas en las relaciones** (`: registra`, `: tiene`): un diagrama sin palabras obliga a adivinar.
> - **Una nota por diagrama** para lo que la sintaxis no dice: por qué una relación es composición y no agregación.
> - **Versiona el diagrama** en el mismo repositorio que el código: si divergen, ya sabes cuál miente.

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Diagram as code** | El diagrama es texto plano: se versiona, se hace `merge` y se revisa en la PR |
| **Miembros** | `+` público · `-` privado · `#` protegido · `~` interno |
| **Estáticos y abstractos** | `$` al final (estático, subrayado) · `*` al final (abstracto, cursiva) |
| **Seis relaciones** | `<\|--` herencia · `*--` composición · `o--` agregación · `-->` asociación · `..>` dependencia · `<\|..` realización |
| **Navegabilidad** | `-->` una dirección · `<-->` ambas (más acoplamiento) |
| **Multiplicidad** | `"1"`, `"0..1"`, `"*"` o `"1..*"` en los extremos, entre comillas |
| **Estereotipos** | `<<interface>>`, `<<abstract>>`, `<<enumeration>>` |
| **Genéricos** | `List~Alumno~` se renderiza como `List<Alumno>` |
| **Herramientas** | VS Code (Mermaid Chart, Draw.io) · StarUML para ingeniería directa |

> 💡 **¿Qué viene después?** En el **Punto 07: JetBrains Rider** verás cómo comprobar que este dibujo coincide con el código real mediante la ingeniería inversa.
