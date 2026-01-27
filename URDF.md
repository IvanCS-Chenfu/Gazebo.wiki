# Índice

- [1. Introducción](#1-Introducción)

- [2. Componentes Físicos](#2-Componentes-Físicos)
   - [2.1. Links](#21-Links)
   - [2.2. Joints](#22-Joints)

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


# 2. Componentes Físicos
## 2.1. Links
## 2.2. Joints

# 3. Macros

# 4. Utilizar datos ROS2