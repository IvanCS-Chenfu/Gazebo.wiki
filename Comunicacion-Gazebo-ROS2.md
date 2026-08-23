<a id="inicio"></a>
# Comunicación Gazebo Classic ↔ ROS 2

> Explicación profunda de la frontera entre la comunicación nativa de Gazebo Classic y el grafo ROS 2. En este repositorio **no se usa `ros_gz_bridge` como mecanismo principal**, porque ese puente pertenece al ecosistema Gazebo moderno. Para Gazebo Classic se utiliza `gazebo_ros_pkgs`.

## 📌 Ficha rápida
| Campo | Información |
|---|---|
| Nivel | Intermedio → Avanzado |
| Capas | Gazebo Transport, gazebo_ros, gazebo_msgs, gazebo_plugins, ROS 2 DDS |
| Objetivo | saber de dónde sale cada topic/service y cómo depurarlo |

<a id="antes-de-leer"></a>
## 🧭 Antes de leer esta página

**Conocimientos previos:** Fundamentos de Gazebo y fundamentos de nodos, topics, services, QoS, namespaces y TF de ROS 2.

Antes de continuar conviene tener claras estas ideas:

- Gazebo Transport y ROS 2 son grafos de comunicación diferentes.
- `gazebo_ros_pkgs` integra ambos mundos mediante plugins, mensajes, servicios y nodos embebidos.
- ROS 2 se abstrae mediante RMW; no debe reducirse conceptualmente a “ROS 2 = DDS”.

La hoja pertenece a **frontera entre Gazebo Transport y el grafo ROS 2** y su objetivo es explicar cómo plugins y utilidades exponen datos y acciones de Gazebo en ROS 2 sin confundir los dos middleware.

<a id="indice"></a>
## 📑 Índice maestro

1. [Dos grafos de comunicación y su frontera](#apartado-1-dos-grafos)
   - 1.1. [Dos sistemas de comunicación](#1-dos-sistemas)
   - 1.2. [Gazebo Transport](#2-gazebo-transport)
   - 1.3. [ROS 2](#3-ros2)
   - 1.4. [`gazebo_ros_pkgs`](#4-gazebo-ros-pkgs)
   - 1.5. [La frontera arquitectónica Gazebo–ROS](#16-frontera-arquitectonica)
2. [Nodos ROS embebidos, inicialización y concurrencia](#apartado-2-nodos-embebidos)
   - 2.1. [`gazebo_ros::Node`](#5-node)
   - 2.2. [Inicialización ROS dentro de Gazebo](#6-init)
   - 2.3. [Ejecutores, callbacks y concurrencia](#17-ejecutores-hilos)
3. [Interfaces de datos y control](#apartado-3-interfaces)
   - 3.1. [`gazebo_msgs`](#7-gazebo-msgs)
   - 3.2. [Servicios de mundo y entidades](#8-servicios)
   - 3.3. [Tópicos y sensores](#9-topics)
4. [Tiempo, namespaces, QoS, TF y multi-robot](#apartado-4-semantica-ros)
   - 4.1. [`/clock` y `use_sim_time`](#10-clock)
   - 4.2. [Namespaces y remappings](#11-namespaces)
   - 4.3. [QoS](#12-qos)
   - 4.4. [TF](#13-tf)
   - 4.5. [Multi-robot](#14-multirobot)
   - 4.6. [Tiempo simulado y QoS como parte de la semántica](#18-tiempo-y-qos)
5. [Diagnóstico y contexto de migración](#apartado-5-diagnostico-migracion)
   - 5.1. [Diagnóstico sistemático](#15-debug)
   - 5.2. [Contexto de la futura migración](#19-migracion-contexto)

<a id="mapa-mental-general"></a>
## 🧠 Mapa mental general de la hoja

```mermaid
flowchart LR
    GZ["Gazebo Classic"]
    GT["Gazebo Transport"]
    PL["Plugin gazebo_ros"]
    NODE["gazebo_ros::Node"]
    ROS["Grafo ROS 2"]
    APP["Nodo externo"]
    GZ --> GT
    GZ --> PL
    PL --> NODE
    NODE --> ROS
    ROS --> APP
```

<a id="apartado-1-dos-grafos"></a>
# 1. Dos grafos de comunicación y su frontera

### 📚 Bibliografía del apartado

- [Gazebo Classic — ROS 2 overview](https://classic.gazebosim.org/tutorials?tut=ros2_overview)
- [gazebo_ros 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/)
- [gazebo_ros::Node — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1Node.html)
- [gazebo_ros::Executor — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1Executor.html)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Dos grafos de comunicación y su frontera"] --> B["Interfaz de Gazebo"]
    B --> C["Adaptación / nodo ROS"]
    C --> D["Consumidor ROS 2"]
```

<a id="1-dos-sistemas"></a>
## 1.1. Dos sistemas de comunicación

Gazebo Classic puede funcionar sin ROS 2 y ROS 2 puede funcionar sin Gazebo. Cuando ambos se conectan existen dos grafos conceptualmente diferentes:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Dos sistemas de comunicación"] --> B["Interfaz de Gazebo"]
    B --> C["Adaptación / nodo ROS"]
    C --> D["Consumidor ROS 2"]
```

```mermaid
flowchart LR
    GZ["Gazebo Transport"] <--> SIM["gzserver / plugins"]
    SIM <--> GR["gazebo_ros / gazebo_plugins"]
    GR <--> ROS["ROS 2 topics · services · params"]
    ROS <--> APP["Nodos del usuario / RViz2"]
```

Esto es esencial para depurar. Un dato puede existir dentro de Gazebo y no estar publicado en ROS 2 si ningún plugin crea esa interfaz.

<a id="2-gazebo-transport"></a>
## 1.2. Gazebo Transport

Gazebo Transport utiliza mensajes Protobuf y un master para descubrimiento. Permite que procesos de Gazebo intercambien estado y comandos.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Gazebo Transport"] --> B["Interfaz de Gazebo"]
    B --> C["Adaptación / nodo ROS"]
    C --> D["Consumidor ROS 2"]
```

```bash
gz topic -l
gz topic -i /gazebo/default/pose/info
```

Los nombres exactos dependen del mundo y versión. Esta capa se utiliza para comprender Gazebo por sí mismo; la mayor parte del código ROS 2 de este repositorio interactuará mediante `gazebo_ros_pkgs`.

<a id="3-ros2"></a>
## 1.3. ROS 2

ROS 2 aporta nodos, tópicos, servicios, parámetros, acciones, TF y QoS sobre un middleware DDS/RMW. Esta wiki asume que esos conceptos ya se han estudiado en la [wiki de ROS 2](https://github.com/IvanCS-Chenfu/ROS2/wiki).

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["ROS 2"] --> B["Interfaz de Gazebo"]
    B --> C["Adaptación / nodo ROS"]
    C --> D["Consumidor ROS 2"]
```

Comandos de introspección especialmente útiles:

```bash
ros2 node list
ros2 topic list -t
ros2 service list -t
ros2 interface show gazebo_msgs/srv/SpawnEntity
ros2 topic info -v <topic>
```

<a id="4-gazebo-ros-pkgs"></a>
## 1.4. `gazebo_ros_pkgs`

El metapaquete contiene cuatro piezas conceptuales:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["gazebo_ros_pkgs"] --> B["Interfaz de Gazebo"]
    B --> C["Adaptación / nodo ROS"]
    C --> D["Consumidor ROS 2"]
```

| Componente | Papel |
|---|---|
| `gazebo_dev` | desarrollo contra Gazebo |
| `gazebo_msgs` | tipos ROS 2 específicos de Gazebo |
| `gazebo_ros` | inicialización, Node, conversiones, factory, estado, propiedades |
| `gazebo_plugins` | plugins listos que exponen sensores/funciones a ROS 2 |

`gazebo_ros` no es un “bridge universal” que replique automáticamente todos los topics de Gazebo. Cada plugin decide qué interfaz ROS 2 crea y cómo traduce los datos.

<a id="16-frontera-arquitectonica"></a>
## 1.5. La frontera arquitectónica Gazebo–ROS

Una integración limpia trata Gazebo como productor y consumidor de **estado simulado**, y ROS 2 como infraestructura donde viven algoritmos externos, herramientas y aplicaciones robóticas. El plugin es una frontera: traduce tipos, nombres, tiempo y políticas de comunicación.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["La frontera arquitectónica Gazebo–ROS"] --> B["Interfaz de Gazebo"]
    B --> C["Adaptación / nodo ROS"]
    C --> D["Consumidor ROS 2"]
```

Esto ayuda a decidir dónde colocar lógica.

Un plugin debería contener lógica que necesita proximidad al ciclo del simulador, acceso directo a su API o una interfaz eficiente. Un nodo ROS externo es preferible cuando la lógica no necesita ejecutarse dentro del proceso de Gazebo, porque queda mejor aislado y es más fácil de probar.

### 1.5.1. Coste de acoplarse al proceso

Un fallo grave dentro de un plugin puede detener `gzserver`. Un nodo externo puede fallar sin destruir necesariamente la simulación. Esta diferencia convierte el aislamiento de procesos en una decisión de arquitectura, no solo de estilo.

### 1.5.2. Traducción de tipos

La integración debe resolver conversiones entre:

- tipos matemáticos de Gazebo / Ignition Math;
- mensajes internos de Gazebo cuando se use Transport;
- mensajes ROS 2;
- convenciones de frames y unidades.

Nunca debe asumirse que dos estructuras llamadas “Pose” tienen automáticamente la misma semántica.

### 💡 Ideas importantes

- El apartado **Dos grafos de comunicación y su frontera** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Dos sistemas de comunicación**, **Gazebo Transport**, **ROS 2**, **`gazebo_ros_pkgs`**, **La frontera arquitectónica Gazebo–ROS**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Dos grafos de comunicación y su frontera** conecta Dos sistemas de comunicación, Gazebo Transport, ROS 2, `gazebo_ros_pkgs`, La frontera arquitectónica Gazebo–ROS. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-2-nodos-embebidos"></a>
# 2. Nodos ROS embebidos, inicialización y concurrencia

### 📚 Bibliografía del apartado

- [Gazebo Classic — ROS 2 overview](https://classic.gazebosim.org/tutorials?tut=ros2_overview)
- [gazebo_ros 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/)
- [gazebo_ros::Node — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1Node.html)
- [gazebo_ros::Executor — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1Executor.html)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Nodos ROS embebidos, inicialización y concurrencia"] --> B["Interfaz de Gazebo"]
    B --> C["Adaptación / nodo ROS"]
    C --> D["Consumidor ROS 2"]
```

<a id="5-node"></a>
## 2.1. `gazebo_ros::Node`

Los plugins C++ que hablan ROS 2 pueden obtener un nodo mediante `gazebo_ros::Node`. Esta clase hereda de `rclcpp::Node` y gestiona un executor compartido por plugins.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["gazebo_ros::Node"] --> B["Interfaz de Gazebo"]
    B --> C["Adaptación / nodo ROS"]
    C --> D["Consumidor ROS 2"]
```

Fragmento conceptual:

```cpp
auto node = gazebo_ros::Node::Get(_sdf);
```

La configuración SDF del plugin puede definir namespace, remappings, parámetros y QoS:

```xml
<plugin name="mi_plugin" filename="libmi_plugin.so">
  <ros>
    <namespace>/robot1</namespace>
    <remapping>estado:=telemetria</remapping>
  </ros>
</plugin>
```

<a id="6-init"></a>
## 2.2. Inicialización ROS dentro de Gazebo

`libgazebo_ros_init.so` inicializa el soporte ROS necesario. `libgazebo_ros_factory.so` añade además la factory de entidades. Algunos launch oficiales cargan estos componentes automáticamente.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Inicialización ROS dentro de Gazebo"] --> B["Interfaz de Gazebo"]
    B --> C["Adaptación / nodo ROS"]
    C --> D["Consumidor ROS 2"]
```

```bash
gazebo -s libgazebo_ros_init.so -s libgazebo_ros_factory.so
```

No debe asumirse que abrir `gazebo` sin plugins crea `/spawn_entity`, `/clock` u otras interfaces ROS.

<a id="17-ejecutores-hilos"></a>
## 2.3. Ejecutores, callbacks y concurrencia

`gazebo_ros::Node` deriva de `rclcpp::Node` y las instancias se integran con un executor compartido. La documentación de Iron describe un executor multihilo que ejecuta eventos en un hilo separado.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Ejecutores, callbacks y concurrencia"] --> B["Interfaz de Gazebo"]
    B --> C["Adaptación / nodo ROS"]
    C --> D["Consumidor ROS 2"]
```

Esto significa que un callback ROS y un callback de actualización de Gazebo pueden ejecutarse concurrentemente. Si ambos leen o escriben la misma variable, existe una condición de carrera salvo que el diseño lo evite.

Una arquitectura frecuente es:

```text
callback ROS
   ↓
actualiza comando protegido / atómico
   ↓
callback de simulación
   ↓
consume último comando
   ↓
modifica Gazebo
```

Así la API física se utiliza desde el contexto de actualización mientras ROS se limita a entregar comandos.

### 2.3.1. No bloquear

Operaciones de red, esperas, procesamiento de visión pesado o acceso a disco no deben introducirse sin análisis en el callback que controla la simulación. Un bloqueo puede reducir el RTF o congelar el servidor.

### 💡 Ideas importantes

- El apartado **Nodos ROS embebidos, inicialización y concurrencia** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**`gazebo_ros::Node`**, **Inicialización ROS dentro de Gazebo**, **Ejecutores, callbacks y concurrencia**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Nodos ROS embebidos, inicialización y concurrencia** conecta `gazebo_ros::Node`, Inicialización ROS dentro de Gazebo, Ejecutores, callbacks y concurrencia. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-3-interfaces"></a>
# 3. Interfaces de datos y control

### 📚 Bibliografía del apartado

- [Gazebo Classic — ROS 2 overview](https://classic.gazebosim.org/tutorials?tut=ros2_overview)
- [gazebo_ros 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/)
- [gazebo_ros::Node — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1Node.html)
- [gazebo_ros::Executor — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1Executor.html)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Interfaces de datos y control"] --> B["Interfaz de Gazebo"]
    B --> C["Adaptación / nodo ROS"]
    C --> D["Consumidor ROS 2"]
```

<a id="7-gazebo-msgs"></a>
## 3.1. `gazebo_msgs`

`gazebo_msgs` contiene interfaces específicas de Gazebo. Para esta wiki interesan especialmente familias relacionadas con:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["gazebo_msgs"] --> B["Interfaz de Gazebo"]
    B --> C["Adaptación / nodo ROS"]
    C --> D["Consumidor ROS 2"]
```

- entidades y modelos;
- links y joints;
- propiedades de mundo;
- aplicación de wrench;
- spawn/delete;
- estado y propiedades físicas.

Siempre se verificará la versión instalada:

```bash
ros2 interface list | grep gazebo_msgs
ros2 interface show gazebo_msgs/srv/GetEntityState
```

Interfaces antiguas pueden aparecer marcadas como deprecated pero mantenerse por compatibilidad con ROS 1 bridge. La documentación nueva prioriza las interfaces recomendadas en Iron.

<a id="8-servicios"></a>
## 3.2. Servicios de mundo y entidades

Ejemplos conceptuales de operaciones disponibles según los plugins cargados:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Servicios de mundo y entidades"] --> B["Interfaz de Gazebo"]
    B --> C["Adaptación / nodo ROS"]
    C --> D["Consumidor ROS 2"]
```

| Operación | Interfaz típica |
|---|---|
| crear entidad | `SpawnEntity` |
| eliminar entidad | `DeleteEntity` |
| leer pose/velocidad | `GetEntityState` |
| fijar pose/velocidad | `SetEntityState` |
| leer propiedades de modelo | `GetModelProperties` |
| leer propiedades de link | `GetLinkProperties` |
| aplicar fuerza/torque | `ApplyLinkWrench` |

La presencia del tipo de mensaje en el sistema no implica que exista el servicio en ejecución: también debe estar cargado el plugin servidor correspondiente.

<a id="9-topics"></a>
## 3.3. Tópicos y sensores

Los plugins de sensores pueden convertir una medición de Gazebo a mensajes ROS 2 como `sensor_msgs/Image`, `LaserScan`, `PointCloud2`, `Imu`, etc. El plugin define:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Tópicos y sensores"] --> B["Interfaz de Gazebo"]
    B --> C["Adaptación / nodo ROS"]
    C --> D["Consumidor ROS 2"]
```

- nombre de tópico;
- frame del mensaje;
- frecuencia efectiva;
- QoS;
- posibles remappings.

La teoría de cada sensor está en [Explicación de sensores](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Explicacion-de-sensores) y su implementación en [Sensores en Gazebo](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Sensores-en-Gazebo).

### 💡 Ideas importantes

- El apartado **Interfaces de datos y control** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**`gazebo_msgs`**, **Servicios de mundo y entidades**, **Tópicos y sensores**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Interfaces de datos y control** conecta `gazebo_msgs`, Servicios de mundo y entidades, Tópicos y sensores. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-4-semantica-ros"></a>
# 4. Tiempo, namespaces, QoS, TF y multi-robot

### 📚 Bibliografía del apartado

- [Gazebo Classic — ROS 2 overview](https://classic.gazebosim.org/tutorials?tut=ros2_overview)
- [gazebo_ros 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/)
- [gazebo_ros::Node — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1Node.html)
- [gazebo_ros::Executor — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1Executor.html)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Tiempo, namespaces, QoS, TF y multi-robot"] --> B["Interfaz de Gazebo"]
    B --> C["Adaptación / nodo ROS"]
    C --> D["Consumidor ROS 2"]
```

<a id="10-clock"></a>
## 4.1. `/clock` y `use_sim_time`

Cuando Gazebo publica `/clock`, un nodo ROS 2 puede utilizar ese reloj:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["/clock y use_sim_time"] --> B["Interfaz de Gazebo"]
    B --> C["Adaptación / nodo ROS"]
    C --> D["Consumidor ROS 2"]
```

```bash
ros2 topic echo /clock
ros2 param set /mi_nodo use_sim_time true
```

Si un algoritmo usa wall time mientras los sensores llevan simulation time, las marcas temporales dejan de representar la misma evolución. Esto es crítico en filtros, SLAM, navegación y sincronización de sensores.

<a id="11-namespaces"></a>
## 4.2. Namespaces y remappings

Los namespaces permiten ejecutar varias instancias sin colisiones de nombres. Deben coordinarse entre:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Namespaces y remappings"] --> B["Interfaz de Gazebo"]
    B --> C["Adaptación / nodo ROS"]
    C --> D["Consumidor ROS 2"]
```

- nombre de modelo en Gazebo;
- namespace del plugin ROS;
- tópicos y servicios;
- `robot_namespace` al hacer spawn;
- frames TF.

Un tópico absoluto (`/camera/image`) ignora el namespace del nodo, mientras que uno relativo puede heredarlo. Evitar nombres absolutos dentro de modelos reutilizables facilita multi-robot.

<a id="12-qos"></a>
## 4.3. QoS

ROS 2 permite políticas de reliability, durability, history y depth. Los sensores de alta frecuencia suelen preferir perfiles equivalentes a datos de sensor; servicios requieren compatibilidad diferente.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["QoS"] --> B["Interfaz de Gazebo"]
    B --> C["Adaptación / nodo ROS"]
    C --> D["Consumidor ROS 2"]
```

Diagnóstico:

```bash
ros2 topic info -v /robot1/scan
```

Si existe publisher y subscriber pero no llegan datos, comparar QoS es una de las primeras comprobaciones.

<a id="13-tf"></a>
## 4.4. TF

TF describe relaciones entre frames ROS. No sustituye al estado físico interno de Gazebo. Un patrón habitual es:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["TF"] --> B["Interfaz de Gazebo"]
    B --> C["Adaptación / nodo ROS"]
    C --> D["Consumidor ROS 2"]
```

```text
URDF/Xacro → robot_state_publisher → /tf y /tf_static
Gazebo → sensores/estado físico → mensajes ROS con frame_id
```

Los nombres de `frame_id` de sensores deben ser compatibles con el árbol TF para visualizarlos correctamente en RViz2.

<a id="14-multirobot"></a>
## 4.5. Multi-robot

Una arquitectura robusta replica el mismo modelo con parámetros:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Multi-robot"] --> B["Interfaz de Gazebo"]
    B --> C["Adaptación / nodo ROS"]
    C --> D["Consumidor ROS 2"]
```

```text
/robot1/...    frames robot1_...
/robot2/...    frames robot2_...
```

La estrategia exacta de frames se documentará en el ejemplo completo para evitar dobles prefijos o frames inexistentes.

<a id="18-tiempo-y-qos"></a>
## 4.6. Tiempo simulado y QoS como parte de la semántica

`/clock` permite que nodos ROS 2 sigan el tiempo de simulación. Esto es esencial para pausas, reproducción y simulaciones más lentas o rápidas que tiempo real. Un nodo que usa wall time para integrar mientras sus datos tienen timestamps simulados mezcla dos relojes.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Tiempo simulado y QoS como parte de la semántica"] --> B["Interfaz de Gazebo"]
    B --> C["Adaptación / nodo ROS"]
    C --> D["Consumidor ROS 2"]
```

QoS también es semántica. Un sensor de alta frecuencia puede preferir políticas distintas a un estado de configuración. Si publisher y subscriber usan QoS incompatibles, “el tópico existe” pero no hay comunicación útil.

### 4.6.1. Diagnóstico por capas

El diagnóstico debe seguir la arquitectura:

```text
¿existe la entidad?
        ↓
¿está cargado el plugin?
        ↓
¿existe el nodo?
        ↓
¿existe la interfaz?
        ↓
¿coinciden tipo y QoS?
        ↓
¿coinciden namespace y remap?
        ↓
¿coinciden tiempo y frames?
        ↓
¿el dato tiene sentido?
```

Esta secuencia evita intentar arreglar TF cuando en realidad el plugin nunca se cargó.

### 💡 Ideas importantes

- El apartado **Tiempo, namespaces, QoS, TF y multi-robot** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**`/clock` y `use_sim_time`**, **Namespaces y remappings**, **QoS**, **TF**, **Multi-robot**, **Tiempo simulado y QoS como parte de la semántica**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Tiempo, namespaces, QoS, TF y multi-robot** conecta `/clock` y `use_sim_time`, Namespaces y remappings, QoS, TF, Multi-robot, Tiempo simulado y QoS como parte de la semántica. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-5-diagnostico-migracion"></a>
# 5. Diagnóstico y contexto de migración

### 📚 Bibliografía del apartado

- [Gazebo Classic — ROS 2 overview](https://classic.gazebosim.org/tutorials?tut=ros2_overview)
- [gazebo_ros 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/)
- [gazebo_ros::Node — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1Node.html)
- [gazebo_ros::Executor — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1Executor.html)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Diagnóstico y contexto de migración"] --> B["Interfaz de Gazebo"]
    B --> C["Adaptación / nodo ROS"]
    C --> D["Consumidor ROS 2"]
```

<a id="15-debug"></a>
## 5.1. Diagnóstico sistemático

Cuando “Gazebo y ROS no se comunican”, recorrer capas:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Diagnóstico sistemático"] --> B["Interfaz de Gazebo"]
    B --> C["Adaptación / nodo ROS"]
    C --> D["Consumidor ROS 2"]
```

1. ¿Gazebo está ejecutándose?
2. ¿el plugin se cargó? revisar consola `--verbose`;
3. ¿el `.so` se encontró? revisar `GAZEBO_PLUGIN_PATH`;
4. ¿el plugin creó un nodo ROS? `ros2 node list`;
5. ¿creó topic/service? `ros2 topic/service list -t`;
6. ¿tipos coinciden? `ros2 topic info -v`;
7. ¿QoS compatible?
8. ¿namespace/remapping correcto?
9. ¿tiempo simulado coherente?
10. ¿frame_id existe en TF?

> [!NOTE]
> TODO — Código: plugin C++ mínimo que lea una magnitud de Gazebo y la publique en ROS 2; nodo Python/C++ externo que consuma exactamente el mismo tópico.

> [!NOTE]
> TODO — Imagen: diagrama capturado con `rqt_graph` mostrando Gazebo/plugin, topics ROS y un nodo consumidor.

<a id="19-migracion-contexto"></a>
## 5.2. Contexto de la futura migración

Gazebo moderno utiliza una arquitectura de integración con ROS diferente, centrada en paquetes `ros_gz` y bridges con Gazebo Transport. Esta wiki no desarrolla esa arquitectura todavía.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Contexto de la futura migración"] --> B["Interfaz de Gazebo"]
    B --> C["Adaptación / nodo ROS"]
    C --> D["Consumidor ROS 2"]
```

La idea que sí conviene retener desde ahora es que un conocimiento conceptual como “separar simulador de middleware”, “definir frames”, “validar tiempo” o “evitar callbacks bloqueantes” seguirá siendo útil después de migrar, aunque cambien bibliotecas, nombres de paquetes y APIs.

> [!NOTE]
> TODO — Imagen: esquema comparativo conceptual, no de API, entre la integración Classic (`gazebo_ros_pkgs`) y la futura integración Gazebo moderno (`ros_gz`).

### 💡 Ideas importantes

- El apartado **Diagnóstico y contexto de migración** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Diagnóstico sistemático**, **Contexto de la futura migración**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Diagnóstico y contexto de migración** conecta Diagnóstico sistemático, Contexto de la futura migración. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


## 📚 Bibliografía general de la hoja

- [Gazebo Classic — ROS 2 overview](https://classic.gazebosim.org/tutorials?tut=ros2_overview)
- [gazebo_ros 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/)
- [gazebo_ros::Node — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1Node.html)
- [gazebo_ros::Executor — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1Executor.html)
- [gazebo_msgs 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_msgs/)
- [Gazebo Classic — Tutorials](https://classic.gazebosim.org/tutorials)
- [SDFormat 1.7 specification](https://sdformat.org/spec/1.7/)

## ➡️ Siguiente lectura recomendada

Continúa con **[Plugins de Gazebo](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Plugins-de-Gazebo)**. La secuencia está diseñada para que los conceptos de esta hoja se utilicen inmediatamente en la siguiente.

---
[⬅️ Generación y ciclo de vida de modelos](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Generacion-y-ciclo-de-vida-de-modelos) · [🏠 Home](https://github.com/IvanCS-Chenfu/Gazebo/wiki) · [➡️ Plugins de Gazebo](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Plugins-de-Gazebo)
