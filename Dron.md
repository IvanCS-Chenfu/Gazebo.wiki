En esta página se explicará al completo como se ha programado un dron con inteligencia artificial

# HardWare y Plugin

## Parámetros

Todos los parámetros del diseño del dron se encontrarán en el archivo [dron.yaml](https://github.com/IvanCS-Chenfu/Gazebo/blob/main/my_quadracopter/config/dron.yaml).

En este archivo se dirán las dimensiones del dron

```yaml
carcasa:
  peso_base: 1.0           # kg
  peso_brazos: 0.1         # kg (por brazo)
  peso_motor: 0.05         # kg (por motor)
  longitud_brazo: 0.2      # metros
  altura_base: 0.05        # metros
  radio_motor: 0.02        # metros
```

Características de las hélices
```yaml
helices:
  radio_helice: 0.05       # metros
  coeficiente_fuerza: 1.1  # N·s²/m⁴
  coeficiente_par: 0.01    # N·m·s²/m⁴
  sentido_giro:            # 1 = CW, -1 = CCW (alternado)
    - 1
    - -1
    - 1
    - -1
```

Finalmente características del plugin del motor para cambiar de la señal ```PWM``` con la que se alimenta a velocidad angular del mismo.

```yaml
plugin:
  intensidad_ruido: 0.02         # fuerza aleatoria ±N
  coeficiente_pwm_w: 0.05        # rad/s por unidad de PWM
  frecuencia_actualizacion: 100  # Hz
  max_pwm: 255                   # valor PWM máximo absoluto
```

## URDF
En un principio se intentó acceder a los parámetros del ```.yaml``` para la creación del URDF. Sin embargo, por ahora no está implementada dicha opción

El archivo [quadcopter.xacro](https://github.com/IvanCS-Chenfu/Gazebo/blob/main/my_quadracopter/urdf/quadcopter.xacro) tiene, a parte del ```link``` de la base, una macro la cual pone tanto los 4 brazos como los 4 motores.

Se llaman de la siguiente forma
```xacro
  <xacro:arm_with_motor name="front"  parent="base_link" dx="0" dy="0.2" yaw="0"/>
  <xacro:arm_with_motor name="back"   parent="base_link" dx="0" dy="-0.2" yaw="0"/>
  <xacro:arm_with_motor name="left"   parent="base_link" dx="-0.2" dy="0" yaw="1.5708"/>
  <xacro:arm_with_motor name="right"  parent="base_link" dx="0.2" dy="0" yaw="1.5708"/>
```

Esto crea los brazos, los motores, y las juntas correspondientes.
El dron se verá así

![image](https://github.com/user-attachments/assets/5147c78a-c1a4-4497-b47d-24020bbc135c)

Finalmente se implementa el plugin.
```xacro
  <gazebo>
    <plugin name="quadcopter_plugin" filename="libquadcopter_plugin.so">
      <ros_topic>/pwm_signals</ros_topic>
    </plugin>
  </gazebo>
```

## Plugin

## Prueba

# Software