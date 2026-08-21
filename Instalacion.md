<a id="inicio"></a>
# Instalación

> Preparación del entorno de referencia: **Ubuntu 22.04.5 LTS + ROS 2 Iron + Gazebo Classic 11.x**, validado principalmente con **Gazebo 11.10.2**.

## 📌 Ficha rápida
| Campo | Información |
|---|---|
| Nivel | Básico |
| Requisitos | Ubuntu 22.04.5, ROS 2 Iron |
| Resultado | Gazebo Classic y `gazebo_ros_pkgs` accesibles desde ROS 2 |

<a id="indice"></a>
## 📑 Índice
1. [Qué se instala](#1-que-se-instala)
2. [Comprobar ROS 2 Iron](#2-comprobar-ros-2-iron)
3. [Comprobar Gazebo Classic](#3-comprobar-gazebo-classic)
4. [`gazebo_ros_pkgs`](#4-gazebo-ros-pkgs)
5. [Variables de entorno](#5-variables-de-entorno)
6. [Comprobación funcional](#6-comprobacion-funcional)
7. [Errores comunes](#7-errores-comunes)

<a id="1-que-se-instala"></a>
# 1. Qué se instala

Gazebo Classic es un simulador independiente de ROS 2. ROS 2 se integra mediante el conjunto `gazebo_ros_pkgs`, que aporta mensajes, servicios, utilidades y plugins para ejecutar código ROS dentro de Gazebo o controlar la simulación desde nodos ROS 2.

Los paquetes más importantes son:

| Paquete | Función |
|---|---|
| `gazebo_ros` | Inicialización y utilidades ROS 2 para Gazebo, factory de entidades, estado, propiedades y clases auxiliares |
| `gazebo_msgs` | Mensajes y servicios específicos para consultar/modificar Gazebo desde ROS 2 |
| `gazebo_plugins` | Plugins listos para cámaras, IMU, diff-drive y otras funciones |
| `gazebo_dev` | Cabeceras y configuración de desarrollo necesaria para compilar contra Gazebo |

> `gazebo_ros2_control` **no forma parte del alcance de este repositorio**. El control mediante `ros2_control` se estudiará en otro proyecto de robótica.

<a id="2-comprobar-ros-2-iron"></a>
# 2. Comprobar ROS 2 Iron

En cada terminal nueva:

```bash
source /opt/ros/iron/setup.bash
```

Comprobaciones rápidas:

```bash
printenv ROS_DISTRO
ros2 --help
ros2 pkg list | head
```

El valor esperado de `ROS_DISTRO` es `iron`.

<a id="3-comprobar-gazebo-classic"></a>
# 3. Comprobar Gazebo Classic

```bash
gazebo --version
gzserver --version
gzclient --version
```

El entorno de referencia utilizado en esta wiki es Gazebo 11.10.2. Los conceptos se escriben para Gazebo Classic 11.x y deben validarse contra 11.10.2 antes de convertir un ejemplo en referencia oficial.

Para abrir una simulación vacía:

```bash
gazebo --verbose
```

Para separar servidor y cliente:

```bash
# Terminal 1
gzserver --verbose

# Terminal 2
gzclient --verbose
```

<a id="4-gazebo-ros-pkgs"></a>
# 4. `gazebo_ros_pkgs`

Con ROS 2 Iron ya cargado:

```bash
ros2 pkg list | grep '^gazebo'
```

Si los paquetes necesarios no están presentes, el paquete binario habitual es:

```bash
sudo apt update
sudo apt install ros-iron-gazebo-ros-pkgs
```

Comprobar recursos:

```bash
ros2 pkg prefix gazebo_ros
ros2 pkg prefix gazebo_msgs
ros2 interface list | grep gazebo_msgs
```

Los plugins de inicialización y factory suelen localizarse bajo el prefijo de ROS 2. Para inspeccionarlos sin asumir una ruta fija:

```bash
find /opt/ros/iron -name 'libgazebo_ros_init.so' -o -name 'libgazebo_ros_factory.so'
```

<a id="5-variables-de-entorno"></a>
# 5. Variables de entorno

Gazebo utiliza varias rutas para encontrar modelos, plugins y recursos:

| Variable | Uso principal |
|---|---|
| `GAZEBO_MODEL_PATH` | Modelos y carpetas `model://...` |
| `GAZEBO_PLUGIN_PATH` | Bibliotecas `.so` de plugins |
| `GAZEBO_RESOURCE_PATH` | Mundos, materiales y otros recursos |
| `GAZEBO_MASTER_URI` | Dirección del master de Gazebo Transport |

Inspección:

```bash
echo "$GAZEBO_MODEL_PATH"
echo "$GAZEBO_PLUGIN_PATH"
echo "$GAZEBO_RESOURCE_PATH"
echo "$GAZEBO_MASTER_URI"
```

Si se ha compilado un workspace propio:

```bash
source /opt/ros/iron/setup.bash
source ~/tu_ws/install/setup.bash
```

> **Regla práctica:** si un paquete o plugin funciona en una terminal y en otra no, lo primero es comparar los `source` ejecutados y las variables de entorno.

<a id="6-comprobacion-funcional"></a>
# 6. Comprobación funcional

Una forma sencilla de comprobar la integración ROS 2 es cargar los plugins base al iniciar Gazebo:

```bash
gazebo --verbose \
  -s libgazebo_ros_init.so \
  -s libgazebo_ros_factory.so
```

En otra terminal:

```bash
source /opt/ros/iron/setup.bash
ros2 service list | grep -E 'spawn|entity|gazebo'
ros2 topic list | grep clock
```

La presencia exacta de servicios depende de los plugins y del mundo cargado. En las hojas posteriores se explica qué plugin crea cada interfaz.

> **🖼️ Imagen pendiente:** terminal mostrando `gazebo --version`, `ROS_DISTRO=iron`, paquetes `gazebo_*` instalados y Gazebo abierto correctamente.

<a id="7-errores-comunes"></a>
# 7. Errores comunes

| Síntoma | Causa habitual | Comprobación |
|---|---|---|
| `gazebo: command not found` | Gazebo no instalado o PATH incorrecto | `which gazebo` |
| no existe `/spawn_entity` | factory ROS no cargada | comprobar `libgazebo_ros_factory.so` |
| plugin `.so` no encontrado | ruta no exportada | `echo $GAZEBO_PLUGIN_PATH` |
| modelo `model://...` no encontrado | ruta de modelos incorrecta | `echo $GAZEBO_MODEL_PATH` |
| ROS no ve interfaces | no se hizo `source` | `printenv ROS_DISTRO` |

## Bibliografía y enlaces de interés

- [Gazebo Classic — instalación y tutoriales](https://classic.gazebosim.org/tutorials?cat=install) — documentación oficial de Gazebo Classic.
- [Installing gazebo_ros_pkgs (ROS 2)](https://classic.gazebosim.org/tutorials?cat=connect_ros&tut=ros2_installing) — integración oficial de Gazebo Classic con ROS 2.
- [gazebo_ros 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/) — API del paquete usado por ROS 2 Iron.
- [gazebo_msgs 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_msgs/) — mensajes y servicios disponibles.

---
[🏠 Volver a Home](https://github.com/IvanCS-Chenfu/Gazebo/wiki) · [➡️ Siguiente: Fundamentos de Gazebo](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Fundamentos-de-Gazebo)
