<a id="inicio"></a>
# Descripción de modelos: URDF, Xacro y SDF

> Cómo describir geometría, masa, inercia, articulaciones, frames, colisiones, materiales y propiedades específicas de simulación. URDF y Xacro se presentan primero por su integración con ROS 2; SDF se estudia después como formato nativo de Gazebo.

## 📌 Ficha rápida
| Campo | Información |
|---|---|
| Nivel | Básico → Avanzado |
| Requisitos | Fundamentos, XML, transformaciones 3D |
| Formatos | URDF, Xacro, SDFormat 1.7 como referencia de documentación |
| Resultado | Modelo correcto antes de introducirlo en Gazebo |

<a id="indice"></a>
## 📑 Índice
1. [URDF, Xacro y SDF: qué resuelve cada uno](#1-formatos)
2. [Links](#2-links)
3. [Geometría visual y de colisión](#3-visual-collision)
4. [Masa e inercia](#4-inercia)
5. [Joints](#5-joints)
6. [Frames y transformaciones](#6-frames)
7. [Materiales, fricción y contacto](#7-materiales-fisica)
8. [Xacro](#8-xacro)
9. [Extensiones `<gazebo>`](#9-gazebo-tag)
10. [SDF](#10-sdf)
11. [Conversión URDF → SDF](#11-conversion)
12. [Organización recomendada](#12-organizacion)
13. [Validación y errores](#13-validacion)

<a id="1-formatos"></a>
# 1. URDF, Xacro y SDF: qué resuelve cada uno

**URDF** describe principalmente un árbol cinemático de robot: links, joints y propiedades asociadas. **Xacro** es un preprocesador XML que permite reutilizar código, declarar propiedades y crear macros; el resultado final sigue siendo URDF. **SDF** es el formato de descripción propio del ecosistema Gazebo y puede describir modelos, mundos, luces, actores, sensores, plugins y parámetros físicos que URDF no representa de forma nativa.

```mermaid
flowchart LR
    X[Xacro] -->|procesado| U[URDF]
    U -->|conversión interna| S[SDF]
    S --> G[Gazebo Classic]
    U --> R[robot_state_publisher / ROS 2]
```

> **Idea clave:** Xacro no es “un URDF mejor”; es una herramienta para generar XML. SDF no es simplemente “otro URDF”; cubre un dominio de simulación más amplio.

<a id="2-links"></a>
# 2. Links

Un `link` representa un sólido rígido. Conviene separar tres descripciones:

```xml
<link name="base_link">
  <visual>...</visual>
  <collision>...</collision>
  <inertial>...</inertial>
</link>
```

- `visual`: cómo se dibuja;
- `collision`: qué geometría utiliza el motor físico;
- `inertial`: masa, centro de masa y tensor de inercia.

Un link visualmente correcto pero sin inercia física válida puede fallar al simularse.

<a id="3-visual-collision"></a>
# 3. Geometría visual y de colisión

Primitivas típicas:

```xml
<geometry><box size="1 0.5 0.2"/></geometry>
<geometry><cylinder radius="0.1" length="0.05"/></geometry>
<geometry><sphere radius="0.08"/></geometry>
<geometry><mesh filename="package://mi_robot/meshes/chasis.dae" scale="1 1 1"/></geometry>
```

Buenas prácticas:

- usar mallas visuales detalladas y collisions simples cuando sea posible;
- verificar unidades: Gazebo trabaja en SI;
- evitar mallas no cerradas o extremadamente densas como collision;
- comprobar que la escala del mesh es correcta;
- desplazar `visual` o `collision` con `origin` respecto al frame del link, sin confundirlo con el frame del joint.

<a id="4-inercia"></a>
# 4. Masa e inercia

El tensor de inercia expresa la resistencia a acelerar angularmente un cuerpo alrededor de sus ejes. En el frame de inercia:

```math
I = \begin{bmatrix}
I_{xx} & I_{xy} & I_{xz} \\
I_{xy} & I_{yy} & I_{yz} \\
I_{xz} & I_{yz} & I_{zz}
\end{bmatrix}
```

Ejemplo URDF:

```xml
<inertial>
  <origin xyz="0 0 0" rpy="0 0 0"/>
  <mass value="2.0"/>
  <inertia ixx="0.05" ixy="0" ixz="0" iyy="0.08" iyz="0" izz="0.10"/>
</inertial>
```

Para primitivas simples se pueden calcular valores analíticos. Para una caja de masa `m` y dimensiones `x,y,z`:

```math
I_{xx}=\frac{m}{12}(y^2+z^2),\quad
I_{yy}=\frac{m}{12}(x^2+z^2),\quad
I_{zz}=\frac{m}{12}(x^2+y^2)
```

Las inercias deben ser físicamente coherentes, positivas y compatibles con la distribución de masa. Valores diminutos inventados para “que Gazebo acepte el URDF” suelen producir vibraciones o explosiones numéricas.

> Para la teoría completa de cambios de frame y rotaciones, consultar [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n).

<a id="5-joints"></a>
# 5. Joints

Un joint relaciona un link padre con uno hijo.

```xml
<joint name="wheel_joint" type="continuous">
  <parent link="base_link"/>
  <child link="wheel_link"/>
  <origin xyz="0.2 0.25 0" rpy="0 0 0"/>
  <axis xyz="0 1 0"/>
  <limit effort="10" velocity="20"/>
  <dynamics damping="0.01" friction="0.0"/>
</joint>
```

Tipos principales de URDF:

| Tipo | Movimiento |
|---|---|
| `fixed` | ningún grado de libertad |
| `revolute` | rotación limitada |
| `continuous` | rotación sin límites angulares |
| `prismatic` | traslación limitada |
| `floating` | 6 DoF |
| `planar` | movimiento en un plano |

`axis` se expresa en el frame del joint. Los límites de esfuerzo y velocidad deben tener unidades coherentes: N·m y rad/s para rotación, N y m/s para traslación.

<a id="6-frames"></a>
# 6. Frames y transformaciones

El `origin` de un joint define la transformación desde el frame padre al frame asociado al hijo cuando la coordenada articular está en cero.

```math
{^P T_C} = T(x,y,z)\,R_{RPY}(r,p,y)
```

No deben confundirse:

1. frame del link;
2. pose de la geometría visual respecto al link;
3. pose de la collision respecto al link;
4. pose del centro de masa respecto al link;
5. transformación impuesta por el joint.

`robot_state_publisher` utiliza la estructura URDF y las posiciones articulares para publicar TF. Gazebo mantiene además sus propias poses físicas. En una simulación bien configurada ambas representaciones deben ser conceptualmente coherentes, aunque procedan de mecanismos distintos.

<a id="7-materiales-fisica"></a>
# 7. Materiales, fricción y contacto

URDF puede describir un material visual básico. Gazebo necesita además parámetros específicos para contacto y física. En URDF se introducen habitualmente mediante extensiones `<gazebo reference="...">`.

```xml
<gazebo reference="wheel_link">
  <material>Gazebo/Black</material>
  <mu1>1.0</mu1>
  <mu2>1.0</mu2>
  <kp>100000</kp>
  <kd>1</kd>
  <selfCollide>false</selfCollide>
  <gravity>true</gravity>
</gazebo>
```

`mu1` y `mu2` modelan fricción en dos direcciones tangenciales del contacto. Su efecto depende del motor físico y de la geometría de contacto; no existe un valor universal correcto para “una rueda”.

<a id="8-xacro"></a>
# 8. Xacro

Xacro reduce repetición y permite parametrizar familias de links/joints.

```xml
<xacro:property name="wheel_radius" value="0.08"/>

<xacro:macro name="wheel" params="name x y">
  <link name="${name}">...</link>
  <joint name="${name}_joint" type="continuous">...</joint>
</xacro:macro>
```

Ejecutar:

```bash
xacro robot.urdf.xacro > /tmp/robot.urdf
check_urdf /tmp/robot.urdf
```

Xacro también permite argumentos y propiedades proporcionados desde launch o línea de comandos. No es un canal de comunicación en tiempo real con ROS 2: el procesamiento ocurre antes de que Gazebo reciba la descripción resultante.

<a id="9-gazebo-tag"></a>
# 9. Extensiones `<gazebo>`

El tag `<gazebo>` permite incorporar datos que se convertirán a elementos SDFormat al transformar URDF a SDF. Puede referenciar links/joints o contener plugins a nivel de robot.

Usos habituales:

- materiales de Gazebo;
- propiedades de contacto;
- sensores;
- plugins;
- parámetros de joints que URDF no expresa directamente.

Debe consultarse la compatibilidad concreta con SDFormat/Gazebo 11 antes de copiar etiquetas de documentación de Gazebo moderno.

<a id="10-sdf"></a>
# 10. SDF

SDF puede describir directamente un modelo:

```xml
<?xml version="1.0"?>
<sdf version="1.7">
  <model name="simple_box">
    <pose>0 0 0.5 0 0 0</pose>
    <link name="link">
      <inertial>...</inertial>
      <collision name="collision">...</collision>
      <visual name="visual">...</visual>
    </link>
  </model>
</sdf>
```

O un mundo completo:

```xml
<sdf version="1.7">
  <world name="default">
    <physics type="ode">...</physics>
    <include><uri>model://ground_plane</uri></include>
    <include><uri>model://sun</uri></include>
  </world>
</sdf>
```

SDF añade conceptos como `world`, `actor`, `light`, múltiples modelos e información de simulación más rica.

<a id="11-conversion"></a>
# 11. Conversión URDF → SDF

Gazebo convierte URDF a SDF internamente. Es útil inspeccionar el resultado:

```bash
gz sdf -p robot.urdf > /tmp/robot.sdf
```

La inspección permite comprobar:

- cómo se resolvieron joints y frames;
- qué extensiones `<gazebo>` se transformaron;
- qué valores por defecto añadió SDF;
- si el modelo resultante coincide con la intención original.

> **Idea clave:** el archivo que escribes puede ser URDF, pero el simulador acaba trabajando con una representación SDF.

<a id="12-organizacion"></a>
# 12. Organización recomendada

Para un robot de tamaño medio:

```text
urdf/
├── robot.urdf.xacro
├── properties.xacro
├── materials.xacro
├── links.xacro
├── joints.xacro
├── sensors.xacro
└── gazebo.xacro
meshes/
worlds/
launch/
```

La división debe seguir responsabilidades reales, no fragmentar por fragmentar. Los nombres deben facilitar encontrar qué archivo controla cada elemento.

<a id="13-validacion"></a>
# 13. Validación y errores

Comandos útiles:

```bash
xacro robot.urdf.xacro > /tmp/robot.urdf
check_urdf /tmp/robot.urdf
gz sdf -p /tmp/robot.urdf > /tmp/robot.sdf
```

Errores frecuentes:

| Error | Consecuencia |
|---|---|
| masa cero/negativa | modelo inválido o inestable |
| tensor no físico | explosión o comportamiento extraño |
| collision ausente | objeto atraviesa otros objetos |
| visual desplazado | parece que TF está mal aunque la física esté bien |
| axis incorrecto | joint gira/traslada en dirección inesperada |
| mesh con escala errónea | robot gigante o diminuto |
| `package://` no resoluble | recurso no encontrado |

> **💻 Código completo pendiente:** robot didáctico progresivo: caja → chasis → ruedas → joints → Xacro → propiedades Gazebo → versión SDF equivalente.

> **🖼️ Imagen pendiente:** RViz2 mostrando TF/RobotModel y Gazebo mostrando visual/collision del mismo robot.

## Bibliografía y enlaces de interés

- [URDF in Gazebo](https://classic.gazebosim.org/tutorials?tut=ros_urdf) — diferencias URDF/SDF y extensiones necesarias.
- [SDFormat 1.7 specification](https://sdformat.org/spec/1.7/) — especificación del formato usada como referencia.
- [SDFormat extensions to URDF](https://sdformat.org/tutorials/?cat=specification&tut=sdformat_urdf_extensions) — funcionamiento del tag `<gazebo>`.
- [Gazebo model appearance tutorials](https://classic.gazebosim.org/tutorials?cat=guided_i) — materiales y apariencia.

---
[⬅️ Fundamentos](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Fundamentos-de-Gazebo) · [🏠 Home](https://github.com/IvanCS-Chenfu/Gazebo/wiki) · [➡️ Generación de modelos](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Generacion-y-ciclo-de-vida-de-modelos)
