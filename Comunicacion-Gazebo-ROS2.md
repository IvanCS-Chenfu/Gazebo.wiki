<a id="inicio"></a>
# Comunicación Gazebo Classic ↔ ROS 2

> Explicación profunda de la frontera entre la comunicación nativa de Gazebo Classic y el grafo ROS 2. En este repositorio **no se usa `ros_gz_bridge` como mecanismo principal**, porque ese puente pertenece al ecosistema Gazebo moderno. Para Gazebo Classic se utiliza `gazebo_ros_pkgs`.

## 📌 Ficha rápida
| Campo | Información |
|---|---|
| Nivel | Intermedio → Avanzado |
| Capas | Gazebo Transport, gazebo_ros, gazebo_msgs, gazebo_plugins, ROS 2 DDS |
| Objetivo | saber de dónde sale cada topic/service y cómo depurarlo |

<a id="indice"></a>
## 📑 Índice
1. [Dos sistemas de comunicación](#1-dos-sistemas)
2. [Gazebo Transport](#2-gazebo-transport)
3. [ROS 2](#3-ros2)
4. [`gazebo_ros_pkgs`](#4-gazebo-ros-pkgs)
5. [`gazebo_ros::Node`](#5-node)
6. [Inicialización ROS dentro de Gazebo](#6-init)
7. [`gazebo_msgs`](#7-gazebo-msgs)
8. [Servicios de mundo y entidades](#8-servicios)
9. [Tópicos y sensores](#9-topics)
10. [`/clock` y `use_sim_time`](#10-clock)
11. [Namespaces y remappings](#11-namespaces)
12. [QoS](#12-qos)
13. [TF](#13-tf)
14. [Multi-robot](#14-multirobot)
15. [Diagnóstico sistemático](#15-debug)

<a id="1-dos-sistemas"></a>
# 1. Dos sistemas de comunicación

Gazebo Classic puede funcionar sin ROS 2 y ROS 2 puede funcionar sin Gazebo. Cuando ambos se conectan existen dos grafos conceptualmente diferentes:

```mermaid
flowchart LR
    GZ[Gazebo Transport] <--> SIM[gzserver / plugins]
    SIM <--> GR[gazebo_ros / gazebo_plugins]
    GR <--> ROS[ROS 2 topics · services · params]
    ROS <--> APP[Nodos del usuario / RViz2]
```

Esto es esencial para depurar. Un dato puede existir dentro de Gazebo y no estar publicado en ROS 2 si ningún plugin crea esa interfaz.

<a id="2-gazebo-transport"></a>
# 2. Gazebo Transport

Gazebo Transport utiliza mensajes Protobuf y un master para descubrimiento. Permite que procesos de Gazebo intercambien estado y comandos.

```bash
gz topic -l
gz topic -i /gazebo/default/pose/info
```

Los nombres exactos dependen del mundo y versión. Esta capa se utiliza para comprender Gazebo por sí mismo; la mayor parte del código ROS 2 de este repositorio interactuará mediante `gazebo_ros_pkgs`.

<a id="3-ros2"></a>
# 3. ROS 2

ROS 2 aporta nodos, tópicos, servicios, parámetros, acciones, TF y QoS sobre un middleware DDS/RMW. Esta wiki asume que esos conceptos ya se han estudiado en la [wiki de ROS 2](https://github.com/IvanCS-Chenfu/ROS2/wiki).

Comandos de introspección especialmente útiles:

```bash
ros2 node list
ros2 topic list -t
ros2 service list -t
ros2 interface show gazebo_msgs/srv/SpawnEntity
ros2 topic info -v <topic>
```

<a id="4-gazebo-ros-pkgs"></a>
# 4. `gazebo_ros_pkgs`

El metapaquete contiene cuatro piezas conceptuales:

| Componente | Papel |
|---|---|
| `gazebo_dev` | desarrollo contra Gazebo |
| `gazebo_msgs` | tipos ROS 2 específicos de Gazebo |
| `gazebo_ros` | inicialización, Node, conversiones, factory, estado, propiedades |
| `gazebo_plugins` | plugins listos que exponen sensores/funciones a ROS 2 |

`gazebo_ros` no es un “bridge universal” que replique automáticamente todos los topics de Gazebo. Cada plugin decide qué interfaz ROS 2 crea y cómo traduce los datos.

<a id="5-node"></a>
# 5. `gazebo_ros::Node`

Los plugins C++ que hablan ROS 2 pueden obtener un nodo mediante `gazebo_ros::Node`. Esta clase hereda de `rclcpp::Node` y gestiona un executor compartido por plugins.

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
# 6. Inicialización ROS dentro de Gazebo

`libgazebo_ros_init.so` inicializa el soporte ROS necesario. `libgazebo_ros_factory.so` añade además la factory de entidades. Algunos launch oficiales cargan estos componentes automáticamente.

```bash
gazebo -s libgazebo_ros_init.so -s libgazebo_ros_factory.so
```

No debe asumirse que abrir `gazebo` sin plugins crea `/spawn_entity`, `/clock` u otras interfaces ROS.

<a id="7-gazebo-msgs"></a>
# 7. `gazebo_msgs`

`gazebo_msgs` contiene interfaces específicas de Gazebo. Para esta wiki interesan especialmente familias relacionadas con:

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
# 8. Servicios de mundo y entidades

Ejemplos conceptuales de operaciones disponibles según los plugins cargados:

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
# 9. Tópicos y sensores

Los plugins de sensores pueden convertir una medición de Gazebo a mensajes ROS 2 como `sensor_msgs/Image`, `LaserScan`, `PointCloud2`, `Imu`, etc. El plugin define:

- nombre de tópico;
- frame del mensaje;
- frecuencia efectiva;
- QoS;
- posibles remappings.

La teoría de cada sensor está en [Explicación de sensores](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Explicacion-de-sensores) y su implementación en [Sensores en Gazebo](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Sensores-en-Gazebo).

<a id="10-clock"></a>
# 10. `/clock` y `use_sim_time`

Cuando Gazebo publica `/clock`, un nodo ROS 2 puede utilizar ese reloj:

```bash
ros2 topic echo /clock
ros2 param set /mi_nodo use_sim_time true
```

Si un algoritmo usa wall time mientras los sensores llevan simulation time, las marcas temporales dejan de representar la misma evolución. Esto es crítico en filtros, SLAM, navegación y sincronización de sensores.

<a id="11-namespaces"></a>
# 11. Namespaces y remappings

Los namespaces permiten ejecutar varias instancias sin colisiones de nombres. Deben coordinarse entre:

- nombre de modelo en Gazebo;
- namespace del plugin ROS;
- tópicos y servicios;
- `robot_namespace` al hacer spawn;
- frames TF.

Un tópico absoluto (`/camera/image`) ignora el namespace del nodo, mientras que uno relativo puede heredarlo. Evitar nombres absolutos dentro de modelos reutilizables facilita multi-robot.

<a id="12-qos"></a>
# 12. QoS

ROS 2 permite políticas de reliability, durability, history y depth. Los sensores de alta frecuencia suelen preferir perfiles equivalentes a datos de sensor; servicios requieren compatibilidad diferente.

Diagnóstico:

```bash
ros2 topic info -v /robot1/scan
```

Si existe publisher y subscriber pero no llegan datos, comparar QoS es una de las primeras comprobaciones.

<a id="13-tf"></a>
# 13. TF

TF describe relaciones entre frames ROS. No sustituye al estado físico interno de Gazebo. Un patrón habitual es:

```text
URDF/Xacro → robot_state_publisher → /tf y /tf_static
Gazebo → sensores/estado físico → mensajes ROS con frame_id
```

Los nombres de `frame_id` de sensores deben ser compatibles con el árbol TF para visualizarlos correctamente en RViz2.

<a id="14-multirobot"></a>
# 14. Multi-robot

Una arquitectura robusta replica el mismo modelo con parámetros:

```text
/robot1/...    frames robot1_...
/robot2/...    frames robot2_...
```

La estrategia exacta de frames se documentará en el ejemplo completo para evitar dobles prefijos o frames inexistentes.

<a id="15-debug"></a>
# 15. Diagnóstico sistemático

Cuando “Gazebo y ROS no se comunican”, recorrer capas:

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

> **💻 Código completo pendiente:** plugin C++ mínimo que lea una magnitud de Gazebo y la publique en ROS 2; nodo Python/C++ externo que consuma exactamente el mismo tópico.

> **🖼️ Imagen pendiente:** diagrama capturado con `rqt_graph` mostrando Gazebo/plugin, topics ROS y un nodo consumidor.

## Bibliografía y enlaces de interés

- [ROS 2 overview — Gazebo Classic](https://classic.gazebosim.org/tutorials?tut=ros2_overview) — componentes de `gazebo_ros_pkgs`.
- [gazebo_ros 3.8.0](https://docs.ros.org/en/iron/p/gazebo_ros/) — API de Iron.
- [gazebo_ros::Node](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1Node.html) — namespaces, remappings, parámetros y QoS en plugins.
- [gazebo_msgs 3.8.0](https://docs.ros.org/en/iron/p/gazebo_msgs/) — interfaces.
- [Gazebo Transport tutorials](https://classic.gazebosim.org/tutorials?cat=transport) — comunicación nativa de Gazebo Classic.

---
[⬅️ Generación de modelos](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Generacion-y-ciclo-de-vida-de-modelos) · [🏠 Home](https://github.com/IvanCS-Chenfu/Gazebo/wiki) · [➡️ Plugins](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Plugins-de-Gazebo)
