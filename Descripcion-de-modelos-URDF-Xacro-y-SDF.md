<a id="inicio"></a>
# Descripción de modelos: URDF, Xacro y SDF

> Cómo describir geometría, masa, inercia, articulaciones, frames, colisiones, materiales y propiedades específicas de simulación. URDF y Xacro se presentan primero por su integración con ROS 2; SDF se estudia después como formato nativo de Gazebo.

## 📌 Ficha rápida
| Campo | Información |
|---|---|
| Nivel | Básico → Avanzado |
| Requisitos | Fundamentos, XML, transformaciones 3D |
| Formatos | URDF, Xacro, SDFormat 1.7 como referencia de documentación |
| Resultado | Modelo correcto antes de introducirlo en Gazebo |

<a id="antes-de-leer"></a>
## 🧭 Antes de leer esta página

**Conocimientos previos:** Fundamentos de Gazebo, XML básico y transformaciones 3D. Para la matemática de rotaciones se enlaza la wiki de Métodos Matemáticos.

Antes de continuar conviene tener claras estas ideas:

- URDF representa principalmente la estructura de un robot; Xacro genera XML; SDF describe de forma nativa entidades de simulación.
- Un modelo visualmente correcto puede ser físicamente incorrecto.
- Gazebo Classic 11 utiliza libsdformat9 y soporta SDFormat 1.7 como referencia de esta wiki.

La hoja pertenece a **descripción estructural, cinemática y física de robots y objetos** y su objetivo es separar con precisión URDF, Xacro y SDFormat y razonar sobre links, joints, frames, geometría e inercia.

<a id="indice"></a>
## 📑 Índice maestro

1. [Formatos y flujo de descripción](#apartado-1-formatos)
   - 1.1. [URDF, Xacro y SDF: qué resuelve cada uno](#1-formatos)
   - 1.2. [Xacro](#8-xacro)
   - 1.3. [Extensiones `<gazebo>`](#9-gazebo-tag)
   - 1.4. [SDF](#10-sdf)
   - 1.5. [Conversión URDF → SDF](#11-conversion)
   - 1.6. [Cuándo usar URDF/Xacro y cuándo SDF](#17-urdf-sdf-eleccion)
2. [Descripción de cuerpos rígidos](#apartado-2-cuerpo-rigido)
   - 2.1. [Links](#2-links)
   - 2.2. [Geometría visual y de colisión](#3-visual-collision)
   - 2.3. [Masa e inercia](#4-inercia)
   - 2.4. [Semántica física de un modelo](#14-semantica-fisica)
3. [Joints, frames y transformaciones](#apartado-3-cinematica-frames)
   - 3.1. [Joints](#5-joints)
   - 3.2. [Frames y transformaciones](#6-frames)
   - 3.3. [Frames y semántica de pose en SDFormat 1.7](#15-frames-sdf)
4. [Materiales, fricción y contacto](#apartado-4-interaccion-fisica)
   - 4.1. [Materiales, fricción y contacto](#7-materiales-fisica)
5. [Diseño mantenible con Xacro](#apartado-5-xacro-ingenieria)
   - 5.1. [Xacro como herramienta de diseño](#16-xacro-diseno)
6. [Organización, validación y diagnóstico](#apartado-6-organizacion-validacion)
   - 6.1. [Organización recomendada](#12-organizacion)
   - 6.2. [Validación y errores](#13-validacion)

<a id="mapa-mental-general"></a>
## 🧠 Mapa mental general de la hoja

```mermaid
flowchart LR
    X["Xacro"]
    U["URDF"]
    S["SDF 1.7"]
    L["Links"]
    J["Joints"]
    I["Inercia"]
    G["Gazebo Classic"]
    X --> U
    U --> S
    U --> L
    U --> J
    L --> I
    S --> G
```

<a id="apartado-1-formatos"></a>
# 1. Formatos y flujo de descripción

### 📚 Bibliografía del apartado

- [Gazebo Classic — Using a URDF in Gazebo](https://classic.gazebosim.org/tutorials?tut=ros_urdf)
- [SDFormat 1.7 specification](https://sdformat.org/spec/1.7/)
- [SDFormat roadmap / downstream support](https://sdformat.org/tutorials/developers/roadmap/)
- [xacro documentation — ROS 2 Iron](https://docs.ros.org/en/iron/p/xacro/)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Formatos y flujo de descripción"] --> B["Descripción"]
    B --> C["Semántica física/cinemática"]
    C --> D["Modelo simulable"]
```

<a id="1-formatos"></a>
## 1.1. URDF, Xacro y SDF: qué resuelve cada uno

**URDF** describe principalmente un árbol cinemático de robot: links, joints y propiedades asociadas. **Xacro** es un preprocesador XML que permite reutilizar código, declarar propiedades y crear macros; el resultado final sigue siendo URDF. **SDF** es el formato de descripción propio del ecosistema Gazebo y puede describir modelos, mundos, luces, actores, sensores, plugins y parámetros físicos que URDF no representa de forma nativa.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["URDF, Xacro y SDF: qué resuelve cada uno"] --> B["Descripción"]
    B --> C["Semántica física/cinemática"]
    C --> D["Modelo simulable"]
```

```mermaid
flowchart LR
    X["Xacro"] -->|procesado| U["URDF"]
    U -->|conversión interna| S["SDF"]
    S --> G["Gazebo Classic"]
    U --> R["robot_state_publisher / ROS 2"]
```

> **Idea clave:** Xacro no es “un URDF mejor”; es una herramienta para generar XML. SDF no es simplemente “otro URDF”; cubre un dominio de simulación más amplio.

<a id="8-xacro"></a>
## 1.2. Xacro

Xacro reduce repetición y permite parametrizar familias de links/joints.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Xacro"] --> B["Descripción"]
    B --> C["Semántica física/cinemática"]
    C --> D["Modelo simulable"]
```

```xml
<xacro:property name="wheel_radius" value="0.08"/>

<xacro:macro name="wheel" params="name x y">
  <link name="${name}">...</link>
  <joint name="${name}_joint" type="continuous">...</joint>
</xacro:macro>
```

Ejecutar:

```bash
xacro robot.urdf.xacro > /tmp/robot.urdf
check_urdf /tmp/robot.urdf
```

Xacro también permite argumentos y propiedades proporcionados desde launch o línea de comandos. No es un canal de comunicación en tiempo real con ROS 2: el procesamiento ocurre antes de que Gazebo reciba la descripción resultante.

<a id="9-gazebo-tag"></a>
## 1.3. Extensiones `<gazebo>`

El tag `<gazebo>` permite incorporar datos que se convertirán a elementos SDFormat al transformar URDF a SDF. Puede referenciar links/joints o contener plugins a nivel de robot.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Extensiones gazebo"] --> B["Descripción"]
    B --> C["Semántica física/cinemática"]
    C --> D["Modelo simulable"]
```

Usos habituales:

- materiales de Gazebo;
- propiedades de contacto;
- sensores;
- plugins;
- parámetros de joints que URDF no expresa directamente.

Debe consultarse la compatibilidad concreta con SDFormat/Gazebo 11 antes de copiar etiquetas de documentación de Gazebo moderno.

<a id="10-sdf"></a>
## 1.4. SDF

SDF puede describir directamente un modelo:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["SDF"] --> B["Descripción"]
    B --> C["Semántica física/cinemática"]
    C --> D["Modelo simulable"]
```

```xml
<?xml version="1.0"?>
<sdf version="1.7">
  <model name="simple_box">
    <pose>0 0 0.5 0 0 0</pose>
    <link name="link">
      <inertial>...</inertial>
      <collision name="collision">...</collision>
      <visual name="visual">...</visual>
    </link>
  </model>
</sdf>
```

O un mundo completo:

```xml
<sdf version="1.7">
  <world name="default">
    <physics type="ode">...</physics>
    <include><uri>model://ground_plane</uri></include>
    <include><uri>model://sun</uri></include>
  </world>
</sdf>
```

SDF añade conceptos como `world`, `actor`, `light`, múltiples modelos e información de simulación más rica.

<a id="11-conversion"></a>
## 1.5. Conversión URDF → SDF

Gazebo convierte URDF a SDF internamente. Es útil inspeccionar el resultado:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Conversión URDF → SDF"] --> B["Descripción"]
    B --> C["Semántica física/cinemática"]
    C --> D["Modelo simulable"]
```

```bash
gz sdf -p robot.urdf > /tmp/robot.sdf
```

La inspección permite comprobar:

- cómo se resolvieron joints y frames;
- qué extensiones `<gazebo>` se transformaron;
- qué valores por defecto añadió SDF;
- si el modelo resultante coincide con la intención original.

> **Idea clave:** el archivo que escribes puede ser URDF, pero el simulador acaba trabajando con una representación SDF.

<a id="17-urdf-sdf-eleccion"></a>
## 1.6. Cuándo usar URDF/Xacro y cuándo SDF

No existe una regla de que “SDF sea mejor” en todos los casos.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Cuándo usar URDF/Xacro y cuándo SDF"] --> B["Descripción"]
    B --> C["Semántica física/cinemática"]
    C --> D["Modelo simulable"]
```

**URDF/Xacro es especialmente útil** cuando el mismo robot se consume desde ROS 2, TF, RViz2 y herramientas que esperan `robot_description`.

**SDF es especialmente útil** cuando el objeto o escenario necesita semántica propia de simulación: worlds, múltiples modelos, luces, física global, actors, ciertos sensores, plugins o estructuras no representables limpiamente en URDF.

En muchos proyectos la solución natural es:

```text
robot → Xacro/URDF
mundo → SDF
propiedades específicas de Gazebo → extensiones / SDF
```

La Wiki mantendrá esta separación salvo que un caso práctico demuestre que conviene otra arquitectura.

> [!NOTE]
> TODO — Código: reconstruir un mismo robot mínimo en URDF/Xacro y SDF, imprimir la conversión de Gazebo y comparar frame, masa, collision y joint.

### 💡 Ideas importantes

- El apartado **Formatos y flujo de descripción** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**URDF, Xacro y SDF: qué resuelve cada uno**, **Xacro**, **Extensiones `<gazebo>`**, **SDF**, **Conversión URDF → SDF**, **Cuándo usar URDF/Xacro y cuándo SDF**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Formatos y flujo de descripción** conecta URDF, Xacro y SDF: qué resuelve cada uno, Xacro, Extensiones `<gazebo>`, SDF, Conversión URDF → SDF, Cuándo usar URDF/Xacro y cuándo SDF. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-2-cuerpo-rigido"></a>
# 2. Descripción de cuerpos rígidos

### 📚 Bibliografía del apartado

- [Gazebo Classic — Using a URDF in Gazebo](https://classic.gazebosim.org/tutorials?tut=ros_urdf)
- [SDFormat 1.7 specification](https://sdformat.org/spec/1.7/)
- [SDFormat roadmap / downstream support](https://sdformat.org/tutorials/developers/roadmap/)
- [xacro documentation — ROS 2 Iron](https://docs.ros.org/en/iron/p/xacro/)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Descripción de cuerpos rígidos"] --> B["Descripción"]
    B --> C["Semántica física/cinemática"]
    C --> D["Modelo simulable"]
```

<a id="2-links"></a>
## 2.1. Links

Un `link` representa un sólido rígido. Conviene separar tres descripciones:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Links"] --> B["Descripción"]
    B --> C["Semántica física/cinemática"]
    C --> D["Modelo simulable"]
```

```xml
<link name="base_link">
  <visual>...</visual>
  <collision>...</collision>
  <inertial>...</inertial>
</link>
```

- `visual`: cómo se dibuja;
- `collision`: qué geometría utiliza el motor físico;
- `inertial`: masa, centro de masa y tensor de inercia.

Un link visualmente correcto pero sin inercia física válida puede fallar al simularse.

<a id="3-visual-collision"></a>
## 2.2. Geometría visual y de colisión

Este subapartado desarrolla **Geometría visual y de colisión** dentro del marco de descripción estructural, cinemática y física de robots y objetos. El objetivo es fijar su significado antes de utilizarlo en configuraciones, APIs o prácticas.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Geometría visual y de colisión"] --> B["Descripción"]
    B --> C["Semántica física/cinemática"]
    C --> D["Modelo simulable"]
```

Primitivas típicas:

```xml
<geometry><box size="1 0.5 0.2"/></geometry>
<geometry><cylinder radius="0.1" length="0.05"/></geometry>
<geometry><sphere radius="0.08"/></geometry>
<geometry><mesh filename="package://mi_robot/meshes/chasis.dae" scale="1 1 1"/></geometry>
```

Buenas prácticas:

- usar mallas visuales detalladas y collisions simples cuando sea posible;
- verificar unidades: Gazebo trabaja en SI;
- evitar mallas no cerradas o extremadamente densas como collision;
- comprobar que la escala del mesh es correcta;
- desplazar `visual` o `collision` con `origin` respecto al frame del link, sin confundirlo con el frame del joint.

<a id="4-inercia"></a>
## 2.3. Masa e inercia

El tensor de inercia expresa la resistencia a acelerar angularmente un cuerpo alrededor de sus ejes. En el frame de inercia:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Masa e inercia"] --> B["Descripción"]
    B --> C["Semántica física/cinemática"]
    C --> D["Modelo simulable"]
```

```math
I = \begin{bmatrix}
I_{xx} & I_{xy} & I_{xz} \\
I_{xy} & I_{yy} & I_{yz} \\
I_{xz} & I_{yz} & I_{zz}
\end{bmatrix}
```

Ejemplo URDF:

```xml
<inertial>
  <origin xyz="0 0 0" rpy="0 0 0"/>
  <mass value="2.0"/>
  <inertia ixx="0.05" ixy="0" ixz="0" iyy="0.08" iyz="0" izz="0.10"/>
</inertial>
```

Para primitivas simples se pueden calcular valores analíticos. Para una caja de masa `m` y dimensiones `x,y,z`:

```math
I_{xx}=\frac{m}{12}(y^2+z^2),\quad
I_{yy}=\frac{m}{12}(x^2+z^2),\quad
I_{zz}=\frac{m}{12}(x^2+y^2)
```

Las inercias deben ser físicamente coherentes, positivas y compatibles con la distribución de masa. Valores diminutos inventados para “que Gazebo acepte el URDF” suelen producir vibraciones o explosiones numéricas.

> Para la teoría completa de cambios de frame y rotaciones, consultar [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n).

<a id="14-semantica-fisica"></a>
## 2.4. Semántica física de un modelo

El XML solo es correcto si los valores describen un sistema físicamente coherente. La validación sintáctica detecta etiquetas mal cerradas o atributos ausentes, pero no puede decidir por sí sola si una masa, una inercia o una geometría de colisión representan el objeto que se pretende simular.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Semántica física de un modelo"] --> B["Descripción"]
    B --> C["Semántica física/cinemática"]
    C --> D["Modelo simulable"]
```

### 2.4.1. Centro de masa e inercia no son decoración

El origen de `<inertial>` sitúa el frame en el que se expresa la inercia y, en URDF, permite desplazar el centro de masa respecto al frame del link. Si el centro de masa real está desplazado y se modela en el origen geométrico por comodidad, las respuestas angular y gravitatoria pueden cambiar.

El tensor de inercia debe ser simétrico y físicamente realizable. Los términos cruzados pueden ser cero cuando el frame está alineado con ejes principales, pero no existe una regla que permita fijarlos siempre a cero. En una práctica futura se calcularán inercias de primitivas y se compararán con mallas o modelos CAD.

### 2.4.2. Condición de coherencia geométrica

Para depurar un modelo conviene visualizar por separado:

1. frame del link;
2. geometría visual;
3. geometría de colisión;
4. centro de masa;
5. eje del joint;
6. frame padre e hijo.

Muchos errores atribuidos a Gazebo son realmente desacuerdos entre esos seis elementos.

### 2.4.3. `fixed` no significa “parte del mundo”

Un joint `fixed` elimina movimiento relativo entre dos links, pero los links siguen formando parte de un modelo que puede moverse globalmente. Un modelo estático, en cambio, pertenece a una semántica distinta de SDF. Esta diferencia es fundamental al construir escenarios.

### 💡 Ideas importantes

- El apartado **Descripción de cuerpos rígidos** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Links**, **Geometría visual y de colisión**, **Masa e inercia**, **Semántica física de un modelo**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Descripción de cuerpos rígidos** conecta Links, Geometría visual y de colisión, Masa e inercia, Semántica física de un modelo. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-3-cinematica-frames"></a>
# 3. Joints, frames y transformaciones

### 📚 Bibliografía del apartado

- [Gazebo Classic — Using a URDF in Gazebo](https://classic.gazebosim.org/tutorials?tut=ros_urdf)
- [SDFormat 1.7 specification](https://sdformat.org/spec/1.7/)
- [SDFormat roadmap / downstream support](https://sdformat.org/tutorials/developers/roadmap/)
- [xacro documentation — ROS 2 Iron](https://docs.ros.org/en/iron/p/xacro/)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Joints, frames y transformaciones"] --> B["Descripción"]
    B --> C["Semántica física/cinemática"]
    C --> D["Modelo simulable"]
```

<a id="5-joints"></a>
## 3.1. Joints

Un joint relaciona un link padre con uno hijo.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Joints"] --> B["Descripción"]
    B --> C["Semántica física/cinemática"]
    C --> D["Modelo simulable"]
```

```xml
<joint name="wheel_joint" type="continuous">
  <parent link="base_link"/>
  <child link="wheel_link"/>
  <origin xyz="0.2 0.25 0" rpy="0 0 0"/>
  <axis xyz="0 1 0"/>
  <limit effort="10" velocity="20"/>
  <dynamics damping="0.01" friction="0.0"/>
</joint>
```

Tipos principales de URDF:

| Tipo | Movimiento |
|---|---|
| `fixed` | ningún grado de libertad |
| `revolute` | rotación limitada |
| `continuous` | rotación sin límites angulares |
| `prismatic` | traslación limitada |
| `floating` | 6 DoF |
| `planar` | movimiento en un plano |

`axis` se expresa en el frame del joint. Los límites de esfuerzo y velocidad deben tener unidades coherentes: N·m y rad/s para rotación, N y m/s para traslación.

<a id="6-frames"></a>
## 3.2. Frames y transformaciones

El `origin` de un joint define la transformación desde el frame padre al frame asociado al hijo cuando la coordenada articular está en cero.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Frames y transformaciones"] --> B["Descripción"]
    B --> C["Semántica física/cinemática"]
    C --> D["Modelo simulable"]
```

```math
{^P T_C} = T(x,y,z)\,R_{RPY}(r,p,y)
```

No deben confundirse:

1. frame del link;
2. pose de la geometría visual respecto al link;
3. pose de la collision respecto al link;
4. pose del centro de masa respecto al link;
5. transformación impuesta por el joint.

`robot_state_publisher` utiliza la estructura URDF y las posiciones articulares para publicar TF. Gazebo mantiene además sus propias poses físicas. En una simulación bien configurada ambas representaciones deben ser conceptualmente coherentes, aunque procedan de mecanismos distintos.

<a id="15-frames-sdf"></a>
## 3.3. Frames y semántica de pose en SDFormat 1.7

SDFormat 1.7 introduce una semántica de frames más rica que el árbol URDF tradicional. Una pose puede expresarse respecto a un frame nombrado, y el alcance de nombres importa. Esta capacidad permite describir modelos complejos con referencias más explícitas, pero también crea errores si se mezclan sin entender:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Frames y semántica de pose en SDFormat 1.7"] --> B["Descripción"]
    B --> C["Semántica física/cinemática"]
    C --> D["Modelo simulable"]
```

- pose del modelo en el world;
- pose del link en el modelo;
- pose del visual/collision respecto al link;
- pose del joint;
- frame semántico de una pose;
- nombres *scoped*.

`relative_to` afecta a la interpretación de la pose inicial; no crea por sí solo una restricción dinámica. La dinámica posterior depende de los bodies y joints.

### 3.3.1. URDF y árbol cinemático

URDF obliga a una estructura de árbol: cada link, salvo la raíz, tiene un único joint padre. Esta estructura encaja muy bien con `robot_state_publisher`, pero es menos general que un formato de simulación completo.

Cuando Gazebo convierte URDF a SDF, debe traducir esa estructura y sus extensiones. Por eso es útil inspeccionar el SDF resultante cuando aparece un comportamiento inesperado.

### 💡 Ideas importantes

- El apartado **Joints, frames y transformaciones** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Joints**, **Frames y transformaciones**, **Frames y semántica de pose en SDFormat 1.7**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Joints, frames y transformaciones** conecta Joints, Frames y transformaciones, Frames y semántica de pose en SDFormat 1.7. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-4-interaccion-fisica"></a>
# 4. Materiales, fricción y contacto

### 📚 Bibliografía del apartado

- [Gazebo Classic — Using a URDF in Gazebo](https://classic.gazebosim.org/tutorials?tut=ros_urdf)
- [SDFormat 1.7 specification](https://sdformat.org/spec/1.7/)
- [SDFormat roadmap / downstream support](https://sdformat.org/tutorials/developers/roadmap/)
- [xacro documentation — ROS 2 Iron](https://docs.ros.org/en/iron/p/xacro/)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Materiales, fricción y contacto"] --> B["Descripción"]
    B --> C["Semántica física/cinemática"]
    C --> D["Modelo simulable"]
```

<a id="7-materiales-fisica"></a>
## 4.1. Materiales, fricción y contacto

URDF puede describir un material visual básico. Gazebo necesita además parámetros específicos para contacto y física. En URDF se introducen habitualmente mediante extensiones `<gazebo reference="...">`.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Materiales, fricción y contacto"] --> B["Descripción"]
    B --> C["Semántica física/cinemática"]
    C --> D["Modelo simulable"]
```

```xml
<gazebo reference="wheel_link">
  <material>Gazebo/Black</material>
  <mu1>1.0</mu1>
  <mu2>1.0</mu2>
  <kp>100000</kp>
  <kd>1</kd>
  <selfCollide>false</selfCollide>
  <gravity>true</gravity>
</gazebo>
```

`mu1` y `mu2` modelan fricción en dos direcciones tangenciales del contacto. Su efecto depende del motor físico y de la geometría de contacto; no existe un valor universal correcto para “una rueda”.

### 💡 Ideas importantes

- El apartado **Materiales, fricción y contacto** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Materiales, fricción y contacto**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Materiales, fricción y contacto** conecta Materiales, fricción y contacto. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-5-xacro-ingenieria"></a>
# 5. Diseño mantenible con Xacro

### 📚 Bibliografía del apartado

- [Gazebo Classic — Using a URDF in Gazebo](https://classic.gazebosim.org/tutorials?tut=ros_urdf)
- [SDFormat 1.7 specification](https://sdformat.org/spec/1.7/)
- [SDFormat roadmap / downstream support](https://sdformat.org/tutorials/developers/roadmap/)
- [xacro documentation — ROS 2 Iron](https://docs.ros.org/en/iron/p/xacro/)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Diseño mantenible con Xacro"] --> B["Descripción"]
    B --> C["Semántica física/cinemática"]
    C --> D["Modelo simulable"]
```

<a id="16-xacro-diseno"></a>
## 5.1. Xacro como herramienta de diseño

Xacro aporta propiedades, argumentos, macros, expresiones e inclusión de archivos. Su ventaja no es reducir el número de líneas por sí mismo, sino **capturar invariantes**.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Xacro como herramienta de diseño"] --> B["Descripción"]
    B --> C["Semántica física/cinemática"]
    C --> D["Modelo simulable"]
```

Una macro de rueda, por ejemplo, puede parametrizar radio, ancho, masa, posición y orientación. La macro debe representar un concepto repetible. Una macro que solo envuelve tres líneas usadas una vez añade abstracción sin beneficio.

Buenas reglas:

- propiedades para constantes del modelo;
- argumentos para decisiones de lanzamiento/configuración;
- macros para estructuras repetibles;
- archivos separados por responsabilidades;
- nombres explícitos que eviten colisiones;
- comprobar siempre el URDF expandido.

### 5.1.1. Errores que Xacro puede ocultar

La reutilización también propaga errores. Si una macro de inercia contiene una fórmula equivocada, todas las instancias estarán equivocadas. Por eso las macros físicas deben validarse con casos numéricos sencillos.

### 💡 Ideas importantes

- El apartado **Diseño mantenible con Xacro** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Xacro como herramienta de diseño**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Diseño mantenible con Xacro** conecta Xacro como herramienta de diseño. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-6-organizacion-validacion"></a>
# 6. Organización, validación y diagnóstico

### 📚 Bibliografía del apartado

- [Gazebo Classic — Using a URDF in Gazebo](https://classic.gazebosim.org/tutorials?tut=ros_urdf)
- [SDFormat 1.7 specification](https://sdformat.org/spec/1.7/)
- [SDFormat roadmap / downstream support](https://sdformat.org/tutorials/developers/roadmap/)
- [xacro documentation — ROS 2 Iron](https://docs.ros.org/en/iron/p/xacro/)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Organización, validación y diagnóstico"] --> B["Descripción"]
    B --> C["Semántica física/cinemática"]
    C --> D["Modelo simulable"]
```

<a id="12-organizacion"></a>
## 6.1. Organización recomendada

Para un robot de tamaño medio:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Organización recomendada"] --> B["Descripción"]
    B --> C["Semántica física/cinemática"]
    C --> D["Modelo simulable"]
```

```text
urdf/
├── robot.urdf.xacro
├── properties.xacro
├── materials.xacro
├── links.xacro
├── joints.xacro
├── sensors.xacro
└── gazebo.xacro
meshes/
worlds/
launch/
```

La división debe seguir responsabilidades reales, no fragmentar por fragmentar. Los nombres deben facilitar encontrar qué archivo controla cada elemento.

<a id="13-validacion"></a>
## 6.2. Validación y errores

Este subapartado desarrolla **Validación y errores** dentro del marco de descripción estructural, cinemática y física de robots y objetos. El objetivo es fijar su significado antes de utilizarlo en configuraciones, APIs o prácticas.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Validación y errores"] --> B["Descripción"]
    B --> C["Semántica física/cinemática"]
    C --> D["Modelo simulable"]
```

Comandos útiles:

```bash
xacro robot.urdf.xacro > /tmp/robot.urdf
check_urdf /tmp/robot.urdf
gz sdf -p /tmp/robot.urdf > /tmp/robot.sdf
```

Errores frecuentes:

| Error | Consecuencia |
|---|---|
| masa cero/negativa | modelo inválido o inestable |
| tensor no físico | explosión o comportamiento extraño |
| collision ausente | objeto atraviesa otros objetos |
| visual desplazado | parece que TF está mal aunque la física esté bien |
| axis incorrecto | joint gira/traslada en dirección inesperada |
| mesh con escala errónea | robot gigante o diminuto |
| `package://` no resoluble | recurso no encontrado |

> [!NOTE]
> TODO — Código: robot didáctico progresivo: caja → chasis → ruedas → joints → Xacro → propiedades Gazebo → versión SDF equivalente.

> [!NOTE]
> TODO — Imagen: RViz2 mostrando TF/RobotModel y Gazebo mostrando visual/collision del mismo robot.

### 💡 Ideas importantes

- El apartado **Organización, validación y diagnóstico** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Organización recomendada**, **Validación y errores**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Organización, validación y diagnóstico** conecta Organización recomendada, Validación y errores. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


## 📚 Bibliografía general de la hoja

- [Gazebo Classic — Using a URDF in Gazebo](https://classic.gazebosim.org/tutorials?tut=ros_urdf)
- [SDFormat 1.7 specification](https://sdformat.org/spec/1.7/)
- [SDFormat roadmap / downstream support](https://sdformat.org/tutorials/developers/roadmap/)
- [xacro documentation — ROS 2 Iron](https://docs.ros.org/en/iron/p/xacro/)
- [URDF tutorials — ROS 2](https://docs.ros.org/en/iron/Tutorials/Intermediate/URDF/URDF-Main.html)
- [Gazebo Classic — Tutorials](https://classic.gazebosim.org/tutorials)
- [gazebo_ros 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/)

## ➡️ Siguiente lectura recomendada

Continúa con **[Generación y ciclo de vida de modelos](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Generacion-y-ciclo-de-vida-de-modelos)**. La secuencia está diseñada para que los conceptos de esta hoja se utilicen inmediatamente en la siguiente.

---
[⬅️ Fundamentos de Gazebo](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Fundamentos-de-Gazebo) · [🏠 Home](https://github.com/IvanCS-Chenfu/Gazebo/wiki) · [➡️ Generación y ciclo de vida de modelos](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Generacion-y-ciclo-de-vida-de-modelos)
