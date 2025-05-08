# Diferential Drive
El plugin que vamos a explicar sirve como puente para controlar un robot diferencial en Gazebo.
El plugin:
- Escucha comandos de velocidad (```/cmd_vel```) enviados desde ROS2
- Calcula la velocidad de cada rueda
- Aplica esas velocidades a las articulaciones  (```joint```) del modelo simulado.

## En el archivo [diff_drive_plugin.hpp](https://github.com/IvanCS-Chenfu/Gazebo/blob/main/my_box_robot/include/my_box_robot/diff_drive_plugin.hpp)

### Librerías

```cpp
#ifndef DIFF_DRIVE_PLUGIN_HPP
#define DIFF_DRIVE_PLUGIN_HPP
```
Esto es un include guard, evita que el archivo se incluya dos veces por error durante la compilación.

```cpp
#include <gazebo/common/Plugin.hh>
```
Incluye clases base para plugins de Gazebo como ```ModelPlugin```.

```cpp
#include <gazebo/physics/physics.hh>
```
Permite acceder a entidades físicas de Gazebo: modelos, joints, etc.

```cpp
#include <sdf/sdf.hh>
```
Accede a parámetros definidos en el URDF/SDF que acompaña al modelo.

```cpp
#include <gazebo_ros/node.hpp>
```
Permite crear nodos ROS 2 dentro de Gazebo.

```cpp
#include <rclcpp/rclcpp.hpp>
```
API de ROS 2 C++ (rclcpp) para usar nodos, logs, suscripciones...

```cpp
#include <geometry_msgs/msg/twist.hpp>
```
Mensaje estándar para velocidades lineales y angulares (```cmd_vel```).

### Clase
```cpp
class DiffDrivePlugin : public ModelPlugin
```
Tu clase hereda de ```ModelPlugin```. Esto hace que Gazebo la cargue automáticamente como plugin cuando encuentra esto en el URDF.

```cpp
DiffDrivePlugin();
```
Constructor por defecto. No hace nada en este caso, pero se define por buena práctica

```cpp
void Load(gazebo::physics::ModelPtr model, sdf::ElementPtr sdf) override;
```
Se ejecuta automáticamente al cargar el plugin. ```model``` es el robot; ```sdf``` contiene los parámetros del plugin.

```cpp
void OnCmdVel(const geometry_msgs::msg::Twist::SharedPtr msg);
```
Función callback que recibe los mensajes ```/cmd_vel```.

```cpp
gazebo::physics::ModelPtr model_;
```
Puntero al modelo en el que se ha insertado el plugin.

```cpp
gazebo::physics::JointPtr left_wheel_joint_;
gazebo::physics::JointPtr right_wheel_joint_;
```
Punteros a las articulaciones de las ruedas.

```cpp
gazebo_ros::Node::SharedPtr ros_node_;
```
Nodo ROS dentro del plugin.

```cpp
rclcpp::Subscription<geometry_msgs::msg::Twist>::SharedPtr cmd_vel_sub_;
```
Suscripción a ```/cmd_vel```.

```cpp
double wheel_radius_;
double wheel_separation_;
```
Parámetros leídos del URDF para calcular cinemática diferencial.

## En el archivo [diff_drive_plugin.cpp](https://github.com/IvanCS-Chenfu/Gazebo/blob/main/my_box_robot/src/diff_drive_plugin.cpp)