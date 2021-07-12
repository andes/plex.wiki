## Qué es una ZUI?
Es una tipología de interfaz gráfica de usuario (GUI) en la cual los elementos informativos son desplegados en un escritorio o lienzo virtual permitiendo una multiplicidad de interacciones como click, zoom, rotaciones, mouseover, selecciones simples/múltiples entre otras. La interactividad sobre el componente principal genera una serie de eventos que motorizan la navegación y posibilitan el propósito exploratorio de éste tipo de interfaces.

## Cómo las utilizamos en ANDES?
Principalmente en el marco de un módulos exploratorios o de navegación: visualización de la HUDS, visualización episódica en Internación, mapa de turnos y agendas. También existen propuestas ZUI en diversos prototipos.

## Teoría del punto, cluster, segmento y área
Todos los componentes principales de las interfaces exploratorias se construyen a partir de los siguientes elementos gráficos:

* **Punto:** representa la mínima unidad gráfica dentro del componente principal o lienzo virtual.
* **Cluster:** es un recurso visual que agrupa varios puntos que comparten una misma coordenada dentro del lienzo virtual.
* **Segmento:** es un conjunto de puntos interelacionados que se extienden bajo una misma variable (por ej.: el tiempo).
* **Área:** se corresponde con una superficie que engloba una serie de elementos definiendo un sub-grupo (por ej.: un recorte temporal, una zona corporal, una región en un mapa, un sector en un plano)
 
# Lineamiento principal / idea rectora
Se jerarquiza el componente principal, entendiendo que es el recurso disparador del resto de la interacciones presentes en la pantalla como mouseover, zooms, recortes, clicks o selecciones. Estos eventos pueden posibilitar la aparición de diferentes recursos tanto a nivel layout como a nivel gráfico. Luego se destina y subdivide el panel principal con la lógica listado-detalle, para alojar el resultado de la interacciones que ocurren dentro del componente principal (zoomeos, filtrados, selección de puntos, clusters, rangos, tracks/layers, áreas).

## Lineamientos no visuales
a. Foco:
b. Drill down: La profundización de la información a partir del recorte dado por el recurso principal.
c. Lo partitivo, lo asociativo y lo jerárquico
- Partes:
- Asociaciones: representaciones asociativas entre puntos (trastorno-medicamentos, solicitudes-procedimientos)
- Jerarquías:
d. Noción cronológica (recurso complementario): La incorporación de una representación (o natación) visual cronológica.
e. Noción no-lineal: representaciones visuales sin sentido cronológico (por ejemplo: una notación de grafo). 
f. Concepción de un esquema visual que sea:
- Escalable: Permitir la visualización de los registros de salud de un paciente extendidos en el tiempo desde una consulta hasta su HUDS entera.
- Customizable:  Posibilitar múltiples accesos a la información a partir de interacciones sobre el timeline y operaciones sobre los tracks (aditivas, comparativas, selectivas) sumado a las combinaciones que el usuario desee realizar. (conceptos con organizaciones, ámbitos, episodios, consultas, camas, turnos, etc.).

## Compositivamente
### Layouting
Se delinea a partir del componente principal (o main-feature) como por ejemplo: una línea de tiempo, un mapa, un cuerpo humano.

### Jerarquía, agrupamiento y ordenamiento visual
## Navegabilidad y secuencialidad
* Navegación de lo macro a lo micro (de lo general a lo preliminar, de lo preliminar a lo particular).

## Layouting e interactividad
* Recursos a nivel layout: Despliegue/retracción de paneles, popovers, paneles emergentes
* Recursos visuales de identificación/diferenciación: cromaticidad, iconografía, aspectos formales, recursos tipográficos (uso de iniciales y números en clusters).
* Recursos interactivos: zoomeos, filtrados, selección de tracks, puntos, rangos (áreas), clusters.

## Los componentes y sus estados
_Alteraciones en la percepción de los elementos como respuesta ante eventos e interacciones que pueden ocurrir en el lienzo virtual._
_Son representaciones (mayormente visuales) que operan complementarias al foco y enfatizan el aspecto jerárquico, partitivo y asociativo del elemento._
_Un componente o elemento gráfico puede experimentar 4 fases:_
* **Reposo:** 
* **Hover:**
* **Activo:**
* **Seleccionado:**
_Un componente puede alterar su estado como respuesta a una interacción u evento que ocurre sobre otro elemento y que lo involucra de manera indirecta (por caracter asociativo, jerárquico o partitivo)_
 