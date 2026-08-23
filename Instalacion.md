<a id="inicio"></a>
# Instalación

> Preparación del entorno de referencia: **Ubuntu 22.04.5 LTS + ROS 2 Iron + Gazebo Classic 11.x**, validado principalmente con **Gazebo 11.10.2**.

## 📌 Ficha rápida
| Campo | Información |
|---|---|
| Nivel | Básico |
| Requisitos | Ubuntu 22.04.5, ROS 2 Iron |
| Resultado | Gazebo Classic y `gazebo_ros_pkgs` accesibles desde ROS 2 |

<a id="antes-de-leer"></a>
## 🧭 Antes de leer esta página

**Conocimientos previos:** Manejo básico de Linux, terminal, APT y conceptos elementales de ROS 2.

Antes de continuar conviene tener claras estas ideas:

- El stack de esta wiki es **histórico y reproducible**, no la recomendación moderna para proyectos nuevos.
- Gazebo Classic y ROS 2 son sistemas distintos; la integración depende de `gazebo_ros_pkgs`.
- Los comandos prácticos de instalación se conservan, pero toda afirmación sobre versiones debe poder comprobarse.

La hoja pertenece a **preparación del entorno Gazebo Classic 11 + ROS 2 Iron** y su objetivo es distinguir qué pertenece a Gazebo, qué pertenece a ROS 2 y cómo comprobar que la integración está realmente disponible.

<a id="indice"></a>
## 📑 Índice maestro

1. [Entorno, versiones y componentes](#apartado-1-entorno-y-alcance)
   - 1.1. [Qué se instala](#1-que-se-instala)
   - 1.2. [Versiones, soporte y alcance histórico](#8-versiones-y-alcance)
2. [Verificación del entorno](#apartado-2-verificacion)
   - 2.1. [Comprobar ROS 2 Iron](#2-comprobar-ros-2-iron)
   - 2.2. [Comprobar Gazebo Classic](#3-comprobar-gazebo-classic)
   - 2.3. [`gazebo_ros_pkgs`](#4-gazebo-ros-pkgs)
3. [Configuración del entorno de ejecución](#apartado-3-configuracion)
   - 3.1. [Variables de entorno](#5-variables-de-entorno)
4. [Comprobación funcional y diagnóstico](#apartado-4-validacion)
   - 4.1. [Comprobación funcional](#6-comprobacion-funcional)
   - 4.2. [Errores comunes](#7-errores-comunes)

<a id="mapa-mental-general"></a>
## 🧠 Mapa mental general de la hoja

```mermaid
flowchart LR
    OS["Ubuntu 22.04.5"]
    ROS["ROS 2 Iron"]
    GZ["Gazebo Classic 11.10.2"]
    PKG["gazebo_ros_pkgs"]
    OK["Entorno validado"]
    OS --> ROS
    OS --> GZ
    ROS --> PKG
    GZ --> PKG
    PKG --> OK
```

<a id="apartado-1-entorno-y-alcance"></a>
# 1. Entorno, versiones y componentes

### 📚 Bibliografía del apartado

- [Ubuntu 22.04 — Gazebo 11.10.2 package](https://packages.ubuntu.com/jammy/science/gazebo)
- [gazebo_ros 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/)
- [Gazebo Classic — ROS 2 overview](https://classic.gazebosim.org/tutorials?tut=ros2_overview)
- [ROS 2 — End-of-Life distributions](https://docs.ros.org/en/rolling/Releases/End-of-Life.html)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Entorno, versiones y componentes"] --> B["Componente"]
    B --> C["Comprobación"]
    C --> D["Entorno reproducible"]
```

<a id="1-que-se-instala"></a>
## 1.1. Qué se instala

Gazebo Classic es un simulador independiente de ROS 2. ROS 2 se integra mediante el conjunto `gazebo_ros_pkgs`, que aporta mensajes, servicios, utilidades y plugins para ejecutar código ROS dentro de Gazebo o controlar la simulación desde nodos ROS 2.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Qué se instala"] --> B["Componente"]
    B --> C["Comprobación"]
    C --> D["Entorno reproducible"]
```

Los paquetes más importantes son:

| Paquete | Función |
|---|---|
| `gazebo_ros` | Inicialización y utilidades ROS 2 para Gazebo, factory de entidades, estado, propiedades y clases auxiliares |
| `gazebo_msgs` | Mensajes y servicios específicos para consultar/modificar Gazebo desde ROS 2 |
| `gazebo_plugins` | Plugins listos para cámaras, IMU, diff-drive y otras funciones |
| `gazebo_dev` | Cabeceras y configuración de desarrollo necesaria para compilar contra Gazebo |

> `gazebo_ros2_control` **no forma parte del alcance de este repositorio**. El control mediante `ros2_control` se estudiará en otro proyecto de robótica.

<a id="8-versiones-y-alcance"></a>
## 1.2. Versiones, soporte y alcance histórico

La instalación de esta wiki debe entenderse como la reconstrucción de un **entorno de referencia concreto**. Ubuntu 22.04 publica Gazebo Classic 11.10.2 y Gazebo 11 utiliza libsdformat9, cuya versión de especificación soportada es SDFormat 1.7. ROS 2 Iron fue la última distribución de ROS 2 con soporte binario asociado a Gazebo Classic 11. Esto hace que la combinación elegida sea coherente para reproducir el conocimiento histórico del repositorio.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Versiones, soporte y alcance histórico"] --> B["Componente"]
    B --> C["Comprobación"]
    C --> D["Entorno reproducible"]
```

La palabra *canónico* no significa *actual*. Gazebo Classic alcanzó el final de su ciclo de vida en enero de 2025 y ROS 2 Iron también está fuera de soporte. Por ello, una instalación nueva destinada a producción debería valorar una distribución ROS 2 soportada y Gazebo moderno. Esta wiki, sin embargo, documenta deliberadamente Classic porque el objetivo es entender y preservar con rigor el stack en el que se desarrollaron los experimentos.

La consecuencia editorial es importante: no se mezclarán comandos de `ros_gz`, Gazebo Harmonic o Jetty dentro de ejemplos de Gazebo Classic. Cuando exista una diferencia moderna relevante se añadirá una nota breve de contexto y se dejará la migración detallada para una fase futura.

### 1.2.1. Qué significa “reproducible”

Un entorno es reproducible cuando otra persona puede identificar, como mínimo:

- sistema operativo y arquitectura;
- distribución ROS 2;
- versión de Gazebo;
- versión de `gazebo_ros_pkgs`;
- versión de SDFormat soportada;
- paquetes adicionales instalados;
- variables de entorno y workspaces cargados;
- recursos externos necesarios.

No basta con afirmar “funciona en mi ordenador”. La Wiki debe permitir reconstruir las condiciones que hacen que funcione.

### 1.2.2. Paquetes binarios frente a código fuente

Para aprender Gazebo Classic no es necesario compilar el simulador desde código fuente. Los paquetes binarios son preferibles cuando se busca un entorno estable y fácilmente repetible. Compilar desde fuente solo aporta valor cuando se necesita depurar internamente Gazebo, modificarlo o usar una versión no disponible en la distribución.

El mismo criterio se aplica a `gazebo_ros_pkgs`: para la teoría y la mayoría de prácticas se utilizarán los paquetes binarios de Iron. La lectura del código fuente oficial puede utilizarse como referencia para comprender qué plugin crea una interfaz determinada, pero eso no obliga a compilarlo.

### 1.2.3. Separar instalación de workspace

El workspace del usuario debe considerarse una capa posterior:

```text
Sistema operativo
        ↓
ROS 2 Iron
        ↓
Gazebo Classic 11
        ↓
gazebo_ros_pkgs
        ↓
workspace del usuario
        ↓
paquetes y plugins propios
```

Esta separación simplifica el diagnóstico. Si `gazebo --version` falla, el problema no está en un paquete del workspace. Si Gazebo se abre pero un `.so` propio no carga, la instalación base puede estar bien y el fallo pertenecer al workspace.

> [!NOTE]
> TODO — Código: crear en la fase práctica un script de diagnóstico que imprima versiones, prefijos ROS, variables de Gazebo y bibliotecas `gazebo_ros` disponibles.

> [!NOTE]
> TODO — Imagen: captura única del entorno de referencia mostrando `lsb_release`, `ROS_DISTRO`, `gazebo --version` y los prefijos de `gazebo_ros` / `gazebo_msgs`.

### 💡 Ideas importantes

- El apartado **Entorno, versiones y componentes** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Qué se instala**, **Versiones, soporte y alcance histórico**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Entorno, versiones y componentes** conecta Qué se instala, Versiones, soporte y alcance histórico. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-2-verificacion"></a>
# 2. Verificación del entorno

### 📚 Bibliografía del apartado

- [Ubuntu 22.04 — Gazebo 11.10.2 package](https://packages.ubuntu.com/jammy/science/gazebo)
- [gazebo_ros 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/)
- [Gazebo Classic — ROS 2 overview](https://classic.gazebosim.org/tutorials?tut=ros2_overview)
- [ROS 2 — End-of-Life distributions](https://docs.ros.org/en/rolling/Releases/End-of-Life.html)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Verificación del entorno"] --> B["Componente"]
    B --> C["Comprobación"]
    C --> D["Entorno reproducible"]
```

<a id="2-comprobar-ros-2-iron"></a>
## 2.1. Comprobar ROS 2 Iron

Este subapartado desarrolla **Comprobar ROS 2 Iron** dentro del marco de preparación del entorno Gazebo Classic 11 + ROS 2 Iron. El objetivo es fijar su significado antes de utilizarlo en configuraciones, APIs o prácticas.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Comprobar ROS 2 Iron"] --> B["Componente"]
    B --> C["Comprobación"]
    C --> D["Entorno reproducible"]
```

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
## 2.2. Comprobar Gazebo Classic

Este subapartado desarrolla **Comprobar Gazebo Classic** dentro del marco de preparación del entorno Gazebo Classic 11 + ROS 2 Iron. El objetivo es fijar su significado antes de utilizarlo en configuraciones, APIs o prácticas.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Comprobar Gazebo Classic"] --> B["Componente"]
    B --> C["Comprobación"]
    C --> D["Entorno reproducible"]
```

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
## 2.3. `gazebo_ros_pkgs`

Este subapartado desarrolla **`gazebo_ros_pkgs`** dentro del marco de preparación del entorno Gazebo Classic 11 + ROS 2 Iron. El objetivo es fijar su significado antes de utilizarlo en configuraciones, APIs o prácticas.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["gazebo_ros_pkgs"] --> B["Componente"]
    B --> C["Comprobación"]
    C --> D["Entorno reproducible"]
```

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

### 💡 Ideas importantes

- El apartado **Verificación del entorno** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Comprobar ROS 2 Iron**, **Comprobar Gazebo Classic**, **`gazebo_ros_pkgs`**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Verificación del entorno** conecta Comprobar ROS 2 Iron, Comprobar Gazebo Classic, `gazebo_ros_pkgs`. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-3-configuracion"></a>
# 3. Configuración del entorno de ejecución

### 📚 Bibliografía del apartado

- [Ubuntu 22.04 — Gazebo 11.10.2 package](https://packages.ubuntu.com/jammy/science/gazebo)
- [gazebo_ros 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/)
- [Gazebo Classic — ROS 2 overview](https://classic.gazebosim.org/tutorials?tut=ros2_overview)
- [ROS 2 — End-of-Life distributions](https://docs.ros.org/en/rolling/Releases/End-of-Life.html)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Configuración del entorno de ejecución"] --> B["Componente"]
    B --> C["Comprobación"]
    C --> D["Entorno reproducible"]
```

<a id="5-variables-de-entorno"></a>
## 3.1. Variables de entorno

Gazebo utiliza varias rutas para encontrar modelos, plugins y recursos:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Variables de entorno"] --> B["Componente"]
    B --> C["Comprobación"]
    C --> D["Entorno reproducible"]
```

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

### 💡 Ideas importantes

- El apartado **Configuración del entorno de ejecución** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Variables de entorno**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Configuración del entorno de ejecución** conecta Variables de entorno. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-4-validacion"></a>
# 4. Comprobación funcional y diagnóstico

### 📚 Bibliografía del apartado

- [Ubuntu 22.04 — Gazebo 11.10.2 package](https://packages.ubuntu.com/jammy/science/gazebo)
- [gazebo_ros 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/)
- [Gazebo Classic — ROS 2 overview](https://classic.gazebosim.org/tutorials?tut=ros2_overview)
- [ROS 2 — End-of-Life distributions](https://docs.ros.org/en/rolling/Releases/End-of-Life.html)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Comprobación funcional y diagnóstico"] --> B["Componente"]
    B --> C["Comprobación"]
    C --> D["Entorno reproducible"]
```

<a id="6-comprobacion-funcional"></a>
## 4.1. Comprobación funcional

Una forma sencilla de comprobar la integración ROS 2 es cargar los plugins base al iniciar Gazebo:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Comprobación funcional"] --> B["Componente"]
    B --> C["Comprobación"]
    C --> D["Entorno reproducible"]
```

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

> [!NOTE]
> TODO — Imagen: terminal mostrando `gazebo --version`, `ROS_DISTRO=iron`, paquetes `gazebo_*` instalados y Gazebo abierto correctamente.

<a id="7-errores-comunes"></a>
## 4.2. Errores comunes

Este subapartado desarrolla **Errores comunes** dentro del marco de preparación del entorno Gazebo Classic 11 + ROS 2 Iron. El objetivo es fijar su significado antes de utilizarlo en configuraciones, APIs o prácticas.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Errores comunes"] --> B["Componente"]
    B --> C["Comprobación"]
    C --> D["Entorno reproducible"]
```

| Síntoma | Causa habitual | Comprobación |
|---|---|---|
| `gazebo: command not found` | Gazebo no instalado o PATH incorrecto | `which gazebo` |
| no existe `/spawn_entity` | factory ROS no cargada | comprobar `libgazebo_ros_factory.so` |
| plugin `.so` no encontrado | ruta no exportada | `echo $GAZEBO_PLUGIN_PATH` |
| modelo `model://...` no encontrado | ruta de modelos incorrecta | `echo $GAZEBO_MODEL_PATH` |
| ROS no ve interfaces | no se hizo `source` | `printenv ROS_DISTRO` |

### 💡 Ideas importantes

- El apartado **Comprobación funcional y diagnóstico** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Comprobación funcional**, **Errores comunes**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Comprobación funcional y diagnóstico** conecta Comprobación funcional, Errores comunes. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


## 📚 Bibliografía general de la hoja

- [Ubuntu 22.04 — Gazebo 11.10.2 package](https://packages.ubuntu.com/jammy/science/gazebo)
- [gazebo_ros 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/)
- [Gazebo Classic — ROS 2 overview](https://classic.gazebosim.org/tutorials?tut=ros2_overview)
- [ROS 2 — End-of-Life distributions](https://docs.ros.org/en/rolling/Releases/End-of-Life.html)
- [SDFormat roadmap / downstream support](https://sdformat.org/tutorials/developers/roadmap/)
- [Gazebo Classic — Tutorials](https://classic.gazebosim.org/tutorials)
- [SDFormat 1.7 specification](https://sdformat.org/spec/1.7/)

## ➡️ Siguiente lectura recomendada

Continúa con **[Fundamentos de Gazebo](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Fundamentos-de-Gazebo)**. La secuencia está diseñada para que los conceptos de esta hoja se utilicen inmediatamente en la siguiente.

---
[🏠 Home](https://github.com/IvanCS-Chenfu/Gazebo/wiki) · [➡️ Fundamentos de Gazebo](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Fundamentos-de-Gazebo)
