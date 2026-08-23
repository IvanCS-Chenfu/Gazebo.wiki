<a id="inicio"></a>
# Sensores en Gazebo Classic

> Cómo añadir, configurar, publicar y visualizar sensores simulados. Para entender físicamente cada medida, consultar primero [Explicación de sensores](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Explicacion-de-sensores).

## 📌 Ficha rápida
| Campo | Información |
|---|---|
| Nivel | Intermedio |
| Descripción | URDF `<gazebo>` / SDF `<sensor>` |
| Integración | `gazebo_plugins`, `sensor_msgs`, RViz2 |

<a id="antes-de-leer"></a>
## 🧭 Antes de leer esta página

**Conocimientos previos:** Explicación de sensores, SDF, Comunicación Gazebo–ROS 2 y frames.

Antes de continuar conviene tener claras estas ideas:

- Definir `<sensor>` crea un sensor de Gazebo; publicar en ROS 2 normalmente requiere la integración/plugin correspondiente.
- La configuración exacta depende del tipo de sensor y de la versión del plugin.
- La validación debe comparar configuración, dato ROS, frame y comportamiento observable.

La hoja pertenece a **representación de sensores en SDFormat y publicación de datos desde Gazebo Classic** y su objetivo es conectar teoría de sensores con `<sensor>`, actualización, ruido, plugins Gazebo–ROS y mensajes ROS 2.

<a id="indice"></a>
## 📑 Índice maestro

1. [Arquitectura de sensores en Gazebo](#apartado-1-arquitectura)
   - 1.1. [Arquitectura de un sensor](#1-arquitectura)
   - 1.2. [Parámetros comunes](#2-comunes)
   - 1.3. [Semántica de `<sensor>` en SDFormat 1.7](#15-sdf-sensor)
   - 1.4. [Del sensor de Gazebo al mensaje ROS 2](#16-plugin-publicacion)
2. [Cámaras, profundidad y LiDAR](#apartado-2-opticos-rango)
   - 2.1. [Cámara RGB](#3-camera)
   - 2.2. [Depth / RGB-D](#4-depth)
   - 2.3. [LiDAR 2D/3D](#5-lidar)
   - 2.4. [Range / sonar](#6-range)
   - 2.5. [Cámaras: RGB, profundidad y calibración](#17-camera-depth)
   - 2.6. [LiDAR y discretización angular](#18-lidar)
3. [IMU, GNSS y magnetómetro](#apartado-3-inerciales-posicion)
   - 3.1. [IMU](#7-imu)
   - 3.2. [GPS](#8-gps)
   - 3.3. [Magnetómetro](#9-magnetometro)
   - 3.4. [IMU, GNSS, contacto y fuerza/par](#19-imu-gps-contact)
4. [Contacto, fuerza-par y ground truth](#apartado-4-contacto-fuerza)
   - 4.1. [Contacto](#10-contacto)
   - 4.2. [Fuerza-par](#11-ft)
   - 4.3. [Ground truth como telemetría](#12-ground-truth)
5. [RViz2, ruido y validación integrada](#apartado-5-validacion)
   - 5.1. [Visualización en RViz2](#13-rviz)
   - 5.2. [Ruido y validación](#14-ruido)
   - 5.3. [Validación integrada Gazebo + ROS + RViz2](#20-validacion-integrada)

<a id="mapa-mental-general"></a>
## 🧠 Mapa mental general de la hoja

```mermaid
flowchart LR
    SDF["<sensor> SDF"]
    GZS["Sensor Gazebo"]
    NOISE["Modelo de ruido"]
    PLUGIN["Plugin / integración ROS"]
    MSG["sensor_msgs"]
    RVIZ["RViz2 / algoritmo"]
    SDF --> GZS
    NOISE --> GZS
    GZS --> PLUGIN
    PLUGIN --> MSG
    MSG --> RVIZ
```

<a id="apartado-1-arquitectura"></a>
# 1. Arquitectura de sensores en Gazebo

### 📚 Bibliografía del apartado

- [SDFormat 1.7 specification](https://sdformat.org/spec/1.7/)
- [gazebo_plugins — ROS 2](https://docs.ros.org/en/iron/p/gazebo_plugins/)
- [sensor_msgs — ROS 2 Iron](https://docs.ros.org/en/iron/p/sensor_msgs/)
- [Gazebo Classic — ROS 2 overview](https://classic.gazebosim.org/tutorials?tut=ros2_overview)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Arquitectura de sensores en Gazebo"] --> B["Sensor SDF"]
    B --> C["Simulación + integración ROS"]
    C --> D["Mensaje validado"]
```

<a id="1-arquitectura"></a>
## 1.1. Arquitectura de un sensor

En SDF, un sensor se asocia normalmente a un link:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Arquitectura de un sensor"] --> B["Sensor SDF"]
    B --> C["Simulación + integración ROS"]
    C --> D["Mensaje validado"]
```

```xml
<link name="sensor_link">
  <sensor name="mi_sensor" type="...">
    <update_rate>30</update_rate>
    ...
    <plugin name="ros_plugin" filename="...">...</plugin>
  </sensor>
</link>
```

El elemento `<sensor>` define la simulación de la medida; el plugin ROS 2 expone sus datos al grafo ROS cuando sea necesario.

En URDF, estos elementos se incorporan mediante `<gazebo reference="link">` y se convierten a SDF.

<a id="2-comunes"></a>
## 1.2. Parámetros comunes

Aunque cada sensor tiene campos propios, se repiten ideas:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Parámetros comunes"] --> B["Sensor SDF"]
    B --> C["Simulación + integración ROS"]
    C --> D["Mensaje validado"]
```

- `update_rate`;
- pose del sensor respecto al link;
- `always_on`;
- visualización del sensor en GUI;
- ruido;
- tópico/frame configurado por plugin;
- clipping/range/FOV/resolution.

La frecuencia configurada no garantiza que el consumidor reciba exactamente esa tasa si la simulación no mantiene RTF o el plugin aplica throttling.

<a id="15-sdf-sensor"></a>
## 1.3. Semántica de `<sensor>` en SDFormat 1.7

En Gazebo Classic 11, un sensor SDF se asocia normalmente a un link o joint según el tipo. Los parámetros comunes incluyen nombre, tipo, `always_on`, `update_rate`, pose y visualización, además de una configuración específica.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Semántica de sensor en SDFormat 1.7"] --> B["Sensor SDF"]
    B --> C["Simulación + integración ROS"]
    C --> D["Mensaje validado"]
```

La idea fundamental es:

```text
modelo físico
   ↓
link / joint
   ↓
<sensor>
   ↓
clase de sensor de Gazebo
   ↓
dato de Gazebo
```

La publicación ROS es otra capa.

### 1.3.1. `update_rate`

`update_rate` establece la frecuencia de generación del sensor, no la frecuencia de física global. Un valor de cero o la omisión tiene semántica definida por la especificación/tipo y debe comprobarse en la versión utilizada.

Una frecuencia alta no siempre es mejor: cámaras y LiDAR pueden convertirse en el mayor coste computacional del escenario.

### 1.3.2. Pose del sensor

La pose del sensor respecto a su padre define su frame geométrico dentro del modelo. El `frame_id` publicado hacia ROS debe ser coherente con esa geometría y con TF.

<a id="16-plugin-publicacion"></a>
## 1.4. Del sensor de Gazebo al mensaje ROS 2

Un error conceptual frecuente es pensar que el tag `<sensor>` “crea un topic ROS”. En realidad, el sensor pertenece a Gazebo. Para integrarlo con ROS 2 se necesita el mecanismo/plugin adecuado de `gazebo_plugins` / `gazebo_ros_pkgs`.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Del sensor de Gazebo al mensaje ROS 2"] --> B["Sensor SDF"]
    B --> C["Simulación + integración ROS"]
    C --> D["Mensaje validado"]
```

La cadena debe validarse:

```text
¿sensor existe?
   ↓
¿sensor produce datos en Gazebo?
   ↓
¿plugin ROS se cargó?
   ↓
¿nodo/topic ROS existe?
   ↓
¿tipo, QoS y frame son correctos?
```

Esta secuencia permite distinguir un fallo de sensor de un fallo de bridge/plugin.

### 💡 Ideas importantes

- El apartado **Arquitectura de sensores en Gazebo** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Arquitectura de un sensor**, **Parámetros comunes**, **Semántica de `<sensor>` en SDFormat 1.7**, **Del sensor de Gazebo al mensaje ROS 2**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Arquitectura de sensores en Gazebo** conecta Arquitectura de un sensor, Parámetros comunes, Semántica de `<sensor>` en SDFormat 1.7, Del sensor de Gazebo al mensaje ROS 2. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-2-opticos-rango"></a>
# 2. Cámaras, profundidad y LiDAR

### 📚 Bibliografía del apartado

- [SDFormat 1.7 specification](https://sdformat.org/spec/1.7/)
- [gazebo_plugins — ROS 2](https://docs.ros.org/en/iron/p/gazebo_plugins/)
- [sensor_msgs — ROS 2 Iron](https://docs.ros.org/en/iron/p/sensor_msgs/)
- [Gazebo Classic — ROS 2 overview](https://classic.gazebosim.org/tutorials?tut=ros2_overview)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Cámaras, profundidad y LiDAR"] --> B["Sensor SDF"]
    B --> C["Simulación + integración ROS"]
    C --> D["Mensaje validado"]
```

<a id="3-camera"></a>
## 2.1. Cámara RGB

Conceptualmente se configurarán:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Cámara RGB"] --> B["Sensor SDF"]
    B --> C["Simulación + integración ROS"]
    C --> D["Mensaje validado"]
```

- resolución `width × height`;
- formato;
- FOV horizontal;
- near/far clip;
- rate;
- ruido;
- frame óptico;
- plugin ROS 2 de cámara.

Mensajes esperados: `Image` y `CameraInfo`.

```bash
ros2 topic list | grep image
ros2 topic hz /robot/camera/image_raw
```

> Teoría: [Cámara RGB](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Explicacion-de-sensores#3-camera). Procesamiento: [OpenCV](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV).

<a id="4-depth"></a>
## 2.2. Depth / RGB-D

Una depth camera puede producir imagen de profundidad y/o point cloud. Es importante validar convención de unidades, frame óptico y relación con intrínsecos.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Depth / RGB-D"] --> B["Sensor SDF"]
    B --> C["Simulación + integración ROS"]
    C --> D["Mensaje validado"]
```

> [!NOTE]
> TODO — Imagen: Gazebo mostrando la escena, RViz2 mostrando imagen RGB y nube de puntos coloreada.

<a id="5-lidar"></a>
## 2.3. LiDAR 2D/3D

Este subapartado desarrolla **LiDAR 2D/3D** dentro del marco de representación de sensores en SDFormat y publicación de datos desde Gazebo Classic. El objetivo es fijar su significado antes de utilizarlo en configuraciones, APIs o prácticas.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["LiDAR 2D/3D"] --> B["Sensor SDF"]
    B --> C["Simulación + integración ROS"]
    C --> D["Mensaje validado"]
```

El sensor de rayos configura:

- samples;
- resolución;
- min/max angle;
- min/max range;
- número de líneas verticales en 3D;
- noise;
- update rate.

En ROS 2 se visualizará como `LaserScan` o `PointCloud2` según el plugin/configuración.

<a id="6-range"></a>
## 2.4. Range / sonar

Se utilizará para ilustrar sensores de un único rango/FOV limitado y su publicación como `sensor_msgs/Range` cuando el plugin correspondiente lo permita.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Range / sonar"] --> B["Sensor SDF"]
    B --> C["Simulación + integración ROS"]
    C --> D["Mensaje validado"]
```

<a id="17-camera-depth"></a>
## 2.5. Cámaras: RGB, profundidad y calibración

Una cámara simulada necesita parámetros intrínsecos derivados de resolución y FOV o configuraciones equivalentes. El plugin ROS debe publicar imagen y, cuando corresponda, información de cámara coherente.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Cámaras: RGB, profundidad y calibración"] --> B["Sensor SDF"]
    B --> C["Simulación + integración ROS"]
    C --> D["Mensaje validado"]
```

Para depth/RGB-D aparecen varias representaciones posibles:

- imagen de profundidad;
- nube de puntos;
- imagen RGB + profundidad alineada;
- información de cámara.

La práctica futura documentará exactamente qué publica el plugin de Iron utilizado, sin asumir nombres heredados de ROS 1.

### 2.5.1. Render y headless

Los sensores basados en renderizado pueden tener requisitos diferentes de un sensor puramente físico. Ejecutar `gzserver` sin GUI no significa necesariamente que no exista render offscreen, pero la disponibilidad depende del sistema gráfico y configuración. La práctica deberá validarse en el entorno de referencia.

<a id="18-lidar"></a>
## 2.6. LiDAR y discretización angular

Para un LiDAR deben distinguirse:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["LiDAR y discretización angular"] --> B["Sensor SDF"]
    B --> C["Simulación + integración ROS"]
    C --> D["Mensaje validado"]
```

- FOV horizontal/vertical;
- número de muestras;
- resolución;
- rango mínimo y máximo;
- ruido;
- frecuencia;
- frame.

Un `LaserScan` 2D y un `PointCloud2` 3D no son representaciones intercambiables sin información geométrica.

### 2.6.1. Ray frente a GPU ray

Gazebo Classic incluye sensores basados en rayos y variantes aceleradas por GPU. La elección afecta rendimiento, dependencia gráfica y posiblemente comportamiento. La Wiki evitará prescribir una opción universal: se medirá en la fase práctica.

### 💡 Ideas importantes

- El apartado **Cámaras, profundidad y LiDAR** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Cámara RGB**, **Depth / RGB-D**, **LiDAR 2D/3D**, **Range / sonar**, **Cámaras: RGB, profundidad y calibración**, **LiDAR y discretización angular**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Cámaras, profundidad y LiDAR** conecta Cámara RGB, Depth / RGB-D, LiDAR 2D/3D, Range / sonar, Cámaras: RGB, profundidad y calibración, LiDAR y discretización angular. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-3-inerciales-posicion"></a>
# 3. IMU, GNSS y magnetómetro

### 📚 Bibliografía del apartado

- [SDFormat 1.7 specification](https://sdformat.org/spec/1.7/)
- [gazebo_plugins — ROS 2](https://docs.ros.org/en/iron/p/gazebo_plugins/)
- [sensor_msgs — ROS 2 Iron](https://docs.ros.org/en/iron/p/sensor_msgs/)
- [Gazebo Classic — ROS 2 overview](https://classic.gazebosim.org/tutorials?tut=ros2_overview)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["IMU, GNSS y magnetómetro"] --> B["Sensor SDF"]
    B --> C["Simulación + integración ROS"]
    C --> D["Mensaje validado"]
```

<a id="7-imu"></a>
## 3.1. IMU

La IMU debe quedar fijada rígidamente a un frame conocido. Se configurará ruido por componente cuando la implementación de Gazebo lo soporte y se verificará:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["IMU"] --> B["Sensor SDF"]
    B --> C["Simulación + integración ROS"]
    C --> D["Mensaje validado"]
```

```bash
ros2 topic echo /robot/imu
ros2 topic hz /robot/imu
```

En RViz2 puede combinarse con TF/visualizadores; para interpretar aceleración y gravedad consultar [IMU](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Explicacion-de-sensores#7-imu).

<a id="8-gps"></a>
## 3.2. GPS

Un GPS simulado necesita un world con referencia geográfica coherente cuando se pretenda interpretar latitud/longitud. Se documentarán parámetros de ruido y publicación ROS.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["GPS"] --> B["Sensor SDF"]
    B --> C["Simulación + integración ROS"]
    C --> D["Mensaje validado"]
```

<a id="9-magnetometro"></a>
## 3.3. Magnetómetro

Se estudiará el campo simulado, frame y ruido. Su uso principal será demostrar heading y fusión futura, no crear un modelo geomagnético de alta fidelidad.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Magnetómetro"] --> B["Sensor SDF"]
    B --> C["Simulación + integración ROS"]
    C --> D["Mensaje validado"]
```

<a id="19-imu-gps-contact"></a>
## 3.4. IMU, GNSS, contacto y fuerza/par

La configuración de una IMU debe comprobar orientación de frame, gravedad, ruido y covarianza publicada. Para GNSS habrá que definir la relación entre coordenadas del world y georreferencia cuando se utilice.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["IMU, GNSS, contacto y fuerza/par"] --> B["Sensor SDF"]
    B --> C["Simulación + integración ROS"]
    C --> D["Mensaje validado"]
```

Los sensores de contacto dependen de geometrías de `collision`, no de `visual`. Si un bumper visual toca una pared pero su collision no coincide, el sensor puede reaccionar de forma aparentemente extraña.

Un force-torque asociado a un joint requiere comprender la convención de frame y signo. Será obligatorio contrastarlo con una carga estática conocida.

### 💡 Ideas importantes

- El apartado **IMU, GNSS y magnetómetro** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**IMU**, **GPS**, **Magnetómetro**, **IMU, GNSS, contacto y fuerza/par**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**IMU, GNSS y magnetómetro** conecta IMU, GPS, Magnetómetro, IMU, GNSS, contacto y fuerza/par. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-4-contacto-fuerza"></a>
# 4. Contacto, fuerza-par y ground truth

### 📚 Bibliografía del apartado

- [SDFormat 1.7 specification](https://sdformat.org/spec/1.7/)
- [gazebo_plugins — ROS 2](https://docs.ros.org/en/iron/p/gazebo_plugins/)
- [sensor_msgs — ROS 2 Iron](https://docs.ros.org/en/iron/p/sensor_msgs/)
- [Gazebo Classic — ROS 2 overview](https://classic.gazebosim.org/tutorials?tut=ros2_overview)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Contacto, fuerza-par y ground truth"] --> B["Sensor SDF"]
    B --> C["Simulación + integración ROS"]
    C --> D["Mensaje validado"]
```

<a id="10-contacto"></a>
## 4.1. Contacto

Un contact sensor se asocia a una collision concreta. Debe identificarse correctamente el nombre de collision y comprobar si el contacto ocurre realmente según bitmasks/física.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Contacto"] --> B["Sensor SDF"]
    B --> C["Simulación + integración ROS"]
    C --> D["Mensaje validado"]
```

<a id="11-ft"></a>
## 4.2. Fuerza-par

Se configurará en la interfaz mecánica apropiada y se documentará el frame en el que se publica la wrench. Se comparará la lectura con esfuerzos aplicados conocidos para validar signos/ejes.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Fuerza-par"] --> B["Sensor SDF"]
    B --> C["Simulación + integración ROS"]
    C --> D["Mensaje validado"]
```

<a id="12-ground-truth"></a>
## 4.3. Ground truth como telemetría

Pose, velocidad y aceleración de links/joints se enlazan a [Estado y telemetría](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Estado-y-telemetria), no se mezclarán con sensores físicos. En proyectos podrá publicarse un tópico `/ground_truth/...` para comparar estimadores.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Ground truth como telemetría"] --> B["Sensor SDF"]
    B --> C["Simulación + integración ROS"]
    C --> D["Mensaje validado"]
```

### 💡 Ideas importantes

- El apartado **Contacto, fuerza-par y ground truth** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Contacto**, **Fuerza-par**, **Ground truth como telemetría**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Contacto, fuerza-par y ground truth** conecta Contacto, Fuerza-par, Ground truth como telemetría. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-5-validacion"></a>
# 5. RViz2, ruido y validación integrada

### 📚 Bibliografía del apartado

- [SDFormat 1.7 specification](https://sdformat.org/spec/1.7/)
- [gazebo_plugins — ROS 2](https://docs.ros.org/en/iron/p/gazebo_plugins/)
- [sensor_msgs — ROS 2 Iron](https://docs.ros.org/en/iron/p/sensor_msgs/)
- [Gazebo Classic — ROS 2 overview](https://classic.gazebosim.org/tutorials?tut=ros2_overview)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["RViz2, ruido y validación integrada"] --> B["Sensor SDF"]
    B --> C["Simulación + integración ROS"]
    C --> D["Mensaje validado"]
```

<a id="13-rviz"></a>
## 5.1. Visualización en RViz2

El patrón de validación de cada sensor será:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Visualización en RViz2"] --> B["Sensor SDF"]
    B --> C["Simulación + integración ROS"]
    C --> D["Mensaje validado"]
```

1. comprobar tópico y tipo;
2. comprobar frecuencia;
3. comprobar `header.frame_id`;
4. comprobar TF hasta Fixed Frame;
5. añadir display correcto en RViz2;
6. comparar lo visto en RViz2 con la escena de Gazebo.

Ejemplos:

- `Image` → panel de imagen / herramientas ROS;
- `LaserScan` → LaserScan;
- `PointCloud2` → PointCloud2;
- frames → TF;
- datos escalares/vectoriales → terminal/PlotJuggler/rqt según caso.

<a id="14-ruido"></a>
## 5.2. Ruido y validación

Para validar un modelo de ruido se recogerán muestras con el robot inmóvil y se comparará media/desviación con la configuración. Un sensor “ruidoso” debe mostrar el efecto de forma medible, no solo contener un tag `<noise>`.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Ruido y validación"] --> B["Sensor SDF"]
    B --> C["Simulación + integración ROS"]
    C --> D["Mensaje validado"]
```

> [!NOTE]
> TODO — Código: un robot didáctico con cámara, depth, LiDAR, IMU, GPS, magnetómetro, contacto y force-torque; launch para Gazebo + RViz2 y consumidores C++/Python cuando proceda.

> [!NOTE]
> TODO — Vídeo: recorrido del robot por un mundo mientras RViz2 muestra simultáneamente cámara, LiDAR, nube de puntos y TF.

<a id="20-validacion-integrada"></a>
## 5.3. Validación integrada Gazebo + ROS + RViz2

Cada sensor de la fase práctica deberá superar cuatro niveles:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Validación integrada Gazebo + ROS + RViz2"] --> B["Sensor SDF"]
    B --> C["Simulación + integración ROS"]
    C --> D["Mensaje validado"]
```

1. **Gazebo:** está cargado y actualiza;
2. **ROS:** existe el mensaje esperado;
3. **semántica:** frame, unidades, tiempo y covarianza son correctos;
4. **experimento:** el valor coincide con una escena conocida.

RViz2 ayuda a inspeccionar, pero no sustituye una comprobación numérica.

> [!NOTE]
> TODO — Vídeo: dashboard de validación con Gazebo, RViz2 y terminal/gráficas mostrando simultáneamente el estado ground truth y varias mediciones.

### 💡 Ideas importantes

- El apartado **RViz2, ruido y validación integrada** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Visualización en RViz2**, **Ruido y validación**, **Validación integrada Gazebo + ROS + RViz2**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**RViz2, ruido y validación integrada** conecta Visualización en RViz2, Ruido y validación, Validación integrada Gazebo + ROS + RViz2. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


## 📚 Bibliografía general de la hoja

- [SDFormat 1.7 specification](https://sdformat.org/spec/1.7/)
- [gazebo_plugins — ROS 2](https://docs.ros.org/en/iron/p/gazebo_plugins/)
- [sensor_msgs — ROS 2 Iron](https://docs.ros.org/en/iron/p/sensor_msgs/)
- [Gazebo Classic — ROS 2 overview](https://classic.gazebosim.org/tutorials?tut=ros2_overview)
- [REP-103 — Standard Units of Measure and Coordinate Conventions](https://www.ros.org/reps/rep-0103.html)
- [Gazebo Classic — Tutorials](https://classic.gazebosim.org/tutorials)
- [gazebo_ros 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/)

## ➡️ Siguiente lectura recomendada

Continúa con **[Entornos y mundos](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Entornos-y-mundos)**. La secuencia está diseñada para que los conceptos de esta hoja se utilicen inmediatamente en la siguiente.

---
[⬅️ Explicación de sensores](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Explicacion-de-sensores) · [🏠 Home](https://github.com/IvanCS-Chenfu/Gazebo/wiki) · [➡️ Entornos y mundos](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Entornos-y-mundos)
