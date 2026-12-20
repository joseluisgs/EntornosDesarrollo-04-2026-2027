- [7. JetBrains Rider: integración total y flujo de trabajo real](#7-jetbrains-rider-integración-total-y-flujo-de-trabajo-real)
  - [7.1. Visualización de mermaid en Rider](#71-visualización-de-mermaid-en-rider)
  - [7.2. Ingeniería inversa: de código a diagrama](#72-ingeniería-inversa-de-código-a-diagrama)
  - [7.3. Ingeniería directa: ¿de diagrama a código?](#73-ingeniería-directa-de-diagrama-a-código)
  - [7.4. El flujo de trabajo definitivo (The Golden Path)](#74-el-flujo-de-trabajo-definitivo-the-golden-path)
  - [7.5. Trucos pro en Rider para diagramas](#75-trucos-pro-en-rider-para-diagramas)


# 7. JetBrains Rider: integración total y flujo de trabajo real

> 💡 **Punto de partida:** Has escrito cien líneas de C#… ¿y cómo sabes si el código que has escrito se parece al diagrama que dibujaste? Rider puede darte la respuesta: genera el diagrama desde tu código y te dice si has mentido por el camino.

> 💡 **¿Por qué me importa?**
> Todo el tema se juega en un círculo: del enunciado al diagrama, del diagrama al código y del código otra vez al diagrama. Rider es la herramienta que cierra ese círculo, y la ingeniería inversa es lo que te permite demostrar que tu diseño y tu implementación dicen lo mismo.
> 
> 🔗 **Conexión con otros puntos:** Este punto cierra el ciclo de los **Puntos 01 a 06**: ahí analizaste y dibujaste; aquí verificas. El **Punto 09** es donde aplicas todo esto en un caso completo, y el **Punto 10** te muestra qué pasa cuando el diseño sale mal.

En los puntos anteriores aprendiste a analizar un enunciado y a dibujar el diagrama. Ahora vamos a la otra punta del circuito: usar Rider para comprobar que el código y el diagrama dicen lo mismo, y qué hacer cuando no coinciden.

**Objetivos de aprendizaje:**

- Configurar Rider para previsualizar diagramas Mermaid
- Generar un diagrama UML desde código existente (ingeniería inversa)
- Diferenciar la ingeniería inversa de la ingeniería directa
- Aplicar el flujo completo: análisis → diseño → código → validación
- Usar las herramientas de Rider para detectar acoplamientos y dependencias circulares

Rider no solo es un editor de código; es una plataforma de ingeniería que permite visualizar la arquitectura de tu software en tiempo real. Aquí veremos cómo conectar tus diagramas Mermaid con el código y cómo usar la potencia de la ingeniería inversa.

## 7.1. Visualización de mermaid en Rider

Rider no renderiza Mermaid de forma nativa en el editor de código C#, pero tiene un soporte excepcional mediante el ecosistema de plugins:

1. **Plugin de Mermaid:** Debes instalar el plugin "Mermaid" desde `Settings > Plugins`.
2. **Archivos .md:** Una vez instalado, cualquier bloque de código Mermaid dentro de un archivo Markdown (`.md`) mostrará una **previsualización en tiempo real** en un panel lateral.
3. **Utilidad:** Esto permite que tengas el diagrama abierto a la derecha mientras pica el código a la izquierda, asegurando que cumple con el diseño.


## 7.2. Ingeniería inversa: de código a diagrama

Esta es la función más potente. Permite verificar si lo que han programado coincide con lo que pensaron.

* **Cómo generarlo:** Haz clic derecho sobre un proyecto, una carpeta o una clase específica en el explorador de soluciones y selecciona **Diagrams > Show Diagram**.
* **Qué obtenemos:** Rider genera automáticamente un diagrama UML profesional con:
* Relaciones de herencia (flechas blancas).
* Relaciones de uso/asociación (flechas finas).
* Miembros, métodos y sus visibilidades.


* **Interactividad:** Puedes arrastrar clases al diagrama, ocultar métodos privados para limpiar la vista o exportar el resultado como imagen para tus entregas.


## 7.3. Ingeniería directa: ¿de diagrama a código?

Es importante aclarar la diferencia entre herramientas:

1. **En Rider:** Rider está enfocado a la **Ingeniería Inversa** y visualización. No permite "dibujar" un cuadrado y que aparezca el archivo `.cs` automáticamente (aunque puedes crear clases desde el diagrama con atajos de teclado).
2. **En Herramientas CASE (como StarUML):** Si el flujo de trabajo requiere que el diagrama genere el código (Ingeniería Directa), se recomienda **StarUML**. En StarUML diseñas el modelo completo y usas el comando `Generate Code` para crear el esqueleto de las clases en C#.


## 7.4. El flujo de trabajo definitivo (The Golden Path)

Para que el alumnado trabaje como profesionales, este es el proceso recomendado:

1. **Análisis:** Leer el enunciado y extraer las entidades (Punto 5).
2. **Diseño (Mermaid):** Escribir el diagrama en un archivo `README.md` dentro de la solución de Rider.
3. **Codificación:** Crear las clases en C# siguiendo el diagrama Mermaid.
4. **Validación (Rider Diagrams):** Usar la función **Show Diagram** de Rider sobre el código escrito.
5. **Contraste:** Comparar el diagrama generado por Rider con el diagrama original en Mermaid.
   - *¿Faltan flechas?* Quizás olvidaste una relación en el código.
   - *¿Hay flechas de más?* Tal vez has acoplado clases que no deberían conocerse.

```mermaid
flowchart LR
    A[1. Análisis del enunciado] --> B[2. Diagrama en Mermaid]
    B --> C[3. Código C#]
    C --> D[4. Rider: Show Diagram]
    D --> E{¿Coinciden?}
    E -->|No| F[Corregir código o diseño]
    F --> B
    E -->|Sí| G[Diseño validado]

    style A fill:#2196F3,color:#fff
    style B fill:#FF9800,color:#fff
    style D fill:#9C27B0,color:#fff
    style G fill:#4CAF50,color:#fff
    style F fill:#f44336,color:#fff
```


## 7.5. Trucos pro en Rider para diagramas

* **Filtros de Visibilidad:** En el panel de diagramas de Rider, puedes activar/desactivar la visualización de campos, propiedades o métodos. Esto es vital en clases complejas para no saturar la vista.
* **Dependencia de Estructura:** Rider permite ver un "Dependency Matrix", que es un diagrama avanzado para ver qué carpetas o namespaces dependen de otros, ideal para detectar **dependencias circulares** (el gran enemigo del punto 5.3).
* **Exportación:** Puedes exportar el diagrama a formato `.uml` (propio de IntelliJ/Rider) o como imagen `PNG/SVG` para incluirlo en la documentación oficial del proyecto.


📌 **Ejemplo real:** En cualquier revisión de código profesional, el paso de «abrir el diagrama y comparar» es rutinario: si el diagrama dice que `CentroControl` solo conoce a `NodoRed` y en el código aparece un `new SensorContaminacion()` escondido dentro, el diseño ya está roto aunque nadie lo haya notado todavía.

> 💡 **Buenas prácticas con Rider y los diagramas:**
> - **Diagrama en el repositorio, no en tu cabeza.** Guarda el Mermaid en un `README.md` de la solución: se versiona con Git y se revisa en la pull request.
> - **Valida después de cada pieza, no al final.** Genera el diagrama cuando hayas escrito una clase nueva; corregirlo todo al final duele mucho más.
> - **Oculta los miembros privados** en las vistas grandes: el diagrama debe leerse, no saturarse.
> - **Exporta el resultado** en `PNG` o `SVG` para la documentación y las entregas.

**Resumen del punto:**

| Concepto | Descripción |
|----------|-------------|
| **Previsualización de Mermaid** | Plugin de Rider: los bloques de un `.md` se renderizan en un panel lateral |
| **Ingeniería inversa** | De código a diagrama: clic derecho → *Diagrams > Show Diagram* |
| **Ingeniería directa** | De diagrama a código; en Rider no existe, para eso está StarUML |
| **Golden path** | Análisis → Mermaid → C# → *Show Diagram* → contraste |
| **Contraste** | Si faltan flechas, falta relación en el código; si sobran, hay acoplamiento |
| **Dependency Matrix** | Matriz de dependencias para cazar las dependencias circulares |
| **Exportación** | Formatos `.uml`, `PNG` y `SVG` para documentación y entregas |

> 💡 **La regla para no olvidar:** Usa **Mermaid** para planificar y documentar. Usa **Rider** para programar y verificar que tu código es tan limpio y ordenado como tu diagrama.

> 💡 **¿Qué viene después?** En el **Punto 08: Principios SOLID** veremos las reglas que hacen que el código que escribas a partir de un diagrama sobreviva al tiempo y a los cambios de requisitos.
