# Diagramas del Sistema

## Introducción a los Diagramas

La arquitectura y el diseño del sistema se documentan mediante dos diagramas principales que proporcionan perspectivas complementarias sobre la estructura del software desarrollado. El diagrama de arquitectura ofrece una visión de alto nivel de la organización del sistema en capas y la interacción entre sus componentes principales, mientras que el diagrama de clases detalla la estructura interna de cada componente, sus atributos, métodos y relaciones.

Estos diagramas no solo sirven como documentación del estado actual del sistema, sino que constituyeron herramientas fundamentales durante el proceso de diseño, permitiendo al equipo de desarrollo visualizar la estructura completa antes de la implementación y tomar decisiones arquitectónicas informadas. La notación utilizada sigue los estándares de UML (Unified Modeling Language), facilitando la comprensión del sistema tanto para los miembros del equipo como para terceros interesados en comprender la estructura del proyecto.

---

## Diagrama de Arquitectura

El diagrama de arquitectura presenta la organización del sistema en capas lógicas, cada una con responsabilidades claramente definidas. Esta arquitectura en capas se fundamenta en principios de diseño de software establecidos que buscan maximizar la cohesión dentro de cada capa mientras minimizan el acoplamiento entre capas diferentes.

La **capa de presentación** constituye la interfaz entre el usuario y el sistema, englobando todos los componentes visuales y de interacción. Esta capa incluye las ventanas principales de la aplicación (MainWindow, EditarNodoWindow e InstruccionesWindow) así como los componentes especializados de visualización como ArbolView, responsable del renderizado gráfico del árbol genealógico.

La **capa de servicios** actúa como intermediaria entre la presentación y la lógica de negocio, proporcionando funcionalidades especializadas de alto nivel. El MapaService encapsula toda la complejidad de la integración con la biblioteca de mapas Mapsui, ofreciendo una interfaz simplificada para la visualización geográfica que abstrae los detalles de implementación de la capa de presentación.

La **capa de lógica de negocio** contiene los componentes centrales que implementan las reglas y operaciones fundamentales del dominio. El SistemaFamiliar orquesta la interacción entre el árbol genealógico y el grafo geográfico, manteniendo la consistencia entre ambas estructuras. Esta capa incluye tres componentes estáticos especializados: **CalculadoraDistancias** implementa la fórmula de Haversine para cálculos geográficos precisos, **CalculadoraEstadisticas** analiza las distancias entre familiares proporcionando métricas agregadas (máximo, mínimo, promedio), y **ReglasNegocio** centraliza las validaciones del dominio, como la diferencia mínima de edad entre padres e hijos (10 años). Esta capa garantiza que todas las operaciones cumplan con las restricciones del dominio.

La **capa de estructuras de datos** proporciona las implementaciones de bajo nivel de las estructuras fundamentales utilizadas en todo el sistema. Las implementaciones completamente manuales de listas enlazadas, pilas y colas demuestran una comprensión profunda de estos conceptos fundamentales, prescindiendo deliberadamente de las colecciones proporcionadas por el framework.

Finalmente, la **capa de helpers y utilidades** agrupa funcionalidades transversales que son utilizadas por múltiples componentes del sistema. El ValidacionHelper centraliza toda la lógica de validación de datos, garantizando la consistencia en las reglas de validación aplicadas en diferentes puntos del sistema.

### Diagrama de Arquitectura
[<img src="https://github.com/user-attachments/assets/0d933cd9-712c-4e82-9fe0-deba15bb53c0" width="1000" alt="Diagrama de Arquitectura">](https://github.com/user-attachments/assets/0d933cd9-712c-4e82-9fe0-deba15bb53c0)

## Diagrama de Clases

El diagrama de clases proporciona una vista detallada de la estructura interna del sistema, mostrando todas las clases principales, sus atributos, métodos públicos y las relaciones que existen entre ellas. Este diagrama refleja las decisiones de diseño orientado a objetos tomadas durante el desarrollo, incluyendo la aplicación de principios como encapsulamiento, herencia y composición.

Las clases se organizan en grupos lógicos que reflejan su propósito dentro del sistema. Las **estructuras de datos genéricas** (ListaEnlazada<T>, Cola<T> y Pila<T>) son implementaciones parametrizadas que pueden trabajar con cualquier tipo de dato, demostrando el uso de genéricos en C#. Estas estructuras fueron diseñadas para ser eficientes y proporcionar interfaces intuitivas que ocultan la complejidad de la gestión de nodos internos.

**Nota importante sobre estructuras de datos:** La implementación actual incluye 
`ListaEnlazada<T>`, `Pila<T>` y `Cola<T>` como estructuras de datos genéricas 
implementadas manualmente. La estructura `Array<T>` que aparecía en versiones 
anteriores de la documentación fue removida del sistema en favor del uso exclusivo 
de listas enlazadas para mayor flexibilidad en las operaciones de inserción y 
eliminación.

La clase **NodoFamiliar** representa la entidad central del dominio, encapsulando toda la información relevante de un miembro familiar. Esta clase no solo almacena datos básicos como nombre y cédula, sino que también mantiene referencias a otros nodos que representan relaciones familiares: padre, cónyuge e hijos. La decisión de mantener una referencia bidireccional entre padres e hijos facilita la navegación en ambas direcciones del árbol.

Una característica importante de **NodoFamiliar** es su capacidad para mantener referencias a múltiples padres (hasta dos), almacenadas en una `ListaEnlazada<NodoFamiliar>`. Esto permite representar correctamente familias 
donde un hijo tiene referencias a ambos progenitores. Los métodos `TienePadres()` y 
`TieneDosPadres()` facilitan las validaciones de integridad familiar.

El **ArbolGenealogico** implementa operaciones de alto nivel sobre el árbol, 
proporcionando métodos para búsqueda, inserción, eliminación y recorrido. La clase 
mantiene una referencia a la raíz del árbol y garantiza la integridad estructural 
mediante validaciones en cada operación. Métodos especializados como 
`AgregarPadreARaiz` permiten la inserción de ancestros sin perder la estructura 
existente, mientras que `ObtenerNodosJerarquicos()` devuelve solo los nodos en la 
línea directa de descendencia (excluyendo cónyuges), útil para visualización del 
árbol. La búsqueda se puede realizar por nombre (`BuscarPorNombre`) o por cédula 
(`BuscarPorCedula`), garantizando unicidad de identificadores. El método 
`AgregarConyuge` gestiona las relaciones matrimoniales bidireccionales.

El **GrafoGeografico** representa la perspectiva espacial de la familia, manteniendo 
una colección de nodos que contienen información geográfica a través de su **clase 
interna `NodoGrafo`** (implementada como *inner class* para mantener el 
encapsulamiento). Esta clase puede construirse automáticamente desde un árbol 
genealógico mediante `ConstruirDesdeArbol()`, sincronizando ambas estructuras. 
Implementa algoritmos de cálculo de distancias basados en coordenadas geográficas 
y proporciona métodos para obtener estadísticas agregadas como 
`ObtenerParMasLejano()` y `ObtenerParMasCercano()`. Los métodos de recorrido 
`RecorridoBFS()` y `RecorridoDFS()` demuestran la aplicación práctica de algoritmos 
clásicos de teoría de grafos para visitar todos los nodos del grafo geográfico. El 
método `RecalcularTodasDistancias()` actualiza automáticamente la matriz de 
distancias cuando se agregan nuevos miembros.

La clase **SistemaFamiliar** actúa como fachada, proporcionando una interfaz unificada para operaciones que afectan tanto al árbol como al grafo. Esta clase garantiza que ambas estructuras permanezcan sincronizadas, actualizando el grafo automáticamente cuando se realizan cambios en el árbol genealógico.

Las clases de **servicios y vistas** (MapaService, ArbolView) encapsulan la lógica de presentación compleja, separándola de la lógica de negocio. Esta separación facilita el testing unitario y permite modificar la presentación visual sin afectar la lógica subyacente.

### Diagrama de Clase
[<img src="https://github.com/user-attachments/assets/eb5438d5-62cb-4ddf-8262-6197ea42b6f4" width="1000" alt="Diagrama de Arquitectura">](https://github.com/user-attachments/assets/eb5438d5-62cb-4ddf-8262-6197ea42b6f4)

## Interpretación y Análisis de los Diagramas

Los diagramas presentados revelan una arquitectura que equilibra la separación de responsabilidades con la eficiencia en las operaciones. La decisión de implementar manualmente las estructuras de datos fundamentales no solo cumple con los requisitos académicos del proyecto, sino que también proporciona un control fino sobre el comportamiento y el rendimiento de estas estructuras.

La dualidad entre el árbol genealógico y el grafo geográfico se gestiona de manera elegante mediante la clase SistemaFamiliar, que actúa como punto de coordinación. Esta decisión arquitectónica previene la duplicación de lógica y garantiza que las modificaciones en una estructura se reflejen apropiadamente en la otra.

La separación entre la lógica de visualización (ArbolView, MapaService) y la lógica de negocio (ArbolGenealogico, GrafoGeografico) facilita enormemente el testing unitario, ya que permite probar la lógica de negocio de manera independiente de su presentación visual. Esta separación también facilitaría futuras extensiones del sistema, como la implementación de interfaces alternativas o la exportación de datos a diferentes formatos.

El uso extensivo de validaciones centralizadas en ValidacionHelper demuestra una consideración seria por la integridad de los datos y la experiencia del usuario, previniendo estados inconsistentes en el sistema y proporcionando retroalimentación clara cuando se detectan errores en la entrada de datos.

Adicionalmente, se incluye `InstruccionesWindow`, una ventana de ayuda 
contextual que proporciona al usuario una guía paso a paso sobre cómo utilizar la 
aplicación, mejorando significativamente la experiencia de usuario especialmente 
para usuarios nuevos.

## Componentes de Cálculo y Reglas de Negocio

El sistema incluye tres componentes estáticos especializados que centralizan la 
lógica de cálculo y validación:

**CalculadoraDistancias** implementa la fórmula de Haversine, el método estándar 
para calcular distancias de gran círculo entre dos puntos en la superficie de una 
esfera usando sus coordenadas geográficas (latitud y longitud). Esta fórmula 
considera la curvatura de la Tierra, proporcionando cálculos precisos incluso para 
distancias intercontinentales.

**CalculadoraEstadisticas** proporciona análisis estadístico sobre las distancias 
geográficas entre miembros familiares. A través de su clase interna 
`ResultadoEstadisticas`, retorna información completa incluyendo el par de 
familiares más lejanos, el más cercano, la distancia promedio y el total de pares 
analizados. Este componente valida que existan datos suficientes antes de realizar 
cálculos, proporcionando mensajes de error descriptivos cuando no es posible 
generar estadísticas.

**ReglasNegocio** centraliza las validaciones del dominio familiar, garantizando la 
integridad de las relaciones. Actualmente implementa la regla fundamental de que 
un padre debe tener al menos 10 años más que sus hijos 
(`DIFERENCIA_EDAD_MINIMA_PADRE_HIJO`). El método 
`ValidarEdadPadreConHijos()` verifica esta restricción antes de permitir 
modificaciones de edad, previniendo inconsistencias biológicamente imposibles en el 
árbol genealógico.



