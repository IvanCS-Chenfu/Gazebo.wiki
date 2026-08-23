<a id="inicio"></a>
# Explicación de sensores

> Hoja conceptual independiente de Gazebo. Explica qué mide cada sensor, qué errores tiene y cómo interpretar sus datos. En el futuro podrá migrarse a un repositorio específico de sensores. La hoja [Sensores en Gazebo](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Sensores-en-Gazebo) se centra en la simulación concreta.

## 📌 Ficha rápida
| Campo | Información |
|---|---|
| Nivel | Básico → Avanzado |
| Sensores | cámara, RGB-D, LiDAR, range/sonar, IMU, GPS, magnetómetro, contacto, fuerza-par |
| Enfoque | principio físico → modelo de medida → errores → mensaje ROS → visualización |

<a id="antes-de-leer"></a>
## 🧭 Antes de leer esta página

**Conocimientos previos:** Probabilidad básica, señales y sistemas, cinemática y frames. Las derivaciones profundas de visión pertenecen a la wiki de Visión por Computador.

Antes de continuar conviene tener claras estas ideas:

- Esta hoja contiene teoría transversal y está diseñada para poder migrarse a otra subwiki en el futuro.
- Una medida no es “el estado con ruido”: puede incluir proyección, discretización, saturación, latencia y modelos de error.
- Ground truth es una referencia de evaluación, no un sensor físicamente realizable.

La hoja pertenece a **teoría general de medición aplicable a sensores reales y simulados** y su objetivo es explicar modelo de medida, ruido, sesgo, resolución, frecuencia, latencia, frames y principales familias de sensores.

<a id="indice"></a>
## 📑 Índice maestro

1. [Modelo de medida e incertidumbre](#apartado-1-modelo-medida)
   - 1.1. [Modelo general de un sensor](#1-modelo)
   - 1.2. [Ruido, bias, resolución y frecuencia](#2-errores)
   - 1.3. [Cadena completa de una medición](#14-cadena-medida)
   - 1.4. [Muestreo, ancho de banda y aliasing](#15-muestreo-aliasing)
   - 1.5. [Incertidumbre y covarianza](#16-covarianza)
2. [Sensores ópticos y de rango](#apartado-2-opticos-rango)
   - 2.1. [Cámara RGB](#3-camera)
   - 2.2. [Cámara de profundidad y RGB-D](#4-depth)
   - 2.3. [LiDAR](#5-lidar)
   - 2.4. [Range / sonar](#6-range)
3. [Sensores inerciales y de referencia global](#apartado-3-inerciales-globales)
   - 3.1. [IMU](#7-imu)
   - 3.2. [GPS/GNSS](#8-gps)
   - 3.3. [Magnetómetro](#9-magnetometro)
4. [Contacto, fuerza-par y ground truth](#apartado-4-contacto-fuerza-groundtruth)
   - 4.1. [Contacto / bumper](#10-contacto)
   - 4.2. [Fuerza-par](#11-ft)
   - 4.3. [Ground truth y sensores virtuales](#12-ground-truth)
5. [Qué mide cada sensor, tiempo y validación](#apartado-5-semantica-validacion)
   - 5.1. [Qué mide realmente cada familia](#17-sensores-especificos)
   - 5.2. [Sincronización y timestamps](#13-tiempo)
   - 5.3. [Validar un sensor](#18-validacion-sensor)

<a id="mapa-mental-general"></a>
## 🧠 Mapa mental general de la hoja

```mermaid
flowchart LR
    X["Magnitud física"]
    H["Modelo h(x)"]
    ERR["Bias + ruido + cuantización"]
    TIME["Muestreo + latencia"]
    Z["Medida z"]
    EST["Estimador / control"]
    X --> H
    H --> ERR
    ERR --> Z
    TIME --> Z
    Z --> EST
```

<a id="apartado-1-modelo-medida"></a>
# 1. Modelo de medida e incertidumbre

### 📚 Bibliografía del apartado

- [sensor_msgs — ROS 2 Iron](https://docs.ros.org/en/iron/p/sensor_msgs/)
- [REP-103 — Standard Units of Measure and Coordinate Conventions](https://www.ros.org/reps/rep-0103.html)
- [REP-145 — Conventions for IMU Sensor Drivers](https://www.ros.org/reps/rep-0145.html)
- [Gazebo Classic — Tutorials](https://classic.gazebosim.org/tutorials)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Modelo de medida e incertidumbre"] --> B["Magnitud real"]
    B --> C["Modelo de medida y errores"]
    C --> D["Dato interpretable"]
```

<a id="1-modelo"></a>
## 1.1. Modelo general de un sensor

Una medida puede escribirse conceptualmente como:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Modelo general de un sensor"] --> B["Magnitud real"]
    B --> C["Modelo de medida y errores"]
    C --> D["Dato interpretable"]
```

```math
z = h(x) + b + n
```

Donde `x` es el estado real, `h` el modelo de observación, `b` un bias y `n` ruido. En sensores reales también aparecen saturación, cuantización, latencia, drift, errores de calibración y fallos.

Una simulación útil no debe limitarse a “publicar el ground truth” cuando pretende evaluar percepción o estimación.

<a id="2-errores"></a>
## 1.2. Ruido, bias, resolución y frecuencia

Este subapartado desarrolla **Ruido, bias, resolución y frecuencia** dentro del marco de teoría general de medición aplicable a sensores reales y simulados. El objetivo es fijar su significado antes de utilizarlo en configuraciones, APIs o prácticas.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Ruido, bias, resolución y frecuencia"] --> B["Magnitud real"]
    B --> C["Modelo de medida y errores"]
    C --> D["Dato interpretable"]
```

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

<a id="14-cadena-medida"></a>
## 1.3. Cadena completa de una medición

Un modelo útil de sensor puede descomponerse:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Cadena completa de una medición"] --> B["Magnitud real"]
    B --> C["Modelo de medida y errores"]
    C --> D["Dato interpretable"]
```

```text
magnitud física
   ↓
principio de medida / modelo geométrico
   ↓
respuesta del sensor
   ↓
ruido + sesgo + deriva
   ↓
saturación / cuantización
   ↓
muestreo
   ↓
timestamp + frame
   ↓
mensaje
```

No todos los sensores necesitan representar cada bloque explícitamente, pero este esquema ayuda a preguntar qué simplificaciones se están haciendo.

### 1.3.1. Exactitud, precisión y resolución

**Exactitud** describe proximidad al valor verdadero.  
**Precisión** describe dispersión de medidas repetidas.  
**Resolución** describe el cambio mínimo representable o distinguible.

Un sensor puede ser preciso pero tener un bias grande, por lo que sus medidas se agrupan estrechamente alrededor de un valor equivocado. También puede tener alta resolución digital sin ser exacto.

### 1.3.2. Sesgo y deriva

Un bias constante puede modelarse como:

```math
z = h(x) + b + n
```

pero muchos sensores tienen bias dependiente de temperatura o que evoluciona en el tiempo. Para una IMU, la integración hace que pequeños errores persistentes provoquen un error de estado creciente.

<a id="15-muestreo-aliasing"></a>
## 1.4. Muestreo, ancho de banda y aliasing

Muestrear a una frecuencia concreta no garantiza que una señal pueda reconstruirse correctamente. Si el fenómeno contiene variaciones más rápidas que la capacidad de medida, puede aparecer aliasing.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Muestreo, ancho de banda y aliasing"] --> B["Magnitud real"]
    B --> C["Modelo de medida y errores"]
    C --> D["Dato interpretable"]
```

En simulación es fácil crear un sensor a 10 Hz dentro de una dinámica que cambia a cientos de Hz. El dato será perfectamente “digital” y aun así insuficiente.

También debe distinguirse:

- frecuencia física del fenómeno;
- frecuencia del solver;
- frecuencia del sensor;
- frecuencia de publicación;
- frecuencia del consumidor.

### 1.4.1. Latencia

Una medición con timestamp $`t`$ puede llegar al algoritmo después. La latencia puede incluir adquisición, procesamiento, transporte y cola. En fusión multisensor, ignorarla equivale a combinar estados correspondientes a instantes diferentes.

<a id="16-covarianza"></a>
## 1.5. Incertidumbre y covarianza

Una desviación estándar escalar es suficiente para variables unidimensionales independientes, pero sensores vectoriales pueden tener errores correlacionados.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Incertidumbre y covarianza"] --> B["Magnitud real"]
    B --> C["Modelo de medida y errores"]
    C --> D["Dato interpretable"]
```

La matriz de covarianza:

```math
\Sigma = E[(x-\mu)(x-\mu)^T]
```

describe varianzas en la diagonal y correlaciones fuera de ella.

En ROS 2 varios mensajes de sensores y estimación incluyen covarianzas. Rellenarlas con ceros sin pensar puede interpretarse de forma distinta según el mensaje o algoritmo; deben documentarse las convenciones exactas.

### 💡 Ideas importantes

- El apartado **Modelo de medida e incertidumbre** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Modelo general de un sensor**, **Ruido, bias, resolución y frecuencia**, **Cadena completa de una medición**, **Muestreo, ancho de banda y aliasing**, **Incertidumbre y covarianza**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Modelo de medida e incertidumbre** conecta Modelo general de un sensor, Ruido, bias, resolución y frecuencia, Cadena completa de una medición, Muestreo, ancho de banda y aliasing, Incertidumbre y covarianza. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-2-opticos-rango"></a>
# 2. Sensores ópticos y de rango

### 📚 Bibliografía del apartado

- [sensor_msgs — ROS 2 Iron](https://docs.ros.org/en/iron/p/sensor_msgs/)
- [REP-103 — Standard Units of Measure and Coordinate Conventions](https://www.ros.org/reps/rep-0103.html)
- [REP-145 — Conventions for IMU Sensor Drivers](https://www.ros.org/reps/rep-0145.html)
- [Gazebo Classic — Tutorials](https://classic.gazebosim.org/tutorials)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Sensores ópticos y de rango"] --> B["Magnitud real"]
    B --> C["Modelo de medida y errores"]
    C --> D["Dato interpretable"]
```

<a id="3-camera"></a>
## 2.1. Cámara RGB

Una cámara proyecta puntos 3D sobre el plano imagen. El modelo pinhole ideal puede expresarse como:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Cámara RGB"] --> B["Magnitud real"]
    B --> C["Modelo de medida y errores"]
    C --> D["Dato interpretable"]
```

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
## 2.2. Cámara de profundidad y RGB-D

Una cámara de profundidad proporciona una estimación de distancia/profundidad por píxel. Una RGB-D combina imagen de color y profundidad con calibración espacial/temporal conocida.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Cámara de profundidad y RGB-D"] --> B["Magnitud real"]
    B --> C["Modelo de medida y errores"]
    C --> D["Dato interpretable"]
```

Debe diferenciarse entre:

- profundidad `Z` respecto al eje óptico;
- rango euclídeo al punto;
- nube de puntos reconstruida.

La conversión a 3D utiliza intrínsecos de cámara y la convención de frame óptico.

<a id="5-lidar"></a>
## 2.3. LiDAR

Un LiDAR mide distancias mediante tiempo de vuelo u otros métodos ópticos. Parámetros clave:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["LiDAR"] --> B["Magnitud real"]
    B --> C["Modelo de medida y errores"]
    C --> D["Dato interpretable"]
```

- número de haces;
- FOV horizontal/vertical;
- resolución angular;
- rango mínimo/máximo;
- frecuencia de escaneo;
- ruido de distancia.

LiDAR 2D suele representarse como `LaserScan`; LiDAR 3D como `PointCloud2` o estructuras equivalentes.

<a id="6-range"></a>
## 2.4. Range / sonar

Sensores de rango devuelven una distancia o haz limitado. En ultrasonidos reales aparecen FOV amplio, rebotes y dependencia de material/ángulo. Una simulación de rayos simple es una aproximación, no una reproducción acústica completa.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Range / sonar"] --> B["Magnitud real"]
    B --> C["Modelo de medida y errores"]
    C --> D["Dato interpretable"]
```

### 💡 Ideas importantes

- El apartado **Sensores ópticos y de rango** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Cámara RGB**, **Cámara de profundidad y RGB-D**, **LiDAR**, **Range / sonar**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Sensores ópticos y de rango** conecta Cámara RGB, Cámara de profundidad y RGB-D, LiDAR, Range / sonar. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-3-inerciales-globales"></a>
# 3. Sensores inerciales y de referencia global

### 📚 Bibliografía del apartado

- [sensor_msgs — ROS 2 Iron](https://docs.ros.org/en/iron/p/sensor_msgs/)
- [REP-103 — Standard Units of Measure and Coordinate Conventions](https://www.ros.org/reps/rep-0103.html)
- [REP-145 — Conventions for IMU Sensor Drivers](https://www.ros.org/reps/rep-0145.html)
- [Gazebo Classic — Tutorials](https://classic.gazebosim.org/tutorials)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Sensores inerciales y de referencia global"] --> B["Magnitud real"]
    B --> C["Modelo de medida y errores"]
    C --> D["Dato interpretable"]
```

<a id="7-imu"></a>
## 3.1. IMU

Una IMU combina acelerómetro y giróscopo; algunos dispositivos incluyen magnetómetro.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["IMU"] --> B["Magnitud real"]
    B --> C["Modelo de medida y errores"]
    C --> D["Dato interpretable"]
```

El acelerómetro ideal mide **specific force**, no “aceleración del mundo” directamente:

```math
f = a - g
```

expresada en el frame del sensor. Por eso una IMU inmóvil sobre una mesa no se interpreta como simplemente `0 m/s²` en todos los contextos.

El giróscopo mide velocidad angular. Errores importantes: bias, random walk, ruido y desalineamiento.

`Imu` puede incluir orientación, velocidad angular, aceleración lineal y matrices de covarianza. La orientación solo tiene sentido si el sensor/sistema realmente la estima o simula.

<a id="8-gps"></a>
## 3.2. GPS/GNSS

GNSS estima posición geográfica a partir de señales satelitales. En simulación se suele modelar latitud, longitud, altitud y ruido, pero un entorno real añade multipath, ocultaciones, geometría satelital y errores atmosféricos.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["GPS/GNSS"] --> B["Magnitud real"]
    B --> C["Modelo de medida y errores"]
    C --> D["Dato interpretable"]
```

ROS utiliza habitualmente `sensor_msgs/msg/NavSatFix`.

<a id="9-magnetometro"></a>
## 3.3. Magnetómetro

Mide campo magnético en el frame del sensor. Puede emplearse como referencia de heading, pero en robots reales sufre perturbaciones hard/soft iron y campos locales.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Magnetómetro"] --> B["Magnitud real"]
    B --> C["Modelo de medida y errores"]
    C --> D["Dato interpretable"]
```

ROS: `sensor_msgs/msg/MagneticField`.

### 💡 Ideas importantes

- El apartado **Sensores inerciales y de referencia global** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**IMU**, **GPS/GNSS**, **Magnetómetro**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Sensores inerciales y de referencia global** conecta IMU, GPS/GNSS, Magnetómetro. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-4-contacto-fuerza-groundtruth"></a>
# 4. Contacto, fuerza-par y ground truth

### 📚 Bibliografía del apartado

- [sensor_msgs — ROS 2 Iron](https://docs.ros.org/en/iron/p/sensor_msgs/)
- [REP-103 — Standard Units of Measure and Coordinate Conventions](https://www.ros.org/reps/rep-0103.html)
- [REP-145 — Conventions for IMU Sensor Drivers](https://www.ros.org/reps/rep-0145.html)
- [Gazebo Classic — Tutorials](https://classic.gazebosim.org/tutorials)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Contacto, fuerza-par y ground truth"] --> B["Magnitud real"]
    B --> C["Modelo de medida y errores"]
    C --> D["Dato interpretable"]
```

<a id="10-contacto"></a>
## 4.1. Contacto / bumper

Un sensor de contacto informa de colisiones entre geometrías. Puede incluir nombres de collisions, puntos, normales y fuerzas dependiendo de la interfaz.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Contacto / bumper"] --> B["Magnitud real"]
    B --> C["Modelo de medida y errores"]
    C --> D["Dato interpretable"]
```

No sustituye a un sensor force-torque: detectar “hay contacto” y medir un wrench son problemas diferentes.

<a id="11-ft"></a>
## 4.2. Fuerza-par

Un sensor force-torque mide una wrench:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Fuerza-par"] --> B["Magnitud real"]
    B --> C["Modelo de medida y errores"]
    C --> D["Dato interpretable"]
```

```math
W = \begin{bmatrix}F_x&F_y&F_z&\tau_x&\tau_y&\tau_z\end{bmatrix}^T
```

Es frecuente colocarlo en joints o interfaces mecánicas. El frame del sensor es imprescindible para interpretar signos y ejes.

<a id="12-ground-truth"></a>
## 4.3. Ground truth y sensores virtuales

Pose, velocidad o aceleración obtenidas directamente del simulador son excelentes para evaluación:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Ground truth y sensores virtuales"] --> B["Magnitud real"]
    B --> C["Modelo de medida y errores"]
    C --> D["Dato interpretable"]
```

```math
e_p = \|p_{estimada} - p_{gt}\|
```

Pero deben etiquetarse como `ground_truth` para no confundirlas con una medida física realizable.

### 💡 Ideas importantes

- El apartado **Contacto, fuerza-par y ground truth** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Contacto / bumper**, **Fuerza-par**, **Ground truth y sensores virtuales**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Contacto, fuerza-par y ground truth** conecta Contacto / bumper, Fuerza-par, Ground truth y sensores virtuales. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-5-semantica-validacion"></a>
# 5. Qué mide cada sensor, tiempo y validación

### 📚 Bibliografía del apartado

- [sensor_msgs — ROS 2 Iron](https://docs.ros.org/en/iron/p/sensor_msgs/)
- [REP-103 — Standard Units of Measure and Coordinate Conventions](https://www.ros.org/reps/rep-0103.html)
- [REP-145 — Conventions for IMU Sensor Drivers](https://www.ros.org/reps/rep-0145.html)
- [Gazebo Classic — Tutorials](https://classic.gazebosim.org/tutorials)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Qué mide cada sensor, tiempo y validación"] --> B["Magnitud real"]
    B --> C["Modelo de medida y errores"]
    C --> D["Dato interpretable"]
```

<a id="17-sensores-especificos"></a>
## 5.1. Qué mide realmente cada familia

Este subapartado desarrolla **Qué mide realmente cada familia** dentro del marco de teoría general de medición aplicable a sensores reales y simulados. El objetivo es fijar su significado antes de utilizarlo en configuraciones, APIs o prácticas.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Qué mide realmente cada familia"] --> B["Magnitud real"]
    B --> C["Modelo de medida y errores"]
    C --> D["Dato interpretable"]
```

### 5.1.1. Cámara

Una cámara RGB no devuelve “objetos”; devuelve una proyección discretizada de radiancia/color sobre píxeles, después de un modelo óptico y de imagen. Detección, segmentación y profundidad inferida pertenecen a algoritmos posteriores salvo que el sensor simulado modele directamente esas salidas.

### 5.1.2. LiDAR

Un LiDAR mide rangos a lo largo de direcciones de emisión. Una nube de puntos aparece después de transformar cada rango y dirección a coordenadas. FOV, resolución angular, mínimo/máximo rango y ruido condicionan la geometría resultante.

### 5.1.3. IMU

Una IMU típica combina acelerómetros y giróscopos. La aceleración medida por un acelerómetro está relacionada con fuerza específica y gravedad según convención; no debe equipararse sin más a la segunda derivada de la posición world. REP-145 fija convenciones importantes para ROS.

### 5.1.4. GNSS

Un receptor GNSS entrega estimaciones relacionadas con posición geográfica y puede incluir velocidad, covarianza y estado de solución. Un simulador puede generar una versión idealizada; eso no reproduce automáticamente multipath, geometría satelital o errores ionosféricos.

### 5.1.5. Fuerza-par

Un sensor de fuerza/par mide un wrench respecto a un frame definido, normalmente asociado a una unión o elemento estructural. Signos y acción/reacción deben documentarse cuidadosamente.

<a id="13-tiempo"></a>
## 5.2. Sincronización y timestamps

Un sistema multisensor necesita:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Sincronización y timestamps"] --> B["Magnitud real"]
    B --> C["Modelo de medida y errores"]
    C --> D["Dato interpretable"]
```

- timestamps coherentes;
- frames conocidos;
- frecuencias documentadas;
- sincronización aproximada/exacta según algoritmo;
- `use_sim_time` cuando los datos proceden de Gazebo.

Sin esto, fusionar cámara, LiDAR e IMU puede fallar aunque cada tópico individual parezca correcto.

> [!NOTE]
> TODO — Imagen: esquema de un robot mostrando frames y FOV de cámara, LiDAR e IMU.

> [!NOTE]
> TODO — Vídeo: RViz2 mostrando simultáneamente imagen, LaserScan/PointCloud2 e IMU/TF de un robot simulado.

<a id="18-validacion-sensor"></a>
## 5.3. Validar un sensor

Una validación útil necesita una situación cuyo resultado pueda predecirse.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Validar un sensor"] --> B["Magnitud real"]
    B --> C["Modelo de medida y errores"]
    C --> D["Dato interpretable"]
```

Ejemplos:

- IMU inmóvil y orientada de forma conocida;
- LiDAR frente a una pared a distancia medida;
- cámara de una escena con geometría conocida;
- sensor de fuerza bajo una carga estática;
- contacto activado por una colisión controlada.

Después se comparan:

```text
configuración
→ ground truth
→ medida esperada
→ medida obtenida
→ error
```

Solo entonces tiene sentido afirmar que el sensor está “bien configurado”.

> [!NOTE]
> TODO — Código: cuaderno/paquete de validación común que calcule media, desviación, bias y error frente a ground truth para los sensores que se implementen.

### 💡 Ideas importantes

- El apartado **Qué mide cada sensor, tiempo y validación** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Qué mide realmente cada familia**, **Sincronización y timestamps**, **Validar un sensor**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Qué mide cada sensor, tiempo y validación** conecta Qué mide realmente cada familia, Sincronización y timestamps, Validar un sensor. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


## 📚 Bibliografía general de la hoja

- [sensor_msgs — ROS 2 Iron](https://docs.ros.org/en/iron/p/sensor_msgs/)
- [REP-103 — Standard Units of Measure and Coordinate Conventions](https://www.ros.org/reps/rep-0103.html)
- [REP-145 — Conventions for IMU Sensor Drivers](https://www.ros.org/reps/rep-0145.html)
- [Gazebo Classic — Tutorials](https://classic.gazebosim.org/tutorials)
- [SDFormat 1.7 specification](https://sdformat.org/spec/1.7/)
- [gazebo_ros 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/)

## ➡️ Siguiente lectura recomendada

Continúa con **[Sensores en Gazebo](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Sensores-en-Gazebo)**. La secuencia está diseñada para que los conceptos de esta hoja se utilicen inmediatamente en la siguiente.

---
[⬅️ Actuadores](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Actuadores) · [🏠 Home](https://github.com/IvanCS-Chenfu/Gazebo/wiki) · [➡️ Sensores en Gazebo](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Sensores-en-Gazebo)
