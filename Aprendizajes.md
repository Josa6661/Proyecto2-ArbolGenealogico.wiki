# Aprendizajes del Proyecto

## Introducción

El desarrollo de este proyecto ha sido una experiencia de aprendizaje que va más allá de la simple aplicación de estructuras de datos. A lo largo del proceso, enfrentamos desafíos que requirieron investigación, experimentación y trabajo colaborativo. Esta sección documenta los conocimientos adquiridos, enfocándose tanto en aspectos técnicos clave como en las competencias de trabajo en equipo que serán fundamentales para nuestra formación profesional.

---

## Aspectos Técnicos

### Desarrollo de Interfaces Gráficas con WPF

Trabajar con WPF nos introdujo a un paradigma de desarrollo muy diferente al que conocíamos. XAML nos permitió separar la estructura visual de la lógica de la aplicación, facilitando el mantenimiento del código. La visualización del árbol genealógico fue particularmente desafiante, requiriendo calcular posiciones de nodos dinámicamente para evitar superposiciones. Este problema nos mostró que la representación visual de datos no es trivial y requiere considerar tanto la legibilidad como la eficiencia computacional.

### Integración de Bibliotecas Externas y APIs

La integración de Mapsui para mostrar el mapa nos enseñó a trabajar con documentación de terceros y adaptar ejemplos a nuestras necesidades. Superponer las fotografías de familiares sobre el mapa requirió comprender el sistema de capas y coordenadas. El cálculo de distancias con la fórmula de Haversine nos mostró que incluso operaciones aparentemente simples pueden tener complejidades matemáticas subyacentes cuando trabajamos con datos del mundo real.

### Validaciones y Manejo de Errores

Implementar validaciones nos enseñó a pensar defensivamente. No basta con que el código funcione en el "camino feliz" - debe manejar entradas inválidas y situaciones inesperadas. Desarrollamos validaciones en múltiples niveles: desde formato de datos hasta coherencia lógica (como verificar que los padres sean mayores que sus hijos). Aprendimos que los mensajes de error claros son tan importantes como las validaciones mismas, pues guían al usuario a corregir el problema.

### Testing y Aseguramiento de Calidad

Las pruebas unitarias con xUnit nos mostraron el valor de verificar sistemáticamente que el código hace lo que debe hacer. Aprender a probar casos límite (como operaciones sobre estructuras vacías) reveló errores que no hubiéramos detectado con pruebas casuales. Aunque escribir tests toma tiempo, nos dio confianza para modificar código sabiendo que detectaríamos inmediatamente si algo dejaba de funcionar.

---

## Trabajo en Equipo y Colaboración

### Organización y Comunicación

La planificación inicial fue clave: dividimos el proyecto en módulos que podíamos desarrollar en paralelo. Usar GitHub Projects nos dio visibilidad del progreso y nos ayudó a identificar cuando alguien estaba bloqueado. Establecimos reuniones semanales para decisiones importantes y usamos mensajería para coordinación diaria, lo que balanceó bien la necesidad de discusiones profundas con la agilidad de consultas rápidas.

Documentar decisiones importantes resultó invaluable. Cuando posteriormente cuestionábamos una elección de diseño, podíamos revisar el razonamiento original en lugar de simplemente cuestionarnos "¿por qué lo hicimos así?".

### Control de Versiones y Revisión de Código

Git nos permitió trabajar simultáneamente sin pisarnos. El uso de ramas para cada funcionalidad nos dio libertad para experimentar sin romper el código funcional. Los pull requests se convirtieron en momentos de aprendizaje: al revisar el código de otros, aprendimos diferentes formas de resolver problemas y mejoramos nuestra capacidad de leer y entender código ajeno.

Los conflictos de merge, aunque frustrantes al inicio, nos enseñaron la importancia de comunicar en qué parte del código estamos trabajando. Con mejor coordinación, los conflictos problemáticos se redujeron significativamente.

### Resolución Colaborativa de Problemas

El debugging en pareja demostró ser muy efectivo para problemas difíciles. Pensar en voz alta y explicar nuestro razonamiento a otro miembro frecuentemente nos llevaba a encontrar la solución más rápido. También desarrollamos una cultura de preguntar sin miedo: reconocer que no sabemos algo es el primer paso para aprenderlo.

Cuando había desacuerdos técnicos, aprendimos a separar lo personal de lo técnico y a basar los argumentos en criterios objetivos. En algunos casos, implementar prototipos rápidos de las alternativas en disputa resolvía debates que de otra forma habrían sido interminables.

---

## Aprendizajes para la Carrera Profesional

### Pensamiento Algorítmico

El proyecto nos enseñó a descomponer problemas complejos en partes manejables. La visualización del árbol genealógico, que inicialmente parecía abrumadora, se volvió tractable al dividirla en subproblemas: calcular anchos, determinar posiciones, dibujar conexiones. Esta habilidad de descomposición es fundamental y se aplicará a todos los proyectos futuros.

También aprendimos a reconocer patrones: identificar que un problema nuevo es similar a uno que ya conocemos nos permite reutilizar soluciones en lugar de empezar desde cero cada vez.

### Conexión con Futuros Cursos

Los conceptos trabajados aquí son fundacionales para cursos posteriores. El manejo de grafos y árboles nos prepara para Algoritmos II, donde veremos estructuras más complejas. La experiencia con relaciones jerárquicas será directamente aplicable en Bases de Datos. Los patrones de diseño que aplicamos intuitivamente serán formalizados en Ingeniería de Software.

### Preparación para el Mundo Profesional

Este proyecto nos expuso a un flujo de trabajo completo: diseño, implementación, testing, documentación y entrega. La mayoría de los cursos se enfocan en aspectos individuales sin integrarlos, por lo que esta experiencia holística es valiosa.

La experiencia con control de versiones, revisión de código y trabajo colaborativo nos prepara para equipos de desarrollo profesionales. Estas habilidades frecuentemente se asumen pero raramente se enseñan formalmente.

### Habilidades Más Allá de lo Técnico

Aprendimos a estimar el esfuerzo requerido para tareas, identificar dependencias y adaptar planes cuando las cosas no salen como esperábamos. Estas habilidades de gestión son tan importantes como las técnicas para el éxito profesional.

La capacidad de aprender autónomamente usando documentación y experimentación es quizás lo más valioso. La tecnología evoluciona rápidamente; los frameworks específicos que conocemos hoy eventualmente serán reemplazados. Saber cómo aprender nuevas herramientas eficientemente es una habilidad permanente.

---

## Reflexiones Finales

Este proyecto ha sido más que un ejercicio académico. Nos enseñó humildad: problemas que anticipábamos simples resultaron complejos, y viceversa. Nos mostró que el trabajo en equipo efectivo marca la diferencia entre un proyecto mediocre y uno excelente.

Los conceptos dominados aquí son fundacionales pero representan solo una fracción de lo que necesitaremos como ingenieros. El verdadero valor no es la aplicación construida, sino los hábitos mentales, habilidades técnicas y apreciación por la calidad que llevaremos a proyectos futuros.