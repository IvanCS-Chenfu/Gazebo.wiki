# Índice

- [1. Introducción](#1-Introducción)

- [2. Actuadores](#2-Actuadores)
   - [2.1. Links](#21-Links)
   - [2.2. Joints](#22-Joints)
   - [2.3. Mundo Gazebo](#23-Mundo-Gazbo)

- [3. Sensores](#3-Sensores) 
   - [3.1. Links](#31-Links)
   - [3.2. Joints](#32-Joints)
   - [3.3. Otros Sensores](#33-Otros-Sensores)


# 1. Introducción
Los robots a simular en gazebo tendrán tanto actuadores (ejercer una fuerza, motor...) como sensores (cámara, lidar, IMU...). Los actuadores deberán ser capaces de obtener datos de tópicos ROS2 y actuar en gazebo (velocidades queridas de unas ruedas, fuerza ejercida...). Los sensores deberán ser capaces de obtener datos del entorno de gazebo y publicar en tópicos dichos datos.

Para realizar esto se utilizarán plugins de ROS2. Estos plugins no son nodos de ROS2, son scripts los cuales obtienen información del modelo URDF durante la simulación.

# 2. Actuadores
## 2.1. Links
## 2.2. Joints
## 2.3. Mundo Gazebo

# 3. Sensores 
## 3.1. Links
## 3.2. Joints
## 3.3. Otros Sensores