<a id="inicio"></a>
# Generación y ciclo de vida de modelos

> Esta hoja no explica cómo escribir el robot, sino cómo **hacer aparecer, consultar, modificar, eliminar y volver a crear** entidades URDF/SDF dentro de Gazebo Classic.

## 📌 Ficha rápida
| Campo | Información |
|---|---|
| Nivel | Intermedio |
| Requisitos | URDF/Xacro/SDF, servicios ROS 2, launch |
| Interfaces | `gazebo_ros_factory`, `gazebo_ros_state`, `gazebo_msgs` |

<a id="antes-de-leer"></a>
## 🧭 Antes de leer esta página

**Conocimientos previos:** Descripción de modelos y conceptos básicos de servicios ROS 2.

Antes de continuar conviene tener claras estas ideas:

- Publicar TF o `robot_description` no inserta por sí solo un robot en Gazebo.
- `SpawnEntity` recibe XML URDF o SDF y una pose inicial, pero la simulación resultante depende de la validez física del modelo.
- Las entidades necesitan nombres únicos y una política clara de namespaces y frames en escenarios multi-robot.

La hoja pertenece a **creación, inserción, identificación, modificación y eliminación de entidades** y su objetivo es entender cómo un archivo de descripción se transforma en una entidad viva del world y cómo se gestiona su ciclo de vida.

<a id="indice"></a>
## 📑 Índice maestro

1. [Del XML a una entidad del world](#apartado-1-ciclo-vida)
   - 1.1. [Qué significa generar una entidad](#1-spawn)
   - 1.2. [Factory de Gazebo ROS](#2-factory)
   - 1.3. [`SpawnEntity`](#3-spawn-entity)
   - 1.4. [Pensar el spawn como una transacción](#14-transacciones-y-errores)
2. [Fuentes de descripción y launch](#apartado-2-fuentes)
   - 2.1. [URDF, Xacro y SDF como entrada](#4-formatos)
   - 2.2. [Python y C++](#5-python-cpp)
   - 2.3. [Launch y `robot_description`](#6-launch)
   - 2.4. [`robot_description`, TF y spawn son responsabilidades distintas](#13-spawn-y-robot-description)
3. [Identidad, namespaces y multi-robot](#apartado-3-identidad)
   - 3.1. [Multi-robot](#7-multirobot)
   - 3.2. [Identidad, nombres y alcance](#12-identidad-entidades)
   - 3.3. [Multi-robot: tres espacios de nombres](#15-multirobot-profundo)
4. [Estado, eliminación e inserción desde el world](#apartado-4-operaciones)
   - 4.1. [Consultar y modificar estado](#8-estado)
   - 4.2. [Eliminar y reiniciar](#9-eliminar-reset)
   - 4.3. [Generación desde el propio world](#10-world)
5. [Diagnóstico del ciclo de vida](#apartado-5-diagnostico)
   - 5.1. [Diagnóstico](#11-diagnostico)

<a id="mapa-mental-general"></a>
## 🧠 Mapa mental general de la hoja

```mermaid
flowchart LR
    SRC["Xacro / URDF / SDF"]
    XML["XML final"]
    FAC["GazeboRosFactory"]
    WORLD["World"]
    STATE["Estado"]
    DEL["Eliminar / reiniciar"]
    SRC --> XML
    XML --> FAC
    FAC --> WORLD
    WORLD --> STATE
    STATE --> DEL
```

<a id="apartado-1-ciclo-vida"></a>
# 1. Del XML a una entidad del world

### 📚 Bibliografía del apartado

- [gazebo_msgs/SpawnEntity — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_msgs/interfaces/srv/SpawnEntity.html)
- [gazebo_ros 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/)
- [gazebo_ros::GazeboRosState — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1GazeboRosState.html)
- [gazebo_ros::GazeboRosProperties — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1GazeboRosProperties.html)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Del XML a una entidad del world"] --> B["Descripción XML"]
    B --> C["Factory o world"]
    C --> D["Entidad en simulación"]
```

<a id="1-spawn"></a>
## 1.1. Qué significa generar una entidad

Hacer *spawn* significa insertar una nueva entidad en el mundo en tiempo de ejecución. Deben distinguirse dos casos:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Qué significa generar una entidad"] --> B["Descripción XML"]
    B --> C["Factory o world"]
    C --> D["Entidad en simulación"]
```

- el modelo ya aparece declarado dentro del `.world` al iniciar;
- el mundo se inicia y posteriormente una interfaz factory recibe URDF/SDF y crea una entidad.

La segunda estrategia es especialmente útil desde ROS 2 y para sistemas multi-robot.

<a id="2-factory"></a>
## 1.2. Factory de Gazebo ROS

`libgazebo_ros_factory.so` es un SystemPlugin de `gazebo_ros` que inicializa las interfaces de factory necesarias para crear y eliminar entidades desde ROS 2.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Factory de Gazebo ROS"] --> B["Descripción XML"]
    B --> C["Factory o world"]
    C --> D["Entidad en simulación"]
```

```bash
gazebo --verbose \
  -s libgazebo_ros_init.so \
  -s libgazebo_ros_factory.so
```

Comprobar:

```bash
ros2 service list | grep entity
```

<a id="3-spawn-entity"></a>
## 1.3. `SpawnEntity`

En ROS 2 Iron, `gazebo_msgs/srv/SpawnEntity` contiene:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["SpawnEntity"] --> B["Descripción XML"]
    B --> C["Factory o world"]
    C --> D["Entidad en simulación"]
```

- `name`: nombre deseado de la entidad;
- `xml`: descripción completa URDF o SDF como texto;
- `robot_namespace`: namespace aplicado a interfaces ROS asociadas;
- `initial_pose`: pose de inserción;
- `reference_frame`: frame respecto al cual se interpreta esa pose.

Ejemplo conceptual por CLI:

```bash
ros2 interface show gazebo_msgs/srv/SpawnEntity
```

No conviene memorizar la estructura: `ros2 interface show` permite verificar la interfaz instalada en el propio equipo.

<a id="14-transacciones-y-errores"></a>
## 1.4. Pensar el spawn como una transacción

Una aplicación robusta debe distinguir:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Pensar el spawn como una transacción"] --> B["Descripción XML"]
    B --> C["Factory o world"]
    C --> D["Entidad en simulación"]
```

1. preparar XML;
2. validar que no está vacío;
3. comprobar que el servicio existe;
4. enviar petición;
5. comprobar `success`;
6. registrar `status_message`;
7. verificar que la entidad aparece;
8. solo entonces iniciar componentes dependientes.

Esta secuencia evita que un launch continúe como si el robot existiera después de un fallo.

### 1.4.1. Reinicio de experimentos

Para experimentos repetibles hay dos estrategias:

- reiniciar todo el world;
- eliminar y recrear entidades seleccionadas.

No son equivalentes. Reiniciar el world puede restablecer tiempo, plugins y estados globales; eliminar una entidad mantiene el resto del escenario. La práctica futura deberá documentar qué estrategia utiliza.

### 💡 Ideas importantes

- El apartado **Del XML a una entidad del world** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Qué significa generar una entidad**, **Factory de Gazebo ROS**, **`SpawnEntity`**, **Pensar el spawn como una transacción**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Del XML a una entidad del world** conecta Qué significa generar una entidad, Factory de Gazebo ROS, `SpawnEntity`, Pensar el spawn como una transacción. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-2-fuentes"></a>
# 2. Fuentes de descripción y launch

### 📚 Bibliografía del apartado

- [gazebo_msgs/SpawnEntity — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_msgs/interfaces/srv/SpawnEntity.html)
- [gazebo_ros 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/)
- [gazebo_ros::GazeboRosState — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1GazeboRosState.html)
- [gazebo_ros::GazeboRosProperties — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1GazeboRosProperties.html)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Fuentes de descripción y launch"] --> B["Descripción XML"]
    B --> C["Factory o world"]
    C --> D["Entidad en simulación"]
```

<a id="4-formatos"></a>
## 2.1. URDF, Xacro y SDF como entrada

`SpawnEntity` recibe XML, no una “ruta de archivo”. Un nodo puede:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["URDF, Xacro y SDF como entrada"] --> B["Descripción XML"]
    B --> C["Factory o world"]
    C --> D["Entidad en simulación"]
```

1. abrir un `.urdf` y cargar su contenido;
2. ejecutar Xacro y usar la salida URDF;
3. abrir directamente un `.sdf`;
4. obtener el XML desde `robot_description`.

Xacro debe procesarse **antes** de enviar la petición.

```bash
xacro robot.urdf.xacro > /tmp/robot.urdf
```

<a id="5-python-cpp"></a>
## 2.2. Python y C++

El flujo será equivalente en ambos lenguajes cuando se cree el código definitivo:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Python y C++"] --> B["Descripción XML"]
    B --> C["Factory o world"]
    C --> D["Entidad en simulación"]
```

```text
obtener XML → esperar /spawn_entity → construir request → enviar → comprobar response
```

C++ utiliza `rclcpp` y `gazebo_msgs::srv::SpawnEntity`; Python utiliza `rclpy` y `gazebo_msgs.srv.SpawnEntity`.

> [!NOTE]
> TODO — Código: cliente C++ y cliente Python funcionalmente equivalentes que procesen el mismo Xacro y generen el mismo robot en la misma pose.

<a id="6-launch"></a>
## 2.3. Launch y `robot_description`

Un launch reproducible puede iniciar:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Launch y robot_description"] --> B["Descripción XML"]
    B --> C["Factory o world"]
    C --> D["Entidad en simulación"]
```

1. Gazebo con plugins ROS;
2. `robot_state_publisher` con `robot_description`;
3. el proceso o nodo de spawn;
4. opcionalmente RViz2.

Fragmento conceptual:

```python
robot_description = Command(['xacro ', xacro_file])
```

`robot_state_publisher` no “crea” el robot en Gazebo. Publica la estructura cinemática/TF a partir del URDF. El spawn y TF son responsabilidades distintas aunque normalmente se inicien juntos.

> Para launch, nodos y parámetros consultar la [wiki de ROS 2](https://github.com/IvanCS-Chenfu/ROS2/wiki).

<a id="13-spawn-y-robot-description"></a>
## 2.4. `robot_description`, TF y spawn son responsabilidades distintas

En ROS 2 es frecuente procesar Xacro y cargar el XML en el parámetro `robot_description`. `robot_state_publisher` usa esa descripción, junto con estados articulares, para publicar transformaciones.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["robot_description, TF y spawn son responsabilidades distintas"] --> B["Descripción XML"]
    B --> C["Factory o world"]
    C --> D["Entidad en simulación"]
```

Nada de eso crea necesariamente un objeto físico en Gazebo. La cadena correcta debe entenderse como dos ramas que pueden compartir la misma descripción:

```text
Xacro / URDF
   ├── robot_state_publisher → TF
   └── SpawnEntity / world → entidad Gazebo
```

Que ambas ramas usen el mismo XML ayuda a mantener coherencia, pero siguen siendo sistemas diferentes.

### 2.4.1. Estado inicial

`initial_pose` expresa la pose inicial del objeto respecto al `reference_frame`. Si este frame es vacío, `world` o `map`, el servicio usa el frame de mundo de Gazebo según la definición de la interfaz. Un frame de referencia inexistente debe producir error.

La pose inicial no equivale a una trayectoria. Después del spawn, gravedad, contactos, joints y plugins pueden cambiar el estado inmediatamente.

### 💡 Ideas importantes

- El apartado **Fuentes de descripción y launch** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**URDF, Xacro y SDF como entrada**, **Python y C++**, **Launch y `robot_description`**, **`robot_description`, TF y spawn son responsabilidades distintas**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Fuentes de descripción y launch** conecta URDF, Xacro y SDF como entrada, Python y C++, Launch y `robot_description`, `robot_description`, TF y spawn son responsabilidades distintas. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-3-identidad"></a>
# 3. Identidad, namespaces y multi-robot

### 📚 Bibliografía del apartado

- [gazebo_msgs/SpawnEntity — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_msgs/interfaces/srv/SpawnEntity.html)
- [gazebo_ros 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/)
- [gazebo_ros::GazeboRosState — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1GazeboRosState.html)
- [gazebo_ros::GazeboRosProperties — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1GazeboRosProperties.html)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Identidad, namespaces y multi-robot"] --> B["Descripción XML"]
    B --> C["Factory o world"]
    C --> D["Entidad en simulación"]
```

<a id="7-multirobot"></a>
## 3.1. Multi-robot

Cada instancia debe resolver correctamente:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Multi-robot"] --> B["Descripción XML"]
    B --> C["Factory o world"]
    C --> D["Entidad en simulación"]
```

- nombre de entidad único en Gazebo;
- namespace ROS 2;
- nombres de tópicos y servicios;
- TF y posibles prefijos de frame;
- pose inicial;
- parámetros propios.

Un error frecuente es cambiar solo `robot_namespace` y olvidar que nombres de entidades, frames o plugins pueden seguir colisionando.

> [!NOTE]
> TODO — Código: lanzar dos robots idénticos en `(0,0)` y `(2,0)` con namespaces independientes.

<a id="12-identidad-entidades"></a>
## 3.2. Identidad, nombres y alcance

Una entidad insertada en Gazebo necesita una identidad dentro del world. El campo `name` de `SpawnEntity` y los nombres internos de modelos, links y joints no deben tratarse como simples etiquetas: son parte de cómo otras APIs localizan objetos.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Identidad, nombres y alcance"] --> B["Descripción XML"]
    B --> C["Factory o world"]
    C --> D["Entidad en simulación"]
```

En escenarios con varias instancias, el problema aparece rápidamente:

```text
robot
robot
robot
```

no es una estrategia válida. Se necesita una política, por ejemplo `robot_1`, `robot_2`, etc. A nivel ROS, cada instancia puede además tener un namespace. Ambos mecanismos resuelven problemas relacionados pero diferentes: el nombre de Gazebo identifica una entidad del simulador; el namespace organiza interfaces ROS.

### 3.2.1. Nombres scoped

Las APIs de Gazebo pueden utilizar nombres con alcance para distinguir elementos internos, por ejemplo un link dentro de un modelo. La forma exacta debe verificarse en la API usada, pero conceptualmente conviene pensar:

```text
world
└── robot_1
    ├── base_link
    └── wheel_link
```

La misma palabra `base_link` puede existir dentro de varios modelos siempre que el contexto de búsqueda sea correcto.

<a id="15-multirobot-profundo"></a>
## 3.3. Multi-robot: tres espacios de nombres

En un sistema multi-robot conviene separar mentalmente:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Multi-robot: tres espacios de nombres"] --> B["Descripción XML"]
    B --> C["Factory o world"]
    C --> D["Entidad en simulación"]
```

| Espacio | Ejemplo | Evita |
|---|---|---|
| entidad Gazebo | `robot_2` | choque de nombres del simulador |
| namespace ROS | `/robot_2/...` | choque de topics/services |
| frames TF | `robot_2/base_link` o política equivalente | choque de frames |

Una decisión incoherente entre las tres capas es una causa frecuente de sistemas donde Gazebo contiene varios robots pero ROS solo puede distinguir uno.

> [!NOTE]
> TODO — Código: launch que cree dos instancias del mismo Xacro con nombres, namespaces y frames independientes y que compruebe automáticamente que ambas existen.

### 💡 Ideas importantes

- El apartado **Identidad, namespaces y multi-robot** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Multi-robot**, **Identidad, nombres y alcance**, **Multi-robot: tres espacios de nombres**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Identidad, namespaces y multi-robot** conecta Multi-robot, Identidad, nombres y alcance, Multi-robot: tres espacios de nombres. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-4-operaciones"></a>
# 4. Estado, eliminación e inserción desde el world

### 📚 Bibliografía del apartado

- [gazebo_msgs/SpawnEntity — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_msgs/interfaces/srv/SpawnEntity.html)
- [gazebo_ros 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/)
- [gazebo_ros::GazeboRosState — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1GazeboRosState.html)
- [gazebo_ros::GazeboRosProperties — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1GazeboRosProperties.html)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Estado, eliminación e inserción desde el world"] --> B["Descripción XML"]
    B --> C["Factory o world"]
    C --> D["Entidad en simulación"]
```

<a id="8-estado"></a>
## 4.1. Consultar y modificar estado

El plugin de estado de `gazebo_ros` proporciona servicios para consultar/modificar pose y velocidad de entidades. En Iron existe `GetEntityState` / `SetEntityState`; interfaces antiguas como `GetLinkState` se mantienen principalmente por compatibilidad.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Consultar y modificar estado"] --> B["Descripción XML"]
    B --> C["Factory o world"]
    C --> D["Entidad en simulación"]
```

```bash
ros2 interface show gazebo_msgs/srv/GetEntityState
ros2 interface show gazebo_msgs/srv/SetEntityState
```

Modificar directamente pose o velocidad no equivale a aplicar una fuerza. La diferencia física se estudia en [Actuadores](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Actuadores).

<a id="9-eliminar-reset"></a>
## 4.2. Eliminar y reiniciar

El ciclo de vida práctico incluye:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Eliminar y reiniciar"] --> B["Descripción XML"]
    B --> C["Factory o world"]
    C --> D["Entidad en simulación"]
```

- eliminar entidad;
- reiniciar mundo;
- reiniciar tiempo/estado según la operación disponible;
- volver a crear una entidad con nuevas condiciones iniciales.

Antes de automatizar, inspeccionar siempre los servicios presentes:

```bash
ros2 service list
ros2 service type /delete_entity
```

<a id="10-world"></a>
## 4.3. Generación desde el propio world

Para escenarios estáticos o reproducibles, incluir un modelo desde SDF puede ser preferible a spawnearlo dinámicamente:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Generación desde el propio world"] --> B["Descripción XML"]
    B --> C["Factory o world"]
    C --> D["Entidad en simulación"]
```

```xml
<include>
  <uri>model://mi_robot</uri>
  <pose>1 0 0 0 0 0</pose>
</include>
```

La elección depende de si la entidad forma parte fija del escenario o se gestiona dinámicamente desde un sistema externo.

### 💡 Ideas importantes

- El apartado **Estado, eliminación e inserción desde el world** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Consultar y modificar estado**, **Eliminar y reiniciar**, **Generación desde el propio world**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Estado, eliminación e inserción desde el world** conecta Consultar y modificar estado, Eliminar y reiniciar, Generación desde el propio world. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-5-diagnostico"></a>
# 5. Diagnóstico del ciclo de vida

### 📚 Bibliografía del apartado

- [gazebo_msgs/SpawnEntity — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_msgs/interfaces/srv/SpawnEntity.html)
- [gazebo_ros 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/)
- [gazebo_ros::GazeboRosState — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1GazeboRosState.html)
- [gazebo_ros::GazeboRosProperties — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1GazeboRosProperties.html)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Diagnóstico del ciclo de vida"] --> B["Descripción XML"]
    B --> C["Factory o world"]
    C --> D["Entidad en simulación"]
```

<a id="11-diagnostico"></a>
## 5.1. Diagnóstico

Este subapartado desarrolla **Diagnóstico** dentro del marco de creación, inserción, identificación, modificación y eliminación de entidades. El objetivo es fijar su significado antes de utilizarlo en configuraciones, APIs o prácticas.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Diagnóstico"] --> B["Descripción XML"]
    B --> C["Factory o world"]
    C --> D["Entidad en simulación"]
```

| Síntoma | Comprobación |
|---|---|
| `/spawn_entity` no existe | ¿se cargó factory? |
| XML vacío | ejecutar Xacro manualmente |
| entidad ya existe | cambiar `name` o eliminar anterior |
| pose inesperada | revisar `reference_frame` |
| TF correcto pero robot no aparece | TF no equivale a spawn |
| robot aparece y cae/explota | validar inercia/collision |

> [!NOTE]
> TODO — Imagen: Gazebo vacío y la misma escena después de spawnear dos instancias del robot.

### 💡 Ideas importantes

- El apartado **Diagnóstico del ciclo de vida** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Diagnóstico**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Diagnóstico del ciclo de vida** conecta Diagnóstico. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


## 📚 Bibliografía general de la hoja

- [gazebo_msgs/SpawnEntity — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_msgs/interfaces/srv/SpawnEntity.html)
- [gazebo_ros 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/)
- [gazebo_ros::GazeboRosState — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1GazeboRosState.html)
- [gazebo_ros::GazeboRosProperties — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1GazeboRosProperties.html)
- [Gazebo Classic — Using a URDF in Gazebo](https://classic.gazebosim.org/tutorials?tut=ros_urdf)
- [Gazebo Classic — Tutorials](https://classic.gazebosim.org/tutorials)
- [SDFormat 1.7 specification](https://sdformat.org/spec/1.7/)

## ➡️ Siguiente lectura recomendada

Continúa con **[Comunicación Gazebo ↔ ROS 2](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Comunicacion-Gazebo-ROS2)**. La secuencia está diseñada para que los conceptos de esta hoja se utilicen inmediatamente en la siguiente.

---
[⬅️ URDF, Xacro y SDF](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Descripcion-de-modelos-URDF-Xacro-y-SDF) · [🏠 Home](https://github.com/IvanCS-Chenfu/Gazebo/wiki) · [➡️ Comunicación Gazebo ↔ ROS 2](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Comunicacion-Gazebo-ROS2)
