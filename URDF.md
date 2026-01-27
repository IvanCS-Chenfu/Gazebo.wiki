# Índice

- [1. Introducción](#1-Introducción)

- [2. Componentes Físicos](#2-Componentes-Físicos)
   - [2.1. Links](#21-Links)
   - [2.2. Joints](#22-Joints)
   - [2.3. Frames](#23-Frames)
   - [2.4. Gazebo](#24-Gazebo)

- [3. Macros](#3-Macros)

- [4. Utilizar datos ROS2](#4-Utilizar-datos-ROS2)

# 1. Introducción
Un archivo [URDF](https://en.wikipedia.org/wiki/URDF) es aquel que tiene toda la información física de nuestro robot (componentes, articulaciones, sensores, colores, físicas...). Los archivos ```.urdf``` se limitan solamente a la información del robot, sin embargo, utilizando archivos ```.xacro``` se pueden utilizar macros que simplifican el código y comunicar el archivo con un nodo ROS2.

En esta hoja se mostrarán los frames de los "links" y los "joints" utilizando el tópico ```/tf``` y "RViz". Para obtener el tópico ```/tf``` seguir los pasos de la [hoja anterior](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Generar-URDF#3-Crear-Launch). Para activar "RViz", escribir lo siguiente en la terminal:

```bash
rviz2
```

En el software "RViz" se deberá cambiar el valor de ```Global Options >> Fixed Frame``` por el link principal de tu modelo URDF. También se deberá añadir los subapartados ```TF``` y ```RobotModel``` (en este último habrá que poner ```/robot_description``` en ```RobotModel >> Description Topic```).

<p align="center">
   <img width="339" height="367" alt="image" src="https://github.com/user-attachments/assets/3a040490-a8ff-4b17-93cf-8913af2be059" />
</p>

Cualquier archivo ```.xacro``` tendrá el siguiente formato:

```xml
<?xml version="1.0"?>
<robot name="<NOMBRE_ROBOT>" xmlns:xacro="http://www.ros.org/wiki/xacro">

   <!-- CUERPO ROBOT (LINKS, JOINTS, MACROS, GAZEBO...) -->

</robot>
```

# 2. Componentes Físicos
## 2.1. Links
Un "Link" es un sólido rígido el cual forma parte del robot. Un "Link" se compone de un nombre y 3 partes de la siguiente manera:

```xml
<link name="<NOMBRE_LINK>">

  <visual>
     <!-- CUERPO VISUAL -->
  </visual>

  <collision>
     <!-- CUERPO COLISIÓN -->
  </collision>

  <inertial>
     <!-- CUERPO INERCIA -->
  </inertial>

</link>
```

- Cuerpo de ```<visual>```

```xml
<visual>

  <origin xyz="<PX> <PY> <PZ>" rpy="<ROLL> <PITCH> <YAW>"/> <!-- OPCIONAL -->

  <geometry>
     <!-- CUERPO GEOMETRÍA -->
  </geometry>

  <material name="<NOMBRE_MATERIAL>">
     <!-- CUERPO MATERIAL -->
  </material>

</visual>
```

- Cuerpo de ```<collision>```
```xml
<collision>

  <origin xyz="<PX> <PY> <PZ>" rpy="<ROLL> <PITCH> <YAW>"/> <!-- OPCIONAL -->

  <geometry>
     <!-- CUERPO GEOMETRÍA -->
  </geometry>

</collision>
```

- Cuerpo de ```<inertial>```
```xml
<inertial>

  <origin xyz="<PX> <PY> <PZ>" rpy="<ROLL> <PITCH> <YAW>"/> <!-- OPCIONAL -->

  <mass value="<MASA>"/>

  <inertia ixx="<IXX>" ixy="<IXY>" ixz="<IXZ>" iyy="<IYY>" iyz="<IYZ>" izz="<IZZ>"/>

</inertial>
```

- Cuerpo de ```<geometry>```

```xml
<geometry>

    <!-- ELEGIR UNO DE LOS SIGUIENTES -->
    <box size="<X> <Y> <Z>"/>                <!-- Paralelepípedo -->
    <cylinder radius="<R>" length="<L>"/>    <!-- Cilindro -->
    <sphere radius="<R>"/>                   <!-- Esfera -->
    <mesh filename="package://mi_pkg/meshes/pieza.stl" scale="1 1 1"/>    <!-- Malla escalada (formatos comunes: .stl, .dae, .obj)-->

</geometry>
```

- Cuerpo de ```<material>```

```xml
<material name="<NOMBRE_MATERIAL>">

   <!-- ELEGIR UNO DE LOS SIGUIENTES -->
   <color rgba="<R> <G> <B> <Transparencia>"/>   <!-- Valores del 0 al 1 -->
   <texture filename="package://mi_pkg/textures/metal.png"/>    <!-- Textura dada por una imagen -->

</material>
```

## 2.2. Joints
Un "Joint" es una articulación que une dos "Joints". Crea el "Frame" del "Joint" hijo (se habla de ello en el apartado [Frames]())

## 2.3. Frames

El Sistema de Referencia (o "Frame") ```world``` será siempre el centro del "tablero". Los siguientes sistemas de referencia coincidirán con la posición y orientación de las articulaciones creadas ("Joints").

En el archivo ```.xacro```, los "Links" que no tengan padre (no exista un "Joint" en el cual dicho "Link" no sea el hijo de otro "Link"), su "Frame" se encontrará en el "Frame" ```world```.

(En cuanto a "norma general" me voy a referir a cuando el campo ```<origin>``` dentro de ```<link>``` no existe o es 0).

Por norma general, el centro de todos los "Links" se encontrará en su "Frame" el cual es creado de la siguiente manera: El tag ```<joint>``` crea un nuevo frame (child) a una distancia y orientación relativa respecto al "Frame" del padre.

```xml
<joint name="joint1" type="fixed">
  <parent link="base_link"/>
  <child link="link1"/>
  <origin xyz="<PX> <PY> <PZ>" rpy="<ROLL> <PITCH> <YAW>"/>
</joint>
```

En el ejemplo donde se [modifican los "Joints"](https://github.com/IvanCS-Chenfu/Gazebo/blob/main/generar_URDF/urdf/model_joints.xacro), se puede observar esta norma.

```xml
<joint name="joint1" type="fixed">
  <parent link="base_link"/>
  <child link="link1"/>
  <origin xyz="1 0 0" rpy="0 0 0"/>
</joint>

<joint name="joint2" type="fixed">
  <parent link="link1"/>
  <child link="link2"/>
  <origin xyz="0 0 1" rpy="0 0 1.57"/> 
</joint>
```

<p align="center">
   <img width="520" height="510" alt="image" src="https://github.com/user-attachments/assets/94dbaf92-613d-4db8-9f3a-0cf75d4bf459" />
</p>


En cuanto a la modificación del campo ```<origin>``` dentro de ```<link>``` (no "norma general"), el "Link" será desplazado lo decidido por el campo ```<origin>``` respecto a su "Frame" (el cual se sigue creando con el ```<joint>```).

```xml
<origin xyz="<PX> <PY> <PZ>" rpy="<ROLL> <PITCH> <YAW>"/>
```

En el ejemplo donde se [modifican los "Links"](https://github.com/IvanCS-Chenfu/Gazebo/blob/main/generar_URDF/urdf/model_links.xacro), sin modificar los "Joints", se observa como todos los frames coinciden pero los "Links" están en lugares diferentes.

<p align="center">
   <img width="448" height="512" alt="image" src="https://github.com/user-attachments/assets/385ab0d6-9ed9-4864-a606-05b3c92dda4b" />
</p>

## 2.4. Gazebo
Gazebo es un simulador de físicas el cual utiliza "plugins" para conectarse al URDF de manera correcta. Debido a ello no se observan los colores dados por el campo ```<material>```. Para ello se utiliza un campo llamado ```<gazebo>``` para darle ciertas condiciones físicas a un "Link" ya creado.

```xml
<gazebo reference="<NOMBRE_LINK_ELEGIDO>">

  <!-- Dar Color en Gazebo (<NOMBRE_COLOR> = Red/Blue/Grey/White...) -->
  <material>Gazebo/<NOMBRE_COLOR></material>
  
  <!-- Gazebo funciona con 2 fricciones en 2 direcciones perpendiculares (preguntar valores) -->
  <mu1><VALOR_FRICCIÓN_1></mu1>
  <mu2><VALOR_FRICCIÓN_2></mu2>
  
  <!-- Spring costant (kp) y damping (kd). Preguntar valores -->
  <kp><VALOR_RIGIDEZ></kp>
  <kd><VALOR_AMORTIGUAMIENTO></kd>
  
  <!-- Activa la colisión con otros "Links" y Activa la gravedad -->
  <selfCollide><TRUE_OR_FALSE></selfCollide>
  <gravity><TRUE_OR_FALSE></gravity>

</gazebo>
```

# 3. Macros

# 4. Utilizar datos ROS2