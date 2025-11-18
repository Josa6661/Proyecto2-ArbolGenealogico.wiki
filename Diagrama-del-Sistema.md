# Diagramas del Sistema

## Introducción a los Diagramas

La arquitectura y el diseño del sistema se documentan mediante dos diagramas principales que proporcionan perspectivas complementarias sobre la estructura del software desarrollado. El diagrama de arquitectura ofrece una visión de alto nivel de la organización del sistema en capas y la interacción entre sus componentes principales, mientras que el diagrama de clases detalla la estructura interna de cada componente, sus atributos, métodos y relaciones.

Estos diagramas no solo sirven como documentación del estado actual del sistema, sino que constituyeron herramientas fundamentales durante el proceso de diseño, permitiendo al equipo de desarrollo visualizar la estructura completa antes de la implementación y tomar decisiones arquitectónicas informadas. La notación utilizada sigue los estándares de UML (Unified Modeling Language), facilitando la comprensión del sistema tanto para los miembros del equipo como para terceros interesados en comprender la estructura del proyecto.

---

## Diagrama de Arquitectura

El diagrama de arquitectura presenta la organización del sistema en capas lógicas, cada una con responsabilidades claramente definidas. Esta arquitectura en capas se fundamenta en principios de diseño de software establecidos que buscan maximizar la cohesión dentro de cada capa mientras minimizan el acoplamiento entre capas diferentes.

La **capa de presentación** constituye la interfaz entre el usuario y el sistema, englobando todos los componentes visuales y de interacción. Esta capa incluye las ventanas principales de la aplicación (MainWindow y EditarNodoWindow) así como los componentes especializados de visualización como ArbolView, responsable del renderizado gráfico del árbol genealógico.

La **capa de servicios** actúa como intermediaria entre la presentación y la lógica de negocio, proporcionando funcionalidades especializadas de alto nivel. El MapaService encapsula toda la complejidad de la integración con la biblioteca de mapas Mapsui, ofreciendo una interfaz simplificada para la visualización geográfica que abstrae los detalles de implementación de la capa de presentación.

La **capa de lógica de negocio** contiene los componentes centrales que implementan las reglas y operaciones fundamentales del dominio. El SistemaFamiliar orquesta la interacción entre el árbol genealógico y el grafo geográfico, manteniendo la consistencia entre ambas estructuras. Esta capa garantiza que todas las operaciones cumplan con las restricciones del dominio, como las validaciones de edad y las relaciones familiares válidas.

La **capa de estructuras de datos** proporciona las implementaciones de bajo nivel de las estructuras fundamentales utilizadas en todo el sistema. Las implementaciones completamente manuales de listas enlazadas, pilas y colas demuestran una comprensión profunda de estos conceptos fundamentales, prescindiendo deliberadamente de las colecciones proporcionadas por el framework.

Finalmente, la **capa de helpers y utilidades** agrupa funcionalidades transversales que son utilizadas por múltiples componentes del sistema. El ValidacionHelper centraliza toda la lógica de validación de datos, garantizando la consistencia en las reglas de validación aplicadas en diferentes puntos del sistema.
### Diagrama
```plantuml
@startuml Arquitectura

!define RECTANGLE class

skinparam backgroundColor #FEFEFE
skinparam classBackgroundColor #E3F2FD
skinparam classBorderColor #1976D2
skinparam packageBackgroundColor #F5F5F5
skinparam packageBorderColor #757575
skinparam shadowing false

package "Capa de Presentación" as Presentacion #E3F2FD {
  [MainWindow.xaml] as MW
  [EditarNodoWindow.xaml] as EN
  [ArbolView] as AV
}

package "Capa de Servicios" as Servicios #C8E6C9 {
  [MapaService] as MS
}

package "Capa de Lógica de Negocio" as Negocio #FFF9C4 {
  [SistemaFamiliar] as SF
  [ArbolGenealogico] as AG
  [GrafoGeografico] as GG
}

package "Estructuras de Datos" as Estructuras #FFCCBC {
  [NodoFamiliar] as NF
  [ListaEnlazada<T>] as LE
  [Cola<T>] as CO
  [Pila<T>] as PI
}

package "Helpers y Utilidades" as Helpers #E0E0E0 {
  [ValidacionHelper] as VH
}

package "Librerías Externas" as Externas #E1BEE7 {
  [Mapsui] as MAP
  [OpenStreetMap] as OSM
}

MW --> AV : utiliza para\nvisualización
MW --> EN : instancia para\nedición
MW --> SF : gestiona mediante
MW --> MS : solicita\nvisualización a

EN --> VH : valida datos con
MW --> VH : valida datos con

SF --> AG : contiene y\nadministra
SF --> GG : contiene y\nsincroniza

AG --> NF : gestiona colección de
AG --> LE : utiliza para\nalmacenar hijos

GG --> LE : utiliza para\nalmacenar nodos
GG --> CO : utiliza para\nrecorrido BFS
GG --> PI : utiliza para\nrecorrido DFS

MS --> MAP : utiliza servicios de
MAP --> OSM : obtiene tiles de

AV --> AG : lee y renderiza

note right of SF
  **SistemaFamiliar**
  Orquesta la interacción entre
  el árbol genealógico y el grafo
  geográfico, manteniendo la
  consistencia entre ambas
  estructuras de datos
end note

note left of MS
  **MapaService**
  Encapsula la complejidad de
  la integración con Mapsui y
  gestiona la visualización de
  marcadores geográficos
end note

note bottom of Estructuras
  Todas las estructuras de datos
  fueron implementadas manualmente,
  prescindiendo de las colecciones
  estándar de .NET para demostrar
  comprensión profunda
end note

@enduml
```

---

