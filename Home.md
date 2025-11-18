# Proyecto 2 - Árbol Genealógico y Grafo Geográfico

Bienvenido a la documentación del Proyecto 2 de **Algoritmos y Estructuras de Datos I** (CE1103).

---

## 📖 Acerca del Proyecto

El presente proyecto constituye el segundo trabajo práctico del curso CE1103 "Algoritmos y Estructuras de Datos I", impartido durante el segundo semestre del año 2025 en el Tecnológico de Costa Rica. Este proyecto representa un desafío integral que busca evaluar la capacidad del estudiante para diseñar, implementar y programar una aplicación completa que modele relaciones familiares mediante estructuras de datos complejas.

El núcleo del proyecto consiste en la creación de un sistema dual que permita, por un lado, la construcción y visualización de un árbol genealógico familiar completo y, por otro lado, la representación geográfica de las residencias de cada miembro familiar mediante un grafo ponderado. Esta dualidad estructural tiene como propósito fundamental poner a prueba la comprensión profunda del estudiante respecto a dos de los conceptos más importantes en el estudio de las estructuras de datos: los árboles y los grafos.

La aplicación desarrollada no se limita únicamente a la representación visual de estas estructuras, sino que incorpora funcionalidades avanzadas de análisis geográfico, permitiendo calcular distancias reales entre los lugares de residencia de los familiares, identificar patrones de proximidad y generar estadísticas descriptivas sobre la distribución geográfica de la familia.

---

## 🎯 Objetivos del Proyecto

### Objetivo General
Implementar de manera rigurosa y funcional las estructuras de datos de árbol y grafo mediante el desarrollo de una aplicación integral en lenguaje C#. Esta aplicación debe ser capaz de gestionar eficientemente un árbol genealógico familiar, integrando simultáneamente un sistema de análisis geográfico basado en grafos que permita visualizar y cuantificar las distancias entre los miembros de la familia.

### Objetivos Específicos

1. **Modelar el linaje familiar** como estructuras de árbol y grafo coherentes y mutuamente consistentes, donde ambas representaciones coexistan de manera armónica compartiendo la misma información base.

2. **Gestionar de forma integral** los datos esenciales de cada integrante del árbol genealógico, garantizando la integridad referencial, la validación de datos y la coherencia temporal entre diferentes atributos.

3. **Visualizar y analizar** la red familiar en un contexto geográfico mediante algoritmos de cálculo de distancias, representaciones visuales interactivas y estadísticas descriptivas sobre la distribución espacial.

---

## ✨ Características Principales

- 🌳 **Visualización del Árbol Genealógico**: Representación gráfica jerárquica y dinámica de la familia
- 🗺️ **Mapa Interactivo**: Visualización de residencias en mapa mundial con OpenStreetMap
- 📊 **Estadísticas Geográficas**: Análisis de distancias, pares más cercanos y más lejanos
- 🔄 **Gestión Completa**: Agregar, editar y eliminar miembros con validaciones robustas
- 👥 **Relaciones de Cónyuges**: Soporte para parejas y relaciones matrimoniales
- 📏 **Cálculo de Distancias**: Fórmula de Haversine para distancias geográficas reales
- 🧪 **Pruebas Unitarias**: Más de 10 pruebas que garantizan la calidad del código

---

## 🚀 Tecnologías Utilizadas

| Componente | Tecnología | Versión |
|------------|-----------|---------|
| Lenguaje | C# | .NET 8.0 |
| Framework UI | WPF | .NET 8.0 |
| Mapas | Mapsui | 5.0.0 |
| Testing | xUnit | Última |
| Control de Versiones | Git + GitHub | - |

---

## 📚 Navegación de la Documentación

Esta wiki está organizada en las siguientes secciones:

### [🏠 Home](Home)
Página actual - Visión general del proyecto

### [📐 Arquitectura y Diseño](Arquitectura-y-Diseño)
- Diagrama de arquitectura en capas
- Diagrama de clases completo con PlantUML
- Descripción detallada de componentes y sus relaciones

### [🎓 Aprendizajes](Aprendizajes)
- Aspectos técnicos: estructuras de datos, algoritmos, WPF
- Trabajo en equipo: Git, coordinación, resolución de conflictos
- Proyección hacia la carrera profesional

### [📖 Manual de Usuario](Manual-de-Usuario)
- Guía completa paso a paso
- Capturas de pantalla ilustrativas
- Solución de problemas comunes
- Preguntas frecuentes (FAQ)

---

## 👥 Equipo de Desarrollo

Este proyecto fue desarrollado de manera colaborativa por:

- **[Nombre Completo Estudiante 1]** - [correo@estudiantec.cr]
- **[Nombre Completo Estudiante 2]** - [correo@estudiantec.cr]
- **[Nombre Completo Estudiante 3]** - [correo@estudiantec.cr]

**Curso:** CE1103 - Algoritmos y Estructuras de Datos I  
**Período Académico:** II Semestre 2025  
**Institución:** Escuela de Ingeniería en Computadores, Tecnológico de Costa Rica  
**Profesor:** [Nombre del Profesor]

---

## 🚀 Inicio Rápido

### Requisitos del Sistema
- Windows 10 o superior
- .NET 8.0 Runtime
- Conexión a internet (para visualizar el mapa)

### Instalación
1. Descarga el archivo ejecutable desde [Releases](../../releases)
2. Descomprime el archivo ZIP
3. Ejecuta `Proyecto2-ArbolGenealogico.exe`

Para instrucciones detalladas, consulta el [Manual de Usuario](Manual-de-Usuario).

---

## 📊 Estructura del Repositorio
```
Proyecto2-ArbolGenealogico/
├── src/                          # Código fuente de la aplicación
│   └── Proyecto2-ArbolGenealogico/
│       ├── DataStructures/       # Estructuras de datos implementadas
│       ├── Models/               # Modelos de dominio
│       ├── Services/             # Servicios (MapaService)
│       ├── Views/                # Vistas y ventanas WPF
│       ├── Helpers/              # Validaciones y utilidades
│       └── MainWindow.xaml       # Ventana principal
├── tests/                        # Pruebas unitarias
│   └── Proyecto2-ArbolGenealogico.Tests/
└── README.md                     # Archivo readme principal
```

---

## 🧪 Pruebas Unitarias

El proyecto incluye más de **10 pruebas unitarias** que verifican:
- ✅ Estructuras de datos (listas, pilas, colas)
- ✅ Operaciones del árbol genealógico
- ✅ Funcionalidad del grafo geográfico
- ✅ Cálculos de distancias
- ✅ Validaciones de datos
- ✅ Sistema familiar integrado

Para ejecutar las pruebas:
```bash
dotnet test
```

---

## 📄 Licencia

Este proyecto es de código abierto desarrollado con fines educativos para el Tecnológico de Costa Rica.

---

## 📧 Contacto y Soporte

Si encuentras algún problema o tienes sugerencias:
1. Revisa la sección de [Issues](../../issues)
2. Crea un nuevo Issue con:
   - Descripción detallada del problema
   - Pasos para reproducirlo
   - Capturas de pantalla (si aplica)

---

## 🙏 Agradecimientos

Agradecemos al profesor y al equipo docente del curso CE1103 por su guía y apoyo durante el desarrollo de este proyecto. También a la comunidad de código abierto por las bibliotecas utilizadas, especialmente Mapsui y OpenStreetMap.

---

**Última actualización:** Noviembre 2025  
**Versión de la documentación:** 1.0