Welcome to the Proyecto2-ArbolGenealogico wiki!


# Proyecto 2 - Árbol Genealógico y Grafo Geográfico

## Introducción
El presente proyecto constituye el segundo proyecto del curso CE1103 "Algoritmos y Estructuras de Datos I", impartido durante el segundo semestre del año 2025 en el Instituto Tecnológico de Costa Rica. Este proyecto representa un desafío que busca evaluar la capacidad del estudiante para diseñar, implementar y programar una aplicación completa que modele relaciones familiares mediante estructuras de datos vistas en clase.

El núcleo del proyecto consiste en la creación de un sistema dual que permita, por un lado, la construcción y visualización de un árbol genealógico familiar completo y, por otro lado, la representación geográfica de las residencias de cada miembro familiar mediante un grafo ponderado. Esta dualidad estructural tiene como propósito fundamental poner a prueba la comprensión profunda del estudiante respecto a dos de los conceptos más importantes en el estudio de las estructuras de datos: los árboles y los grafos.

La aplicación desarrollada no se limita únicamente a la representación visual de estas estructuras, sino que incorpora funcionalidades avanzadas de análisis geográfico, permitiendo calcular distancias reales entre los lugares de residencia de los familiares, identificar patrones de proximidad y generar estadísticas descriptivas sobre la distribución geográfica de la familia. De esta manera, el proyecto integra conocimientos teóricos de estructuras de datos con aplicaciones prácticas de análisis espacial y visualización de información.

## Contexto Académico
Este proyecto se enmarca dentro del eje curricular de algoritmos y estructuras de datos de la carrera de Ingeniería en Computadores. La naturaleza del trabajo requiere que el estudiante demuestre dominio no solo de los conceptos teóricos fundamentales, sino también de su aplicación práctica en un contexto real y significativo. El árbol genealógico representa una estructura jerárquica natural que permite explorar conceptos como relaciones padre-hijo, ancestros, descendientes y navegación en estructuras arbóreas. Por su parte, el grafo geográfico introduce la complejidad adicional de modelar relaciones métricas entre entidades, implementando algoritmos de cálculo de distancias y análisis de redes.

La elección del dominio familiar para este proyecto no es arbitraria. Las relaciones familiares constituyen un modelo intuitivo y universalmente comprensible que facilita la validación de la correctitud del sistema. Además, la incorporación del componente geográfico añade una dimensión práctica que conecta los conceptos abstractos de la teoría de grafos con situaciones tangibles del mundo real.

## Objetivos del Proyecto

### Objetivo General
El objetivo principal de este proyecto consiste en implementar de manera funcional las estructuras de datos de árbol y grafo mediante el desarrollo de una aplicación integral en lenguaje C#. Esta aplicación debe ser capaz de gestionar eficientemente un árbol genealógico familiar, integrando simultáneamente un sistema de análisis geográfico basado en grafos que permita visualizar y cuantificar las distancias entre los miembros de la familia.

### Objetivos Específicos
El proyecto se estructura en torno a cuatro objetivos específicos que guían su desarrollo y evaluación:

En primer lugar, se busca modelar el linaje familiar como estructuras de árbol y grafo coherentes y mutuamente consistentes. Esto implica diseñar un sistema donde ambas representaciones coexistan de manera armónica, compartiendo la misma información base, pero proporcionando perspectivas complementarias sobre las relaciones familiares. El árbol genealógico debe reflejar fielmente la jerarquía generacional y las relaciones de filiación, mientras que el grafo geográfico debe representar las conexiones espaciales entre todos los miembros de la familia.

En segundo lugar, el sistema debe gestionar de forma integral los datos esenciales de cada integrante del árbol genealógico. Esta gestión no se limita al simple almacenamiento de información, sino que debe garantizar la integridad referencial, la validación de datos y la coherencia temporal entre diferentes atributos como fechas de nacimiento, edades y relaciones familiares. El sistema debe ser capaz de manejar información tanto básica como compleja, incluyendo datos personales, fotografías, coordenadas geográficas y relaciones de parentesco de diversos tipos.

El tercer objetivo específico se centra en la visualización y análisis de la red familiar en un contexto geográfico. Esto requiere la implementación de algoritmos de cálculo de distancias basados en coordenadas reales, la generación de representaciones visuales interactivas sobre mapas reales y la producción de estadísticas descriptivas que permitan comprender la distribución espacial de la familia. El sistema debe proporcionar métricas como distancias entre pares de familiares, identificación de los miembros más próximos y más distantes, así como cálculos de dispersión geográfica promedio.

El cuarto objetivo específico se enfoca en garantizar la comprensión y la capacidad de explicación autónoma del proyecto por parte de cada integrante del equipo de trabajo. Esto implica que cada estudiante debe ser capaz de articular de manera clara y fundamentada no solo los componentes que desarrolló directamente, sino también la arquitectura general del sistema, las decisiones de diseño tomadas conjuntamente y las interconexiones entre los diferentes módulos. El objetivo del proyecto no radica en la distribución de tareas, sino que apuntan hacia una apropiación genuina del conocimiento construido colectivamente, donde cada miembro pueda defender técnicamente las soluciones implementadas y demostrar autoría intelectual sobre el proyecto completo, independientemente de haber trabajado en equipo.

## Descripción General de la Solución
La solución implementada se materializa en una aplicación de escritorio desarrollada íntegramente en C# utilizando el framework Windows Presentation Foundation (WPF) para la interfaz gráfica de usuario. La arquitectura del sistema se fundamenta en una clara separación de responsabilidades, organizando el código en capas bien definidas que facilitan tanto su comprensión como su mantenimiento y extensión futura.

La capa de estructuras de datos constituye el fundamento del sistema, albergando implementaciones completamente manuales de las estructuras fundamentales requeridas. Se desarrollaron desde cero listas enlazadas genéricas, pilas y colas, prescindiendo deliberadamente de las colecciones proporcionadas por el framework .NET. Esta decisión pedagógica obedece al propósito de demostrar una comprensión profunda de los mecanismos internos de estas estructuras, sus características de rendimiento y sus casos de uso óptimos.

Sobre esta base, se construyó la implementación del árbol genealógico como un árbol n-ario, donde cada nodo puede tener un número arbitrario de hijos, reflejando así la naturaleza real de las familias donde una persona puede tener múltiples descendientes. La estructura incorpora además soporte para relaciones laterales de cónyuge, permitiendo modelar no solo las relaciones verticales de ascendencia y descendencia, sino también las conexiones horizontales entre parejas.

El grafo geográfico se implementó como un grafo completo ponderado donde cada nodo representa la ubicación geográfica de un miembro familiar. Las aristas entre nodos tienen pesos que corresponden a las distancias reales calculadas mediante la fórmula de Haversine, que proporciona la distancia ortodrómica (distancia más corta sobre la superficie de una esfera) entre dos puntos dados sus coordenadas de latitud y longitud. Esta elección matemática garantiza la precisión de los cálculos de distancia en un contexto geográfico global.

La interfaz gráfica se diseñó priorizando la usabilidad y la intuición, organizando la información en pestañas que separan lógicamente las diferentes funcionalidades del sistema. La pestaña principal permite la entrada y modificación de datos familiares mediante formularios validados. Una segunda pestaña presenta la visualización del árbol genealógico de manera dinámica, calculando automáticamente las posiciones de cada nodo para evitar superposiciones y mantener la claridad visual incluso con árboles extensos. La tercera pestaña integra un mapa interactivo real utilizando datos de OpenStreetMap, sobre el cual se superponen los marcadores de cada miembro familiar, permitiendo interacciones como la visualización de distancias mediante líneas conectoras y etiquetas informativas. Finalmente, una cuarta pestaña dedicada a estadísticas presenta análisis cuantitativos de la distribución geográfica familiar.

## Tecnologías y Herramientas Utilizadas
El desarrollo del proyecto se realizó íntegramente sobre la plataforma .NET en su versión 8.0, utilizando C# como lenguaje de programación principal. Esta elección tecnológica se fundamenta en la robustez del ecosistema .NET, su excelente soporte para aplicaciones de escritorio y su rica infraestructura para el desarrollo orientado a objetos.

Para la construcción de la interfaz gráfica se empleó Windows Presentation Foundation (WPF), un framework que permite la creación de interfaces de usuario mediante un modelo declarativo basado en XAML. WPF proporciona capacidades avanzadas de renderizado gráfico, animación y enlace de datos que resultaron fundamentales para implementar visualizaciones dinámicas del árbol genealógico y los marcadores geográficos.

La funcionalidad de mapeo geográfico se implementó mediante la biblioteca Mapsui en su versión 5.0.0, una biblioteca de código abierto que proporciona controles de mapa multiplataforma con soporte para diversos proveedores de tiles, incluyendo OpenStreetMap. Esta biblioteca permitió integrar mapas interactivos reales con capacidades de zoom, navegación y superposición de elementos personalizados.

Para garantizar la calidad y correctitud del código implementado, se desarrolló un conjunto completo de pruebas unitarias utilizando el framework xUnit, ampliamente adoptado en el ecosistema .NET por su simplicidad y expresividad. Las pruebas cubren todos los componentes críticos del sistema, desde las estructuras de datos básicas hasta la lógica de negocio compleja de validación y cálculo de distancias.

El control de versiones del proyecto se gestionó mediante Git, utilizando GitHub como plataforma de alojamiento del repositorio. Esto facilitó la colaboración entre los miembros del equipo, permitiendo el trabajo paralelo en diferentes componentes del sistema y la integración controlada mediante revisiones de código.

## Equipo de Desarrollo

Este proyecto fue desarrollado de manera colaborativa por un equipo de tres estudiantes de Ingeniería en Computadores:

- [Camila]
- [Josafat]
- [Ricky Wu Yan]

**Curso:** CE1103 - Algoritmos y Estructuras de Datos I  
**Período Académico:** II Semestre 2025  
**Institución:** Escuela de Ingeniería en Computadores, Tecnológico de Costa Rica  
**Profesor:** [Leonardo Andres Araya Martinez]



