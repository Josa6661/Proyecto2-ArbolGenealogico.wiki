# Diagramas del Sistema

## Introducción a los Diagramas

La arquitectura y el diseño del sistema se documentan mediante dos diagramas principales que proporcionan perspectivas complementarias sobre la estructura del software desarrollado. El diagrama de arquitectura ofrece una visión de alto nivel de la organización del sistema en capas y la interacción entre sus componentes principales, mientras que el diagrama de clases detalla la estructura interna de cada componente, sus atributos, métodos y relaciones.

Estos diagramas no solo sirven como documentación del estado actual del sistema, sino que constituyeron herramientas fundamentales durante el proceso de diseño, permitiendo al equipo de desarrollo visualizar la estructura completa antes de la implementación y tomar decisiones arquitectónicas informadas. La notación utilizada sigue los estándares de UML (Unified Modeling Language), facilitando la comprensión del sistema tanto para los miembros del equipo como para terceros interesados en comprender la estructura del proyecto.

---

## Diagrama de Arquitectura

El diagrama de arquitectura de la aplicación muestra cómo está organizada en distintas capas lógicas que facilitan la división de responsabilidades y hacen el sistema mucho más fácil de mantener y escalar. La estructura sigue principios clásicos de diseño de software, procurando siempre que cada capa haga bien su trabajo y no se meta en lo que le toca a las demás, lo que ayuda a tener menos problemas con dependencias y cambios futuros.
La interacción del usuario arranca en la capa de presentación, donde vive toda la interfaz gráfica, hecha con WPF y XAML para aprovechar una experiencia moderna y cómoda, incluso con dark mode. Allí se encuentran las ventanas principales de la aplicación, como la MainWindow, la ventana para editar los datos de los miembros y la sección de instrucciones, junto con el panel de dibujo del árbol genealógico que se encarga de mostrar de forma visual cómo están relacionados los familiares, tanto por jerarquía como por matrimonio. El usuario navega por pestañas que agrupan acciones como agregar nuevos miembros, consultar estadísticas, ver el mapa con las ubicaciones o gestionar padres.

Ese primer contacto visual es posible gracias a la capa de servicios, que cumple el rol de intermediario entre lo que se ve en pantalla y las operaciones internas más complejas. Por ejemplo, para todo lo que tiene que ver con mapas y visualización geográfica, se utiliza un componente llamado MapaService, que integra y simplifica el uso de bibliotecas como Mapsui y SkiaSharp. Así, el sistema puede dibujar ubicaciones y relaciones en el mapa y mostrarle al usuario solamente lo que necesita saber, sin que la lógica de presentación tenga que preocuparse por los detalles técnicos del renderizado.
Detrás de todo esto está el motor de la lógica de negocio, que es donde realmente se toman las decisiones importantes. Ahí está el SistemaFamiliar, que se encarga de mantener la coherencia entre el árbol genealógico y el grafo geográfico, asegurando que los familiares estén correctamente conectados y que todas las validaciones se respeten. Por ejemplo, nunca se permite agregar un padre que sea demasiado joven; se verifica que haya mínimo diez años de diferencia entre padres e hijos, se chequea que las fechas de nacimiento tengan sentido, y se evita cualquier relación que no cumpla con las normas del dominio familiar. Además, se hacen cálculos estadísticos (como cuántos miembros hay en el árbol, cuántas generaciones se han registrado y cuáles son las distancias más largas o cortas entre familiares en el mapa), junto con cálculos geográficos precisos usando la fórmula de Haversine para medir distancias entre coordenadas reales.

Para que todo esto sea posible y mantener control absoluto sobre cómo se gestionan los datos, en lugar de usar las colecciones genéricas que viene con .NET, se han programado desde cero cada una de las estructuras de datos necesarias. Hay listas enlazadas, pilas y colas, todas implementadas manualmente, junto con arreglos dinámicos adaptados a lo que demanda el modelo. Los componentes centrales como NodoFamiliar almacenan toda la información relevante de cada persona (nombre, cédula, fechas, dirección, contactos, coordenadas, foto), y controlan las relaciones familiares con métodos específicos para agregar hijos, padres o cónyuges, siempre respetando los máximos y mínimos permitidos por el sistema.
Además, en la arquitectura se incluye una capa transversal de helpers y utilidades para centralizar las validaciones de datos y formatos, como el ValidacionHelper, de modo que no haya lógica repetida por toda la aplicación y se aseguren reglas consistentes en todos los puntos donde se reciben o procesan datos.

Por último, todo el flujo de la aplicación desde que el usuario agrega un nuevo miembro y la información se valida, hasta que los datos se sincronizan en el árbol y el grafo y luego se muestran en pantalla está diseñado para que los cambios sean fluidos y las actualizaciones en la interfaz se reflejen automáticamente. Cada acción, como calcular distancias, eliminar nodos con descendencia o agregar padres adicionales, sigue ese recorrido de validaciones y actualizaciones visuales, permitiendo que el sistema se mantenga coherente y robusto.
La arquitectura aprovecha patrones de diseño como fachada (donde el SistemaFamiliar sirve de punto de acceso simplificado a toda la lógica), compuesto (para la construcción flexible de los árboles de familiares), observador (para que la interfaz se actualice cuando los datos cambian), y estrategia (adaptando la forma en que se dibujan los nodos según el tipo y contexto). Todo esto, usando tecnologías como WPF, C# , SkiaSharp y algoritmos propios, consigue una solución flexible, escalable y pensada para que sea sencilla de mantener, probar y extender en el futuro.



### Diagrama de Arquitectura
```mermaid
graph TB
    subgraph "Capa de Presentación"
        MainWindow[MainWindow.xaml/cs<br/>Ventana Principal]
        ArbolView[ArbolView.cs<br/>Visualización del Árbol]
        EditarWindow[EditarNodoWindow<br/>Edición de Nodos]
        InstrucWindow[InstruccionesWindow<br/>Guía de Usuario]
    end
    
    subgraph "Capa de Lógica de Negocio"
        ReglasNegocio[ReglasNegocio<br/>Validaciones de Negocio]
        CalcEstadisticas[CalculadoraEstadisticas<br/>Métricas y Análisis]
        CalcDistancias[CalculadoraDistancias<br/>Cálculos Geográficos]
    end
    
    subgraph "Capa de Servicios"
        MapaService[MapaService<br/>Gestión de Mapas]
    end
    
    subgraph "Capa de Estructuras de Datos"
        SistemaFam[SistemaFamiliar<br/>Coordinador Principal]
        ArbolGen[ArbolGenealogico<br/>Gestión del Árbol]
        GrafoGeo[GrafoGeografico<br/>Gestión de Distancias]
        NodoFam[NodoFamiliar<br/>Entidad Persona]
        ListaEnlazada[ListaEnlazada&lt;T&gt;<br/>Colección Personalizada]
        Cola[Cola&lt;T&gt;<br/>Estructura FIFO]
        Pila[Pila&lt;T&gt;<br/>Estructura LIFO]
    end
    
    subgraph "Capa de Utilidades"
        ValidacionHelper[ValidacionHelper<br/>Validaciones de Entrada]
    end
    
    MainWindow --> SistemaFam
    ArbolView --> ArbolGen
    EditarWindow --> SistemaFam
    InstrucWindow -.-> MainWindow
    
    MainWindow --> ReglasNegocio
    MainWindow --> CalcEstadisticas
    MainWindow --> ValidacionHelper
    
    ReglasNegocio --> NodoFam
    CalcEstadisticas --> ArbolGen
    CalcDistancias --> GrafoGeo
    
    MapaService --> GrafoGeo
    MainWindow --> MapaService
    
    SistemaFam --> ArbolGen
    SistemaFam --> GrafoGeo
    
    ArbolGen --> NodoFam
    ArbolGen --> ListaEnlazada
    ArbolGen --> Cola
    
    GrafoGeo --> ListaEnlazada
    
    NodoFam --> ListaEnlazada
    
    style MainWindow fill:#2196F3,color:#fff
    style ArbolView fill:#2196F3,color:#fff
    style EditarWindow fill:#2196F3,color:#fff
    style InstrucWindow fill:#2196F3,color:#fff
    
    style ReglasNegocio fill:#4CAF50,color:#fff
    style CalcEstadisticas fill:#4CAF50,color:#fff
    style CalcDistancias fill:#4CAF50,color:#fff
    
    style MapaService fill:#FF9800,color:#fff
    
    style SistemaFam fill:#9C27B0,color:#fff
    style ArbolGen fill:#9C27B0,color:#fff
    style GrafoGeo fill:#9C27B0,color:#fff
    style NodoFam fill:#9C27B0,color:#fff
    style ListaEnlazada fill:#607D8B,color:#fff
    style Cola fill:#607D8B,color:#fff
    style Pila fill:#607D8B,color:#fff
    
    style ValidacionHelper fill:#FFC107,color:#000
```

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
```mermaid
classDiagram
    %% Capa de Presentación
    class MainWindow {
        -SistemaFamiliar sistema
        -ArbolView arbolView
        +MainWindow()
        +Agregar_Click()
        +AgregarPadresAMiembro_Click()
        +AgregarConyuge_Click()
        +EliminarConDescendencia_Click()
        +MarcarComoDesconocido_Click()
        +ActualizarEstadisticas_Click()
        +CalcularDistancia_Click()
        +MostrarInstrucciones_Click()
        -ActualizarListaPadres()
        -ActualizarListaConyuges()
        -ActualizarListaMiembrosParaPadres()
        -LimpiarCampos()
    }
    
    class ArbolView {
        -Canvas canvas
        -SistemaFamiliar sistema
        -double nodoAncho
        -double nodoAlto
        -double espacioVertical
        -double espacioHorizontal
        +ArbolView()
        +DibujarArbol(ArbolGenealogico)
        -DibujarNodoCompleto(NodoFamiliar, x, y)
        -DibujarNodoYDescendientes(NodoFamiliar, x, y)
        -DibujarPadres(NodoFamiliar, x, y) double
        -DibujarHermanosConectados(...)
        -DibujarHermanosDeUnSoloPadre(...)
        -DibujarNodoSimple(NodoFamiliar, x, y)
        -DibujarLineaConexion(x1, y1, x2, y2, color)
        -CalcularAnchoSubarbol(NodoFamiliar) double
        -CalcularAnchoTotal(NodoFamiliar) double
        -CalcularAnchoAncestros(NodoFamiliar) double
        -CalcularAlturaHaciaPadres(NodoFamiliar) int
    }
    
    class EditarNodoWindow {
        -NodoFamiliar nodo
        +EditarNodoWindow(NodoFamiliar)
        +Guardar_Click()
        +Cancelar_Click()
    }
    
    class InstruccionesWindow {
        +InstruccionesWindow()
        +Cerrar_Click()
    }
    
    %% Capa de Lógica de Negocio
    class ReglasNegocio {
        <<static>>
        +DIFERENCIA_EDAD_MINIMA_PADRE_HIJO$ int
        +ValidarEdadPadreConHijos(nodo, nuevaEdad, out mensaje)$ bool
    }
    
    class CalculadoraEstadisticas {
        <<static>>
        +CalcularEstadisticas(arbol)$ ResultadoEstadisticas
    }
    
    class ResultadoEstadisticas {
        +HayDatosSuficientes bool
        +MensajeError string
        +ParLejanoA NodoFamiliar
        +ParLejanoB NodoFamiliar
        +DistanciaMaxima double
        +ParCercanoA NodoFamiliar
        +ParCercanoB NodoFamiliar
        +DistanciaMinima double
        +DistanciaPromedio double
        +TotalPares int
    }
    
    class CalculadoraDistancias {
        <<static>>
        -RadioTierraKm$ double
        +CalcularDistanciaHaversine(lat1, lon1, lat2, lon2)$ double
        -GradosARadianes(grados)$ double
    }
    
    %% Capa de Servicios
    class MapaService {
        -MapControl mapControl
        -Canvas overlayCanvas
        -GrafoGeografico grafoActual
        -NodoGrafo nodoSeleccionado
        +MapaService(mapControl)
        +ConfigurarOverlayCanvas(canvas)
        +ConfigurarMapa()
        +CentrarEnUbicacion(lat, lon, zoom)
        +MostrarFamiliaresEnMapa(grafo)
        +LimpiarMarcadores()
        +LimpiarMapaCompleto()
        -MostrarDistancias(nodo)
        -LimpiarLineasDistancia()
        -DibujarLineaDistancia(origen, destino, distancia)
        -ResaltarNodoSeleccionado(nodo)
        -AgregarMarcadorEnCanvas(nodo)
        -ActualizarPosicionesCanvas()
    }
    
    %% Capa de Estructuras de Datos - Coordinador
    class SistemaFamiliar {
        -ArbolGenealogico arbol
        -GrafoGeografico grafo
        +SistemaFamiliar()
        +Arbol ArbolGenealogico
        +Grafo GrafoGeografico
        +AgregarMiembroCompleto(nombrePadre, familiar) bool
        +ReconstruirGrafo()
        +BuscarPorNombre(nombre) NodoFamiliar
        +ParMasLejano() tuple
        +ParMasCercano() tuple
        +ObtenerDistanciaPromedio() double
    }
    
    class ArbolGenealogico {
        -NodoFamiliar raiz
        +ArbolGenealogico()
        +Raiz NodoFamiliar
        +TieneRaiz() bool
        +CrearRaiz(NodoFamiliar)
        +AgregarMiembro(nombrePadre, hijo) bool
        +AgregarPadreAMiembro(nombreMiembro, padre) bool
        +AgregarPadresAMiembro(nombreMiembro, padre, madre) bool
        +AgregarPadreARaiz(nuevoPadre)
        +AgregarConyuge(nombreMiembro, conyuge) bool
        +EliminarMiembro(nombre) bool
        +MarcarComoDesconocido(cedula)
        +BuscarPorNombre(nombre) NodoFamiliar
        +BuscarPorCedula(cedula) NodoFamiliar
        +ObtenerTodos() ListaEnlazada~NodoFamiliar~
        +ObtenerNodosJerarquicos() ListaEnlazada~NodoFamiliar~
        +ObtenerNodosRaiz() ListaEnlazada~NodoFamiliar~
        +ObtenerHijosDeNodo(nombrePadre) ListaEnlazada~NodoFamiliar~
        +ActualizarRaiz()
        +Limpiar()
        -EstablecerConyugesYSincronizarHijos(padre1, padre2)
        -BuscarPorNombreRecursivo(actual, nombre) NodoFamiliar
        -BuscarPorCedulaRecursivo(actual, cedula) NodoFamiliar
        -EliminarRecursivo(actual, nombre) bool
        -ObtenerTodosRecursivo(actual, lista)
        -ObtenerNodosJerarquicosRecursivo(actual, lista)
        -ObtenerTodosDesdeNodo(nodo, lista)
        -EncontrarRaicesReales(nodo, raices, visitados)
    }
    
    class GrafoGeografico {
        -ListaEnlazada~NodoGrafo~ nodos
        -ListaEnlazada~DistanciaEntreNodos~ distancias
        +GrafoGeografico()
        +AgregarNodo(nodo)
        +EliminarNodo(cedula) bool
        +BuscarPorNombre(nombre) NodoGrafo
        +ObtenerTodosNodos() ListaEnlazada~NodoGrafo~
        +ConstruirDesdeArbol(arbol)
        +CalcularYGuardarDistancia(cedula1, cedula2)
        +ObtenerDistancia(cedula1, cedula2) double
        +ObtenerDistanciasDesde(cedula) ListaEnlazada~tuple~
        +RecalcularTodasDistancias()
        +ObtenerParMasLejano() tuple
        +ObtenerParMasCercano() tuple
        +ObtenerDistanciaPromedio() double
        +RecorridoBFS(cedulaInicio) ListaEnlazada~NodoGrafo~
        +RecorridoDFS(cedulaInicio) ListaEnlazada~NodoGrafo~
        +CantidadNodos() int
        +EstaVacio() bool
        -BuscarNodo(cedula) NodoGrafo
        -RecorridoDFSRecursivo(nodo, visitados, resultado)
    }
    
    class NodoGrafo {
        <<inner class>>
        +string Cedula
        +string Nombre
        +double Latitud
        +double Longitud
        +string FotoRuta
        +NodoFamiliar MiembroFamiliar
        +NodoGrafo(cedula, nombre, lat, lon, foto)
        +NodoGrafo(miembro)
    }
    
    class DistanciaEntreNodos {
        <<private inner class>>
        +string Cedula1
        +string Cedula2
        +double Distancia
        +DistanciaEntreNodos(ced1, ced2, dist)
    }
    
    class NodoFamiliar {
        -string nombre
        -string cedula
        -string fechaNacimiento
        -int edad
        -string fotoRuta
        -double latitud
        -double longitud
        -ListaEnlazada~NodoFamiliar~ padres
        -ListaEnlazada~NodoFamiliar~ hijos
        -NodoFamiliar conyuge
        +NodoFamiliar(nombre, cedula, fechaNacimiento, edad, fotoRuta, lat, lon)
        +Nombre string
        +Cedula string
        +FechaNacimiento string
        +Edad int
        +FotoRuta string
        +Latitud double
        +Longitud double
        +Padres ListaEnlazada~NodoFamiliar~
        +Hijos ListaEnlazada~NodoFamiliar~
        +Conyuge NodoFamiliar
        +AgregarHijo(hijo)
        +AgregarPadre(padre) bool
        +EstablecerConyuge(conyuge)
        +ObtenerPrimerPadre() NodoFamiliar
        +TienePadres() bool
        +TieneDosPadres() bool
    }
    
    %% Estructuras de Datos Genéricas
    class ListaEnlazada~T~ {
        -NodoLista~T~ cabeza
        -int cantidad
        +ListaEnlazada()
        +AgregarInicio(valor)
        +AgregarFinal(valor)
        +EliminarPorValor(valor)
        +EliminarPorIndice(indice)
        +Obtener(indice) T
        +Buscar(valor) int
        +Contiene(valor) bool
        +Largo() int
        +Limpiar()
    }
    
    class NodoLista~T~ {
        +T Valor
        +NodoLista~T~ Siguiente
        +NodoLista(valor)
    }
    
    class Cola~T~ {
        -NodoCola~T~ frente
        -NodoCola~T~ final
        -int cantidad
        +Cola()
        +Encolar(valor)
        +Desencolar() T
        +VerFrente() T
        +Largo() int
        +EstaVacia() bool
        +Limpiar()
    }
    
    class NodoCola~T~ {
        <<private inner class>>
        +T Valor
        +NodoCola~T~ Siguiente
    }
    
    class Pila~T~ {
        -NodoPila~T~ tope
        -int cantidad
        +Pila()
        +Apilar(valor)
        +Desapilar() T
        +VerTope() T
        +Largo() int
        +EstaVacia() bool
        +Limpiar()
    }
    
    class NodoPila~T~ {
        <<private inner class>>
        +T Valor
        +NodoPila~T~ Siguiente
    }
    
    %% Capa de Utilidades
    class ValidacionHelper {
        <<static>>
        +ValidarFecha(fecha, out fechaParseada)$ bool
        +ValidarEdad(fechaNacimiento, edadIngresada, out mensaje)$ bool
        +ValidarCoordenadas(latStr, lonStr, out lat, out lon, out mensaje)$ bool
        +ValidarCedula(cedula, out mensaje)$ bool
        +ValidarDiferenciaEdadPadreHijo(fechaPadre, fechaHijo, out mensaje)$ bool
        +ValidarCamposRequeridos(nombre, cedula, fecha, edad, lat, lon, out mensaje)$ bool
        +ValidarDiferenciaEdadConyuges(edadMiembro, edadConyuge, difMax, out mensaje)$ bool
    }
    
    %% Relaciones - Presentación
    MainWindow --> SistemaFamiliar : usa
    MainWindow --> ArbolView : contiene
    MainWindow --> EditarNodoWindow : abre
    MainWindow --> InstruccionesWindow : abre
    MainWindow --> ReglasNegocio : valida con
    MainWindow --> CalculadoraEstadisticas : usa
    MainWindow --> ValidacionHelper : valida con
    MainWindow --> MapaService : usa
    
    ArbolView --> ArbolGenealogico : dibuja
    ArbolView --> NodoFamiliar : lee
    
    EditarNodoWindow --> NodoFamiliar : edita
    
    %% Relaciones - Lógica de Negocio
    ReglasNegocio --> NodoFamiliar : valida
    CalculadoraEstadisticas --> ArbolGenealogico : analiza
    CalculadoraEstadisticas ..> ResultadoEstadisticas : retorna
    CalculadoraDistancias --> GrafoGeografico : calcula
    
    %% Relaciones - Servicios
    MapaService --> GrafoGeografico : lee datos
    MapaService --> NodoGrafo : visualiza
    
    %% Relaciones - Estructuras
    SistemaFamiliar --> ArbolGenealogico : coordina
    SistemaFamiliar --> GrafoGeografico : coordina
    
    ArbolGenealogico --> NodoFamiliar : gestiona
    ArbolGenealogico --> ListaEnlazada : usa
    ArbolGenealogico --> Cola : usa para BFS
    
    GrafoGeografico *-- NodoGrafo : inner class
    GrafoGeografico *-- DistanciaEntreNodos : inner class
    GrafoGeografico --> ListaEnlazada : almacena nodos
    GrafoGeografico --> CalculadoraDistancias : usa
    
    NodoFamiliar --> ListaEnlazada : padres/hijos
    NodoFamiliar --> NodoFamiliar : cónyuge
    
    ListaEnlazada --> NodoLista : contiene
    Cola *-- NodoCola : inner class
    Pila *-- NodoPila : inner class
    
    %% Estilos
    style NodoGrafo fill:#FFE0B2
    style DistanciaEntreNodos fill:#FFE0B2
    style NodoCola fill:#E1BEE7
    style NodoPila fill:#E1BEE7
    style ResultadoEstadisticas fill:#C8E6C9
'''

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



