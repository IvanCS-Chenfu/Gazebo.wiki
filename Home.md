<a id="inicio"></a>

# Gazebo Classic

> Wiki de referencia para aprender a construir, ejecutar, observar y modificar simulaciones robóticas con **Gazebo Classic 11.x**, **ROS 2 Iron** y **Ubuntu 22.04.5 LTS**. El entorno usado como referencia es **Gazebo 11.10.2**.

> [!WARNING]
> Gazebo Classic alcanzó su fin de vida en enero de 2025. Esta wiki se mantiene deliberadamente sobre Gazebo Classic porque es el entorno de trabajo de este repositorio. La futura migración a Gazebo moderno se tratará como un proyecto independiente.

---

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Disciplina | Simulación robótica |
| Simulador | Gazebo Classic 11.x |
| Versión de referencia | Gazebo 11.10.2 |
| Sistema operativo | Ubuntu 22.04.5 LTS |
| Middleware | ROS 2 Iron |
| Descripción | URDF, Xacro y SDFormat |
| Lenguajes | C++, Python, XML/Xacro/SDF, Bash |
| Motor físico principal | ODE |
| Requisitos | ROS 2, Linux, C++, Python y transformaciones 3D |

---

## 🧭 Antes de empezar

Esta wiki presupone conocimientos básicos de ROS 2. Cuando sea necesario se recordará brevemente un concepto y se enlazará a la [wiki de ROS 2](https://github.com/IvanCS-Chenfu/ROS2/wiki).

También es útil conocer:

- [Matrices de transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n) para frames, rotaciones, RPY, cuaterniones, velocidades y fuerzas expresadas en distintos sistemas de referencia.
- [Visión por computador](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki) para procesamiento de imágenes, calibración y percepción una vez que una cámara simulada ya publica datos.
- C++ y Python para los ejemplos de integración. Los plugins nativos de Gazebo que no tengan una alternativa Python equivalente se explicarán únicamente en C++.

---

<a id="ruta"></a>

## 🗺️ Ruta de aprendizaje recomendada

```mermaid
flowchart LR
    A[Instalación] --> B[Fundamentos]
    B --> C[URDF · Xacro · SDF]
    C --> D[Generación de modelos]
    D --> E[Gazebo ↔ ROS 2]
    E --> F[Plugins]
    F --> G[Estado y telemetría]
    G --> H[Actuadores]
    G --> I[Sensores]
    I --> J[Entornos y mundos]
    H --> J
    J --> K[Proyectos y prácticas]
```

---

<a id="indice"></a>

## 📑 Índice maestro de la wiki

### 1. Preparación y arquitectura

- [Instalación](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Instalacion)
- [Fundamentos de Gazebo](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Fundamentos-de-Gazebo)

### 2. Descripción y creación de modelos

- [Descripción de modelos: URDF, Xacro y SDF](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Descripcion-de-modelos-URDF-Xacro-y-SDF)
- [Generación y ciclo de vida de modelos](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Generacion-y-ciclo-de-vida-de-modelos)

### 3. Comunicación y extensibilidad

- [Comunicación Gazebo Classic ↔ ROS 2](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Comunicacion-Gazebo-ROS2)
- [Plugins de Gazebo Classic](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Plugins-de-Gazebo)

### 4. Observar y actuar sobre la simulación

- [Estado y telemetría](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Estado-y-telemetria)
- [Actuadores](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Actuadores)

### 5. Sensores

- [Explicación de sensores](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Explicacion-de-sensores) — teoría general, diseñada para poder migrarse a otro repositorio en el futuro.
- [Sensores en Gazebo](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Sensores-en-Gazebo) — implementación y configuración dentro del simulador.

### 6. Construcción de escenarios

- [Entornos y mundos](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Entornos-y-mundos)

### 7. Integración

- [Proyectos y prácticas](https://github.com/IvanCS-Chenfu/Gazebo/wiki/Proyectos-y-practicas)
- [PX4 SITL](https://github.com/IvanCS-Chenfu/Gazebo/wiki/PX4-SITL) — contenido antiguo conservado; investigación futura.

---

## 🧠 Cómo está organizada esta documentación

Cada hoja intenta seguir la misma progresión:

1. intuición y problema que resuelve;
2. modelo conceptual;
3. API, etiquetas o interfaces importantes;
4. fragmentos pequeños que aclaran la explicación;
5. comandos de diagnóstico;
6. errores comunes;
7. enlaces a otras hojas;
8. bibliografía utilizada;
9. marcadores para código, imágenes y vídeos que se incorporarán en una segunda fase.

Los recursos pendientes se marcan de forma uniforme:

> **💻 Código completo pendiente:** descripción exacta del ejemplo que deberá implementarse.

> **🖼️ Imagen pendiente:** descripción exacta de la captura que deberá tomarse.

> **🎥 Vídeo pendiente:** descripción exacta de la demostración que deberá grabarse o enlazarse.

---

## 🧩 Modelo mental de toda la wiki

```mermaid
flowchart LR
    W[World] --> M[Model]
    M --> L[Link]
    M --> J[Joint]
    L --> C[Collision]
    L --> V[Visual]
    L --> S[Sensor]
    W --> P[Physics]
    W --> PL[Plugins]
    PL --> STATE[Lectura de estado]
    PL --> ACT[Actuación]
    PL --> ROS[ROS 2]
    ROS --> RV[RViz2 / herramientas]
```

---

## Compatibilidad histórica

Las páginas antiguas `URDF`, `Generar-URDF`, `Actuadores-y-Sensores`, `Plugin-ROS2` y `Dron` conservan su URL, pero ahora sirven como páginas de compatibilidad que apuntan a la documentación nueva. El contenido original se conserva en el snapshot `legacy` incluido junto a esta wiki.
