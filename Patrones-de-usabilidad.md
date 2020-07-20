Cada aplicación tiene un propósito y cada interfaz que la compone, un objetivo que, para lograrlo, el usuario transitará uno o varios circuitos con puntos de toma de decisión.

Una toma de decisión escencial e inicial en toda interfaz, es la adquisición de un insumo (en Spotify será un album o una canción, en Whatsapp un contacto o un mensaje) y su posterior vinculación a una acción clave, también alineada con el propósito del sistema. Por caso, la acción ‘play’ sobre la canción o album (el insumo seleccionado originalmente). Posiblemente existirán acciones secundarias, pero éstas responderán a la propia naturaleza del insumo y en ocasiones derivarán en circuitos secundarios.

En varias aplicaciones, el propósito de las mismas se reduce al simple matcheo entre dos insumos (En aerolineas, el encuentro entre un vuelo y un destino ).

A su vez, cada insumo presentará una serie de propiedades inherentes a su naturaleza, esta información será indefectiblemente secuenciada. En muchos casos, será necesario realizar operaciones sobre los insumos seleccionados paralelamente al objetivo principal de la interfaz.
Estas operaciones de desarrollarán sobre circuitos secundarios, que no deberían ser interpretados como operaciones inconexas respecto al circuito principal ni que generen la descontextualización del usuario (situación factible al desviarlo del circuito que transitaba inicialmente).

En la búsqueda de optimizar la usabilidad, se minimiza la cantidad de interacciones que el usuario realiza para lograr su objetivo en la pantalla; intentando conservar el equilibrio
con el grado de intuición que presenta la misma.

Ésta última variable recaerá sobre una serie de desiciones que se tomen sobre los aspectos compositivos en el armado de la pantalla;
tanto visuales (jerarquías, colores, gestaldt, mapa estructural) como interactivos
(navegabilidad, secuencialidad y microinteractividad).

El tercer pilar de la usabilidad, en el cual se tiene quizás, menor influencia pero,
no debe estar excento de análisis, es el de la situación de uso.
El contexto en el cual el usuario transite la interfaz se verá en muchas ocaciones, condicionadolo por los agentes externos que puedan incidir en la experiencia de uso de la aplicación.
Por ejemplo, no será lo mismo un administrativo de ventanilla con un fila de pacientes* esperando por un turno; que un profesional navegando la huds de un paciente desde el living de su casa.

* usuario que no elige ir a pedir un turno, sino que asiste por necesidad


1. Aspectos que inciden en la construcción de la usabilidad

1. NAVEGACIÓN
2. SECUENCIALIDAD: 
Recursividad: Búsqueda-Selección-(Visualización)-Operación-Validación
Direccionalidad: En profundidad/vertical (drill-down de algún aspecto del insumo, hay un cambio de contexto, no necesariamente una navegación) | Horizontal: 
3. ÁMBITOS: Se corresponde con una instancia del primer nivel de secuencialidad recursiva.
4. MOMENTOS: Lo establece la instancia dentro de la secuencialidad en la que esté operando. Inicial, activo-inactivo, reposo / búsqueda, visualización, operativo
5. ACCIONES CLAVE (Posibilitan circuitos secundarios/Navegaciones a sub-módulos)
6. CONSISTENCIA VISUAL (Aspectos compositivos: Jerarquización,  croomaticidad, criterios de agrupación)

2. Cómo establecer lineamientos para lograr
consistencia en la usabilidad?

3. Cómo traducir los esquemas (del flujo, de los insumos) en representaciones visuales?

4. Construcción/tipificación de escenarios que enmarcan la usabilidad (como solución a la imprevisibilidad o inconsistencia actual)

Armado de layouts en base al ámbito o naturaleza del módulo
Asistencial: 
Nodo inicial:
(momento incial de la interfaz: secuencia recursiva implícita)
Instancia de adquisición de insumo A
Panel de búsqueda/resultados (selección del insumo A)
Panel de previsualización del insumo seleccionado (secuencia recursiva mediante acciones secundarias)
Acción clave/principal: Presente en ambos paneles (con su correspondiente jerarquización) > Navegación a nodo central
(confirmación implícita)
Nodo central:
Instancia de adquisición de insumo B
				Panel de búsqueda/resultados (selección del insumo A)
Panel de previsualización del insumo seleccionado (secuencia recursiva mediante acciones secundarias)
Acción clave/principal > vinculada al propósito del módulo
Confirmación de la operación
Nodo de salida:
Recurso visual de validación del producto de las operaciones realizadas en los nodos anteriores
Acción principal > Posibilita regresar al nodo inicial

ABM





ANDES (a través de la matriz de análisis):

0. TIPOLOGÍA DEL MÓDULO
 
Asistenciales
Insumos A: Paciente
Insumo B: Recurso propio del módulo

Casos: RUP, CITAS (Dación de turnos), INTERNACIÓN (Mapa de camas) 

ABM
Se crean y realizan operaciones sobre un único insumo
Operaciones:
Casos: MPI, CITAS, SOLICITUDES (Gestor de agendas)


Exploratorios
	Intervienen múltiples insumos
	Casos: HUDS, BROWSER, BUSCADOR DE TURNOS y PRESTACIONES

 

1. SECUENCIALIDAD
Secuencialidad recursiva:
Explicar concepto
Ejemplificar

Profundización o drill-down
Desarrollar lineamiento
Ejemplificar


2. AMBITOS SEGÚN TIPOLOGÍA DE MÓDULO
Asistencial
Nodo inicial:
Momento inicial: Datos del módulo en función del usuario
Búsqueda,refinamiento y selección del insumo A
Previsualización de datos del insumo seleccionado
(puede darse un drill-down que implique otra secuencia recursiva)
Acción clave que posibilita navegar al siguiente circuito
(La confirmación se encuentra implícita con la mera selección del insumo)

Nodo central:
Búsqueda, refinamiento y selección del insumo B
Previsualización de datos del insumo seleccionado
(puede darse un drill-down que implique otra secuencia recursiva)
Ejecución de operaciones propias del módulo
Acción clave: Confirmación global de las operaciones realizadas

	Nodo de salida (checkout)
Visualización del producto de las operaciones realizadas
Acción clave: Validación. Posibilita navegar al circuito inicial
