Esta sección tiene como objetivo la construcción y tipificación de escenarios que enmarcan la usabilidad, como solución a la imprevisibilidad o posibles inconsistencias de usabilidad presentes en ANDES.

# ### **1. Aspectos que inciden en la construcción de la usabilidad**

1. NAVEGACIÓN
2. SECUENCIALIDAD: 
**Recursividad: **Búsqueda-Selección-(Visualización)-Operación-Validación
**Direccionalidad:** En profundidad/vertical (drill-down de algún aspecto del insumo, hay un cambio de contexto, no necesariamente una navegación) | **Horizontal: **
3. ÁMBITOS: Se corresponde con una instancia del primer nivel de secuencialidad recursiva.
4. MOMENTOS: Lo establece la instancia dentro de la secuencialidad en la que esté operando. Inicial, activo-inactivo, reposo / búsqueda, visualización, operativo
5. ACCIONES CLAVE (Posibilitan circuitos secundarios/Navegaciones a sub-módulos)
6. CONSISTENCIA VISUAL (Aspectos compositivos: Jerarquización, cromaticidad, criterios de agrupación)


# Armado de layouts en base al ámbito o naturaleza del módulo
### # Asistencial:

![layout-datos](https://i.ibb.co/jfVhH25/andes-tipo-datos-wiki.png)

**### Nodo inicial:**
_(momento incial de la interfaz: secuencia recursiva implícita)_

1. Instancia de adquisición de insumo A
2. Panel de **búsqueda/resultados** (selección del insumo A)
3. Panel de previsualización del **insumo seleccionado** (secuencia recursiva mediante acciones secundarias)
4. **Acción clave/principal:** Presente en ambos paneles (con su correspondiente jerarquización) > Navegación a nodo central
5. (confirmación implícita)

**### Nodo central:**
1. Instancia de adquisición de insumo B
2. Panel de búsqueda/resultados (selección del insumo A)
3. Panel de previsualización del insumo seleccionado (secuencia recursiva mediante acciones secundarias)
4. Acción clave/principal > vinculada al propósito del módulo
5. Confirmación de la operación

**### Nodo de salida:**
1. Recurso visual de validación del producto de las operaciones realizadas en los nodos anteriores
2. **Acción principal** > Posibilita regresar al nodo inicial


# **## 1. SECUENCIALIDAD**
**Secuencialidad recursiva**

![secuencialidad recursiva](https://i.ibb.co/88njVM7/andes-recursividad-wiki.png)

**Profundización o drill-down**

# **## 2. Ámbitos según tipología**

**## Asistencial**

![drill-down](https://i.ibb.co/pzvfgRK/andes-esquema-navegacion-wiki.png)

**### Nodo inicial:**
1. **Momento inicial:** Datos del módulo en función del usuario
Búsqueda,refinamiento y selección del insumo A
2. **Previsualización **de datos del insumo seleccionado
(puede darse un drill-down que implique otra secuencia recursiva)
3. **Acción clave** que posibilita navegar al siguiente circuito
(La confirmación se encuentra implícita con la mera selección del insumo)

**### Nodo central**
1. Búsqueda, refinamiento y selección del insumo B
2. Previsualización de datos del insumo seleccionado
(puede darse un drill-down que implique otra secuencia recursiva)
3. Ejecución de operaciones propias del módulo
4. Acción clave: Confirmación global de las operaciones realizadas

**### Nodo de salida (checkout)**
1. **Visualización **del producto de las operaciones realizadas
2. **Acción clave:** Validación. Posibilita navegar al circuito inicial
 
# ANDES a través de la matriz de análisis:

**## Tipología del módulo**
**### Asistenciales**
**Insumos A:** Paciente
**Insumo B:** Recurso propio del módulo

_**Casos:** RUP, CITAS (Dación de turnos), INTERNACIÓN (Mapa de camas) _

**### ABM**
Se crean y realizan operaciones sobre un único insumo
Operaciones:
_**Casos:** MPI, CITAS, SOLICITUDES (Gestor de agendas)_

**### Exploratorios**
Intervienen múltiples insumos
_**Casos:** HUDS, BROWSER, BUSCADOR DE TURNOS y PRESTACIONES_

**### Flujo paralelo**

![flujo-paralelo](https://i.ibb.co/RgxnYRT/andes-paralela-wiki.png)

