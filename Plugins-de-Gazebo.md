<a id="inicio"></a>
# Plugins de Gazebo Classic

> Un plugin es una biblioteca compartida que Gazebo carga en tiempo de ejecución para añadir comportamiento. Esta hoja explica la arquitectura común; Actuadores, Estado, Sensores y Entornos aplican después esos conceptos.

## 📌 Ficha rápida
| Campo | Información |
|---|---|
| Nivel | Intermedio → Avanzado |
| Lenguaje principal | C++ |
| Artefacto | biblioteca compartida `.so` |
| Requisitos | CMake, C++, SDF, eventos de simulación |

<a id="indice"></a>
## 📑 Índice
1. [Qué es un plugin](#1-que-es)
2. [Tipos de plugin](#2-tipos)
3. [Ciclo de vida](#3-ciclo)
4. [ModelPlugin](#4-modelplugin)
5. [WorldPlugin](#5-worldplugin)
6. [SensorPlugin](#6-sensorplugin)
7. [Visual/GUI/System plugins](#7-otros)
8. [Eventos de actualización](#8-update)
9. [Acceso a entidades](#9-entidades)
10. [SDF de configuración](#10-sdf)
11. [Compilación y carga](#11-compilar)
12. [ROS 2 dentro del plugin](#12-ros2)
13. [Seguridad y rendimiento](#13-rendimiento)
14. [Errores comunes](#14-errores)

<a id="1-que-es"></a>
# 1. Qué es un plugin

Un plugin permite ejecutar código nativo dentro del proceso de Gazebo. Puede reaccionar al inicio, leer configuración SDF, acceder a objetos de la API física, conectarse al bucle de actualización y comunicarse por Gazebo Transport o ROS 2.

El código se compila como `.so` y se referencia por nombre:

```xml
<plugin name="mi_plugin" filename="libmi_plugin.so">
  <parametro>valor</parametro>
</plugin>
```

<a id="2-tipos"></a>
# 2. Tipos de plugin

| Tipo | Se asocia a | Uso típico |
|---|---|---|
| `WorldPlugin` | mundo | gestionar escenario, entidades globales |
| `ModelPlugin` | modelo | actuar/leer robot y joints |
| `SensorPlugin` | sensor | procesar o publicar medidas |
| `VisualPlugin` | visual | efectos/renderizado de una entidad |
| `GUIPlugin` | cliente GUI | paneles/herramientas Qt |
| `SystemPlugin` | proceso Gazebo | inicialización global, factory |

URDF puede insertar algunos plugins mediante `<gazebo>`, mientras que SDF permite expresar la jerarquía nativa directamente.

<a id="3-ciclo"></a>
# 3. Ciclo de vida

Patrón simplificado:

```cpp
class MiPlugin : public gazebo::ModelPlugin
{
public:
  void Load(gazebo::physics::ModelPtr model, sdf::ElementPtr sdf) override
  {
    // guardar punteros, leer parámetros y registrar callbacks
  }
};

GZ_REGISTER_MODEL_PLUGIN(MiPlugin)
```

`Load` no es el bucle de control. Normalmente registra funciones que se ejecutan después en eventos de actualización.

<a id="4-modelplugin"></a>
# 4. ModelPlugin

Recibe un `ModelPtr` y permite navegar a links/joints del modelo. Es el tipo principal para:

- leer pose y velocidades;
- aplicar fuerzas/torques;
- establecer estados cuando la API lo permite;
- implementar comportamiento del robot;
- conectar el modelo con ROS 2.

<a id="5-worldplugin"></a>
# 5. WorldPlugin

Accede al `WorldPtr`. Puede:

- consultar modelos existentes;
- insertar/eliminar entidades;
- cambiar propiedades globales;
- controlar lógica de actores/escenario;
- reaccionar a eventos del mundo.

<a id="6-sensorplugin"></a>
# 6. SensorPlugin

Se asocia a una instancia de sensor. Suele convertir el puntero genérico al tipo concreto y conectarse al callback de actualización de medidas.

No debe confundirse el sensor físico simulado con el plugin que consume/publica sus datos.

<a id="7-otros"></a>
# 7. Visual, GUI y System plugins

Se explicarán para completar la arquitectura, pero no serán el centro de los ejemplos:

- `VisualPlugin`: modifica comportamiento visual;
- `GUIPlugin`: extiende `gzclient`;
- `SystemPlugin`: se carga a nivel de proceso, antes/independientemente de un modelo. `libgazebo_ros_factory.so` es un ejemplo relevante.

<a id="8-update"></a>
# 8. Eventos de actualización

Un plugin puede conectarse al ciclo de simulación:

```cpp
update_connection_ = gazebo::event::Events::ConnectWorldUpdateBegin(
  std::bind(&MiPlugin::OnUpdate, this));
```

La frecuencia de `OnUpdate` puede ser muy alta. Publicar en ROS o ejecutar cálculos costosos en cada step sin limitar frecuencia puede degradar el RTF.

<a id="9-entidades"></a>
# 9. Acceso a entidades

Patrones conceptuales:

```cpp
auto link = model->GetLink("base_link");
auto joint = model->GetJoint("wheel_joint");
auto world = model->GetWorld();
```

Siempre comprobar punteros antes de usarlos. Un nombre incorrecto no debe acabar en dereferencia nula.

<a id="10-sdf"></a>
# 10. SDF de configuración

Los parámetros del plugin deberían residir en el modelo/world, no compilarse como constantes:

```xml
<plugin name="state_reader" filename="libstate_reader.so">
  <link_name>base_link</link_name>
  <update_rate>50</update_rate>
</plugin>
```

En C++:

```cpp
if (_sdf->HasElement("link_name")) {
  auto name = _sdf->Get<std::string>("link_name");
}
```

<a id="11-compilar"></a>
# 11. Compilación y carga

CMake conceptual:

```cmake
find_package(gazebo REQUIRED)
add_library(mi_plugin SHARED src/mi_plugin.cpp)
target_include_directories(mi_plugin PRIVATE ${GAZEBO_INCLUDE_DIRS})
target_link_libraries(mi_plugin ${GAZEBO_LIBRARIES})
```

En paquetes ROS 2 se añadirán además `ament_cmake`, `rclcpp`, `gazebo_ros` y las dependencias concretas.

Comprobar biblioteca:

```bash
find install -name 'libmi_plugin.so'
echo "$GAZEBO_PLUGIN_PATH"
```

<a id="12-ros2"></a>
# 12. ROS 2 dentro del plugin

Cuando el plugin necesita ROS 2 se utilizarán las utilidades de `gazebo_ros` en lugar de crear inicializaciones incompatibles por cuenta propia.

```cpp
auto ros_node = gazebo_ros::Node::Get(_sdf);
```

A partir de ahí se crean publishers, subscribers, services o timers de `rclcpp`. Ver [Comunicación Gazebo Classic ↔ ROS 2](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Comunicacion-Gazebo-ROS2).

<a id="13-rendimiento"></a>
# 13. Seguridad y rendimiento

Buenas prácticas:

- guardar `event::ConnectionPtr` durante la vida del callback;
- comprobar punteros de Model/Link/Joint/Sensor;
- desacoplar callbacks ROS y física cuando haya trabajo costoso;
- evitar bloquear el hilo de actualización;
- controlar frecuencia de publicación;
- usar el tiempo simulado para derivadas y dinámica;
- parametrizar nombres y gains en SDF.

<a id="14-errores"></a>
# 14. Errores comunes

| Error | Causa típica |
|---|---|
| `Failed to load plugin` | `.so` no encontrado o dependencia dinámica ausente |
| `undefined symbol` | enlazado/versiones incompatibles |
| segfault en `Load` | link/joint nulo |
| callback nunca se ejecuta | conexión de evento perdida o registro incorrecto |
| Gazebo se congela | operación bloqueante en update |
| ROS no ve nodo | inicialización/configuración `gazebo_ros` incorrecta |

> **💻 Código completo pendiente:** un plugin mínimo por tipo (Model, World, Sensor) y un plugin ROS 2 mínimo que publique el tiempo o pose.

## Bibliografía y enlaces de interés

- [Gazebo Classic plugin tutorials](https://classic.gazebosim.org/tutorials?cat=plugins) — tutoriales oficiales.
- [Gazebo plugins in ROS](https://classic.gazebosim.org/tutorials?tut=ros_gzplugins) — plugins conectados a ROS.
- [gazebo_ros C++ API](https://docs.ros.org/en/iron/p/gazebo_ros/generated/index.html) — clases disponibles en Iron.
- [gazebo_ros::Node](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1Node.html) — nodo ROS para plugins.

---
[⬅️ Comunicación](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Comunicacion-Gazebo-ROS2) · [🏠 Home](https://github.com/IvanCS-Chenfu/Gazebo/wiki) · [➡️ Estado y telemetría](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Estado-y-telemetria)
