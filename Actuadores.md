<a id="inicio"></a>
# Actuadores: modificar Models, Links y Joints

> Cómo provocar movimiento o interacción física desde Gazebo Classic. La hoja separa **imponer estado** de **aplicar dinámica**, porque aunque ambos cambien el movimiento, no representan la misma acción física.

## 📌 Ficha rápida
| Campo | Información |
|---|---|
| Nivel | Intermedio → Avanzado |
| Objetos | Model, Link, Joint |
| Magnitudes | pose, velocidad, fuerza, torque; aceleración como consecuencia/objetivo indirecto cuando proceda |
| ros2_control | No utilizado |

<a id="antes-de-leer"></a>
## 🧭 Antes de leer esta página

**Conocimientos previos:** Estado y telemetría, dinámica básica y frames.

Antes de continuar conviene tener claras estas ideas:

- Modificar directamente un estado y aplicar una causa física no son operaciones equivalentes.
- Fuerzas y torques dependen de frame, punto de aplicación, duración y timestep.
- Los joints imponen restricciones: actuar sobre un link ignorándolas puede crear resultados no físicos.

La hoja pertenece a **acciones que cambian el estado dinámico o cinemático de entidades** y su objetivo es distinguir teletransporte, imposición de velocidad, fuerza, torque, wrench y esfuerzo articular.

<a id="indice"></a>
## 📑 Índice maestro

1. [Modificar estado o aplicar una causa física](#apartado-1-tipos-actuacion)
   - 1.1. [Mapa de operaciones](#1-mapa)
   - 1.2. [Imponer pose](#2-pose)
   - 1.3. [Imponer velocidad](#3-velocidad)
   - 1.4. [Aceleración](#4-aceleracion)
   - 1.5. [Causa física frente a modificación de estado](#12-causa-vs-estado)
2. [Fuerzas, torques y wrenches](#apartado-2-fuerzas-wrench)
   - 2.1. [Aplicar fuerza](#5-fuerza)
   - 2.2. [Aplicar torque](#6-torque)
   - 2.3. [Aplicar wrench en un punto](#7-wrench)
   - 2.4. [Fuerza aplicada en un punto](#13-fuerza-punto)
   - 2.5. [Duración y frecuencia de la actuación](#14-temporalidad)
3. [Actuación sobre articulaciones](#apartado-3-joints)
   - 3.1. [Actuar sobre joints](#8-joints)
   - 3.2. [Actuación sobre joints como sistema restringido](#15-articulaciones)
4. [Frames, ROS 2 y estabilidad](#apartado-4-integracion-seguridad)
   - 4.1. [Frames local y global](#9-frames)
   - 4.2. [ROS 2](#10-ros2)
   - 4.3. [Seguridad física y estabilidad](#11-estabilidad)

<a id="mapa-mental-general"></a>
## 🧠 Mapa mental general de la hoja

```mermaid
flowchart LR
    CMD["Acción"]
    POSE["Pose impuesta"]
    VEL["Velocidad impuesta"]
    FORCE["Fuerza / torque"]
    JOINT["Esfuerzo joint"]
    PHYS["Solver físico"]
    MOVE["Movimiento"]
    CMD --> POSE
    CMD --> VEL
    CMD --> FORCE
    CMD --> JOINT
    FORCE --> PHYS
    JOINT --> PHYS
    PHYS --> MOVE
```

<a id="apartado-1-tipos-actuacion"></a>
# 1. Modificar estado o aplicar una causa física

### 📚 Bibliografía del apartado

- [Gazebo Classic — Physics tutorials](https://classic.gazebosim.org/tutorials?cat=physics)
- [Gazebo Classic — Plugin tutorials](https://classic.gazebosim.org/tutorials?cat=plugins)
- [gazebo_msgs 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_msgs/)
- [gazebo_ros::GazeboRosState — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1GazeboRosState.html)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Modificar estado o aplicar una causa física"] --> B["Comando"]
    B --> C["Restricción o dinámica"]
    C --> D["Movimiento resultante"]
```

<a id="1-mapa"></a>
## 1.1. Mapa de operaciones

Este subapartado desarrolla **Mapa de operaciones** dentro del marco de acciones que cambian el estado dinámico o cinemático de entidades. El objetivo es fijar su significado antes de utilizarlo en configuraciones, APIs o prácticas.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Mapa de operaciones"] --> B["Comando"]
    B --> C["Restricción o dinámica"]
    C --> D["Movimiento resultante"]
```

| Acción | Model | Link | Joint | Naturaleza |
|---|---:|---:|---:|---|
| leer pose | ✓ | ✓ | derivada de su geometría/links | observación |
| imponer pose | ✓ | ✓ según API | posición articular mediante API específica | cambio de estado |
| leer velocidad | ✓/links | ✓ | ✓ | observación |
| imponer velocidad | según API | ✓ | ✓ | cambio de estado/control |
| aplicar fuerza | vía links | ✓ | esfuerzo articular | dinámica |
| aplicar torque | vía links | ✓ | esfuerzo articular | dinámica |
| “imponer aceleración” | no tratar como primitiva universal | normalmente resultado de dinámica | normalmente resultado de esfuerzo/control | depende de API/modelo |

La tabla es conceptual; cada ejemplo futuro comprobará la función exacta de Gazebo 11.10.2.

<a id="2-pose"></a>
## 1.2. Imponer pose

Cambiar directamente la pose equivale a reposicionar una entidad. Es útil para condiciones iniciales, reset, teletransporte o tests, pero **no reproduce un actuador físico**.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Imponer pose"] --> B["Comando"]
    B --> C["Restricción o dinámica"]
    C --> D["Movimiento resultante"]
```

```text
pose nueva → estado de simulación cambia directamente
```

No debe utilizarse para simular un motor si se pretende estudiar dinámica, contactos o consumo de esfuerzo.

<a id="3-velocidad"></a>
## 1.3. Imponer velocidad

Fijar velocidad puede ser útil para ruedas o pruebas controladas, pero puede saltarse parte de la dinámica que aparecería al aplicar torque. En cada ejemplo debe indicarse si la velocidad es una consigna física integrada por el solver o un estado impuesto por la API.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Imponer velocidad"] --> B["Comando"]
    B --> C["Restricción o dinámica"]
    C --> D["Movimiento resultante"]
```

<a id="4-aceleracion"></a>
## 1.4. Aceleración

Una aceleración deseada se obtiene físicamente mediante fuerzas/torques según:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Aceleración"] --> B["Comando"]
    B --> C["Restricción o dinámica"]
    C --> D["Movimiento resultante"]
```

```math
F = m a
```

Y para rotación, de forma simplificada en el frame adecuado:

```math
\tau = I\alpha + \omega \times (I\omega)
```

Por tanto, esta wiki no inventará un supuesto `SetAcceleration()` universal. Si una API concreta ofrece una operación apropiada se documentará; en caso contrario se explicará cómo la aceleración emerge de fuerzas, masa, inercia y restricciones.

<a id="12-causa-vs-estado"></a>
## 1.5. Causa física frente a modificación de estado

Esta es la distinción central de la hoja.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Causa física frente a modificación de estado"] --> B["Comando"]
    B --> C["Restricción o dinámica"]
    C --> D["Movimiento resultante"]
```

Imponer una pose dice al simulador **dónde debe estar** una entidad. Aplicar una fuerza dice **qué causa dinámica actúa** y deja que el solver determine la aceleración y movimiento resultantes.

Las dos operaciones pueden producir un desplazamiento, pero responden preguntas distintas.

| Operación | Interpreta | Respeta dinámica de forma natural |
|---|---|---|
| set pose | estado deseado inmediato | no necesariamente |
| set velocity | velocidad impuesta | parcialmente / según restricciones |
| apply force | causa traslacional | sí, a través del solver |
| apply torque | causa rotacional | sí |
| joint effort | acción sobre un DoF | sí, dentro de la restricción |

Esta tabla no implica que fijar estado sea “incorrecto”. Es útil para resets, inicialización, herramientas de prueba y ciertos modelos abstractos. Lo incorrecto es interpretar luego el resultado como si procediera de un actuador físico.

### 💡 Ideas importantes

- El apartado **Modificar estado o aplicar una causa física** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Mapa de operaciones**, **Imponer pose**, **Imponer velocidad**, **Aceleración**, **Causa física frente a modificación de estado**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Modificar estado o aplicar una causa física** conecta Mapa de operaciones, Imponer pose, Imponer velocidad, Aceleración, Causa física frente a modificación de estado. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-2-fuerzas-wrench"></a>
# 2. Fuerzas, torques y wrenches

### 📚 Bibliografía del apartado

- [Gazebo Classic — Physics tutorials](https://classic.gazebosim.org/tutorials?cat=physics)
- [Gazebo Classic — Plugin tutorials](https://classic.gazebosim.org/tutorials?cat=plugins)
- [gazebo_msgs 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_msgs/)
- [gazebo_ros::GazeboRosState — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1GazeboRosState.html)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Fuerzas, torques y wrenches"] --> B["Comando"]
    B --> C["Restricción o dinámica"]
    C --> D["Movimiento resultante"]
```

<a id="5-fuerza"></a>
## 2.1. Aplicar fuerza

Aplicar fuerza a un link modifica su movimiento a través del motor físico. El resultado depende de masa, gravedad, contactos, joints y timestep.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Aplicar fuerza"] --> B["Comando"]
    B --> C["Restricción o dinámica"]
    C --> D["Movimiento resultante"]
```

Fragmento conceptual C++:

```cpp
link->AddForce({Fx, Fy, Fz});
```

La función exacta y el frame se validarán en el ejemplo oficial.

<a id="6-torque"></a>
## 2.2. Aplicar torque

Este subapartado desarrolla **Aplicar torque** dentro del marco de acciones que cambian el estado dinámico o cinemático de entidades. El objetivo es fijar su significado antes de utilizarlo en configuraciones, APIs o prácticas.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Aplicar torque"] --> B["Comando"]
    B --> C["Restricción o dinámica"]
    C --> D["Movimiento resultante"]
```

```cpp
link->AddTorque({Tx, Ty, Tz});
```

Un torque produce aceleración angular según inercia y restricciones. Aplicar torque al chasis no equivale a ejercer esfuerzo directamente sobre un joint de rueda.

<a id="7-wrench"></a>
## 2.3. Aplicar wrench en un punto

Un wrench combina fuerza y torque. Si una fuerza `F` se aplica en un punto desplazado `r` respecto al origen:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Aplicar wrench en un punto"] --> B["Comando"]
    B --> C["Restricción o dinámica"]
    C --> D["Movimiento resultante"]
```

```math
\tau = r \times F
```

ROS 2 Iron dispone de `gazebo_msgs/srv/ApplyLinkWrench`, que permite definir `reference_frame`, `reference_point`, fuerza/torque, tiempo de inicio y duración.

```bash
ros2 interface show gazebo_msgs/srv/ApplyLinkWrench
```

<a id="13-fuerza-punto"></a>
## 2.4. Fuerza aplicada en un punto

Una fuerza aplicada lejos del centro de masa puede generar traslación y momento. Conceptualmente:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Fuerza aplicada en un punto"] --> B["Comando"]
    B --> C["Restricción o dinámica"]
    C --> D["Movimiento resultante"]
```

```math
\tau = r \times F
```

donde $`r`$ une el punto de referencia con el punto de aplicación y $`F`$ es la fuerza.

Por eso “aplicar 10 N” no define por completo la acción: faltan frame, punto, dirección y duración.

### 2.4.1. Frames local y world

Una fuerza local gira con el link; una fuerza expresada en world mantiene su dirección global. Esta diferencia es crítica en propulsión: el empuje de un rotor suele definirse respecto al cuerpo/rotor, no como una fuerza Z global constante.

El antiguo cuadricóptero de `legacy` será especialmente útil para demostrar este error cuando llegue la fase práctica.

<a id="14-temporalidad"></a>
## 2.5. Duración y frecuencia de la actuación

Aplicar una fuerza durante un solo step y mantener una fuerza constante durante un segundo son acciones completamente distintas.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Duración y frecuencia de la actuación"] --> B["Comando"]
    B --> C["Restricción o dinámica"]
    C --> D["Movimiento resultante"]
```

Una arquitectura de control debe definir:

- cuándo llega el comando;
- cuánto tiempo es válido;
- a qué frecuencia se aplica;
- qué ocurre si dejan de llegar mensajes;
- si se conserva el último comando;
- cómo se limita amplitud y tasa de cambio.

### 2.5.1. Watchdog

Para un actuador comandado desde ROS 2 suele ser prudente definir un timeout. Si el último comando es demasiado antiguo, se sustituye por un estado seguro —por ejemplo, wrench cero—. Sin watchdog, un último mensaje puede quedar activo indefinidamente dependiendo de la implementación.

### 💡 Ideas importantes

- El apartado **Fuerzas, torques y wrenches** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Aplicar fuerza**, **Aplicar torque**, **Aplicar wrench en un punto**, **Fuerza aplicada en un punto**, **Duración y frecuencia de la actuación**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Fuerzas, torques y wrenches** conecta Aplicar fuerza, Aplicar torque, Aplicar wrench en un punto, Fuerza aplicada en un punto, Duración y frecuencia de la actuación. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-3-joints"></a>
# 3. Actuación sobre articulaciones

### 📚 Bibliografía del apartado

- [Gazebo Classic — Physics tutorials](https://classic.gazebosim.org/tutorials?cat=physics)
- [Gazebo Classic — Plugin tutorials](https://classic.gazebosim.org/tutorials?cat=plugins)
- [gazebo_msgs 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_msgs/)
- [gazebo_ros::GazeboRosState — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1GazeboRosState.html)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Actuación sobre articulaciones"] --> B["Comando"]
    B --> C["Restricción o dinámica"]
    C --> D["Movimiento resultante"]
```

<a id="8-joints"></a>
## 3.1. Actuar sobre joints

Sobre una articulación interesa principalmente:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Actuar sobre joints"] --> B["Comando"]
    B --> C["Restricción o dinámica"]
    C --> D["Movimiento resultante"]
```

- establecer posición para inicialización/prueba;
- imponer o controlar velocidad cuando corresponda;
- aplicar esfuerzo (torque o fuerza según tipo);
- respetar límites de URDF/SDF;
- distinguir eje `0` de otros ejes en joints con más DoF.

Un `revolute` usa torque; un `prismatic` usa fuerza lineal.

<a id="15-articulaciones"></a>
## 3.2. Actuación sobre joints como sistema restringido

Un joint reduce grados de libertad. Aplicar esfuerzo sobre él significa actuar en su coordenada permitida. Un joint revolute recibe un torque generalizado; uno prismatic recibe una fuerza generalizada.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Actuación sobre joints como sistema restringido"] --> B["Comando"]
    B --> C["Restricción o dinámica"]
    C --> D["Movimiento resultante"]
```

Los límites de posición, velocidad y esfuerzo forman parte del modelo. La actuación no debería ignorarlos conceptualmente aunque la API permita operaciones de bajo nivel.

También hay que diferenciar:

```text
establecer posición de joint
establecer velocidad de joint
aplicar esfuerzo
implementar un controlador de posición/velocidad
```

Un controlador añade una ley dinámica que calcula el esfuerzo a partir de error; no es lo mismo que imponer directamente el estado.

### 3.2.1. Estabilidad numérica

Fuerzas desproporcionadas, masas diminutas, inercias incorrectas o ganancias elevadas pueden hacer que el solver genere estados muy grandes. La solución no es necesariamente reducir el timestep: primero hay que revisar unidades y modelo físico.

> [!NOTE]
> TODO — Vídeo: misma plataforma sometida a (1) teletransporte, (2) velocidad impuesta y (3) fuerza limitada durante un intervalo, acompañada por gráficas de pose y velocidad.

### 💡 Ideas importantes

- El apartado **Actuación sobre articulaciones** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Actuar sobre joints**, **Actuación sobre joints como sistema restringido**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Actuación sobre articulaciones** conecta Actuar sobre joints, Actuación sobre joints como sistema restringido. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-4-integracion-seguridad"></a>
# 4. Frames, ROS 2 y estabilidad

### 📚 Bibliografía del apartado

- [Gazebo Classic — Physics tutorials](https://classic.gazebosim.org/tutorials?cat=physics)
- [Gazebo Classic — Plugin tutorials](https://classic.gazebosim.org/tutorials?cat=plugins)
- [gazebo_msgs 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_msgs/)
- [gazebo_ros::GazeboRosState — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1GazeboRosState.html)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Frames, ROS 2 y estabilidad"] --> B["Comando"]
    B --> C["Restricción o dinámica"]
    C --> D["Movimiento resultante"]
```

<a id="9-frames"></a>
## 4.1. Frames local y global

Antes de aplicar una fuerza hay que responder: **¿en qué frame están expresados sus componentes?**

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Frames local y global"] --> B["Comando"]
    B --> C["Restricción o dinámica"]
    C --> D["Movimiento resultante"]
```

Ejemplo: “10 N hacia delante del robot” no es el vector `(10,0,0)` del mundo si el robot está girado. Debe transformarse del frame del robot al mundo si la API espera coordenadas globales.

```math
{^W F}={^W R_B}\,{^B F}
```

<a id="10-ros2"></a>
## 4.2. ROS 2

Cuando exista una interfaz de `gazebo_msgs` capaz de hacer exactamente la misma operación, se crearán ejemplos C++ y Python equivalentes. Cuando una operación requiera acceso nativo a la API de Gazebo, se implementará únicamente el plugin C++.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["ROS 2"] --> B["Comando"]
    B --> C["Restricción o dinámica"]
    C --> D["Movimiento resultante"]
```

Ejemplos de interfaces a estudiar:

- `SetEntityState` para pose/velocidad;
- `ApplyLinkWrench` para fuerza/torque sobre links;
- servicios/joint APIs disponibles en la versión instalada.

No se usará `ros2_control` en este repositorio.

<a id="11-estabilidad"></a>
## 4.3. Seguridad física y estabilidad

Este subapartado desarrolla **Seguridad física y estabilidad** dentro del marco de acciones que cambian el estado dinámico o cinemático de entidades. El objetivo es fijar su significado antes de utilizarlo en configuraciones, APIs o prácticas.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Seguridad física y estabilidad"] --> B["Comando"]
    B --> C["Restricción o dinámica"]
    C --> D["Movimiento resultante"]
```

Errores comunes:

- aplicar fuerzas enormes para una masa pequeña;
- ignorar unidades SI;
- imponer pose repetidamente mientras el solver intenta satisfacer joints;
- cambiar velocidad de un link hijo ignorando restricciones;
- usar el frame equivocado;
- aplicar torque cada step sin limitar duración;
- comparar resultados con distinto timestep.

> [!NOTE]
> TODO — Código: para Link y Joint, ejemplos independientes de pose, velocidad, fuerza y torque; versiones C++/Python cuando ROS 2 permita equivalencia y C++ nativo cuando no.

> [!NOTE]
> TODO — Vídeo: comparación del mismo robot teletransportado, movido imponiendo velocidad y acelerado aplicando fuerza/torque.

### 💡 Ideas importantes

- El apartado **Frames, ROS 2 y estabilidad** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Frames local y global**, **ROS 2**, **Seguridad física y estabilidad**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Frames, ROS 2 y estabilidad** conecta Frames local y global, ROS 2, Seguridad física y estabilidad. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


## 📚 Bibliografía general de la hoja

- [Gazebo Classic — Physics tutorials](https://classic.gazebosim.org/tutorials?cat=physics)
- [Gazebo Classic — Plugin tutorials](https://classic.gazebosim.org/tutorials?cat=plugins)
- [gazebo_msgs 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_msgs/)
- [gazebo_ros::GazeboRosState — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/generated/classgazebo__ros_1_1GazeboRosState.html)
- [gazebo_plugins — ROS 2](https://docs.ros.org/en/iron/p/gazebo_plugins/)
- [Gazebo Classic — Tutorials](https://classic.gazebosim.org/tutorials)
- [SDFormat 1.7 specification](https://sdformat.org/spec/1.7/)
- [gazebo_ros 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/)

## ➡️ Siguiente lectura recomendada

Continúa con **[Explicación de sensores](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Explicacion-de-sensores)**. La secuencia está diseñada para que los conceptos de esta hoja se utilicen inmediatamente en la siguiente.

---
[⬅️ Estado y telemetría](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Estado-y-telemetria) · [🏠 Home](https://github.com/IvanCS-Chenfu/Gazebo/wiki) · [➡️ Explicación de sensores](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Explicacion-de-sensores)
