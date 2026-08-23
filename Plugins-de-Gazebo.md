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

<a id="antes-de-leer"></a>
## 🧭 Antes de leer esta página

**Conocimientos previos:** C++ básico, Fundamentos de Gazebo y Comunicación Gazebo–ROS 2.

Antes de continuar conviene tener claras estas ideas:

- Un plugin se ejecuta dentro de un proceso de Gazebo y por ello comparte su memoria, hilos y riesgos de bloqueo.
- El tipo de plugin determina qué objeto padre recibe y qué momento de carga tiene.
- El código histórico sirve como caso de estudio futuro, no como API canónica.

La hoja pertenece a **extensión del simulador mediante bibliotecas dinámicas C++** y su objetivo es entender tipos de plugin, ciclo de vida, eventos, threading, configuración SDF y relación con ROS 2.

<a id="indice"></a>
## 📑 Índice maestro

1. [Concepto, tipos y diseño de plugins](#apartado-1-conceptos)
   - 1.1. [Qué es un plugin](#1-que-es)
   - 1.2. [Tipos de plugin](#2-tipos)
   - 1.3. [Ciclo de vida](#3-ciclo)
   - 1.4. [Diseñar un plugin antes de programarlo](#15-diseno-plugin)
2. [Familias de plugins](#apartado-2-familias)
   - 2.1. [ModelPlugin](#4-modelplugin)
   - 2.2. [WorldPlugin](#5-worldplugin)
   - 2.3. [SensorPlugin](#6-sensorplugin)
   - 2.4. [Visual, GUI y System plugins](#7-otros)
3. [Eventos, entidades y configuración](#apartado-3-eventos-api)
   - 3.1. [Eventos de actualización](#8-update)
   - 3.2. [Acceso a entidades](#9-entidades)
   - 3.3. [SDF de configuración](#10-sdf)
   - 3.4. [Eventos y frecuencia de actualización](#17-eventos-fisica)
4. [Compilación, ROS 2 y gestión de recursos](#apartado-4-compilacion-ros)
   - 4.1. [Compilación y carga](#11-compilar)
   - 4.2. [ROS 2 dentro del plugin](#12-ros2)
   - 4.3. [Seguridad y rendimiento](#13-rendimiento)
   - 4.4. [Vida útil de objetos y conexiones](#16-lifetime)
5. [Pruebas y errores comunes](#apartado-5-pruebas)
   - 5.1. [Errores comunes](#14-errores)
   - 5.2. [Estrategia de prueba de plugins](#18-testing)

<a id="mapa-mental-general"></a>
## 🧠 Mapa mental general de la hoja

```mermaid
flowchart LR
    SDF["<plugin> en SDF"]
    SO["Biblioteca .so"]
    LOAD["Load(...)"]
    API["API Gazebo"]
    EVENT["Eventos"]
    ROS["ROS 2 opcional"]
    SDF --> SO
    SO --> LOAD
    LOAD --> API
    API --> EVENT
    LOAD --> ROS
```

<a id="apartado-1-conceptos"></a>
# 1. Concepto, tipos y diseño de plugins

### 📚 Bibliografía del apartado

- [Gazebo Classic — Plugin tutorials](https://classic.gazebosim.org/tutorials?cat=plugins)
- [gazebo_ros 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/)
- [gazebo_ros::Node — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1Node.html)
- [gazebo_ros::Executor — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1Executor.html)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Concepto, tipos y diseño de plugins"] --> B["Tipo y configuración"]
    B --> C["Ciclo de vida / API"]
    C --> D["Comportamiento del simulador"]
```

<a id="1-que-es"></a>
## 1.1. Qué es un plugin

Un plugin permite ejecutar código nativo dentro del proceso de Gazebo. Puede reaccionar al inicio, leer configuración SDF, acceder a objetos de la API física, conectarse al bucle de actualización y comunicarse por Gazebo Transport o ROS 2.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Qué es un plugin"] --> B["Tipo y configuración"]
    B --> C["Ciclo de vida / API"]
    C --> D["Comportamiento del simulador"]
```

El código se compila como `.so` y se referencia por nombre:

```xml
<plugin name="mi_plugin" filename="libmi_plugin.so">
  <parametro>valor</parametro>
</plugin>
```

<a id="2-tipos"></a>
## 1.2. Tipos de plugin

Este subapartado desarrolla **Tipos de plugin** dentro del marco de extensión del simulador mediante bibliotecas dinámicas C++. El objetivo es fijar su significado antes de utilizarlo en configuraciones, APIs o prácticas.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Tipos de plugin"] --> B["Tipo y configuración"]
    B --> C["Ciclo de vida / API"]
    C --> D["Comportamiento del simulador"]
```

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
## 1.3. Ciclo de vida

Este subapartado desarrolla **Ciclo de vida** dentro del marco de extensión del simulador mediante bibliotecas dinámicas C++. El objetivo es fijar su significado antes de utilizarlo en configuraciones, APIs o prácticas.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Ciclo de vida"] --> B["Tipo y configuración"]
    B --> C["Ciclo de vida / API"]
    C --> D["Comportamiento del simulador"]
```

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

<a id="15-diseno-plugin"></a>
## 1.4. Diseñar un plugin antes de programarlo

Antes de escribir C++ conviene responder:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Diseñar un plugin antes de programarlo"] --> B["Tipo y configuración"]
    B --> C["Ciclo de vida / API"]
    C --> D["Comportamiento del simulador"]
```

1. ¿qué objeto necesita controlar u observar?
2. ¿el comportamiento pertenece a un modelo, world, sensor, GUI o proceso?
3. ¿a qué frecuencia necesita ejecutarse?
4. ¿qué estado persistente mantiene?
5. ¿qué parámetros deben venir de SDF?
6. ¿qué interfaces ROS, si alguna, expone?
7. ¿qué ocurre cuando un parámetro o entidad no existe?
8. ¿qué trabajo puede realizar fuera del hilo de simulación?

Estas preguntas suelen determinar el tipo de plugin sin necesidad de memorizar una plantilla.

### 1.4.1. Configuración frente a código

Los nombres de links, joints, topics, gains y tasas no deberían quedar incrustados en el código si cambian entre modelos. SDF debe contener la configuración que pertenece a una instancia concreta.

El plugin puede validar esos parámetros en `Load` y fallar con un mensaje descriptivo. Es preferible rechazar una configuración incompleta a provocar un `nullptr` más tarde.

### 💡 Ideas importantes

- El apartado **Concepto, tipos y diseño de plugins** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Qué es un plugin**, **Tipos de plugin**, **Ciclo de vida**, **Diseñar un plugin antes de programarlo**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Concepto, tipos y diseño de plugins** conecta Qué es un plugin, Tipos de plugin, Ciclo de vida, Diseñar un plugin antes de programarlo. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-2-familias"></a>
# 2. Familias de plugins

### 📚 Bibliografía del apartado

- [Gazebo Classic — Plugin tutorials](https://classic.gazebosim.org/tutorials?cat=plugins)
- [gazebo_ros 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/)
- [gazebo_ros::Node — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1Node.html)
- [gazebo_ros::Executor — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1Executor.html)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Familias de plugins"] --> B["Tipo y configuración"]
    B --> C["Ciclo de vida / API"]
    C --> D["Comportamiento del simulador"]
```

<a id="4-modelplugin"></a>
## 2.1. ModelPlugin

Recibe un `ModelPtr` y permite navegar a links/joints del modelo. Es el tipo principal para:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["ModelPlugin"] --> B["Tipo y configuración"]
    B --> C["Ciclo de vida / API"]
    C --> D["Comportamiento del simulador"]
```

- leer pose y velocidades;
- aplicar fuerzas/torques;
- establecer estados cuando la API lo permite;
- implementar comportamiento del robot;
- conectar el modelo con ROS 2.

<a id="5-worldplugin"></a>
## 2.2. WorldPlugin

Este subapartado desarrolla **WorldPlugin** dentro del marco de extensión del simulador mediante bibliotecas dinámicas C++. El objetivo es fijar su significado antes de utilizarlo en configuraciones, APIs o prácticas.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["WorldPlugin"] --> B["Tipo y configuración"]
    B --> C["Ciclo de vida / API"]
    C --> D["Comportamiento del simulador"]
```

Accede al `WorldPtr`. Puede:

- consultar modelos existentes;
- insertar/eliminar entidades;
- cambiar propiedades globales;
- controlar lógica de actores/escenario;
- reaccionar a eventos del mundo.

<a id="6-sensorplugin"></a>
## 2.3. SensorPlugin

Se asocia a una instancia de sensor. Suele convertir el puntero genérico al tipo concreto y conectarse al callback de actualización de medidas.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["SensorPlugin"] --> B["Tipo y configuración"]
    B --> C["Ciclo de vida / API"]
    C --> D["Comportamiento del simulador"]
```

No debe confundirse el sensor físico simulado con el plugin que consume/publica sus datos.

<a id="7-otros"></a>
## 2.4. Visual, GUI y System plugins

Se explicarán para completar la arquitectura, pero no serán el centro de los ejemplos:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Visual, GUI y System plugins"] --> B["Tipo y configuración"]
    B --> C["Ciclo de vida / API"]
    C --> D["Comportamiento del simulador"]
```

- `VisualPlugin`: modifica comportamiento visual;
- `GUIPlugin`: extiende `gzclient`;
- `SystemPlugin`: se carga a nivel de proceso, antes/independientemente de un modelo. `libgazebo_ros_factory.so` es un ejemplo relevante.

### 💡 Ideas importantes

- El apartado **Familias de plugins** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**ModelPlugin**, **WorldPlugin**, **SensorPlugin**, **Visual, GUI y System plugins**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Familias de plugins** conecta ModelPlugin, WorldPlugin, SensorPlugin, Visual, GUI y System plugins. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-3-eventos-api"></a>
# 3. Eventos, entidades y configuración

### 📚 Bibliografía del apartado

- [Gazebo Classic — Plugin tutorials](https://classic.gazebosim.org/tutorials?cat=plugins)
- [gazebo_ros 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/)
- [gazebo_ros::Node — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1Node.html)
- [gazebo_ros::Executor — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1Executor.html)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Eventos, entidades y configuración"] --> B["Tipo y configuración"]
    B --> C["Ciclo de vida / API"]
    C --> D["Comportamiento del simulador"]
```

<a id="8-update"></a>
## 3.1. Eventos de actualización

Un plugin puede conectarse al ciclo de simulación:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Eventos de actualización"] --> B["Tipo y configuración"]
    B --> C["Ciclo de vida / API"]
    C --> D["Comportamiento del simulador"]
```

```cpp
update_connection_ = gazebo::event::Events::ConnectWorldUpdateBegin(
  std::bind(&MiPlugin::OnUpdate, this));
```

La frecuencia de `OnUpdate` puede ser muy alta. Publicar en ROS o ejecutar cálculos costosos en cada step sin limitar frecuencia puede degradar el RTF.

<a id="9-entidades"></a>
## 3.2. Acceso a entidades

Este subapartado desarrolla **Acceso a entidades** dentro del marco de extensión del simulador mediante bibliotecas dinámicas C++. El objetivo es fijar su significado antes de utilizarlo en configuraciones, APIs o prácticas.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Acceso a entidades"] --> B["Tipo y configuración"]
    B --> C["Ciclo de vida / API"]
    C --> D["Comportamiento del simulador"]
```

Patrones conceptuales:

```cpp
auto link = model->GetLink("base_link");
auto joint = model->GetJoint("wheel_joint");
auto world = model->GetWorld();
```

Siempre comprobar punteros antes de usarlos. Un nombre incorrecto no debe acabar en dereferencia nula.

<a id="10-sdf"></a>
## 3.3. SDF de configuración

Los parámetros del plugin deberían residir en el modelo/world, no compilarse como constantes:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["SDF de configuración"] --> B["Tipo y configuración"]
    B --> C["Ciclo de vida / API"]
    C --> D["Comportamiento del simulador"]
```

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

<a id="17-eventos-fisica"></a>
## 3.4. Eventos y frecuencia de actualización

Conectarse a `WorldUpdateBegin` no significa que sea obligatorio publicar o hacer trabajo costoso en cada step. Se puede separar:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Eventos y frecuencia de actualización"] --> B["Tipo y configuración"]
    B --> C["Ciclo de vida / API"]
    C --> D["Comportamiento del simulador"]
```

- frecuencia física;
- frecuencia de control;
- frecuencia de publicación;
- frecuencia del sensor.

Por ejemplo, una física a 1000 Hz puede consumir un comando de control actualizado a 100 Hz y publicar telemetría a 50 Hz.

Esta separación reduce carga y obliga a pensar en tiempos de muestreo.

### 3.4.1. Aplicar una acción una sola vez o mantenerla

Un error muy importante aparece con fuerzas. Algunas APIs aplican una fuerza para el step actual; otras configuraciones o plugins mantienen el último comando y lo reaplican cada iteración. El programador debe definir explícitamente la semántica temporal del comando.

### 💡 Ideas importantes

- El apartado **Eventos, entidades y configuración** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Eventos de actualización**, **Acceso a entidades**, **SDF de configuración**, **Eventos y frecuencia de actualización**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Eventos, entidades y configuración** conecta Eventos de actualización, Acceso a entidades, SDF de configuración, Eventos y frecuencia de actualización. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-4-compilacion-ros"></a>
# 4. Compilación, ROS 2 y gestión de recursos

### 📚 Bibliografía del apartado

- [Gazebo Classic — Plugin tutorials](https://classic.gazebosim.org/tutorials?cat=plugins)
- [gazebo_ros 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/)
- [gazebo_ros::Node — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1Node.html)
- [gazebo_ros::Executor — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1Executor.html)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Compilación, ROS 2 y gestión de recursos"] --> B["Tipo y configuración"]
    B --> C["Ciclo de vida / API"]
    C --> D["Comportamiento del simulador"]
```

<a id="11-compilar"></a>
## 4.1. Compilación y carga

Este subapartado desarrolla **Compilación y carga** dentro del marco de extensión del simulador mediante bibliotecas dinámicas C++. El objetivo es fijar su significado antes de utilizarlo en configuraciones, APIs o prácticas.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Compilación y carga"] --> B["Tipo y configuración"]
    B --> C["Ciclo de vida / API"]
    C --> D["Comportamiento del simulador"]
```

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
## 4.2. ROS 2 dentro del plugin

Cuando el plugin necesita ROS 2 se utilizarán las utilidades de `gazebo_ros` en lugar de crear inicializaciones incompatibles por cuenta propia.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["ROS 2 dentro del plugin"] --> B["Tipo y configuración"]
    B --> C["Ciclo de vida / API"]
    C --> D["Comportamiento del simulador"]
```

```cpp
auto ros_node = gazebo_ros::Node::Get(_sdf);
```

A partir de ahí se crean publishers, subscribers, services o timers de `rclcpp`. Ver [Comunicación Gazebo Classic ↔ ROS 2](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Comunicacion-Gazebo-ROS2).

<a id="13-rendimiento"></a>
## 4.3. Seguridad y rendimiento

Este subapartado desarrolla **Seguridad y rendimiento** dentro del marco de extensión del simulador mediante bibliotecas dinámicas C++. El objetivo es fijar su significado antes de utilizarlo en configuraciones, APIs o prácticas.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Seguridad y rendimiento"] --> B["Tipo y configuración"]
    B --> C["Ciclo de vida / API"]
    C --> D["Comportamiento del simulador"]
```

Buenas prácticas:

- guardar `event::ConnectionPtr` durante la vida del callback;
- comprobar punteros de Model/Link/Joint/Sensor;
- desacoplar callbacks ROS y física cuando haya trabajo costoso;
- evitar bloquear el hilo de actualización;
- controlar frecuencia de publicación;
- usar el tiempo simulado para derivadas y dinámica;
- parametrizar nombres y gains en SDF.

<a id="16-lifetime"></a>
## 4.4. Vida útil de objetos y conexiones

Los punteros a `Model`, `World`, `Link`, `Joint` o `Sensor` suelen conservarse durante la vida del plugin. Las conexiones a eventos también deben mantenerse vivas; perder el `ConnectionPtr` puede impedir que el callback siga ejecutándose.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Vida útil de objetos y conexiones"] --> B["Tipo y configuración"]
    B --> C["Ciclo de vida / API"]
    C --> D["Comportamiento del simulador"]
```

El destructor debe considerarse parte del diseño cuando el plugin crea hilos, conexiones o recursos externos. Un hilo detached que continúa accediendo a memoria de un plugin destruido es un patrón peligroso.

### 4.4.1. RAII como regla práctica

En C++ moderno conviene que la vida de conexiones, threads y recursos esté ligada a objetos que los liberan de forma determinista. Aunque los ejemplos introductorios sean pequeños, la Wiki debe enseñar una arquitectura que escale.

### 💡 Ideas importantes

- El apartado **Compilación, ROS 2 y gestión de recursos** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Compilación y carga**, **ROS 2 dentro del plugin**, **Seguridad y rendimiento**, **Vida útil de objetos y conexiones**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Compilación, ROS 2 y gestión de recursos** conecta Compilación y carga, ROS 2 dentro del plugin, Seguridad y rendimiento, Vida útil de objetos y conexiones. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-5-pruebas"></a>
# 5. Pruebas y errores comunes

### 📚 Bibliografía del apartado

- [Gazebo Classic — Plugin tutorials](https://classic.gazebosim.org/tutorials?cat=plugins)
- [gazebo_ros 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/)
- [gazebo_ros::Node — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1Node.html)
- [gazebo_ros::Executor — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1Executor.html)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Pruebas y errores comunes"] --> B["Tipo y configuración"]
    B --> C["Ciclo de vida / API"]
    C --> D["Comportamiento del simulador"]
```

<a id="14-errores"></a>
## 5.1. Errores comunes

Este subapartado desarrolla **Errores comunes** dentro del marco de extensión del simulador mediante bibliotecas dinámicas C++. El objetivo es fijar su significado antes de utilizarlo en configuraciones, APIs o prácticas.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Errores comunes"] --> B["Tipo y configuración"]
    B --> C["Ciclo de vida / API"]
    C --> D["Comportamiento del simulador"]
```

| Error | Causa típica |
|---|---|
| `Failed to load plugin` | `.so` no encontrado o dependencia dinámica ausente |
| `undefined symbol` | enlazado/versiones incompatibles |
| segfault en `Load` | link/joint nulo |
| callback nunca se ejecuta | conexión de evento perdida o registro incorrecto |
| Gazebo se congela | operación bloqueante en update |
| ROS no ve nodo | inicialización/configuración `gazebo_ros` incorrecta |

> [!NOTE]
> TODO — Código: un plugin mínimo por tipo (Model, World, Sensor) y un plugin ROS 2 mínimo que publique el tiempo o pose.

<a id="18-testing"></a>
## 5.2. Estrategia de prueba de plugins

Un plugin debería probarse progresivamente:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Estrategia de prueba de plugins"] --> B["Tipo y configuración"]
    B --> C["Ciclo de vida / API"]
    C --> D["Comportamiento del simulador"]
```

1. carga sin fallar;
2. encuentra entidades;
3. lee configuración;
4. callback se ejecuta;
5. lectura de estado es correcta;
6. actuación es pequeña y predecible;
7. interfaces ROS aparecen;
8. se prueba pausa/reanudación;
9. se prueba ausencia de comandos;
10. se prueba cierre del simulador.

El resultado visual nunca debe ser la única validación. Logs, estados y mensajes permiten demostrar que el plugin hace exactamente lo esperado.

> [!NOTE]
> TODO — Código: crear tres plugins mínimos independientes (Model, World y Sensor) con configuración SDF, validación de errores y cierre seguro; después añadir un cuarto ejemplo integrado con ROS 2.

### 💡 Ideas importantes

- El apartado **Pruebas y errores comunes** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Errores comunes**, **Estrategia de prueba de plugins**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Pruebas y errores comunes** conecta Errores comunes, Estrategia de prueba de plugins. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


## 📚 Bibliografía general de la hoja

- [Gazebo Classic — Plugin tutorials](https://classic.gazebosim.org/tutorials?cat=plugins)
- [gazebo_ros 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/)
- [gazebo_ros::Node — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1Node.html)
- [gazebo_ros::Executor — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1Executor.html)
- [SDFormat 1.7 specification](https://sdformat.org/spec/1.7/)
- [Gazebo Classic — Tutorials](https://classic.gazebosim.org/tutorials)

## ➡️ Siguiente lectura recomendada

Continúa con **[Estado y telemetría](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Estado-y-telemetria)**. La secuencia está diseñada para que los conceptos de esta hoja se utilicen inmediatamente en la siguiente.

---
[⬅️ Comunicación Gazebo ↔ ROS 2](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Comunicacion-Gazebo-ROS2) · [🏠 Home](https://github.com/IvanCS-Chenfu/Gazebo/wiki) · [➡️ Estado y telemetría](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Estado-y-telemetria)
