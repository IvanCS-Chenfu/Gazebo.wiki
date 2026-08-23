<a id="inicio"></a>
# Proyectos y prácticas

> Esta hoja conecta los conceptos de la wiki. En la primera versión funciona como **especificación de los ejemplos que se implementarán después**; todavía no contiene código completo nuevo.

## 📌 Ficha rápida
| Campo | Información |
|---|---|
| Nivel | Básico → Avanzado |
| Objetivo | convertir cada concepto en una práctica reproducible |
| Estado actual | planificación de código, imágenes y vídeos |

<a id="antes-de-leer"></a>
## 🧭 Antes de leer esta página

**Conocimientos previos:** La teoría completa de las hojas anteriores. Esta hoja no sustituye ninguna explicación conceptual.

Antes de continuar conviene tener claras estas ideas:

- En esta primera fase no se implementan todavía las prácticas: se especifica qué deberán demostrar.
- Los proyectos experimentales históricos quedan exclusivamente en `legacy` y no forman parte de la ruta activa.
- El Proyecto Final se diseñará cuando el resto de la teoría esté terminado y revisado.

La hoja pertenece a **plan de la futura fase práctica de la wiki** y su objetivo es definir prácticas progresivas que conviertan la teoría en código, imágenes, vídeos y resultados reproducibles.

<a id="indice"></a>
## 📑 Índice maestro

1. [Metodología de la fase práctica](#apartado-1-metodologia)
   - 1.1. [Robot didáctico progresivo](#1-robot-didactico)
   - 1.2. [Plan de la segunda fase](#9-plan-fase-practica)
   - 1.3. [Requisitos del robot didáctico común](#10-robot-didactico)
2. [Familias de prácticas robóticas](#apartado-2-robots)
   - 2.1. [Robot diferencial](#2-diferencial)
   - 2.2. [Robot Ackermann](#3-ackermann)
   - 2.3. [Manipulador](#4-manipulador)
   - 2.4. [Robot multisensor](#5-multisensor)
3. [Escenarios, multi-robot y modelos externos](#apartado-3-escenarios)
   - 3.1. [Escenario con personas](#6-personas)
   - 3.2. [Multi-robot](#7-multirobot)
   - 3.3. [Robots externos](#8-externos)
4. [Evidencia, Proyecto Final y material histórico](#apartado-4-evidencia-final)
   - 4.1. [Evidencia exigida a cada práctica](#11-evidencia)
   - 4.2. [Proyecto Final: criterios, no diseño todavía](#12-proyecto-final)
   - 4.3. [Material histórico fuera de la ruta activa](#13-fuera-alcance)

<a id="mapa-mental-general"></a>
## 🧠 Mapa mental general de la hoja

```mermaid
flowchart LR
    THEORY["Teoría"]
    ROBOT["Robot didáctico"]
    PRACT["Prácticas progresivas"]
    EVID["Resultados + imágenes + vídeo"]
    FINAL["Proyecto Final futuro"]
    THEORY --> ROBOT
    ROBOT --> PRACT
    PRACT --> EVID
    EVID --> FINAL
```

<a id="apartado-1-metodologia"></a>
# 1. Metodología de la fase práctica

### 📚 Bibliografía del apartado

- [Gazebo Classic — Tutorials](https://classic.gazebosim.org/tutorials)
- [gazebo_ros 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/)
- [SDFormat 1.7 specification](https://sdformat.org/spec/1.7/)
- [Gazebo Classic — Plugin tutorials](https://classic.gazebosim.org/tutorials?cat=plugins)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Metodología de la fase práctica"] --> B["Concepto aprendido"]
    B --> C["Práctica reproducible"]
    C --> D["Evidencia y validación"]
```

<a id="1-robot-didactico"></a>
## 1.1. Robot didáctico progresivo

Este subapartado desarrolla **Robot didáctico progresivo** dentro del marco de plan de la futura fase práctica de la wiki. El objetivo es fijar su significado antes de utilizarlo en configuraciones, APIs o prácticas.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Robot didáctico progresivo"] --> B["Concepto aprendido"]
    B --> C["Práctica reproducible"]
    C --> D["Evidencia y validación"]
```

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

> [!NOTE]
> TODO — Código: paquete C++ y paquete Python equivalentes cuando sea posible, compartiendo URDF/Xacro/worlds.

<a id="9-plan-fase-practica"></a>
## 1.2. Plan de la segunda fase

Las prácticas no deben escribirse en el orden en que “apetezca programar”, sino siguiendo dependencias.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Plan de la segunda fase"] --> B["Concepto aprendido"]
    B --> C["Práctica reproducible"]
    C --> D["Evidencia y validación"]
```

Una secuencia propuesta es:

1. validación del entorno;
2. robot mínimo URDF/Xacro;
3. versión SDF e inspección de conversión;
4. spawn y ciclo de vida;
5. ground truth;
6. actuación simple;
7. plugin nativo;
8. integración ROS 2;
9. sensores uno a uno;
10. mundo reproducible;
11. robot multisensor;
12. multi-robot;
13. proyecto integrador.

Cada práctica reutilizará artefactos anteriores cuando tenga sentido.

### 1.2.1. Qué significa “equivalente C++ y Python”

No se intentará forzar una simetría inexistente. Si una operación puede realizarse mediante una interfaz ROS 2, se intentará ofrecer consumidor/cliente en C++ y Python. Si requiere una API nativa de Gazebo Classic disponible esencialmente en C++, se documentará el plugin C++ y se explicará por qué no existe un equivalente Python directo de la misma arquitectura.

<a id="10-robot-didactico"></a>
## 1.3. Requisitos del robot didáctico común

El robot progresivo debería ser lo bastante sencillo para entender cada archivo, pero suficientemente rico para soportar:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Requisitos del robot didáctico común"] --> B["Concepto aprendido"]
    B --> C["Práctica reproducible"]
    C --> D["Evidencia y validación"]
```

- varios links y joints;
- base móvil;
- actuación;
- ground truth;
- cámara;
- LiDAR;
- IMU;
- posibilidad de sensor de contacto;
- namespaces multi-robot;
- visualización en RViz2;
- ejecución en varios mundos.

No se elegirá un robot externo complejo como núcleo de la enseñanza si obliga a introducir cientos de archivos antes de entender el primer concepto.

### 1.3.1. Reutilización de legacy

El código histórico puede aportar:

- fórmulas;
- patrones de CMake;
- ideas de plugins;
- modelos Xacro;
- pruebas ya realizadas.

Cada pieza se someterá a revisión. Reutilizar significa conservar lo correcto y simplificar/mejorar lo necesario, no copiar por compatibilidad.

### 💡 Ideas importantes

- El apartado **Metodología de la fase práctica** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Robot didáctico progresivo**, **Plan de la segunda fase**, **Requisitos del robot didáctico común**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Metodología de la fase práctica** conecta Robot didáctico progresivo, Plan de la segunda fase, Requisitos del robot didáctico común. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-2-robots"></a>
# 2. Familias de prácticas robóticas

### 📚 Bibliografía del apartado

- [Gazebo Classic — Tutorials](https://classic.gazebosim.org/tutorials)
- [gazebo_ros 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/)
- [SDFormat 1.7 specification](https://sdformat.org/spec/1.7/)
- [Gazebo Classic — Plugin tutorials](https://classic.gazebosim.org/tutorials?cat=plugins)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Familias de prácticas robóticas"] --> B["Concepto aprendido"]
    B --> C["Práctica reproducible"]
    C --> D["Evidencia y validación"]
```

<a id="2-diferencial"></a>
## 2.1. Robot diferencial

Este subapartado desarrolla **Robot diferencial** dentro del marco de plan de la futura fase práctica de la wiki. El objetivo es fijar su significado antes de utilizarlo en configuraciones, APIs o prácticas.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Robot diferencial"] --> B["Concepto aprendido"]
    B --> C["Práctica reproducible"]
    C --> D["Evidencia y validación"]
```

Objetivos:

- ruedas continuous;
- aplicar velocidad/torque sin `ros2_control`;
- odometría ground truth para comparación;
- LiDAR + cámara + IMU;
- navegación manual o comandos ROS 2 simples.

El antiguo `my_box_robot` se conserva en legacy y podrá aportar ideas, pero no será automáticamente el ejemplo oficial.

<a id="3-ackermann"></a>
## 2.2. Robot Ackermann

Permitirá estudiar joints de dirección, geometría de giro y diferencias con diferencial. La teoría de control avanzado se delegará al futuro repositorio de robótica.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Robot Ackermann"] --> B["Concepto aprendido"]
    B --> C["Práctica reproducible"]
    C --> D["Evidencia y validación"]
```

<a id="4-manipulador"></a>
## 2.3. Manipulador

Este subapartado desarrolla **Manipulador** dentro del marco de plan de la futura fase práctica de la wiki. El objetivo es fijar su significado antes de utilizarlo en configuraciones, APIs o prácticas.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Manipulador"] --> B["Concepto aprendido"]
    B --> C["Práctica reproducible"]
    C --> D["Evidencia y validación"]
```

Permitirá demostrar:

- cadenas de links/joints;
- límites;
- esfuerzo articular;
- sensores force-torque;
- colisiones y self-collision;
- comparación con cinemática de otras wikis.

<a id="5-multisensor"></a>
## 2.4. Robot multisensor

Un robot móvil con cámara RGB-D, LiDAR e IMU será el ejemplo de visualización conjunta en RViz2 y de sincronización temporal.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Robot multisensor"] --> B["Concepto aprendido"]
    B --> C["Práctica reproducible"]
    C --> D["Evidencia y validación"]
```

### 💡 Ideas importantes

- El apartado **Familias de prácticas robóticas** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Robot diferencial**, **Robot Ackermann**, **Manipulador**, **Robot multisensor**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Familias de prácticas robóticas** conecta Robot diferencial, Robot Ackermann, Manipulador, Robot multisensor. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-3-escenarios"></a>
# 3. Escenarios, multi-robot y modelos externos

### 📚 Bibliografía del apartado

- [Gazebo Classic — Tutorials](https://classic.gazebosim.org/tutorials)
- [gazebo_ros 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/)
- [SDFormat 1.7 specification](https://sdformat.org/spec/1.7/)
- [Gazebo Classic — Plugin tutorials](https://classic.gazebosim.org/tutorials?cat=plugins)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Escenarios, multi-robot y modelos externos"] --> B["Concepto aprendido"]
    B --> C["Práctica reproducible"]
    C --> D["Evidencia y validación"]
```

<a id="6-personas"></a>
## 3.1. Escenario con personas

Se descargará/creará un robot compatible y se probará en:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Escenario con personas"] --> B["Concepto aprendido"]
    B --> C["Práctica reproducible"]
    C --> D["Evidencia y validación"]
```

- pasillos;
- obstáculos estáticos;
- actores con trayectorias;
- varias personas cruzando;
- escenario procedural reproducible.

<a id="7-multirobot"></a>
## 3.2. Multi-robot

Dos o más instancias del mismo paquete mostrarán namespaces, TF, spawn independiente y sensores sin colisiones de nombres.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Multi-robot"] --> B["Concepto aprendido"]
    B --> C["Práctica reproducible"]
    C --> D["Evidencia y validación"]
```

<a id="8-externos"></a>
## 3.3. Robots externos

Antes de incorporar un robot externo se validará:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Robots externos"] --> B["Concepto aprendido"]
    B --> C["Práctica reproducible"]
    C --> D["Evidencia y validación"]
```

- licencia;
- compatibilidad Gazebo Classic 11;
- dependencia de ROS 2 Iron;
- ausencia de requisito obligatorio `ros2_control` si se quiere usar como ejemplo principal;
- meshes y worlds disponibles;
- posibilidad de aislar la parte Gazebo de controladores externos.

### 💡 Ideas importantes

- El apartado **Escenarios, multi-robot y modelos externos** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Escenario con personas**, **Multi-robot**, **Robots externos**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Escenarios, multi-robot y modelos externos** conecta Escenario con personas, Multi-robot, Robots externos. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


<a id="apartado-4-evidencia-final"></a>
# 4. Evidencia, Proyecto Final y material histórico

### 📚 Bibliografía del apartado

- [Gazebo Classic — Tutorials](https://classic.gazebosim.org/tutorials)
- [gazebo_ros 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/)
- [SDFormat 1.7 specification](https://sdformat.org/spec/1.7/)
- [Gazebo Classic — Plugin tutorials](https://classic.gazebosim.org/tutorials?cat=plugins)

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Evidencia, Proyecto Final y material histórico"] --> B["Concepto aprendido"]
    B --> C["Práctica reproducible"]
    C --> D["Evidencia y validación"]
```

<a id="11-evidencia"></a>
## 4.1. Evidencia exigida a cada práctica

Una práctica futura deberá demostrar su resultado mediante más de una señal cuando sea razonable:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Evidencia exigida a cada práctica"] --> B["Concepto aprendido"]
    B --> C["Práctica reproducible"]
    C --> D["Evidencia y validación"]
```

| Tipo | Ejemplo |
|---|---|
| ejecución | comandos exactos |
| dato | topic/service/estado |
| validación | valor esperado frente a obtenido |
| visual | captura de Gazebo/RViz2 |
| dinámica | gráfica temporal |
| demostración | GIF o vídeo |
| diagnóstico | error deliberado y solución |

Esto convierte la Wiki en material verificable y evita páginas que solo muestran código sin demostrar que funciona.

<a id="12-proyecto-final"></a>
## 4.2. Proyecto Final: criterios, no diseño todavía

El Proyecto Final no se elige en esta fase. Cuando termine la teoría y existan prácticas validadas, deberá:

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Proyecto Final: criterios, no diseño todavía"] --> B["Concepto aprendido"]
    B --> C["Práctica reproducible"]
    C --> D["Evidencia y validación"]
```

- integrar varias hojas lógicas;
- requerir modelado, comunicación, actuación y sensores;
- ejecutarse en un mundo reproducible;
- producir métricas y evidencia;
- tener una arquitectura comprensible;
- evitar depender de tecnología externa que eclipse el aprendizaje de Gazebo.

Ningún proyecto histórico recibe preferencia automática para convertirse en Proyecto Final por el mero hecho de existir en `legacy`.

<a id="13-fuera-alcance"></a>
## 4.3. Material histórico fuera de la ruta activa

Los proyectos experimentales retirados se conservan exclusivamente en `legacy`. No aparecen en el Sidebar, Home ni ruta de aprendizaje de esta Wiki.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    A["Material histórico fuera de la ruta activa"] --> B["Concepto aprendido"]
    B --> C["Práctica reproducible"]
    C --> D["Evidencia y validación"]
```

Si en el futuro se recuperan, se realizará una auditoría nueva de versiones y arquitectura antes de publicar una hoja. La documentación histórica no se tratará como procedimiento válido para 2026 ni como parte del stack didáctico actual.

> [!NOTE]
> TODO — Imagen: tablero visual futuro de prácticas con capturas reales enlazadas a cada hoja cuando se complete la segunda fase.


---
[⬅️ Entornos y mundos](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Entornos-y-mundos) · [🏠 Home](https://github.com/IvanCS-Chenfu/Gazebo/wiki)

### 💡 Ideas importantes

- El apartado **Evidencia, Proyecto Final y material histórico** debe entenderse por su semántica y no como una colección de comandos o etiquetas.
- Los conceptos tratados (**Evidencia exigida a cada práctica**, **Proyecto Final: criterios, no diseño todavía**, **Material histórico fuera de la ruta activa**) forman una cadena: una decisión tomada en un nivel puede cambiar el comportamiento observado en los siguientes.
- Cuando exista una API o formato concreto, la documentación oficial del stack canónico tiene prioridad sobre ejemplos históricos.

### ⚠️ Errores comunes

| Error | Por qué es problemático | Criterio de corrección |
|---|---|---|
| Memorizar una sintaxis sin entender qué representa | dificulta diagnosticar resultados físicamente o semánticamente incorrectos | volver al modelo conceptual y comprobar cada capa |
| Ignorar frame, tiempo, unidades o alcance de nombres cuando aplican | un valor puede ser numéricamente correcto pero significar otra cosa | documentar explícitamente referencia, instante y unidades |
| Mezclar Gazebo Classic con APIs de Gazebo moderno | genera instrucciones incompatibles con el entorno de esta wiki | mantener Classic 11 / ROS 2 Iron como contexto de esta hoja |

### 📝 Mini resumen

**Evidencia, Proyecto Final y material histórico** conecta Evidencia exigida a cada práctica, Proyecto Final: criterios, no diseño todavía, Material histórico fuera de la ruta activa. Al terminar el apartado, el lector debería poder explicar no solo *qué* elementos intervienen, sino *por qué* existen, qué información consumen, qué producen y cómo comprobar que su comportamiento es coherente.

### 🔗 Conexiones con otros apartados

Este apartado se relaciona con el resto de la hoja y con **Fundamentos de Gazebo**, **Comunicación Gazebo ↔ ROS 2** y las hojas posteriores cuando intervengan física, interfaces o validación.


## 📚 Bibliografía general de la hoja

- [Gazebo Classic — Tutorials](https://classic.gazebosim.org/tutorials)
- [gazebo_ros 3.8.0 — ROS 2 Iron](https://docs.ros.org/en/iron/p/gazebo_ros/)
- [SDFormat 1.7 specification](https://sdformat.org/spec/1.7/)
- [Gazebo Classic — Plugin tutorials](https://classic.gazebosim.org/tutorials?cat=plugins)

## ➡️ Siguiente lectura recomendada

La teoría principal de la wiki termina aquí. La siguiente fase será desarrollar y validar las prácticas pendientes antes de diseñar el **Proyecto Final**.

---
[⬅️ Entornos y mundos](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Entornos-y-mundos) · [🏠 Home](https://github.com/IvanCS-Chenfu/Gazebo/wiki)
