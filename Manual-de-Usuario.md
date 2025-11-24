# Manual de Usuario - Árbol Genealógico

##  Índice

1. [Introducción](#introducción)
2. [Instalación y Requisitos](#instalación-y-requisitos)
3. [Interfaz Principal](#interfaz-principal)
4. [Crear tu Primer Árbol](#crear-tu-primer-árbol)
5. [Agregar Miembros](#agregar-miembros)
6. [Agregar Cónyuges](#agregar-cónyuges)
7. [Agregar Padres Adicionales](#agregar-padres-adicionales)
8. [Visualizar el Árbol](#visualizar-el-árbol)
9. [Editar Información](#editar-información)
10. [Eliminar Miembros](#eliminar-miembros)
11. [Estadísticas](#estadísticas)
12. [Mapa de Residencias](#mapa-de-residencias)
13. [Preguntas Frecuentes](#preguntas-frecuentes)
14. [Solución de Problemas](#solución-de-problemas)

---

## 1. Introducción

**Árbol Genealógico** es una aplicación de escritorio diseñada para gestionar y visualizar árboles familiares de forma intuitiva. Permite:

-  Crear árboles genealógicos con múltiples generaciones
- Agregar información detallada de cada familiar (datos personales, ubicación, fotografía)
- Visualizar relaciones familiares de forma gráfica
- Calcular distancias geográficas entre familiares
- Ver estadísticas del árbol familiar
- Editar y eliminar miembros de forma segura

---

## 2. Instalación y Requisitos

### Requisitos del Sistema

- **Sistema Operativo:** Windows 10 o superior
- **Framework:** .NET 8.0 Runtime (se instala automáticamente si es necesario)
- **Espacio en disco:** 100 MB mínimo
- **Memoria RAM:** 2 GB mínimo
- **Resolución de pantalla:** 1280x720 mínimo (recomendado: 1920x1080)

### Instalación

1. Descarga el instalador `ArbolGenealogico-Setup.exe`
2. Ejecuta el instalador
3. Sigue las instrucciones en pantalla
4. La aplicación se instalará en `C:\Program Files\ArbolGenealogico`
5. Se creará un acceso directo en el escritorio

---

## 3. Interfaz Principal

Al abrir la aplicación, verás la ventana principal con las siguientes pestañas:

### Pestañas Disponibles

| Pestaña | Descripción |
|---------|-------------|
| **Agregar Miembros** | Formulario para añadir nuevos familiares |
| **Árbol Genealógico** | Visualización gráfica del árbol familiar |
| **Estadísticas** | Información sobre distancia entre familiares |
| **Mapa de Residencias** | Visualización geográfica de ubicaciones |

### Elementos de la Interfaz

- **Barra de título:** Muestra "Árbol Genealógico"
- **Botón "¿Cómo funciona?":** Abre la guía rápida de uso
- **Panel izquierdo:** Pestañas de navegación
- **Panel central:** Contenido de la pestaña seleccionada
- **Tema:** Modo oscuro moderno con tonos azules

>  Captura 1: Ventana principal al abrir la aplicación, muestra la pestaña "Agregar Miembros"
> 
<img width="1919" height="1006" alt="image" src="https://github.com/user-attachments/assets/ff06e5a2-888d-483c-af83-5df7a776bb8c" />


---

## 4. Crear tu Primer Árbol

### Paso 1: Agregar la Raíz del Árbol

El **primer miembro** que agregues será la raíz (base) de tu árbol familiar.

**Estado Inicial:**
- Al abrir la aplicación, el árbol está vacío
- El panel izquierdo muestra solo los campos básicos
- Los selectores de relaciones están ocultos

**Instrucciones:**

1. En el panel izquierdo, completa los campos obligatorios:
   - **Nombre Completo:** Nombre de la persona
   - **Cédula:** Documento de identidad único
   - **Fecha de Nacimiento:** Formato dd/MM/yyyy (ejemplo: 15/03/1990)
   - **Edad:** Ingresa la edad actual
   - **Latitud y Longitud:** Coordenadas GPS de residencia (ejemplo: 9.9281, -84.0907)

2. Campos opcionales:
   - **Fotografía:** Click en "Explorar..." para seleccionar una imagen

3. **IMPORTANTE:** Al crear el primer miembro:
   - No aparecerán selectores de padre/cónyuge/hermano (se habilitan después)
   - Deja los campos de coordenadas llenos para usar funciones de mapa y distancias

4. Click en el botón **"Agregar"**

> Captura 2:  Árbol despúes de haber agregado el primer miembro
> 
<img width="1889" height="1002" alt="image" src="https://github.com/user-attachments/assets/49fe1853-1e5a-437c-ba1d-1ea8442648f9" />

**Resultado esperado:**

 -Mensaje de confirmación: "Miembro agregado exitosamente"  
 -El árbol muestra el primer nodo (tu raíz)  
 -Los campos se limpian automáticamente  
 -Aparecen los selectores de relaciones (padre, cónyuge, hermano)  
 -Aparecen las secciones adicionales (agregar padres, eliminar)

---

## 5. Agregar Miembros

Una vez que tienes la raíz, puedes agregar más familiares de tres formas:

### Opción A: Agregar un Hijo/a

**Cuándo usar:** Para agregar descendientes (hijos, nietos, etc.)

**Pasos:**

1. Ve a la pestaña **"Agregar Miembros"**
2. Completa los datos personales del nuevo miembro
3. En **"Será hijo/hija de:"**, escribe o selecciona el nombre del padre/madre
4. Deja vacío "Seleccionar Cónyuge"
5. Click en **"Agregar"**

**Validación importante:**
- El padre debe tener **al menos 10 años más** que el hijo
- Si la diferencia es menor, aparecerá un error

>Captura 3: Árbol después de haber agregado hijo
> 
<img width="1888" height="1001" alt="image" src="https://github.com/user-attachments/assets/6978c111-83f5-4a8d-beb1-d32777df7d64" />


---

### Opción B: Agregar un Hermano/a

**Cuándo usar:** Para agregar hermanos de un familiar existente

**Pasos:**

1. Completa los datos personales del nuevo miembro (nombre, cédula, fecha, edad, coordenadas)
2. En el selector **"O Hermano/Hermana de (opcional)"**, elige el familiar de referencia
3. Click en **"Agregar"**

**Resultado:**
- El nuevo hermano se agregará como hijo del primer padre del hermano de referencia
- Si el hermano de referencia tiene 2 padres, el nuevo hermano también tendrá ambos padres automáticamente
- Si solo tiene 1 padre, el nuevo hermano tendrá ese mismo padre

**Nota:** Útil para agregar tíos, primos, etc.

> Captura 4: Árbol después de haber agregado hermano
> 
<img width="1890" height="1005" alt="image" src="https://github.com/user-attachments/assets/1a1e1d90-c27e-4544-9637-73cde1ad5371" />


---

## 6. Agregar Cónyuges

**Cuándo usar:** Para agregar esposos/esposas de miembros existentes

**Pasos:**

1. Completa los datos personales del cónyuge (nombre, cédula, fecha, edad, coordenadas)
2. En **"Seleccionar Cónyuge (opcional)"**, elige a quién agregar como pareja
3. Asegúrate de dejar vacío "Será hijo/hija de"
4. Click en **"Agregar"**

**Notas importantes:**
- Cada persona solo puede tener **un cónyuge**
- Los cónyuges se muestran **horizontalmente conectados** en el árbol
- Si el miembro ya tiene cónyuge, no aparecerá en la lista desplegable
- Los hijos en común se agregan seleccionando a cualquiera de los dos como padre

>Captura 5: Árbol después de haber creado cónyuge
> 
<img width="1605" height="1003" alt="image" src="https://github.com/user-attachments/assets/7e3e3aa7-57dd-433b-8322-bb9b21d92d4f" />


---

## 7. Agregar  Padres a miembros existentes

**Cuándo usar:**  Cuando un miembro no tiene padres y deseas agregarle 

### Ejemplo de Uso

Imagina que agregaste a "María" (sin padre). Ahora quieres agregar a "Ana" como madre de María.
**Pasos:**

-En el panel izquierdo, busca la sección " Agregar Padres a Miembro Existente" (recuadro naranja)
-Completa primero los datos personales de "Ana" en la parte superior del formulario (nombre, cédula, fecha, edad, coordenadas)
-En el selector "Seleccionar Miembro" de la sección naranja, elige a "María"
-Click en el botón " Agregar Como Padre/Madre"

**Resultado automático:**
-Ana se agrega como madre de María
-Si ya había un padre, y quieres agregarle el segundo padre, debes realizar el mismo procedimiento.
-Si Ana tenía otros hijos, el otro padre automáticamente se convierte en padre de ellos también.
-Los hermanos de María ahora tendrán ambos padres.

> Captura 6: Árbol depués de agregar miembro existente
> <img width="1605" height="1003" alt="image" src="https://github.com/user-attachments/assets/be7e2cb7-d38c-438f-aee6-dc0322864e9c" />

**Casos especiales:**

- No puedes agregar más de 2 padres a un miembro
- Solo aparecerán en el selector los miembros que tienen 1 solo padre


---

## 8. Visualizar el Árbol

### Acceder a la Visualización

1. Click en la pestaña **"Árbol Genealógico"**
2. El árbol se dibuja automáticamente

### Elementos Visuales

| Elemento | Descripción |
|----------|-------------|
| **Rectángulo azul** | Nodo que representa a una persona |
| **Línea vertical** | Conexión padre-hijo |
| **Línea horizontal** | Conexión entre cónyuges |
| **Nombre en negrita** | Nombre del familiar en el nodo |
| **Nodos agrupados** | Hermanos (mismos padres) |

### Navegación

- **Scroll vertical:** Desplazarse por generaciones
- **Click en nombre:** Abre ventana de edición del miembro
- El árbol se centra automáticamente

### Estructura del Árbol

```
              Abuelo ══════ Abuela
                 │
              ┌──┴────────────┐
  Padre ═══ Madre            Tío
         │
    ┌────┴────┐
   Hijo1    Hijo2
```

**Leyenda:**
- `═══` : Relación de cónyuge (horizontal)
- `│` : Relación padre-hijo (vertical)
- `┌─┴─┐` : Hermanos (agrupados)

>Captura 7: Árbol genealógico completo
> 
<img width="1603" height="973" alt="image" src="https://github.com/user-attachments/assets/d027d096-18ea-4ca9-ae0f-782e608702cc" />




---

## 9. Editar Información

### Editar un Miembro Existente

**Pasos:**

1. Ve a la pestaña **"Árbol Genealógico"**
2. **Click en el nombre** del familiar que deseas editar
3. Se abrirá una ventana emergente **"Editar Miembro"**
4. Modifica los campos que necesites:
   - Nombre
   - Coordenadas (Latitud/Longitud)
   - Ruta de foto

5. Click en **"Guardar"**



>Captura 8: Ventana "Editar Miembro"
<img width="376" height="496" alt="image" src="https://github.com/user-attachments/assets/99ea567e-1975-4c05-9e37-bd171f893630" />


**Para cancelar:**
- Click en **"Cancelar"** o cierra la ventana
- No se guardarán los cambios


---

## 10. Eliminar Miembros

Existen **dos formas** de eliminar miembros del árbol:

### Opción 1: Eliminar con Descendencia

**Cuándo usar:** Cuando quieres eliminar un familiar y TODOS sus descendientes

**Pasos:**

1. Ve a la pestaña **"Árbol Genealógico"**
2. Click con el **botón derecho** sobre el nombre del familiar
3. Selecciona **"Eliminar con Descendencia"**
4. Aparecerá una ventana de confirmación listando todos los descendientes que se eliminarán
5. Click en **"Sí, eliminar"** para confirmar


**Si es un cónyuge:**
- Solo se elimina el cónyuge
- La jerarquía de hijos se mantiene intacta
- Los hijos siguen conectados al otro padre


>Captura 9: Árbol luego de eliminar al Padre
>
<img width="1599" height="975" alt="image" src="https://github.com/user-attachments/assets/455fd723-322a-4dfb-8065-f76df61a9f44" />


---

### Opción 2: Marcar como Desconocido

**Cuándo usar:** Cuando no tienes información de un familiar pero conoces a sus descendientes

**Pasos:**

1. Ve a la pestaña **"Árbol Genealógico"**
2. Click con el **botón derecho** sobre el nombre del familiar
3. Selecciona **"Marcar como Desconocido"**
4. Confirma la acción

**Resultado:**
- El miembro se reemplaza por un nodo con el nombre **"Desconocido"**
- Toda la información personal se elimina
- **Se mantienen todas las relaciones familiares** (hijos, padres, cónyuge)
- Los descendientes permanecen intactos



>Captura 10: Nodo marcado como "Desconocido" en el árbol
<img width="1603" height="976" alt="image" src="https://github.com/user-attachments/assets/1bdb332a-9d98-4f7b-91d9-fd267f22f87c" />


---

## 11. Estadísticas

### Acceder a las Estadísticas

1. Click en la pestaña **"Estadísticas"**
2. Las métricas se calculan automáticamente

### Información Disponible

| Métrica | Descripción |
|---------|-------------|
| **Distancia Promedio** | Distancia promedio entre todos los familiares (km) |
| **Par de miembros más lejano** | Mayor distancia entre dos familiares (km) |
| **Par de miembros más cercanos** | Menor distancia entre dos familiares (km) |
 
>Captura 11: Pestaña "Estadísticas" mostrando todas las métricas
<img width="424" height="388" alt="image" src="https://github.com/user-attachments/assets/43ab67af-8229-4697-802d-a3a05dc383c3" />



---

## 12. Mapa de Residencias

### Visualizar el Mapa

1. Click en la pestaña **"Mapa de Residencias"**
2. El mapa se genera automáticamente mostrando las ubicaciones de todos los familiares.
3. Click a un familiar, va a generar las distancias entre los familiares.

### Elementos del Mapa

- **Marcadores:** Representan la ubicación de cada familiar
- **Etiquetas:** Nombre del familiar junto al marcador
- **Proyección:** Mapa del mundo con coordenadas geográficas

**Requisito:** Todos los miembros deben tener coordenadas (latitud/longitud) para aparecer en el mapa (si se marca como desconocido a un miembro, este no aparecerá en el mapa y no se tomará en cuenta con las distancias entre familiares)
> Captura 12: Mapa de residencias con sus respectivos distancias
<img width="1614" height="955" alt="image" src="https://github.com/user-attachments/assets/fe3f8dc2-4eb8-4818-b324-b589fd9d624e" />


### Cómo Obtener Coordenadas

**Opción 1: Google Maps**
1. Busca la dirección en Google Maps
2. Click derecho en la ubicación exacta
3. Selecciona las coordenadas (aparecen en la parte superior)
4. Copia y pega en la aplicación

**Opción 2: GPS del teléfono**
1. Activa el GPS en tu teléfono
2. Usa una app de ubicación (Google Maps, Waze)
3. Obtén las coordenadas actuales
4. Ingresa en la aplicación

**Formato de coordenadas:**
- Latitud: -90 a 90 (Ejemplo: -12.046374)
- Longitud: -180 a 180 (Ejemplo: -77.042793)

---

## 13. Preguntas Frecuentes

### ❓ ¿Puedo tener más de dos padres para un miembro?
**No.** Cada persona puede tener un máximo de 2 padres (padre y madre).

### ❓ ¿Puedo agregar más de un cónyuge?
**No.** Cada persona solo puede tener un cónyuge. Para representar segundas nupcias, deberías eliminar el vínculo anterior primero (actualmente no soportado).

### ❓ ¿Qué pasa si agrego un hermano y el miembro de referencia tiene solo 1 padre?
El nuevo hermano tendrá automáticamente el mismo padre. Si luego agregas un segundo padre al miembro de referencia, ambos hermanos obtendrán ese segundo padre automáticamente.

### ❓ ¿Puedo cambiar la raíz del árbol?
Sí, al agregar un padre a la raíz actual con la casilla "Este será padre de la raíz actual", el nuevo miembro se convierte en la raíz.

### ❓ ¿Puedo cambiar la cédula de un miembro?
No, la cédula es el identificador único y no se puede modificar después de crear el miembro.

### ❓ ¿Cómo elimino a un miembro sin eliminar a sus hijos?
Usa la opción **"Marcar como Desconocido"**. Esto mantiene la estructura del árbol pero elimina la información personal.

### ❓ ¿Los datos se guardan automáticamente?
Actualmente los datos se mantienen en memoria mientras la aplicación está abierta. Al cerrar, se pierden. Una futura actualización incluirá guardado en archivo.

### ❓ ¿Puedo exportar el árbol como imagen?
Esta funcionalidad está planificada para una futura versión. Por ahora, puedes usar la tecla `Print Screen` para capturar la pantalla.

### ❓ ¿Qué hago si agregué a alguien con datos incorrectos?
Puedes editarlo haciendo click en su nombre en el árbol, o eliminarlo y agregarlo nuevamente con los datos correctos.

---

## 14. Solución de Problemas

### Problema: "Ya existe un familiar con la cédula '...'"

**Causa:** Intentaste agregar un miembro con una cédula que ya existe en el árbol.

**Solución:**
- Cada cédula debe ser única
- Verifica que no hayas agregado ya a ese familiar
- Si es un error, usa una cédula diferente

---

### Problema: "El padre debe tener al menos 10 años más que el hijo"

**Causa:** La diferencia de edad entre padre e hijo es menor a 10 años.

**Solución:**
- Verifica las fechas de nacimiento
- Corrige la fecha que sea incorrecta
- Si ambas fechas son correctas, es posible que hayas seleccionado al padre incorrecto

---

### Problema: El árbol no se visualiza / aparece en blanco

**Causa posible 1:** No hay ningún miembro en el árbol

**Solución:** Agrega al menos un miembro en la pestaña "Agregar Miembros"

**Causa posible 2:** Error en la visualización

**Solución:**
1. Cambia a otra pestaña
2. Vuelve a "Árbol Genealógico"
3. Si persiste, cierra y vuelve a abrir la aplicación

---

### Problema: No aparecen opciones en "Seleccionar Padre" o "Seleccionar Cónyuge"

**Causa:** No hay miembros disponibles que cumplan con los requisitos

**Para "Seleccionar Padre":**
- Debe haber al menos un miembro en el árbol
- Si no aparece nadie, intenta escribir el nombre manualmente

**Para "Seleccionar Cónyuge":**
- Solo aparecen miembros que NO tienen cónyuge
- Si todos tienen pareja, la lista estará vacía

---

### Problema: "No se encuentra el archivo '...baml'"

**Causa:** Error de compilación o archivos corruptos

**Solución:**
1. Cierra completamente la aplicación
2. Vuelve a abrir
3. Si persiste, reinstala la aplicación

---

### Problema: El mapa no muestra ningún marcador

**Causa:** Los miembros no tienen coordenadas geográficas

**Solución:**
1. Ve al árbol genealógico
2. Edita cada miembro
3. Agrega latitud y longitud
4. Vuelve a la pestaña "Mapa de Residencias"

---

### Problema: "No se pudo agregar el padre/madre a '...'"

**Causa:** El miembro ya tiene 2 padres

**Solución:**
- Verifica en la pestaña "Agregar Padres/Madres" que el miembro tenga menos de 2 padres
- Si necesitas reemplazar un padre, primero debes eliminarlo

---

##  Soporte Adicional

Si tienes problemas que no se resuelven con este manual:

1. **Revisa la Guía Rápida:** Click en el botón "¿Cómo funciona?" en la aplicación
2. **Verifica tu versión:** Asegúrate de tener la última versión instalada
3. **Consulta la documentación técnica:** Disponible en el repositorio de GitHub

---

##  Consejos y Mejores Prácticas

###  Buenas Prácticas

1. **Comienza desde la raíz:** Agrega primero a la persona más antigua que conozcas (abuelo/bisabuelo)
2. **Ve generación por generación:** Es más fácil construir el árbol de arriba hacia abajo
3. **Verifica las fechas:** Asegúrate de que las fechas de nacimiento sean coherentes
4. **Usa cédulas reales:** Facilita identificar a cada persona de forma única
5. **Agrega coordenadas:** Permite usar las funcionalidades de mapa y distancias
6. **Guarda capturas:** Mientras no haya guardado automático, toma capturas del árbol periódicamente

###  Errores Comunes a Evitar

1. **No agregues duplicados:** Cada persona debe aparecer solo una vez
2. **No uses la misma cédula:** Cada cédula debe ser única
3. **No agregues padres muy jóvenes:** Respeta la regla de 10 años de diferencia
4. **No elimines sin confirmar:** La eliminación con descendencia es permanente
