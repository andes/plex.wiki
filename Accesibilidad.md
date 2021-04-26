## Intro
#### ¿Qué es la accesibilidad web?
Es la práctica inclusiva que garantiza que los productos digitales, y especialmente su contenido, estén diseñados y desarrollados para ser utilizados por una amplia gama de personas, incluidas aquellas con alguna disminución en sus capacidades, ya sea visual, motora, auditiva, del habla o cognitiva.

#### En materia de accesibilidad, ANDES aspira a ser:
* Perceptible
* Operable
* Entendible
* Robusta

## A quiénes buscamos incluir en ANDES
#### Personas con alguna de las siguientes discapacidades:
* Ceguera, en cualquiera de sus grados
* Daltonismo o problemas con el procesamiento del color
* Sordera o audición disminuida
* Discapacidad motriz que afecta a la utilización de pantallas o dispositivos
* Problemas relacionados con la compresión o el procesamiento de la información
* Convulsiones (especialmente epilepsia fotosensible)

#### Otras barreras que pueden ser temporales/situacionales
* Incidentales (ej.: un usuario que padece insomnio o se quebró un brazo)
* Contextuales (ej.: un usuario en un ambiente ruidoso o con baja conectividad)

## Lineamientos por niveles compositivos
### Nivel UI
#### Diseño UI inclusivo: del boceto al prototipo
##### **Orden visual:**
1. **Listados**
* Mantener botoneras dentro de los items que integran los listados (de modo que el screen-reader los perciba en orden sin recurrir a tabindex)
* Evitar uso de botoneras junto a sets de pestañas dado que alteran el orden de lectura del screen-reader

### Nivel Componentes
#### Maquetado y buenas prácticas HTML/CSS/JS

### Nivel interfaz
#### Jerarquización, agrupamiento e interactividad

## Lineamientos transversales
#### Aspecto perceptivo
* HTML semántico<br>
_Pertinencia en el uso de [tags y atributos HTML](https://developer.mozilla.org/es/docs/Learn/Accessibility/HTML)_
* Imágenes con texto alternativo<br>
_El uso del [atributo `alt` y `longdesc`](https://www.washington.edu/accessibility/checklist/images/)_
* CSS Accesible<br>
_Pertinencia y cautela en el [uso de clases y propiedades CSS](https://medium.com/@matuzo/writing-css-with-accessibility-in-mind-8514a0007939)_
* Subtitulado / transcripciones<br>
_Tratamiento del [contenido multimedia(videos, audios, interactivos)](https://www.washington.edu/accessibility/checklist/multimedia/)_
* Validación de formularios<br>
_Estructurar, etiquetar e indicar según [recomendaciones para formularios](https://www.washington.edu/accessibility/checklist/forms/)_
* Cromaticidad accesible<br>
_Contrastes óptimos, valores lumínicos mínimos aceptables, no uso de degrades_
* Legibilidad y [lecturabilidad](https://medium.com/refracci%C3%B3n-3/la-importancia-de-dise%C3%B1ar-para-la-lecturabilidad-4e1e93485a3d)<br>
_Familias sans serif, interlineados, interletrados, grosores de astas, etc_
* Contenido escalable<br>
_Permitir user-scale, elementos y [textos zoomeables](https://www.washington.edu/accessibility/checklist/enlarged-text/)_

#### Aspecto operativo
* Posibilidad de operar sólo con teclado
* Indicador de foco
* Sliders, scrolls controlables
* Títulos de secciones
* Saltar contenidos repetidos
* Alternativas para encontrar contenido
* Hipervínculos descriptivos

#### Aspecto del entendimiento
* Lenguaje definido, lecturabilidad
* Comportamiento predictivo de elementos
* Navegación consistente
* Notificaciones de errores y confirmación claras y útiles 

#### Aspecto de la robustez
* HTML válido<br>
_Tags semánticos. Jerarquización mediante <a href="https://www.w3.org/WAI/tutorials/page-structure/headings/">headings</a>_
* ARIA Markup, ARIA Roles<br>
_Útil en elementos dinámicos, emergentes y/o solapados que [no brindan información suficiente](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Roles)_

## Checklists
#### Checklist a nivel componentes
* https://inclusive-components.design/

#### Checklist globales/transversales
* https://www.a11yproject.com/checklist/

## Checklist ANDES
##### Lectura de la pantalla
- [ ] Jerarquíazación de los elementos (el tabeo matchea el orden visual)
- [ ] Distribución (cercanía y agrupamiento de elementos)
- [ ] Uso de un `title` general para presentar la pantalla
- [ ] Uso de headings y/o `plex-label` para contenidos secundarios
- [ ] Diferenciar acciones de links. Notificar apertura de nuevas pestañas.
- [ ] Elementos emergentes perceptibles (alertas, notificaciones)
- [ ] Autofoco sólo cuando es necesario
 
#### Prioridades a resolver
- [ ] HTML Válido
- [ ] Aria Markup
- [ ] Atributo alt en imágenes y elementos gráficos
- [ ] Etiquetas label en formularios

## Lineamientos de accesibilidad en ANDES
### Formularios
- Evitar inputs de formularios sin labels
- No se permiten inputs con placeholders que funcionan como labels
- Las notificaciones (de ayuda, errores) se implementan con [aria-describedby](https://www.w3.org/WAI/WCAG21/Techniques/aria/ARIA1.html)

### Componentes colapsables
#### TABS
#### Agregar roles correspondientes
- role="tablist" al contenedor de las tabs (otorga semántica al elemento, detectando la cantidad de pestañas)
- role="tab" al elementos tabeable de la pestaña (identifica al `<li>` como pestaña)
- role="presentation" para que el screen-reader ignore la semantica de la `<ul>` (que no diga lista, que diga lista de pestañas)

#### Agregar arias correspondientes
- aria-selected (screen-reader menciona la pestaña activa)
- aria-label (screen-reader menciona descripción del título y botones "cerrar")

#### Agregar funcionalidad accesible por teclado
- Focusable con tab
- Agregar evento keydown para que con enter se acceda a la pestaña activa
- Navegación entre tabs con arrows (flechas del teclado)
