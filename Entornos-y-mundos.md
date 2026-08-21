<a id="inicio"></a>
# Entornos y mundos

> Construcción reproducible de escenarios `.world` / SDF: suelo, luces, modelos, edificios, laberintos, actores/personas, física, recursos y generación procedural.

## 📌 Ficha rápida
| Campo | Información |
|---|---|
| Nivel | Básico → Avanzado |
| Formato principal | SDF / `.world` |
| Prioridad | archivos y scripts reproducibles; GUI solo como herramienta auxiliar |

<a id="indice"></a>
## 📑 Índice
1. [Estructura de un world](#1-world)
2. [Modelos incluidos](#2-include)
3. [Luces, escena y suelo](#3-escena)
4. [Física ODE](#4-ode)
5. [Modelos propios y recursos](#5-modelos)
6. [Paredes, edificios y laberintos](#6-estructuras)
7. [Actors y personas](#7-actors)
8. [Personas con lógica propia](#8-personas-plugin)
9. [Múltiples personas](#9-multiples)
10. [Generación procedural](#10-procedural)
11. [Model Database y modelos externos](#11-externos)
12. [Model Editor / Building Editor](#12-editors)
13. [Logging y reproducción](#13-logging)
14. [Estabilidad y rendimiento](#14-estabilidad)

<a id="1-world"></a>
# 1. Estructura de un world

```xml
<sdf version="1.7">
  <world name="default">
    <physics type="ode">...</physics>
    <scene>...</scene>
    <light name="sun" type="directional">...</light>
    <model name="...">...</model>
    <actor name="...">...</actor>
    <plugin name="..." filename="...">...</plugin>
  </world>
</sdf>
```

El world es la fuente reproducible del escenario: debe poder recrear la escena sin arrastrar objetos manualmente en GUI.

<a id="2-include"></a>
# 2. Modelos incluidos

```xml
<include>
  <uri>model://ground_plane</uri>
</include>
```

`model://` utiliza las rutas de modelos conocidas por Gazebo. La pose y nombre de instancia pueden configurarse en el include cuando la versión de SDF lo permita.

<a id="3-escena"></a>
# 3. Luces, escena y suelo

Se documentarán:

- luz direccional/puntual/spot;
- color ambiente/background;
- sombras;
- suelo y materiales;
- niebla cuando tenga sentido;
- impacto del renderizado en cámaras y rendimiento.

Una escena que solo se evalúa con LiDAR puede simplificar render; una de visión necesita iluminación razonable.

<a id="4-ode"></a>
# 4. Física ODE

ODE será el backend principal. Parámetros relevantes:

- gravedad;
- `max_step_size`;
- `real_time_update_rate`;
- solver/iterations;
- contactos;
- fricción.

Se compararán brevemente Bullet, DART y Simbody para saber que existen y qué tipo de diferencias pueden aparecer, pero los ejemplos oficiales se validarán con ODE.

<a id="5-modelos"></a>
# 5. Modelos propios y recursos

Un modelo clásico de Gazebo suele contener:

```text
mi_modelo/
├── model.config
├── model.sdf
├── meshes/
└── materials/
```

`model.config` describe metadata y versiones SDF. `GAZEBO_MODEL_PATH` permite añadir colecciones locales.

<a id="6-estructuras"></a>
# 6. Paredes, edificios y laberintos

Para paredes simples se pueden utilizar boxes estáticas. Un laberinto reproducible debe almacenarse como SDF generado o como estructura parametrizable, no construirse manualmente cada vez.

Ejemplo conceptual de pared:

```xml
<model name="wall_01">
  <static>true</static>
  <link name="link">
    <collision name="collision">...</collision>
    <visual name="visual">...</visual>
  </link>
</model>
```

> **💻 Código completo pendiente:** generador Python y C++ equivalentes que reciban una matriz/celda de laberinto y produzcan el mismo world/SDF.

<a id="7-actors"></a>
# 7. Actors y personas

SDFormat define `<actor>` para modelos animados con skeleton y trayectoria scriptada.

```xml
<actor name="person_1">
  <skin>...</skin>
  <animation name="walking">...</animation>
  <script>
    <loop>true</loop>
    <trajectory id="0" type="walking">...</trajectory>
  </script>
</actor>
```

El primer nivel será una persona visual animada siguiendo waypoints conocidos.

<a id="8-personas-plugin"></a>
# 8. Personas con lógica propia

El segundo nivel será un actor cuyo movimiento se modifica mediante plugin/lógica: waypoints dinámicos, seguimiento de rutas o respuestas a eventos.

La física de un `actor` no debe asumirse idéntica a la de un modelo rígido. Cuando se necesite interacción física real habrá que decidir si se usa un modelo dinámico distinto o collisions apropiadas.

<a id="9-multiples"></a>
# 9. Múltiples personas

Objetivo final: escenarios con varias personas:

- trayectorias distintas;
- velocidades distintas;
- fases/offsets diferentes;
- cruces delante del robot;
- zonas congestionadas;
- comportamiento reproducible mediante seed/configuración.

Esto servirá para evaluar navegación, percepción y tracking en proyectos posteriores.

<a id="10-procedural"></a>
# 10. Generación procedural

Los scripts futuros podrán generar:

- laberintos;
- obstáculos aleatorios;
- pasillos y habitaciones;
- posiciones iniciales de personas;
- escenarios con seed fija.

La wiki puede mostrar fragmentos que expliquen cómo construir XML, pero el generador completo se añadirá en la fase de código.

<a id="11-externos"></a>
# 11. Model Database y modelos externos

Se explicará:

- estructura de modelos descargados;
- rutas `model://`;
- `GAZEBO_MODEL_PATH`;
- compatibilidad de versión SDF;
- meshes/texturas faltantes;
- licencias y procedencia;
- por qué un modelo visualmente correcto puede tener física inadecuada para experimentos.

En proyectos se seleccionarán varios robots conocidos para probarlos en mundos con obstáculos y personas.

<a id="12-editors"></a>
# 12. Model Editor / Building Editor

Se mencionarán como herramientas útiles para prototipado y aprendizaje visual. Sin embargo, la versión oficial de un escenario debe poder regenerarse desde archivos versionados.

<a id="13-logging"></a>
# 13. Logging y reproducción

Registrar simulaciones permite comparar comportamientos sin repetir exactamente la interacción manual. Se documentarán comandos oficiales compatibles con Gazebo 11 cuando se prepare el ejemplo completo.

<a id="14-estabilidad"></a>
# 14. Estabilidad y rendimiento

Problemas frecuentes en mundos grandes:

- demasiadas mallas de collision complejas;
- sensores de cámara/LiDAR a tasas innecesarias;
- luces y sombras costosas;
- demasiados contactos simultáneos;
- timestep demasiado pequeño;
- plugins bloqueantes;
- actors o scripts actualizados cada step sin throttling.

> **🖼️ Imagen pendiente:** tres mundos: vacío, laberinto, y escenario con robot + varias personas.

> **🎥 Vídeo pendiente:** robot recorriendo un laberinto mientras actores cruzan su trayectoria.

## Bibliografía y enlaces de interés

- [Gazebo Classic world-building tutorials](https://classic.gazebosim.org/tutorials?cat=build_world) — construcción de mundos.
- [SDFormat 1.7](https://sdformat.org/spec/1.7/) — `world`, `model`, `actor`, `light`, `physics`.
- [Gazebo physics tutorials](https://classic.gazebosim.org/tutorials?cat=physics) — ODE y parámetros.
- [Gazebo guided tutorials](https://classic.gazebosim.org/tutorials?cat=guided_i) — Model Editor, Building Editor, logging y playback.

---
[⬅️ Sensores en Gazebo](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Sensores-en-Gazebo) · [🏠 Home](https://github.com/IvanCS-Chenfu/Gazebo/wiki) · [➡️ Proyectos y prácticas](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Proyectos-y-practicas)
