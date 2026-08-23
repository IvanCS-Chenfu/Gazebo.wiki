<a id="inicio"></a>
# Entornos y mundos

> Construcción reproducible de escenarios `.world` / SDF: suelo, luces, modelos, edificios, laberintos, actores/personas, física, recursos y generación procedural.

## 📌 Ficha rápida
| Campo | Información |
|---|---|
| Nivel | Básico → Avanzado |
| Formato principal | SDF / `.world` |
| Prioridad | archivos y scripts reproducibles; GUI solo como herramienta auxiliar |

<a id="antes-de-leer"></a>
## 🧭 Antes de leer esta página

**Conocimientos previos:** Fundamentos de Gazebo, SDF y nociones de física y rendimiento.

Antes de continuar conviene tener claras estas ideas:

- Un world controla condiciones globales que pueden cambiar por completo el comportamiento del mismo robot.
- Objetos estáticos, dinámicos y actors tienen semánticas diferentes.
- Un escenario reproducible debe depender de archivos versionados y recursos resolubles, no de edición manual irrepetible.

La hoja pertenece a **construcción del escenario global, recursos, física, iluminación, actores y reproducibilidad** y su objetivo es entender el world como configuración completa del experimento y no solo como una lista de modelos.

<a id="indice"></a>
## 📑 Índice maestro

1. [El world como definición del experimento](#apartado-1-world)
   - 1.1. [Estructura de un world](#1-world)
   - 1.2. [Modelos incluidos](#2-include)
   - 1.3. [Luces, escena y suelo](#3-escena)
   - 1.4. [Física ODE](#4-ode)
   - 1.5. [Modelos propios y recursos](#5-modelos)
   - 1.6. [El world como definición del experimento](#15-world-experimento)
   - 1.7. [Modelos estáticos y dinámicos](#16-estaticos-dinamicos)
2. [Recursos y construcción de escenarios](#apartado-2-recursos-construccion)
   - 2.1. [Paredes, edificios y laberintos](#6-estructuras)
   - 2.2. [Model Database y modelos externos](#11-externos)
   - 2.3. [Model Editor / Building Editor](#12-editors)
3. [Actors y personas](#apartado-3-actors)
   - 3.1. [Actors y personas](#7-actors)
   - 3.2. [Personas con lógica propia](#8-personas-plugin)
   - 3.3. [Múltiples personas](#9-multiples)
   - 3.4. [Actors y entidades físicas](#17-actors)
4. [Generación procedural reproducible](#apartado-4-procedural)
   - 4.1. [Generación procedural](#10-procedural)
   - 4.2. [Generación procedural reproducible](#18-procedural)
5. [Logging, rendimiento y reproducción](#apartado-5-rendimiento-registro)
   - 5.1. [Logging y reproducción](#13-logging)
   - 5.2. [Estabilidad y rendimiento](#14-estabilidad)
   - 5.3. [Rendimiento: medir antes de optimizar](#19-rendimiento-medir)
   - 5.4. [Logging como herramienta experimental](#20-logging-ciencia)

<a id="mapa-mental-general"></a>
## 🧠 Mapa mental general de la hoja

```mermaid
flowchart LR
    WORLD["World SDF"]
    PHYS["Physics"]
    SCENE["Scene + lights"]
    MODELS["Models"]
    ACTORS["Actors"]
    PL["World plugins"]
    LOG["Logging / reproducción"]
    WORLD --> PHYS
    WORLD --> SCENE
    WORLD --> MODELS
    WORLD --> ACTORS
    WORLD --> PL
    WORLD --> LOG
```

<a id="apartado-1-world"></a>
# 1. El world como definición del experimento

### 📚 Bibliografía del apartado

- [Gazebo Classic — Building a world](https://classic.gazebosim.org/tutorials?cat=build_world&tut=build_world)
- [SDFormat 1.7 specification](https://sdformat.org/spec/1.7/)
- [Gazebo Classic — Physics tutorials](https://classic.gazebosim.org/tutorials?cat=physics)
- [Gazebo Classic — Tutorials](https://classic.gazebosim.org/tutorials)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["El world como definición del experimento"] --> B["World SDF"]
    B --> C["Condiciones del experimento"]
    C --> D["Escenario reproducible"]
```

<a id="1-world"></a>
## 1.1. Estructura de un world

Este subapartado desarrolla **Estructura de un world** dentro del marco de construcción del escenario global, recursos, física, iluminación, actores y reproducibilidad. El objetivo es fijar su significado antes de utilizarlo en configuraciones, APIs o prácticas.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Estructura de un world"] --> B["World SDF"]
    B --> C["Condiciones del experimento"]
    C --> D["Escenario reproducible"]
```

```xml
<sdf version="1.7">
  <world name="default">
    <physics type="ode">...</physics>
    <scene>...</scene>
    <light name="sun" type="directional">...</light>
    <model name="...">...</model>
    <actor name="...">...</actor>
    <plugin name="..." filename="...">...</plugin>
  </world>
</sdf>
```

El world es la fuente reproducible del escenario: debe poder recrear la escena sin arrastrar objetos manualmente en GUI.

<a id="2-include"></a>
## 1.2. Modelos incluidos

Este subapartado desarrolla **Modelos incluidos** dentro del marco de construcción del escenario global, recursos, física, iluminación, actores y reproducibilidad. El objetivo es fijar su significado antes de utilizarlo en configuraciones, APIs o prácticas.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Modelos incluidos"] --> B["World SDF"]
    B --> C["Condiciones del experimento"]
    C --> D["Escenario reproducible"]
```

```xml
<include>
  <uri>model://ground_plane</uri>
</include>
```

`model://` utiliza las rutas de modelos conocidas por Gazebo. La pose y nombre de instancia pueden configurarse en el include cuando la versión de SDF lo permita.

<a id="3-escena"></a>
## 1.3. Luces, escena y suelo

Este subapartado desarrolla **Luces, escena y suelo** dentro del marco de construcción del escenario global, recursos, física, iluminación, actores y reproducibilidad. El objetivo es fijar su significado antes de utilizarlo en configuraciones, APIs o prácticas.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Luces, escena y suelo"] --> B["World SDF"]
    B --> C["Condiciones del experimento"]
    C --> D["Escenario reproducible"]
```

Se documentarán:

- luz direccional/puntual/spot;
- color ambiente/background;
- sombras;
- suelo y materiales;
- niebla cuando tenga sentido;
- impacto del renderizado en cámaras y rendimiento.

Una escena que solo se evalúa con LiDAR puede simplificar render; una de visión necesita iluminación razonable.

<a id="4-ode"></a>
## 1.4. Física ODE

ODE será el backend principal. Parámetros relevantes:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Física ODE"] --> B["World SDF"]
    B --> C["Condiciones del experimento"]
    C --> D["Escenario reproducible"]
```

- gravedad;
- `max_step_size`;
- `real_time_update_rate`;
- solver/iterations;
- contactos;
- fricción.

Se compararán brevemente Bullet, DART y Simbody para saber que existen y qué tipo de diferencias pueden aparecer, pero los ejemplos oficiales se validarán con ODE.

<a id="5-modelos"></a>
## 1.5. Modelos propios y recursos

Un modelo clásico de Gazebo suele contener:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Modelos propios y recursos"] --> B["World SDF"]
    B --> C["Condiciones del experimento"]
    C --> D["Escenario reproducible"]
```

```text
mi_modelo/
├── model.config
├── model.sdf
├── meshes/
└── materials/
```

`model.config` describe metadata y versiones SDF. `GAZEBO_MODEL_PATH` permite añadir colecciones locales.

<a id="15-world-experimento"></a>
## 1.6. El world como definición del experimento

Un robot idéntico puede comportarse de manera distinta si cambian:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["El world como definición del experimento"] --> B["World SDF"]
    B --> C["Condiciones del experimento"]
    C --> D["Escenario reproducible"]
```

- gravedad;
- motor físico;
- timestep;
- fricción del suelo;
- geometría del escenario;
- iluminación;
- contactos;
- viento si se modela;
- actores;
- plugins globales.

Por ello el `.world` debe versionarse junto con el robot y considerarse parte de la configuración experimental.

### 1.6.1. Separar escenario y robot

El modelo del robot no debería contener elementos que pertenecen al laboratorio salvo que exista una razón clara. Del mismo modo, el world no debería duplicar internamente toda la definición del robot si puede incluirlo como recurso versionado.

Esta separación permite reutilizar:

```text
mismo robot + varios worlds
mismo world + varios robots
```

<a id="16-estaticos-dinamicos"></a>
## 1.7. Modelos estáticos y dinámicos

Un objeto estático se trata de forma distinta a un body dinámico. Marcar como estáticos suelos, paredes y edificios que nunca deben moverse puede mejorar rendimiento.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Modelos estáticos y dinámicos"] --> B["World SDF"]
    B --> C["Condiciones del experimento"]
    C --> D["Escenario reproducible"]
```

No debe utilizarse `static` para “arreglar” un objeto que se cae por tener una inercia incorrecta. Eso cambia el problema físico en vez de resolverlo.

### 1.7.1. Collision del entorno

Las mallas arquitectónicas detalladas pueden ser visualmente atractivas pero costosas o problemáticas como collision. Una estrategia habitual consiste en mantener un visual complejo y construir collision a partir de volúmenes simples.

### 💡 Ideas importantes

- El apartado **El world como definición del experimento** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Estructura de un world**, **Modelos incluidos**, **Luces, escena y suelo**, **Física ODE**, **Modelos propios y recursos**, **El world como definición del experimento**, **Modelos estáticos y dinámicos**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**El world como definición del experimento** conecta Estructura de un world, Modelos incluidos, Luces, escena y suelo, Física ODE, Modelos propios y recursos, El world como definición del experimento, Modelos estáticos y dinámicos. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-2-recursos-construccion"></a>
# 2. Recursos y construcción de escenarios

### 📚 Bibliografía del apartado

- [Gazebo Classic — Building a world](https://classic.gazebosim.org/tutorials?cat=build_world&tut=build_world)
- [SDFormat 1.7 specification](https://sdformat.org/spec/1.7/)
- [Gazebo Classic — Physics tutorials](https://classic.gazebosim.org/tutorials?cat=physics)
- [Gazebo Classic — Tutorials](https://classic.gazebosim.org/tutorials)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Recursos y construcción de escenarios"] --> B["World SDF"]
    B --> C["Condiciones del experimento"]
    C --> D["Escenario reproducible"]
```

<a id="6-estructuras"></a>
## 2.1. Paredes, edificios y laberintos

Para paredes simples se pueden utilizar boxes estáticas. Un laberinto reproducible debe almacenarse como SDF generado o como estructura parametrizable, no construirse manualmente cada vez.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Paredes, edificios y laberintos"] --> B["World SDF"]
    B --> C["Condiciones del experimento"]
    C --> D["Escenario reproducible"]
```

Ejemplo conceptual de pared:

```xml
<model name="wall_01">
  <static>true</static>
  <link name="link">
    <collision name="collision">...</collision>
    <visual name="visual">...</visual>
  </link>
</model>
```

> [!NOTE]
> TODO — Código: generador Python y C++ equivalentes que reciban una matriz/celda de laberinto y produzcan el mismo world/SDF.

<a id="11-externos"></a>
## 2.2. Model Database y modelos externos

Este subapartado desarrolla **Model Database y modelos externos** dentro del marco de construcción del escenario global, recursos, física, iluminación, actores y reproducibilidad. El objetivo es fijar su significado antes de utilizarlo en configuraciones, APIs o prácticas.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Model Database y modelos externos"] --> B["World SDF"]
    B --> C["Condiciones del experimento"]
    C --> D["Escenario reproducible"]
```

Se explicará:

- estructura de modelos descargados;
- rutas `model://`;
- `GAZEBO_MODEL_PATH`;
- compatibilidad de versión SDF;
- meshes/texturas faltantes;
- licencias y procedencia;
- por qué un modelo visualmente correcto puede tener física inadecuada para experimentos.

En proyectos se seleccionarán varios robots conocidos para probarlos en mundos con obstáculos y personas.

<a id="12-editors"></a>
## 2.3. Model Editor / Building Editor

Se mencionarán como herramientas útiles para prototipado y aprendizaje visual. Sin embargo, la versión oficial de un escenario debe poder regenerarse desde archivos versionados.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Model Editor / Building Editor"] --> B["World SDF"]
    B --> C["Condiciones del experimento"]
    C --> D["Escenario reproducible"]
```

### 💡 Ideas importantes

- El apartado **Recursos y construcción de escenarios** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Paredes, edificios y laberintos**, **Model Database y modelos externos**, **Model Editor / Building Editor**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Recursos y construcción de escenarios** conecta Paredes, edificios y laberintos, Model Database y modelos externos, Model Editor / Building Editor. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-3-actors"></a>
# 3. Actors y personas

### 📚 Bibliografía del apartado

- [Gazebo Classic — Building a world](https://classic.gazebosim.org/tutorials?cat=build_world&tut=build_world)
- [SDFormat 1.7 specification](https://sdformat.org/spec/1.7/)
- [Gazebo Classic — Physics tutorials](https://classic.gazebosim.org/tutorials?cat=physics)
- [Gazebo Classic — Tutorials](https://classic.gazebosim.org/tutorials)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Actors y personas"] --> B["World SDF"]
    B --> C["Condiciones del experimento"]
    C --> D["Escenario reproducible"]
```

<a id="7-actors"></a>
## 3.1. Actors y personas

SDFormat define `<actor>` para modelos animados con skeleton y trayectoria scriptada.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Actors y personas"] --> B["World SDF"]
    B --> C["Condiciones del experimento"]
    C --> D["Escenario reproducible"]
```

```xml
<actor name="person_1">
  <skin>...</skin>
  <animation name="walking">...</animation>
  <script>
    <loop>true</loop>
    <trajectory id="0" type="walking">...</trajectory>
  </script>
</actor>
```

El primer nivel será una persona visual animada siguiendo waypoints conocidos.

<a id="8-personas-plugin"></a>
## 3.2. Personas con lógica propia

El segundo nivel será un actor cuyo movimiento se modifica mediante plugin/lógica: waypoints dinámicos, seguimiento de rutas o respuestas a eventos.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Personas con lógica propia"] --> B["World SDF"]
    B --> C["Condiciones del experimento"]
    C --> D["Escenario reproducible"]
```

La física de un `actor` no debe asumirse idéntica a la de un modelo rígido. Cuando se necesite interacción física real habrá que decidir si se usa un modelo dinámico distinto o collisions apropiadas.

<a id="9-multiples"></a>
## 3.3. Múltiples personas

Objetivo final: escenarios con varias personas:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Múltiples personas"] --> B["World SDF"]
    B --> C["Condiciones del experimento"]
    C --> D["Escenario reproducible"]
```

- trayectorias distintas;
- velocidades distintas;
- fases/offsets diferentes;
- cruces delante del robot;
- zonas congestionadas;
- comportamiento reproducible mediante seed/configuración.

Esto servirá para evaluar navegación, percepción y tracking en proyectos posteriores.

<a id="17-actors"></a>
## 3.4. Actors y entidades físicas

Un `actor` de SDF está pensado para movimiento animado/scripted, incluyendo animación esquelética y trayectorias. No debe asumirse que es idéntico a un modelo dinámico de cuerpos rígidos.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Actors y entidades físicas"] --> B["World SDF"]
    B --> C["Condiciones del experimento"]
    C --> D["Escenario reproducible"]
```

Si se necesita una persona que realmente empuje objetos, reciba fuerzas y responda a contactos dinámicos, puede ser necesario otro tipo de modelado. Si solo se necesita una figura visual que recorra una trayectoria para una cámara, un actor puede ser suficiente.

Esta distinción debe decidirse según el objetivo del experimento.

### 💡 Ideas importantes

- El apartado **Actors y personas** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Actors y personas**, **Personas con lógica propia**, **Múltiples personas**, **Actors y entidades físicas**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Actors y personas** conecta Actors y personas, Personas con lógica propia, Múltiples personas, Actors y entidades físicas. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-4-procedural"></a>
# 4. Generación procedural reproducible

### 📚 Bibliografía del apartado

- [Gazebo Classic — Building a world](https://classic.gazebosim.org/tutorials?cat=build_world&tut=build_world)
- [SDFormat 1.7 specification](https://sdformat.org/spec/1.7/)
- [Gazebo Classic — Physics tutorials](https://classic.gazebosim.org/tutorials?cat=physics)
- [Gazebo Classic — Tutorials](https://classic.gazebosim.org/tutorials)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Generación procedural reproducible"] --> B["World SDF"]
    B --> C["Condiciones del experimento"]
    C --> D["Escenario reproducible"]
```

<a id="10-procedural"></a>
## 4.1. Generación procedural

Los scripts futuros podrán generar:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Generación procedural"] --> B["World SDF"]
    B --> C["Condiciones del experimento"]
    C --> D["Escenario reproducible"]
```

- laberintos;
- obstáculos aleatorios;
- pasillos y habitaciones;
- posiciones iniciales de personas;
- escenarios con seed fija.

La wiki puede mostrar fragmentos que expliquen cómo construir XML, pero el generador completo se añadirá en la fase de código.

<a id="18-procedural"></a>
## 4.2. Generación procedural reproducible

Generar escenarios programáticamente permite variar:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Generación procedural reproducible"] --> B["World SDF"]
    B --> C["Condiciones del experimento"]
    C --> D["Escenario reproducible"]
```

- número y posición de obstáculos;
- dimensiones de pasillos;
- distribución de objetos;
- trayectorias;
- semillas de aleatoriedad.

Pero una generación procedural solo es científicamente útil si puede repetirse. Cada ejecución debería registrar la semilla y parámetros que generaron el world.

Una arquitectura posible:

```text
configuración YAML / parámetros
        ↓
generador
        ↓
world/model SDF
        ↓
validación
        ↓
Gazebo
```

La fase práctica decidirá si generar SDF previamente o insertar entidades mediante una API.

### 💡 Ideas importantes

- El apartado **Generación procedural reproducible** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Generación procedural**, **Generación procedural reproducible**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Generación procedural reproducible** conecta Generación procedural, Generación procedural reproducible. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-5-rendimiento-registro"></a>
# 5. Logging, rendimiento y reproducción

### 📚 Bibliografía del apartado

- [Gazebo Classic — Building a world](https://classic.gazebosim.org/tutorials?cat=build_world&tut=build_world)
- [SDFormat 1.7 specification](https://sdformat.org/spec/1.7/)
- [Gazebo Classic — Physics tutorials](https://classic.gazebosim.org/tutorials?cat=physics)
- [Gazebo Classic — Tutorials](https://classic.gazebosim.org/tutorials)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Logging, rendimiento y reproducción"] --> B["World SDF"]
    B --> C["Condiciones del experimento"]
    C --> D["Escenario reproducible"]
```

<a id="13-logging"></a>
## 5.1. Logging y reproducción

Registrar simulaciones permite comparar comportamientos sin repetir exactamente la interacción manual. Se documentarán comandos oficiales compatibles con Gazebo 11 cuando se prepare el ejemplo completo.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Logging y reproducción"] --> B["World SDF"]
    B --> C["Condiciones del experimento"]
    C --> D["Escenario reproducible"]
```

<a id="14-estabilidad"></a>
## 5.2. Estabilidad y rendimiento

Problemas frecuentes en mundos grandes:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Estabilidad y rendimiento"] --> B["World SDF"]
    B --> C["Condiciones del experimento"]
    C --> D["Escenario reproducible"]
```

- demasiadas mallas de collision complejas;
- sensores de cámara/LiDAR a tasas innecesarias;
- luces y sombras costosas;
- demasiados contactos simultáneos;
- timestep demasiado pequeño;
- plugins bloqueantes;
- actors o scripts actualizados cada step sin throttling.

> [!NOTE]
> TODO — Imagen: tres mundos: vacío, laberinto, y escenario con robot + varias personas.

> [!NOTE]
> TODO — Vídeo: robot recorriendo un laberinto mientras actores cruzan su trayectoria.

<a id="19-rendimiento-medir"></a>
## 5.3. Rendimiento: medir antes de optimizar

El RTF ofrece una primera señal, pero no explica dónde está el cuello de botella. Para diagnosticar se puede reducir el escenario progresivamente:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Rendimiento: medir antes de optimizar"] --> B["World SDF"]
    B --> C["Condiciones del experimento"]
    C --> D["Escenario reproducible"]
```

1. ejecutar headless;
2. desactivar sensores caros;
3. simplificar collision;
4. reducir sombras/luces;
5. desactivar plugins;
6. reducir número de entidades;
7. comparar timestep y tasas.

El objetivo es identificar qué componente cambia significativamente el rendimiento.

### 5.3.1. Fidelidad frente a coste

Un escenario de entrenamiento masivo puede priorizar velocidad; una validación de contacto puede necesitar un timestep pequeño; una demo visual puede priorizar renderizado. No existe un único “world óptimo”.

<a id="20-logging-ciencia"></a>
## 5.4. Logging como herramienta experimental

Registrar una simulación permite separar la ejecución física de la inspección posterior. Además del log propio de Gazebo, los sistemas ROS pueden registrar topics con sus herramientas correspondientes.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Logging como herramienta experimental"] --> B["World SDF"]
    B --> C["Condiciones del experimento"]
    C --> D["Escenario reproducible"]
```

La Wiki distinguirá claramente:

- log de estado de Gazebo;
- bag de ROS 2;
- métricas generadas por scripts;
- vídeo/captura visual.

Cada artefacto responde a preguntas diferentes.

> [!NOTE]
> TODO — Código: generador procedural reproducible de un laberinto con semilla explícita y un script que registre RTF y número de entidades.

### 💡 Ideas importantes

- El apartado **Logging, rendimiento y reproducción** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Logging y reproducción**, **Estabilidad y rendimiento**, **Rendimiento: medir antes de optimizar**, **Logging como herramienta experimental**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Logging, rendimiento y reproducción** conecta Logging y reproducción, Estabilidad y rendimiento, Rendimiento: medir antes de optimizar, Logging como herramienta experimental. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


## 📚 Bibliografía general de la hoja

- [Gazebo Classic — Building a world](https://classic.gazebosim.org/tutorials?cat=build_world&tut=build_world)
- [SDFormat 1.7 specification](https://sdformat.org/spec/1.7/)
- [Gazebo Classic — Physics tutorials](https://classic.gazebosim.org/tutorials?cat=physics)
- [Gazebo Classic — Tutorials](https://classic.gazebosim.org/tutorials)
- [gazebo_ros 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/)

## ➡️ Siguiente lectura recomendada

Continúa con **[Proyectos y prácticas](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Proyectos-y-practicas)**. La secuencia está diseñada para que los conceptos de esta hoja se utilicen inmediatamente en la siguiente.

---
[⬅️ Sensores en Gazebo](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Sensores-en-Gazebo) · [🏠 Home](https://github.com/IvanCS-Chenfu/Gazebo/wiki) · [➡️ Proyectos y prácticas](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Proyectos-y-practicas)
