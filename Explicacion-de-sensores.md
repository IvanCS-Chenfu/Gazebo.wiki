<a id="inicio"></a>
# Explicación de sensores

> Hoja conceptual independiente de Gazebo. Explica qué mide cada sensor, qué errores tiene y cómo interpretar sus datos. En el futuro podrá migrarse a un repositorio específico de sensores. La hoja [Sensores en Gazebo](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Sensores-en-Gazebo) se centra en la simulación concreta.

## 📌 Ficha rápida
| Campo | Información |
|---|---|
| Nivel | Básico → Avanzado |
| Sensores | cámara, RGB-D, LiDAR, range/sonar, IMU, GPS, magnetómetro, contacto, fuerza-par |
| Enfoque | principio físico → modelo de medida → errores → mensaje ROS → visualización |

<a id="indice"></a>
## 📑 Índice
1. [Modelo general de un sensor](#1-modelo)
2. [Ruido, bias, resolución y frecuencia](#2-errores)
3. [Cámara RGB](#3-camera)
4. [Cámara de profundidad y RGB-D](#4-depth)
5. [LiDAR](#5-lidar)
6. [Range / sonar](#6-range)
7. [IMU](#7-imu)
8. [GPS/GNSS](#8-gps)
9. [Magnetómetro](#9-magnetometro)
10. [Contacto / bumper](#10-contacto)
11. [Fuerza-par](#11-ft)
12. [Ground truth y sensores virtuales](#12-ground-truth)
13. [Sincronización y timestamps](#13-tiempo)

<a id="1-modelo"></a>
# 1. Modelo general de un sensor

Una medida puede escribirse conceptualmente como:

```math
z = h(x) + b + n
```

Donde `x` es el estado real, `h` el modelo de observación, `b` un bias y `n` ruido. En sensores reales también aparecen saturación, cuantización, latencia, drift, errores de calibración y fallos.

Una simulación útil no debe limitarse a “publicar el ground truth” cuando pretende evaluar percepción o estimación.

<a id="2-errores"></a>
# 2. Ruido, bias, resolución y frecuencia

Conceptos:

- **ruido**: variación aleatoria de medida;
- **bias**: offset sistemático;
- **drift**: evolución lenta del error;
- **resolución**: incremento mínimo distinguible;
- **rango**: intervalo medible;
- **saturación**: valores fuera del rango máximo;
- **frecuencia**: muestras por segundo;
- **latencia**: retraso entre fenómeno y dato disponible;
- **FOV**: campo de visión angular.

La desviación estándar `σ` de una gaussiana se utiliza con frecuencia como modelo de ruido básico, aunque no representa todos los errores reales.

<a id="3-camera"></a>
# 3. Cámara RGB

Una cámara proyecta puntos 3D sobre el plano imagen. El modelo pinhole ideal puede expresarse como:

```math
s\begin{bmatrix}u\\v\\1\end{bmatrix} =
K\begin{bmatrix}R&t\end{bmatrix}
\begin{bmatrix}X\\Y\\Z\\1\end{bmatrix}
```

`K` contiene parámetros intrínsecos (`fx`, `fy`, `cx`, `cy`). En cámara real se añaden distorsiones de lente y otros efectos.

La explicación de calibración, intrínsecos y procesamiento de imágenes debe apoyarse prioritariamente en la [hoja OpenCV de Visión por Computador](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV). Si algún concepto necesario no está cubierto allí, esta sección debe ampliarse sin duplicar innecesariamente el resto de la wiki.

Mensajes ROS habituales:

- `sensor_msgs/msg/Image`;
- `sensor_msgs/msg/CameraInfo`.

<a id="4-depth"></a>
# 4. Cámara de profundidad y RGB-D

Una cámara de profundidad proporciona una estimación de distancia/profundidad por píxel. Una RGB-D combina imagen de color y profundidad con calibración espacial/temporal conocida.

Debe diferenciarse entre:

- profundidad `Z` respecto al eje óptico;
- rango euclídeo al punto;
- nube de puntos reconstruida.

La conversión a 3D utiliza intrínsecos de cámara y la convención de frame óptico.

<a id="5-lidar"></a>
# 5. LiDAR

Un LiDAR mide distancias mediante tiempo de vuelo u otros métodos ópticos. Parámetros clave:

- número de haces;
- FOV horizontal/vertical;
- resolución angular;
- rango mínimo/máximo;
- frecuencia de escaneo;
- ruido de distancia.

LiDAR 2D suele representarse como `LaserScan`; LiDAR 3D como `PointCloud2` o estructuras equivalentes.

<a id="6-range"></a>
# 6. Range / sonar

Sensores de rango devuelven una distancia o haz limitado. En ultrasonidos reales aparecen FOV amplio, rebotes y dependencia de material/ángulo. Una simulación de rayos simple es una aproximación, no una reproducción acústica completa.

<a id="7-imu"></a>
# 7. IMU

Una IMU combina acelerómetro y giróscopo; algunos dispositivos incluyen magnetómetro.

El acelerómetro ideal mide **specific force**, no “aceleración del mundo” directamente:

```math
f = a - g
```

expresada en el frame del sensor. Por eso una IMU inmóvil sobre una mesa no se interpreta como simplemente `0 m/s²` en todos los contextos.

El giróscopo mide velocidad angular. Errores importantes: bias, random walk, ruido y desalineamiento.

`Imu` puede incluir orientación, velocidad angular, aceleración lineal y matrices de covarianza. La orientación solo tiene sentido si el sensor/sistema realmente la estima o simula.

<a id="8-gps"></a>
# 8. GPS/GNSS

GNSS estima posición geográfica a partir de señales satelitales. En simulación se suele modelar latitud, longitud, altitud y ruido, pero un entorno real añade multipath, ocultaciones, geometría satelital y errores atmosféricos.

ROS utiliza habitualmente `sensor_msgs/msg/NavSatFix`.

<a id="9-magnetometro"></a>
# 9. Magnetómetro

Mide campo magnético en el frame del sensor. Puede emplearse como referencia de heading, pero en robots reales sufre perturbaciones hard/soft iron y campos locales.

ROS: `sensor_msgs/msg/MagneticField`.

<a id="10-contacto"></a>
# 10. Contacto / bumper

Un sensor de contacto informa de colisiones entre geometrías. Puede incluir nombres de collisions, puntos, normales y fuerzas dependiendo de la interfaz.

No sustituye a un sensor force-torque: detectar “hay contacto” y medir un wrench son problemas diferentes.

<a id="11-ft"></a>
# 11. Fuerza-par

Un sensor force-torque mide una wrench:

```math
W = \begin{bmatrix}F_x&F_y&F_z&\tau_x&\tau_y&\tau_z\end{bmatrix}^T
```

Es frecuente colocarlo en joints o interfaces mecánicas. El frame del sensor es imprescindible para interpretar signos y ejes.

<a id="12-ground-truth"></a>
# 12. Ground truth y sensores virtuales

Pose, velocidad o aceleración obtenidas directamente del simulador son excelentes para evaluación:

```math
e_p = \|p_{estimada} - p_{gt}\|
```

Pero deben etiquetarse como `ground_truth` para no confundirlas con una medida física realizable.

<a id="13-tiempo"></a>
# 13. Sincronización y timestamps

Un sistema multisensor necesita:

- timestamps coherentes;
- frames conocidos;
- frecuencias documentadas;
- sincronización aproximada/exacta según algoritmo;
- `use_sim_time` cuando los datos proceden de Gazebo.

Sin esto, fusionar cámara, LiDAR e IMU puede fallar aunque cada tópico individual parezca correcto.

> **🖼️ Imagen pendiente:** esquema de un robot mostrando frames y FOV de cámara, LiDAR e IMU.

> **🎥 Vídeo pendiente:** RViz2 mostrando simultáneamente imagen, LaserScan/PointCloud2 e IMU/TF de un robot simulado.

## Bibliografía y enlaces de interés

- [Visión por Computador — OpenCV](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki/OpenCV) — cámara, calibración y procesamiento cuando ya esté desarrollado allí.
- [ROS 2 sensor_msgs](https://docs.ros.org/en/iron/p/sensor_msgs/) — definiciones de mensajes de sensores.
- [Gazebo Classic sensor noise tutorial](https://classic.gazebosim.org/tutorials?cat=guided_i) — modelado de ruido en simulación.
- [REP 103](https://www.ros.org/reps/rep-0103.html) — convenciones de unidades y frames ROS.
- [REP 145](https://www.ros.org/reps/rep-0145.html) — convenciones de IMU en ROS.

---
[⬅️ Actuadores](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Actuadores) · [🏠 Home](https://github.com/IvanCS-Chenfu/Gazebo/wiki) · [➡️ Sensores en Gazebo](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Sensores-en-Gazebo)
