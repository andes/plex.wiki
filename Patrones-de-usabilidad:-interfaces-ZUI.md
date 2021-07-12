## Qué es una ZUI?
Un ZUI es un tipo de interfaz gráfica de usuario (GUI). Los elementos de información aparecen directamente en un escritorio virtual infinito (generalmente creado con gráficos vectoriales), en lugar de ventanas. Los usuarios pueden desplazar la visión por la superficie virtual en dos dimensiones y acercar / alejar la visión sobre los objetos de interés.

## Cómo las utilizamos en ANDES?
Principalmente en el marco de un módulos exploratorios o de navegación: visualización de la HUDS, visualización episódica en Internación, mapa de turnos y agendas. También existen propuestas ZUI en diversos prototipos.

## Teoría del punto, cluster, segmento y área
Todos los componentes principales de las interfaces exploratorias se construyen a partir de los siguientes elementos gráficos:

* **Punto:** representa la mínima unidad gráfica dentro del componente principal o lienzo virtual.
* **Cluster:** es un recurso visual que agrupa varios puntos que comparten una misma coordenada dentro del lienzo virtual.
* **Segmento:** es un conjunto de puntos interelacionados que se extienden bajo una misma variable (por ej.: el tiempo).
* **Área:** 
 
# Lineamiento principal / idea rectora
Se jerarquiza la línea de tiempo enmarcándola en un cabezal con filtros, entendiendo que es el recurso disparador del resto de la interacciones presentes en la pantalla. Luego se destina y subdivide el panel principal con la lógica listado-detalle, para alojar el resultado de la interacciones que ocurren dentro del componente principal (zoomeos, filtrados, selección de tracks, puntos, rangos, clusters).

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

 