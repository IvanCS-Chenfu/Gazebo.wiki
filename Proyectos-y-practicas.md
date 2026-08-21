<a id="inicio"></a>
# Proyectos y prácticas

> Esta hoja conecta los conceptos de la wiki. En la primera versión funciona como **especificación de los ejemplos que se implementarán después**; todavía no contiene código completo nuevo.

## 📌 Ficha rápida
| Campo | Información |
|---|---|
| Nivel | Básico → Avanzado |
| Objetivo | convertir cada concepto en una práctica reproducible |
| Estado actual | planificación de código, imágenes y vídeos |

<a id="indice"></a>
## 📑 Índice
1. [Robot didáctico progresivo](#1-robot-didactico)
2. [Robot diferencial](#2-diferencial)
3. [Robot Ackermann](#3-ackermann)
4. [Manipulador](#4-manipulador)
5. [Robot multisensor](#5-multisensor)
6. [Escenario con personas](#6-personas)
7. [Multi-robot](#7-multirobot)
8. [Robots externos](#8-externos)
9. [PX4 y drones](#9-px4)

<a id="1-robot-didactico"></a>
# 1. Robot didáctico progresivo

Secuencia recomendada:

```text
caja rígida
→ visual/collision/inertia
→ varios links
→ joints
→ ruedas
→ Xacro/macros
→ spawn
→ estado
→ actuación
→ cámara/IMU/LiDAR
→ world con obstáculos
```

El mismo robot se reutilizará para que cada hoja añada una idea sin obligar al lector a entender un proyecto completamente nuevo.

> **💻 Código completo pendiente:** paquete C++ y paquete Python equivalentes cuando sea posible, compartiendo URDF/Xacro/worlds.

<a id="2-diferencial"></a>
# 2. Robot diferencial

Objetivos:

- ruedas continuous;
- aplicar velocidad/torque sin `ros2_control`;
- odometría ground truth para comparación;
- LiDAR + cámara + IMU;
- navegación manual o comandos ROS 2 simples.

El antiguo `my_box_robot` se conserva en legacy y podrá aportar ideas, pero no será automáticamente el ejemplo oficial.

<a id="3-ackermann"></a>
# 3. Robot Ackermann

Permitirá estudiar joints de dirección, geometría de giro y diferencias con diferencial. La teoría de control avanzado se delegará al futuro repositorio de robótica.

<a id="4-manipulador"></a>
# 4. Manipulador

Permitirá demostrar:

- cadenas de links/joints;
- límites;
- esfuerzo articular;
- sensores force-torque;
- colisiones y self-collision;
- comparación con cinemática de otras wikis.

<a id="5-multisensor"></a>
# 5. Robot multisensor

Un robot móvil con cámara RGB-D, LiDAR e IMU será el ejemplo de visualización conjunta en RViz2 y de sincronización temporal.

<a id="6-personas"></a>
# 6. Escenario con personas

Se descargará/creará un robot compatible y se probará en:

- pasillos;
- obstáculos estáticos;
- actores con trayectorias;
- varias personas cruzando;
- escenario procedural reproducible.

<a id="7-multirobot"></a>
# 7. Multi-robot

Dos o más instancias del mismo paquete mostrarán namespaces, TF, spawn independiente y sensores sin colisiones de nombres.

<a id="8-externos"></a>
# 8. Robots externos

Antes de incorporar un robot externo se validará:

- licencia;
- compatibilidad Gazebo Classic 11;
- dependencia de ROS 2 Iron;
- ausencia de requisito obligatorio `ros2_control` si se quiere usar como ejemplo principal;
- meshes y worlds disponibles;
- posibilidad de aislar la parte Gazebo de controladores externos.

<a id="9-px4"></a>
# 9. PX4 y drones

No se desarrolla todavía. La página [PX4 SITL](https://github.com/IvanCS-Chenfu/Gazebo/wiki/PX4-SITL) se conserva por interés futuro, pero **no forma parte de la ruta validada de esta nueva wiki**.

El antiguo proyecto `my_quadracopter` se conserva en legacy.

## Criterio de finalización de una práctica

Una práctica futura no se considerará terminada hasta incluir:

- código C++ y Python equivalentes cuando sea técnicamente posible;
- explicación de diferencias de arquitectura entre lenguajes;
- package/CMake/setup correctos;
- launch reproducible;
- comandos de ejecución;
- resultado esperado;
- imagen;
- vídeo/GIF cuando aporte valor;
- errores comunes;
- enlaces exactos desde la wiki.

---
[⬅️ Entornos y mundos](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Entornos-y-mundos) · [🏠 Home](https://github.com/IvanCS-Chenfu/Gazebo/wiki)
