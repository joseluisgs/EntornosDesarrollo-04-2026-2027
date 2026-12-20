- [10. Museo de los horrores: Anti-Patrones y errores comunes](#10-museo-de-los-horrores-anti-patrones-y-errores-comunes)
  - [1. 👹 the god class (La Clase Dios)](#1--the-god-class-la-clase-dios)
    - [El mal diseño](#el-mal-diseño)
    - [La solución (Divide y Vencerás)](#la-solución-divide-y-vencerás)
  - [2. 🕸️ el espagueti relacional (Dependencias Circulares)](#2-️-el-espagueti-relacional-dependencias-circulares)
    - [El mal diseño](#el-mal-diseño-1)
    - [La solución (Romper el Ciclo)](#la-solución-romper-el-ciclo)
  - [3. 🏚️ obsesión primitiva (Arrays Paralelos)](#3-️-obsesión-primitiva-arrays-paralelos)
    - [El mal código](#el-mal-código)
    - [La solución (Encapsulamiento)](#la-solución-encapsulamiento)
  - [4. 👻 el poltergeist (Clases Fantasma)](#4--el-poltergeist-clases-fantasma)
    - [El mal diseño](#el-mal-diseño-2)
    - [La solución (Kiss - Keep It Simple)](#la-solución-kiss---keep-it-simple)
  - [5. 🧟 el muerto viviente (Datos Zombis)](#5--el-muerto-viviente-datos-zombis)
    - [El mal diseño (Mala Agregación)](#el-mal-diseño-mala-agregación)
    - [La solución (Composición Correcta)](#la-solución-composición-correcta)


# 10. Museo de los horrores: Anti-Patrones y errores comunes

> 💡 **Punto de partida:** ¿Y si el problema no estuviera en Git, sino en el diseño? Estos cinco anti-patrones son los que más veces aparecen en entregas de alumnos: se parecen tanto que casi se reconocen a distancia. Bienvenido al museo: aquí se exponen los cadáveres del código para que no seas tú el siguiente.

> 💡 **¿Por qué me importa?**
> No basta con saber hacerlo bien: hay que saber reconocerlo mal. Cuando revises tu propio diagrama antes de entregar, buscarás exactamente estos cinco síntomas. Detectarlos a tiempo es lo que separa una entrega limpia de otra que vuelve con comentarios rojos.
> 
> 🔗 **Conexión con otros puntos:** Cada horror de aquí es la cara mala de un principio del **Punto 08 (SOLID)** y de una decisión de diseño de los **Puntos 03 y 04**. El **Punto 09** mostró cómo hacerlo bien; esto es lo contrario.

Este punto recopila los errores de diseño más frecuentes: los anti-patrones que surgen cuando se ignoran los principios que has ido aprendiendo, con su detección y su arreglo correspondiente.

**Objetivos de aprendizaje:**

- Reconocer los cinco anti-patrones clásicos de diseño
- Detectar sus síntomas en un diagrama ajeno —y también en el tuyo—
- Aplicar la corrección indicada en cada caso
- Relacionar cada anti-patrón con el principio SOLID que lo resuelve

> 📝 **Nota del profesor:** Estos errores son "clásicos" porque todos los desarrolladores principiantes los cometen. La diferencia entre un programador junior y uno senior no es no cometer errores, sino saber detectarlos y corregirlos rápidamente. Memoriza estos anti-patrones y tu código mejorará dramáticamente. Si ves tu diagrama reflejado aquí... ¡corrígelo antes de entregar!

> **"Aprender de los errores de otros es de sabios; aprender de los propios es de inteligentes... pero es mejor ser sabio y no romper la producción."**


## 1. 👹 the god class (La Clase Dios)

**El Horror:** Una sola clase que lo sabe todo, lo hace todo y lo controla todo. Es el anti-patrón más común.

### El mal diseño
Una clase `Sistema` que gestiona usuarios, conecta a la base de datos, envía emails e imprime facturas.

```mermaid
classDiagram
    class SistemaGod {
        +ConectarBD()
        +ValidarUsuario()
        +EnviarEmail()
        +CalcularIVA()
        +ImprimirPDF()
        +HacerCafe()
    }
    note for SistemaGod "¡Violación total de SRP!\nSi cambia la BD, tocas la clase.\nSi cambia el email, tocas la clase."
```

### La solución (Divide y Vencerás)
Aplicar **SRP (Single Responsibility Principle)**. Cada clase tiene una única responsabilidad.

```mermaid
classDiagram
    class Autenticador { +ValidarUsuario() }
    class RepositorioBD { +Conectar() }
    class ServicioEmail { +Enviar() }
    class GestorFacturas { +CalcularIVA() }

    Autenticador ..> RepositorioBD : Usa
    GestorFacturas ..> ServicioEmail : Notifica
```


## 2. 🕸️ el espagueti relacional (Dependencias Circulares)

**El Horror:** El problema del "Huevo y la Gallina". A necesita a B para existir, pero B necesita a A.

### El mal diseño
El `Profesor` tiene una lista de `Alumnos`, y el `Alumno` tiene una propiedad `Tutor` de tipo `Profesor`.
*   **Problema:** No puedes serializar a JSON (bucle infinito). Es difícil de testear. Acoplamiento máximo.

```mermaid
classDiagram
    class Profesor { +List~Alumno~ Alumnos }
    class Alumno { +Profesor Tutor }
    
    Profesor "1" <--> "*" Alumno : Dependencia Circular Infinita
```

### La solución (Romper el Ciclo)
1.  **Opción A (Jerarquía):** El padre conoce a los hijos, pero los hijos no necesitan conocer al padre (o usan un ID).
2.  **Opción B (Intermediario):** Usar una clase `Asignatura` o `Matricula` que los vincule.

```mermaid
classDiagram
    class Profesor { }
    class Alumno { }
    class Matricula {
        +Profesor Docente
        +Alumno Estudiante
    }
    
    Profesor "1" --> "*" Matricula
    Alumno "1" --> "*" Matricula
    note for Matricula "El intermediario rompe el abrazo mortal"
```

> 💡 **Diagnóstico clínico:** Si al serializar a JSON tu sistema explota con "Circular reference detected", tienes dependencias circulares. El intermediario es el tratamiento definitivo.


## 3. 🏚️ obsesión primitiva (Arrays Paralelos)

**El Horror:** Miedo a crear clases. El alumno intenta resolverlo todo con listas de tipos básicos (`string`, `int`).

### El mal código

Así se ve este horror escrito en C#:

```csharp
public class Tienda {
    // ¡ERROR! Si ordenas una lista y la otra no, los datos se desalinean.
    public List<string> NombresProductos = new();
    public List<double> PreciosProductos = new();
    public List<int> StockProductos = new();
}
```

### La solución (Encapsulamiento)
Crea una clase (o `record`) que agrupe los datos que viajan juntos. Cohesión.

```csharp
public class Producto { // ¡Mucho mejor!
    public string Nombre { get; set; }
    public double Precio { get; set; }
    public int Stock { get; set; }
}

public class Tienda {
    public List<Producto> Inventario = new();
}
```

> 📝 **La ley de la abstracción:** Si dos o más variables primitives están relacionadas (nombre + precio + stock), nace una clase. Es como la química: cuando los átomos se combinan, forman moléculas. Los `string` y `int` son átomos; las clases son moléculas.


## 4. 👻 el poltergeist (Clases Fantasma)

**El Horror:** Clases que no hacen nada, solo pasan la pelota. Tienen nombres como `GestorDeDatos`, `ControladorDeManager`, `AdminInfo`.

### El mal diseño
Para pedir un libro, el `Usuario` llama al `Bibliotecario`, que llama al `GestorPrestamos`, que llama al `SistemaLibros`, que finalmente accede al `Libro`.

```mermaid
classDiagram
    Usuario --> Bibliotecario
    Bibliotecario --> GestorPrestamos
    GestorPrestamos --> SistemaLibros
    SistemaLibros --> Libro
    note for GestorPrestamos "Clase inútil sin estado ni lógica real.\nSolo molesta."
```

### La solución (Kiss - Keep It Simple)
Elimina los intermediarios innecesarios. Si una clase no tiene responsabilidad real, bórrala.

```mermaid
classDiagram
    Usuario --> SistemaBiblioteca
    SistemaBiblioteca --> Libro
```

> 💡 **La navaja de Occam del diseño:** Si dos clases tienen una relación, preguntarte: "¿Puedo eliminar una sin que la otra pierda funcionalidad?" Si la respuesta es "la intermedia sí", elimínala.


## 5. 🧟 el muerto viviente (Datos Zombis)

**El Horror:** Eliminar un objeto padre pero dejar "vivos" a sus hijos dependientes en memoria, provocando fugas de memoria o inconsistencias.

### El mal diseño (Mala Agregación)
Un `Coche` crea sus `Ruedas` fuera y no se responsabiliza de ellas. Si borras el coche de la base de datos, las ruedas quedan huérfanas ocupando espacio.

### La solución (Composición Correcta)
Si el hijo **NO TIENE SENTIDO** sin el padre (ej: Ruedas de un coche, Páginas de un libro, Líneas de un pedido), usa **Composición**.

```mermaid
classDiagram
    class Coche {
        +List~Rueda~ Ruedas
        +Destruir()
    }
    note for Coche "Al destruir el Coche,\nse deben destruir las Ruedas."
    Coche *-- Rueda : Composición
```

> 📝 **Pregunta de examen:** ¿Qué tipo de relación UML usarías para representar: (a) Un `Departamento` que contiene `Empleados` que pueden existir en otros departamentos, (b) Un `Pedido` que contiene `LíneasDePedido` que no tienen sentido sin el pedido?


📌 **Ejemplo real:** En una entrega real de primer curso apareció una clase `SistemaGestion` de mil líneas que gestionaba usuarios, enviaba correos, generaba facturas y hasta calculaba el IVA. El equipo tardó tres semanas en deshacerlo; con el SRP del Punto 08 se habría partido en cuatro clases en una tarde.

**💡 Buenas prácticas: cómo evitar caer en el museo**

1. **Refactoriza pronto:** Si detectas un "olor" (smell), corrígelo antes de que huela peor.
2. **Principio KISS:** Keep It Simple, Stupid. Menos clases = menos problemas.
3. **Cohesión alta, acoplamiento bajo:** Cada clase debe tener una responsabilidad clara y mínima dependencia de otras.
4. **Nombrado significativo:** Si tu clase se llama `Gestor`, probablemente esté haciendo demasiado.
5. **Usa herramientas:** Rider tiene analizadores que detectan muchos de estos problemas automáticamente.

> 📝 **Consejo del Examinador:** En el examen, si detectas un anti-patrón y lo corriges en tu diseño, menciónalo explícitamente. "Aquí uso composición en lugar de agregación porque..." demuestra que entiendes POR QUÉ, no solo el QUÉ.

**Resumen del punto:**

| Anti-patrón | Síntoma en el diagrama | Corrección |
|---|---|---|
| **La clase Dios** | Una clase lo hace todo: datos, impresión, correo, base de datos | SRP: una clase, una responsabilidad |
| **El espagueti relacional** | A → B → C → A: dependencias circulares | Romper el ciclo con una interfaz o una capa intermedia |
| **La obsesión primitiva** | Atributos sueltos en paralelo (listas de nombres y listas de precios) | Clase relación o clase que agrupe esos datos |
| **El poltergeist** | Clases que se usan una vez y nunca más, o que nadie instancia | KISS: borra lo que no aporta |
| **El muerto viviente** | Agregación donde debía haber composición (las ruedas sobreviven al coche) | Rombo lleno si la parte no existe sin el todo |

> 💡 **¿Qué viene después?** Con este punto cierras el tema: ya sabes analizar, dibujar, codificar y revisar. En la **UD05** darás el siguiente salto trabajando con datos y persistencia, donde estos mismos principios volverán a jugar.
