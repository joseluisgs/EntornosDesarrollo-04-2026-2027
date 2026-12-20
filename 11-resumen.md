- [11. Resumen y conclusiones](#11-resumen-y-conclusiones)
  - [11.1. Mapa conceptual de la unidad](#111-mapa-conceptual-de-la-unidad)
  - [11.2. Conceptos clave](#112-conceptos-clave)
    - [Herencia vs. composición](#herencia-vs-composición)
    - [Principios SOLID](#principios-solid)
  - [11.3. Herramientas y perfiles](#113-herramientas-y-perfiles)
  - [11.4. Errores comunes a evitar](#114-errores-comunes-a-evitar)
  - [11.5. Checklist de supervivencia](#115-checklist-de-supervivencia)
    - [Consejos finales](#consejos-finales)
  - [11.6. Glosario de términos](#116-glosario-de-términos)
  - [11.7. Ejercicios de repaso](#117-ejercicios-de-repaso)
  - [11.8. ¿Qué viene después?](#118-qué-viene-después)
  - [11.9. Mapa de conexiones entre temas](#119-mapa-de-conexiones-entre-temas)


# 11. Resumen y conclusiones

> 💡 **Punto de partida:** Si tuvieras que repasar todo el tema en cinco minutos antes del examen, ¿qué te llevarías? Este resumen es esa hoja: el mapa, los conceptos, las herramientas, los errores que no debes cometer y un checklist para comprobar que lo tienes.

> 💡 **¿Por qué me importa?**
> Un resumen no es repetir: es ordenar. Aquí tienes todo el tema en una sola página navegable, con el enlace a cada punto por si necesitas volver atrás.
> 
> 🔗 **Conexión con otros puntos:** Este punto cierra la **UD04**. Recorre desde el **Punto 01** (conceptos) hasta el **Punto 10** (errores), pasando por las herramientas de los puntos **06** y **07**.

Hemos recorrido un largo camino desde los conceptos básicos de objetos hasta patrones de diseño arquitectónico. Aquí tienes los puntos clave para llevarte:

**Objetivos de aprendizaje:**

- Repasar los conceptos fundamentales de la unidad en una sola vista
- Consolidar el vocabulario técnico con el glosario
- Comprobar tu dominio con el checklist de supervivencia
- Tener a mano los ejercicios de repaso y el mapa de conexiones con otras unidades

> 💡 **Consejo del Profesor:** El diseño orientado a objetos es como aprender a tocar un instrumento. Al principio todo cuesta, pero con la práctica los patrones se vuelven naturales.

## 11.1. Mapa conceptual de la unidad

```mermaid
graph TD
    UD04[UD04: Diseño OO y UML] --> CB[Conceptos Base]
    UD04 --> REL[Relaciones]
    UD04 --> AVZ[POO Avanzada]
    UD04 --> SL[SOLID]
    UD04 --> HR[Herramientas]
    UD04 --> BP[Buenas Prácticas]

    CB --> CB1[Clase vs Objeto]
    CB --> CB2[Encapsulamiento]
    CB --> CB3[Abstracción]
    CB -->     CB4[Visibilidad]

    REL --> ASO[Asociación]
    REL --> AGR[Agregación]
    REL --> COM[Composición]
    REL --> DEP[Dependencia]
    REL --> INT[Interfaces]

    AVZ --> HER2[Herencia]
    AVZ --> INT2[Interfaces]
    AVZ --> POL[Polimorfismo]
    AVZ --> ABS[Clases Abstractas]
    AVZ --> EST[Estáticos]

    SL --> S[SRP: Responsabilidad Única]
    SL --> O[OCP: Abierto/Cerrado]
    SL --> L[LSP: Sustitución Liskov]
    SL --> I[ISP: Segregación Interfaces]
    SL --> D[DIP: Inversión Dependencias]

    HR --> MER[Mermaid]
    HR --> RID[JetBrains Rider]
    HR --> IR[Ingeniería Inversa]

    BP --> ID[Inyección Dependencias]
    BP --> FP[Factory Pattern]
    BP --> GC[Evitar God Class]

    style UD04 fill:#2196F3,color:#fff
    style CB fill:#4CAF50,color:#fff
    style REL fill:#FF9800,color:#fff
    style AVZ fill:#9C27B0,color:#fff
    style SL fill:#607D8B,color:#fff
    style HR fill:#f44336,color:#fff
    style BP fill:#607D8B,color:#fff
```

## 11.2. Conceptos clave

| Concepto            | Descripción                       | UML                                     |
| ------------------- | --------------------------------- | --------------------------------------- |
| **Clase**           | El molde o plantilla              | Rectángulo con 3 compartimentos           |
| **Objeto**          | Instancia concreta de una clase   | No se dibuja en diagrama                |
| **Encapsulamiento** | Proteger datos con visibilidad    | `+` público, `-` privado, `#` protegido |
| **Abstracción**     | Esencializar lo importante        | Clases y métodos                        |
| **Asociación**      | "Conoce a" otra clase             | Línea simple                            |
| **Agregación**      | "Tiene un" pero sobrevive solo    | Rombo hueco `o--`                       |
| **Composición**     | "Es parte de" y muere con el todo | Rombo lleno `*--`                       |
| **Herencia**        | "Es un" tipo de                   | Flecha triangular `\u003c\|--` |
| **Interfaz**        | Contrato de comportamiento        | `\u00abinterface\u00bb`                       |

### Herencia vs. composición

| Aspecto           | Herencia                     | Composición               |
| ----------------- | ---------------------------- | ------------------------- |
| **Relación**      | "Es un"                      | "Tiene un"                |
| **Acoplamiento**  | Alto (rígido)                | Bajo (flexible)           |
| **Cambios**       | Afecta a todas las subclases | Solo afecta al objeto     |
| **Polimorfismo**  | Sí (clases)                  | Sí (interfaces)           |
| **Recomendación** | Usar con cuidado             | **Favorecer composición** |

### Principios SOLID

```mermaid
graph LR
    S[SRP] --> O[OCP]
    O --> L[LSP]
    L --> I[ISP]
    I --> D[DIP]
    
    style S fill:#4CAF50,color:#fff
    style O fill:#FF9800,color:#fff
    style L fill:#9C27B0,color:#fff
    style I fill:#2196F3,color:#fff
    style D fill:#f44336,color:#fff
```

| Principio | Significado                                       | Ejemplo Práctico                                       |
| --------- | ------------------------------------------------- | ------------------------------------------------------ |
| **S**     | Una clase, una responsabilidad                    | Separar `Factura` de `ImpresoraFactura`                |
| **O**     | Abierto para extensión, cerrado para modificación | Usar herencia/interfaces                               |
| **L**     | Las subclases deben cumplir el contrato del padre | Un `Pato` que no vuela no hereda de `AveVoladora`      |
| **I**     | Interfaces pequeñas y específicas                 | `IActualizar` + `IGuardar` en lugar de `IPersistencia` |
| **D**     | Depender de abstracciones, no de concreciones     | `Coche` depende de `IMotor`, no de `MotorGasolina`     |

## 11.3. Herramientas y perfiles

| Herramienta | Para qué la usas en este tema |
|---|---|
| **Mermaid** | Escribir los diagramas de clases como texto y versionarlos con Git |
| **JetBrains Rider** | Generar el diagrama desde el código (*Diagrams > Show Diagram*) y validar el diseño |
| **StarUML** | Ingeniería directa: generar el esqueleto de código desde el diagrama |
| **VS Code + extensiones** | Previsualizar Mermaid y editar los apuntes del tema |
| **Draw.io** | Bocetos rápidos a mano antes de pasarlo a Mermaid |

> 💡 **El flujo completo:** analiza el enunciado en papel, dibuja en Mermaid, programa en Rider y verifica con la ingeniería inversa. Si las tres piezas coinciden, el diseño es sólido.

## 11.4. Errores comunes a evitar

| Anti-patrón              | Problema                            | Solución                         |
| ------------------------ | ----------------------------------- | -------------------------------- |
| **God Class**            | Clase que lo sabe todo y hace todo  | Dividir responsabilidades        |
| **Dependencia Circular** | A necesita B, B necesita A          | Usar interfaces, romper ciclo    |
| **Obsesión Primitiva**   | Arrays paralelos en lugar de clases | Crear clase con propiedades      |
| **Poltergeist**          | Clases que solo pasan la pelota     | Eliminar intermediarios inútiles |

## 11.5. Checklist de supervivencia

Antes de dar por cerrado el tema, asegúrate de poder responder **SÍ**:

- [ ] ¿Entiendo la diferencia entre Clase y Objeto?
- [ ] ¿Puedo dibujar una clase UML con sus 3 compartments?
- [ ] ¿Sé usar correctamente `+`, `-`, `#` para visibilidad?
- [ ] ¿Distinguo entre Asociación, Agregación y Composición?
- [ ] ¿Sé cuándo usar Herencia y cuándo Composición?
- [ ] ¿Puedo dibujar una interfaz en UML?
- [ ] ¿Entiendo qué es la Inyección de Dependencias?
- [ ] ¿Conozco los 5 principios SOLID?
- [ ] ¿Puedo identificar un "God Class"?
- [ ] ¿Sé usar Mermaid para diagramas de clases?
- [ ] ¿Puedo usar la ingeniería inversa de Rider?

### Consejos finales

- **Analiza primero, programa después:** Usa el análisis lingüístico (Sustantivos → Clases, Verbos → Métodos)
- **Usa Mermaid:** Es el estándar "Diagram as Code". Intégralo en tu flujo de trabajo diario
- **Favorece composición sobre herencia:** El principio Composition over Inheritance
- **Refactoriza:** No tengas miedo de cambiar tu diseño si detectas un "olor" (smell) en el código
- **Rider es tu amigo:** Usa sus herramientas de diagramas para verificar que lo que programas coincide con tu diseño
- **¡Practica!** La teoría de objetos se asienta diseñando y equivocándose

📌 **Ejemplo real:** El recorrido de esta unidad es el mismo que sigue un equipo cuando arranca un proyecto: primero acuerdan el diseño en un diagrama que caben todos, después cada desarrollador lo implementa por su parte y, en la revisión, comparan el código con el diagrama para ver si se han desviado. Cuando alguien dice «hemos diseñado antes de programar», esto es exactamente a lo que se refiere.

> 📝 **Truco:** En el examen, si dudas entre herencia y composición, elige composición. Es más fácil defender una composición bien diseñada que una herencia mal usada.

## 11.6. Glosario de términos

| Término | Definición |
|---|---|
| **Abstracción** | Aislar lo esencial de un objeto para definir su clase |
| **Agregación** | Relación «todo-parte» débil: la parte sobrevive sin el todo |
| **Anti-patrón** | Solución recurrente que crea problemas en vez de resolverlos |
| **Clase / Objeto** | El molde / cada ejemplo concreto creado a partir de él |
| **Composición** | Relación «todo-parte» fuerte: la parte muere con el todo |
| **Dependencia** | Uso puntual de una clase desde otra (flecha discontinua) |
| **Diagrama de clases** | Representación estática del sistema: clases y relaciones |
| **Encapsulamiento** | Agrupar datos y comportamiento protegiendo el estado interno |
| **Herencia** | Jerarquía «es-un»: la subclase reutiliza la superclase |
| **Ingeniería inversa** | Generar el diagrama desde el código existente |
| **Interfaz** | Contrato puro de comportamiento, sin implementación |
| **Liskov** | Las subclases deben sustituir a la padre sin romper el contrato |
| **Multiplicidad** | Cuántos objetos participan en una relación (`1`, `0..*`, `*`) |
| **SRP** | Una clase, una sola razón para cambiar |

## 11.7. Ejercicios de repaso

1. **Análisis lingüístico:** Modela este enunciado: *«Una biblioteca presta libros a sus socios. Cada préstamo tiene fecha y puede incluir varios libros. La biblioteca avisa por email o por SMS».*
2. **Herencia o composición:** Decide y justifica: *«un empleado que además es conductor»* frente a *«un coche que tiene un motor»*.
3. **Rompe una N:M:** Diseña la clase intermedia para *«estudiantes y asignaturas, con nota y fecha de examen»*.
4. **SOLID en un sitio real:** En el Punto 09, señala dónde se aplica el OCP y dónde el DIP.
5. **Tu propio museo:** Describe un anti-patrón que hayas visto en tu código y cómo lo corregiste.

## 11.8. ¿Qué viene después?

En la **UD05** darás el siguiente salto: los datos dejan de vivir en memoria y pasan a guardarse. Los principios que has aprendido aquí —sobre todo el SRP y la inyección de dependencias— son exactamente los que necesitarás para organizar el acceso a datos sin apelmazarlo todo.

| Tema de la UD actual | Se usa en la siguiente UD para |
|---|---|
| Clases y encapsulamiento | Modelar las entidades que se van a guardar |
| Interfaces e inyección de dependencias | Separar el acceso a datos del resto del código |
| Principios SOLID | Mantener mantenible el código de persistencia |
| Mermaid y diagramas | Documentar el modelo de datos |

## 11.9. Mapa de conexiones entre temas

```mermaid
graph LR
    UD03[UD03: Git y GitHub] -->|versionar el diseño| UD04[UD04: Diseño OO y UML]
    UD04 -->|modelar antes de programar| UD05[UD05: datos y persistencia]

    style UD03 fill:#4CAF50,color:#fff
    style UD04 fill:#2196F3,color:#fff
    style UD05 fill:#FF9800,color:#fff
```
