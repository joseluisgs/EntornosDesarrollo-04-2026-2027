- [4. El gran dilema: herencia vs. composición](#4-el-gran-dilema-herencia-vs-composición)
  - [4.1. Herencia (Generalización): el concepto "es-un"](#41-herencia-generalización-el-concepto-es-un)
  - [4.2. Composición/Asociación: el concepto "tiene-un"](#42-composiciónasociación-el-concepto-tiene-un)
  - [4.3. Caso de estudio: el problema del motor híbrido](#43-caso-de-estudio-el-problema-del-motor-híbrido)
    - [El "callejón sin salida" de la herencia](#el-callejón-sin-salida-de-la-herencia)
    - [La solución maestra: interfaces y composición](#la-solución-maestra-interfaces-y-composición)
  - [4.4. Especialización vs. especificación](#44-especialización-vs-especificación)
    - [El truco de "examen" para detectar este diseño](#el-truco-de-examen-para-detectar-este-diseño)
    - [Tabla comparativa](#tabla-comparativa)


# 4. El gran dilema: herencia vs. composición

> 💡 **Punto de partida:** Un pájaro vuela... pero un pingüino también es un pájaro y no vuela. Si modelas eso con herencia, ¿qué haces con el pingüino? Este es el dilema que más discusiones provoca en un equipo: **¿heredar o componer?**

> 💡 **¿Por qué me importa?**
> Elegir mal aquí sale caro: la herencia mal usada deja un código rígido donde cambiar una cosa obliga a tocar diez. La frase *«favorecer la composición sobre la herencia»* no es un capricho: es lo que separa un diseño que aguanta de uno que hay que reescribir.
> 
> 🔗 **Conexión con otros puntos:** En el **Punto 03** viste las relaciones y su notación; aquí nos centramos en las dos que más se confunden. Lo que aprendas se aplica directamente en el **Punto 08 (principios SOLID)**, donde una herencia mal usada es justo lo que rompe el principio de Liskov.

En el Punto 03 conectaste clases con líneas; ahora elegimos qué línea usar. Este punto enfrenta herencia y composición con un caso de estudio —el motor híbrido— que demuestra por qué la herencia se queda corta y cómo la salvan las interfaces.

**Objetivos de aprendizaje:**

- Distinguir el concepto «es-un» (herencia) del «tiene-un» (composición)
- Reconocer los límites de la herencia en C#: solo se hereda de una clase
- Resolver el problema del motor híbrido con interfaces y composición
- Diferenciar la especialización (herencia) de la especificación (inyección)
- Aplicar la regla «favorecer composición sobre herencia» en un diseño
- Detectar en un enunciado cuándo conviene **no** usar herencia (CCEE d)

En el diseño de software, la forma en que estructuramos la reutilización de código determina si nuestro sistema será un bloque de hormigón (rígido) o un juego de LEGO (flexible).

> 💡 **Analogía del LEGO:** La composición es como construir con piezas de LEGO. Cada pieza cumple una función específica y puedes combinarlas de mil formas diferentes. La herencia es más como una figura de action man: si quieres cambiarla, tienes que reemplazar toda la figura.

## 4.1. Herencia (Generalización): el concepto "es-un"

La herencia crea una jerarquía donde la subclase adquiere la esencia de la superclase.

* **Uso:** Cuando un objeto es una versión especializada de otro.
* **Riesgo:** Si la jerarquía crece, nos encontramos con comportamientos que no todas las hijas necesitan, pero que heredan por obligación.

**Ejemplo de Herencia:**

```mermaid
classDiagram
    class Animal {
        +string nombre
        +Comer()
        +Dormir()
    }
    class Perro {
        +Ladrar()
    }
    class Gato {
        +Maullar()
    }
    
    Perro --|> Animal : hereda
    Gato --|> Animal : hereda
```

**Cuándo usar herencia:**
- Un `Perro` **ES UN** `Animal`
- Un `Coche` **ES UN** `Vehículo`
- Un `Circulo` **ES UNA** `Forma`

> 📝 **Nota del Profesor:** La herencia crea un ACOPLAMIENTO FUERTE. Cuando usas herencia, estás diciendo que tu clase ES una versión especial de otra. Esto es muy rígido. Pregúntate: "¿Esto ES siempre esto otro, o TIENE esto otro?"

## 4.2. Composición/Asociación: el concepto "tiene-un"

La composición construye funcionalidad mediante la suma de piezas. En lugar de "ser" algo, la clase **"tiene"** una referencia a un objeto que sabe hacer ese algo.

* **Uso:** Cuando queremos que una clase use funcionalidades de otras de forma flexible.
* **Principio:** Favorecer la composición permite cambiar piezas en tiempo de ejecución sin alterar la estructura del objeto principal.

**Ejemplo de Composición:**

```mermaid
classDiagram
    class Coche {
        -IMotor motor
        +Arrancar()
    }
    class IMotor {
        <<interface>>
        +Encender()
    }
    class MotorGasolina {
        +Encender()
    }
    class MotorElectrico {
        +Encender()
    }
    
    Coche --> IMotor : tiene
    IMotor <|.. MotorGasolina : implementa
    IMotor <|.. MotorElectrico : implementa
```

**Cuándo usar composición:**
- Un `Coche` **TIENE UN** `Motor`
- Un `Ordenador` **TIENE UN** `Procesador`
- Un `Equipo` **TIENE** `Jugadores`

> 📝 **Regla de oro:** **"Favorecer composición sobre herencia"**. Este es uno de los principios más importantes del diseño orientado a objetos. El libro "Design Patterns" de 1994 ya lo establecía.

## 4.3. Caso de estudio: el problema del motor híbrido

Imagina que tenemos que modelar diferentes tipos de motores con comportamientos específicos:

1. **Motor Eléctrico:** Tiene `Encender()` y `Recargar()`.
2. **Motor de Explosión:** Tiene `Encender()` y `Repostar()`.
3. **Motor Híbrido:** ¡Necesita hacer las tres cosas!

### El "callejón sin salida" de la herencia

Si intentamos resolverlo con herencia pura en C#, chocamos contra un muro:

* Si `MotorHibrido` hereda de `MotorElectrico`, no puede heredar de `MotorExplosion` (C# solo permite heredar de **una** clase).
* Si creamos una clase base `Motor` con todo, el `MotorElectrico` heredaría por error un método `Repostar()` (gasolina) que no puede usar.

### La solución maestra: interfaces y composición

Dividimos las capacidades en **contratos (interfaces)** y componemos el motor híbrido.

```mermaid
classDiagram
    class IMotor {
        <<interface>>
        +Encender()
    }
    class IElectrico {
        <<interface>>
        +Recargar()
    }
    class IExplosion {
        <<interface>>
        +Repostar()
    }
    
    IMotor <|-- IElectrico
    IMotor <|-- IExplosion
    
    class MotorElectrico {
        +Encender()
        +Recargar()
    }
    class MotorExplosion {
        +Encender()
        +Repostar()
    }
    class MotorHibrido {
        +Encender()
        +Recargar()
        +Repostar()
    }
    
    IElectrico <|.. MotorElectrico
    IExplosion <|.. MotorExplosion
    IElectrico <|.. MotorHibrido
    IExplosion <|.. MotorHibrido
    IMotor <|.. MotorHibrido
    
    class Coche {
        -IMotor motor
        +Coche(IMotor m)
        +Viajar()
    }
    Coche *-- IMotor : composición
```

> 💡 **La magia de la composición:** El `Coche` no sabe qué tipo de motor tiene. Solo sabe que tiene algo que implementa `IMotor`. Puedes inyectar cualquier motor y el código del `Coche` no cambia.

## 4.4. Especialización vs. especificación

Este ejemplo nos enseña la diferencia real:

* **Especialización (Herencia):** El `MotorElectrico` es una especialización de `IMotor`.
* **Especificación (Inyección):** El `Coche` no sabe qué motor tiene, solo especifica que "necesita algo que se encienda" (`IMotor`).

## El truco de "examen" para detectar este diseño

Si en el enunciado lees:

> *"El sistema debe permitir combinar capacidades de distintos tipos..."*
> O:
> *"Existen elementos que comparten una base pero tienen funcionalidades cruzadas..."*

**No uses herencia.** Crea interfaces para cada capacidad (`IElectrico`, `IExplosion`) y haz que tus clases las implementen según necesiten. Luego, usa **Inyección de Dependencias** para pasarle el objeto resultante a la clase principal.

### Tabla comparativa

| Aspecto                    | Herencia             | Composición                          |
| -------------------------- | -------------------- | ------------------------------------ |
| **Relación**               | "Es un"              | "Tiene un"                           |
| **Acoplamiento**           | Alto (rígido)        | Bajo (flexible)                      |
| **Flexibilidad**           | Baja                 | Alta                                 |
| **Cambiar comportamiento** | Difícil              | Fácil (inyectar otra implementación) |
| **Reutilización**          | Por herencia         | Por delegación                       |
| **UML**                    | Flecha triangular `< | --`                                  | Flecha normal `-->`, composición `*--` |

> 📝 **Ejercicio de examen:** Dado este enunciado: *"Un pájaro puede volar. Un pingüino es un pájaro pero no puede volar."* ¿Cómo lo modelarías? La respuesta correcta sería usar interfaces: `IVolador` con método `Volar()`, y solo las clases que pueden volar lo implementan. `Pingüino` heredaría de `Ave` pero no implementaría `IVolador`.

**Representación en Mermaid:**

```mermaid
classDiagram
    class IMotor {
        <<interface>>
        +Encender()
    }
    class IElectrico {
        <<interface>>
        +Recargar()
    }
    class IExplosion {
        <<interface>>
        +Repostar()
    }

    IMotor <|-- IElectrico
    IMotor <|-- IExplosion

    class MotorElectrico {
        +Encender()
        +Recargar()
    }
    class MotorExplosion {
        +Encender()
        +Repostar()
    }
    class MotorHibrido {
        +Encender()
        +Recargar()
        +Repostar()
    }

    IElectrico <|.. MotorElectrico
    IExplosion <|.. MotorExplosion
    IElectrico <|.. MotorHibrido
    IExplosion <|.. MotorHibrido
    IMotor <|.. MotorHibrido

    class Coche {
        -IMotor _motor
        +Coche(IMotor m)
    }
    Coche *-- IMotor : Composición

```

**Código C# (Composición con DIP):**

```csharp
// Interfaz base para todos los motores
public interface IMotor
{
    void Encender();
}

// Capacidades específicas como interfaces separadas
public interface IElectrico
{
    void Recargar();
}

public interface IExplosion
{
    void Repostar();
}

// Implementaciones concretas
public class MotorElectrico : IMotor, IElectrico
{
    public void Encender() { /* silencioso */ }
    public void Recargar() { /* carga batería */ }
}

public class MotorExplosion : IMotor, IExplosion
{
    public void Encender() { /* brum */ }
    public void Repostar() { /* gasolina */ }
}

public class MotorHibrido : IMotor, IElectrico, IExplosion
{
    public void Encender() { /* silencioso */ }
    public void Recargar() { /* carga batería */ }
    public void Repostar() { /* gasolina */ }
}

// El Coche solo sabe que necesita algo que implemente IMotor
// No sabe ni le importa qué tipo específico es
public class Coche
{
    private readonly IMotor _motor;
    
    // Inyección de dependencia: el motor se "inyecta" desde fuera
    public Coche(IMotor motor)
    {
        _motor = motor;
    }
    
    public void Arrancar()
    {
        _motor.Encender();
    }
}

// Uso flexible:
var cocheElectrico = new Coche(new MotorElectrico());
var cocheGasolina = new Coche(new MotorExplosion());
var cocheHibrido = new Coche(new MotorHibrido());
// ¡Sin cambiar la clase Coche, podemos cambiar su comportamiento!
```

**Ventaja final para el alumno:**
Gracias a este diseño, si mañana inventamos un **Motor de Hidrógeno**, solo tenemos que crear la clase e inyectarla en el `Coche`. El código del `Coche` **no se toca**. Esto es cumplir el principio de "Abierto a la extensión, cerrado a la modificación".

📌 **Ejemplo real:** En el ecosistema .NET verás esto todo el tiempo: `List<T>` *tiene* elementos, no *es* un elemento; `MotorElectrico` implementa `IMotor`, no hereda de `MotorGasolina`. Y el día que alguien te proponga «herencia» para resolverlo todo, acuérdate del pingüino.

> 💡 **Buenas prácticas con herencia y composición:**
> - **Pregunta «¿es-un o tiene-un?» antes de dibujar la flecha.** Si dudas, es que aún no tienes clara la relación.
> - **Profundidad máxima: dos niveles.** Jerarquías de tres saltos suelen indicar que faltan interfaces.
> - **Ante la duda, compón.** Cambiar una pieza siempre sale más barato que reescribir una jerarquía.
> - **Interfaces para capacidades cruzadas.** Un objeto puede implementar tantas como necesite; de una clase solo hereda una vez.

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Herencia (es-un)** | Jerarquía rígida: la hija es versión especializada del padre; flecha triangular continua |
| **Composición (tiene-un)** | La clase guarda una referencia y delega; flecha normal o rombo |
| **Límite de C#** | Solo se hereda de **una** clase: no existe herencia múltiple de clases |
| **Interfaces por capacidades** | Si hay funcionalidades cruzadas, una interfaz por capacidad (`IElectrico`, `IExplosion`) |
| **Inyección por constructor** | El `Coche` recibe cualquier `IMotor` sin que su código cambie |
| **Especialización** | La subclase es una especialización de la interfaz o de la clase padre |
| **Especificación** | La clase solo especifica qué necesita, sin saber qué le entregan |
| **OCP** | Abierto a la extensión, cerrado a la modificación: añadir un motor sin tocar `Coche` |

> 💡 **¿Qué viene después?** En el **Punto 05: Técnicas de análisis y trucos** verás cómo pasar de un enunciado en lenguaje natural a un diagrama: el paso que más cuesta en el examen y en la vida real.
