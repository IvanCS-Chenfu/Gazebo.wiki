<a id="inicio"></a>
# Sensores en Gazebo Classic

> Cómo añadir, configurar, publicar y visualizar sensores simulados. Para entender físicamente cada medida, consultar primero [Explicación de sensores](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Explicacion-de-sensores).

## 📌 Ficha rápida
| Campo | Información |
|---|---|
| Nivel | Intermedio |
| Descripción | URDF `<gazebo>` / SDF `<sensor>` |
| Integración | `gazebo_plugins`, `sensor_msgs`, RViz2 |

<a id="indice"></a>
## 📑 Índice
1. [Arquitectura de un sensor](#1-arquitectura)
2. [Parámetros comunes](#2-comunes)
3. [Cámara RGB](#3-camera)
4. [Depth / RGB-D](#4-depth)
5. [LiDAR 2D/3D](#5-lidar)
6. [Range/sonar](#6-range)
7. [IMU](#7-imu)
8. [GPS](#8-gps)
9. [Magnetómetro](#9-magnetometro)
10. [Contacto](#10-contacto)
11. [Fuerza-par](#11-ft)
12. [Ground truth como telemetría](#12-ground-truth)
13. [Visualización en RViz2](#13-rviz)
14. [Ruido y validación](#14-ruido)

<a id="1-arquitectura"></a>
# 1. Arquitectura de un sensor

En SDF, un sensor se asocia normalmente a un link:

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
# 2. Parámetros comunes

Aunque cada sensor tiene campos propios, se repiten ideas:

- `update_rate`;
- pose del sensor respecto al link;
- `always_on`;
- visualización del sensor en GUI;
- ruido;
- tópico/frame configurado por plugin;
- clipping/range/FOV/resolution.

La frecuencia configurada no garantiza que el consumidor reciba exactamente esa tasa si la simulación no mantiene RTF o el plugin aplica throttling.

<a id="3-camera"></a>
# 3. Cámara RGB

Conceptualmente se configurarán:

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
# 4. Depth / RGB-D

Una depth camera puede producir imagen de profundidad y/o point cloud. Es importante validar convención de unidades, frame óptico y relación con intrínsecos.

> **🖼️ Imagen pendiente:** Gazebo mostrando la escena, RViz2 mostrando imagen RGB y nube de puntos coloreada.

<a id="5-lidar"></a>
# 5. LiDAR 2D/3D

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
# 6. Range / sonar

Se utilizará para ilustrar sensores de un único rango/FOV limitado y su publicación como `sensor_msgs/Range` cuando el plugin correspondiente lo permita.

<a id="7-imu"></a>
# 7. IMU

La IMU debe quedar fijada rígidamente a un frame conocido. Se configurará ruido por componente cuando la implementación de Gazebo lo soporte y se verificará:

```bash
ros2 topic echo /robot/imu
ros2 topic hz /robot/imu
```

En RViz2 puede combinarse con TF/visualizadores; para interpretar aceleración y gravedad consultar [IMU](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Explicacion-de-sensores#7-imu).

<a id="8-gps"></a>
# 8. GPS

Un GPS simulado necesita un world con referencia geográfica coherente cuando se pretenda interpretar latitud/longitud. Se documentarán parámetros de ruido y publicación ROS.

<a id="9-magnetometro"></a>
# 9. Magnetómetro

Se estudiará el campo simulado, frame y ruido. Su uso principal será demostrar heading y fusión futura, no crear un modelo geomagnético de alta fidelidad.

<a id="10-contacto"></a>
# 10. Contacto

Un contact sensor se asocia a una collision concreta. Debe identificarse correctamente el nombre de collision y comprobar si el contacto ocurre realmente según bitmasks/física.

<a id="11-ft"></a>
# 11. Fuerza-par

Se configurará en la interfaz mecánica apropiada y se documentará el frame en el que se publica la wrench. Se comparará la lectura con esfuerzos aplicados conocidos para validar signos/ejes.

<a id="12-ground-truth"></a>
# 12. Ground truth como telemetría

Pose, velocidad y aceleración de links/joints se enlazan a [Estado y telemetría](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Estado-y-telemetria), no se mezclarán con sensores físicos. En proyectos podrá publicarse un tópico `/ground_truth/...` para comparar estimadores.

<a id="13-rviz"></a>
# 13. Visualización en RViz2

El patrón de validación de cada sensor será:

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
# 14. Ruido y validación

Para validar un modelo de ruido se recogerán muestras con el robot inmóvil y se comparará media/desviación con la configuración. Un sensor “ruidoso” debe mostrar el efecto de forma medible, no solo contener un tag `<noise>`.

> **💻 Código completo pendiente:** un robot didáctico con cámara, depth, LiDAR, IMU, GPS, magnetómetro, contacto y force-torque; launch para Gazebo + RViz2 y consumidores C++/Python cuando proceda.

> **🎥 Vídeo pendiente:** recorrido del robot por un mundo mientras RViz2 muestra simultáneamente cámara, LiDAR, nube de puntos y TF.

## Bibliografía y enlaces de interés

- [Gazebo Classic guided sensor tutorials](https://classic.gazebosim.org/tutorials?cat=guided_i) — LiDAR, ruido y sensores.
- [Gazebo plugins in ROS](https://classic.gazebosim.org/tutorials?tut=ros_gzplugins) — publicación de sensores hacia ROS.
- [gazebo_plugins documentation — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_plugins/) — plugins disponibles para Iron.
- [sensor_msgs — ROS 2 Iron](https://docs.ros.org/en/iron/p/sensor_msgs/) — mensajes estándar.
- [Explicación de sensores](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Explicacion-de-sensores) — teoría conceptual usada en esta hoja.

---
[⬅️ Explicación de sensores](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Explicacion-de-sensores) · [🏠 Home](https://github.com/IvanCS-Chenfu/Gazebo/wiki) · [➡️ Entornos y mundos](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Entornos-y-mundos)
