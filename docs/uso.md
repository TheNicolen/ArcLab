# Guía de usuario

[Inicio de ArcLab](index.md)

Esta guía describe el desarrollo actual de ArcLab. Consulta [Descargas](descargas.md) y [Patch Logs](changelog.md) para saber qué incluye tu versión instalada.

## Proyectos y archivos

ArcLab abre un proyecto sin nombre. Usa **Ctrl+N**, **Archivo → Nuevo archivo** o el botón del explorador para elegir el tipo de documento. **Ctrl+S** guarda el proyecto y permite nombrarlo en el primer guardado. El menú **Archivo** contiene también **Guardar Proyecto Como**, **Importar archivos** y el interruptor de autoguardado. La barra superior muestra la ruta del archivo activo y el estado del guardado.

| Extensión | Contenido |
| --- | --- |
| .arc | Gestor del proyecto, inventario y relaciones entre documentos |
| .dcl | Diagrama lógico |
| .fsm | Máquina de estados |
| .bool | Ejercicio del resolvedor booleano |
| .tim | Diagrama de tiempos |
| .sv | Fuente SystemVerilog |
| .xdc | Restricciones y asignaciones físicas |
| .xpr | Proyecto de Vivado |

Abre el **.arc** para recuperar el proyecto. Mantén su carpeta completa al moverlo a otro equipo. Los documentos visuales nuevos se guardan junto al gestor. Las fuentes y restricciones pueden quedar en subcarpetas. Al importar un archivo admitido, ArcLab lo copia al proyecto. En el explorador puedes expandir carpetas, abrir archivos en pestañas y usar el menú contextual para renombrar, duplicar o eliminar documentos. Cerrar una pestaña solo cierra su editor.

En los editores gráficos compatibles, arrastra con el botón izquierdo sobre el fondo para seleccionar varias figuras y con el botón derecho para mover la vista. El menú **Edición** reúne Deshacer, Rehacer, Copiar, Pegar, Eliminar selección y Seleccionar todo. **Vista** permite cambiar de tema o activar pantalla completa con **F11**.

## Diagrama lógico

1. Coloca entradas, salidas y compuertas en la pizarra desde la cinta de herramientas.
2. Une los puertos. Para un circuito secuencial, configura el elemento de memoria, su reloj o habilitación y las señales de control que correspondan.
3. Para reutilizar un circuito, agrega un **Submódulo** y vincúlalo con otro diagrama del proyecto. Los puertos del diagrama vinculado forman su interfaz.
4. Usa **Simular en vivo** o **Simulación → Combinacional en tiempo real** para comprobar un circuito combinacional. Cambia las entradas y observa las salidas.
5. Usa **Hoja técnica** para consultar los datos que ArcLab puede extraer del circuito. La cinta también permite exportar SVG, ver código generado y sintetizar RTL.

## Máquinas de estados

Crea un archivo **.fsm** y elige Moore o Mealy. Coloca los estados, selecciona el inicial y dibuja las transiciones. En Moore, configura la salida en cada estado. En Mealy, edita la condición de entrada y la salida de cada transición. La tabla de transiciones resume el contenido del diagrama. Puedes mover estados y ajustar las curvas y etiquetas en la pizarra. El modelo se puede convertir a RTL para usarlo en un proyecto XPR.

## Resolvedor booleano

Crea un **.bool** para trabajar con una función booleana. Define las variables y los valores de la función, revisa su tabla de verdad y usa las herramientas de simplificación para estudiar el resultado y sus pasos. Comprueba la equivalencia comparando las salidas para cada combinación de entrada.

## Diagrama de tiempos

Crea un **.tim** para representar señales y sus cambios en el tiempo. Agrega o edita las trazas en la cuadrícula. También puedes obtener un diagrama desde un **.sv** usando **Diagrama de tiempos** en la cinta del editor RTL. ArcLab ejecuta un banco de prueba con estímulos generados y obtiene las trazas resultantes. Para verificar una secuencia concreta, revisa qué estímulos cubre la captura.

## Editor SystemVerilog y XDC

Crea o importa un **.sv** o **.xdc**. El editor resalta sintaxis y presenta avisos básicos. En SystemVerilog, el panel de señales enumera entradas, salidas y nodos internos. Pulsa un nombre para resaltar sus apariciones. La cinta permite extraer un diagrama lógico, una FSM Moore o Mealy y un diagrama de tiempos, según la estructura del RTL. Los documentos generados se incorporan al proyecto. Una descripción puramente combinacional puede generar trazas y un diagrama lógico. La extracción de una FSM requiere lógica de estado reconocible.

## Exportar un diseño

- **Archivo → Generar XPR**. Elige un archivo principal entre los diagramas y FSM, define el nombre del proyecto, revisa la jerarquía y selecciona las fuentes que quieres incluir. Asigna los puertos a pines en las tablas de entradas y salidas. El flujo genera SystemVerilog y restricciones XDC y usa Vivado en modo Tcl para crear el XPR.
- **Archivo → Generar XPR desde RTL**. Trabaja con las fuentes y restricciones del proyecto. Usa **Elegir módulo principal** para determinar el top. Para probarlo directamente en la placa virtual, usa **Simular RTL del proyecto en Basys 3**.
- **Archivo → Generar C++**. Disponible para el diagrama lógico o la FSM activa. Genera código equivalente para estudiar o ejercitar su comportamiento desde C++.

El proyecto XPR generado desde el RTL de ArcLab se guarda junto al gestor **.arc**, con los archivos auxiliares que Vivado organiza en su estructura de proyecto.
