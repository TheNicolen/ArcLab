# Tutorial de ArcLab

## Índice

- [Simulador Basys 3](#simulador-basys-3)
- [Instrumentos virtuales](#instrumentos-virtuales)
- [Diagnóstico de simulación](#diagnostico-de-simulacion)
- [Proyectos y edición](#proyectos-y-edicion)
- [Diagramas lógicos](#diagramas-logicos)
- [SystemVerilog y exportación](#systemverilog-y-exportacion)
- [Máquinas de estados](#maquinas-de-estados)
- [Diagramas de tiempo](#diagramas-de-tiempo)
- [Álgebra booleana](#algebra-booleana)

## Simulador Basys 3

1. Ve a **Simulación → Basys 3 · Simulador** y pulsa **Abrir XPR**. Conserva el proyecto junto con su RTL, sus restricciones XDC y los archivos `.mem` que el XPR referencia. Para inicializar una memoria, incluye el archivo en las fuentes del proyecto y usa su nombre en la ruta relativa de `$readmemh`.
2. Elige **Sirius**. Si el motor indica que falta una herramienta, revisa **Ubicación**.
3. Pulsa **Iniciar**. Cuando termine la compilación, acciona un interruptor o pulsador. Los LED y el visualizador responden según los pines definidos en el XDC. El panel **Señales** muestra los valores durante la simulación.
4. Usa **Pausar** y **Continuar** para inspeccionar el estado, **Detener** para cerrar la sesión y **Registro** para ver los mensajes del motor.

| Motor | Disponibilidad y requisitos |
| --- | --- |
| **Sirius** | Motor predeterminado en Windows y disponible en Linux. Usa Yosys con Slang y GCC. El paquete `.deb` de ArcLab incluye Yosys y Slang y declara las dependencias del compilador. |
| **Verilator** | Windows. Usa una instalación compatible de MSYS2 UCRT64 con Verilator y el compilador C++. |
| **XSim** | Windows. Usa las herramientas de simulación de una instalación de Vivado. |

**Nexys Video** aparece como próxima incorporación. Para este flujo, abre **Basys 3 · Simulador**.

![Placa virtual Basys 3](assets/Simulador_basys3.png)

## Instrumentos virtuales

Los instrumentos dependen del motor seleccionado y de los pines que el diseño tenga asignados. Selecciona **Sirius** para este flujo.

| Herramienta | Cómo usarla |
| --- | --- |
| **Monitor VGA** | Abre el monitor y ejecuta un diseño con salidas RGB, HSYNC y VSYNC asignadas a los pines VGA de la Basys 3. El modo de captura corresponde a 640 × 480. Puedes mover la ventana a otra pantalla. |
| **Osciloscopio** | Abre la ventana y selecciona las conexiones **CH1+** y **CH1−**. Usa una señal PMOD y una referencia de tierra para observar un nivel respecto a GND. Ajusta **Ciclos por muestra** en el simulador para cambiar el intervalo entre lecturas. |
| **Generador** | Selecciona una entrada de interruptor asignada, introduce la frecuencia en Hz y el ciclo útil en porcentaje, y pulsa **Conectar**. Usa **Desconectar** para recuperar el control manual de esa entrada. |
| **DAC** | Elige el conector PMOD y la resolución. Conecta el DAC virtual para interpretar los bits del conector como un nivel de salida y consulta el valor mostrado por el simulador. |
| **Teclado** | Con un diseño que tenga asignados reloj y datos PS/2, pulsa **Teclado**. Selecciona el teclado virtual o el del PC y envía teclas con la simulación iniciada. Para el teclado del PC, da el foco a la ventana del simulador. |

## Diagnóstico de simulación

- **Falta un archivo.** Comprueba que el XPR conserve las rutas relativas a sus fuentes y que las memorias referenciadas por el RTL estén incluidas como archivos del proyecto.
- **No aparece una señal o un instrumento está deshabilitado.** Revisa el motor y el XDC. Para VGA necesitas RGB y sincronías. Para el teclado necesitas ambos pines PS/2.
- **El motor rechaza el RTL.** Abre **Registro** y revisa la primera celda, IP o mensaje de elaboración que reporta el fallo. Sirius en ArcLab 1.4.3 admite las operaciones de buses anchos usadas por LabEval2, incluido su multiplexor de 448 bits. La compatibilidad depende de las operaciones del diseño.
- **El monitor permanece vacío.** Comprueba que la simulación esté en marcha y que el RTL genere sincronías para el modo VGA de 640 × 480.

## Proyectos y edición

1. En la bienvenida, pulsa **Crear Nuevo Proyecto** y ponle un nombre. Para retomar un trabajo, usa **Abrir Proyecto (.arc)**.
2. Pulsa **+** en el explorador. Elige el tipo de archivo y su nombre. Puedes reunir diagramas lógicos, máquinas de estados, diagramas de tiempo y ejercicios de álgebra en un mismo proyecto.
3. Selecciona un archivo en el explorador. La barra de herramientas y el área de trabajo cambian con el tipo seleccionado.
4. Guarda una copia desde **Archivo → Guardar Proyecto Como...**.

En los lienzos de lógica y estados, arrastra las figuras para moverlas. Con **Edición → Selección múltiple** activado, arrastra con el botón izquierdo desde un espacio vacío para encerrar varias figuras. Mantén **Ctrl** o **Mayús** al trazar el recuadro para sumar figuras a la selección. Arrastra con el botón derecho sobre el fondo para desplazar la vista.

| Acción | Atajo |
| --- | --- |
| Deshacer / Rehacer | Ctrl+Z / Ctrl+Y |
| Copiar / Pegar | Ctrl+C / Ctrl+V |
| Seleccionar todo | Ctrl+A |
| Eliminar selección | Supr |
| Alternar pantalla completa | F11 |

En **Vista** puedes alternar el modo claro y oscuro y controlar la pantalla completa. **Ayuda** muestra información sobre ArcLab y abre el sitio de descargas.

## Diagramas lógicos

| Herramienta | Uso |
| --- | --- |
| **INPUT**, **OUTPUT** | Añade los puertos del diagrama y ponles nombres que indiquen su función. |
| **AND**, **OR**, **XOR**, **NOT** | Inserta la operación lógica correspondiente. Abre la configuración de una compuerta para ajustar sus entradas o negar la salida cuando esté disponible. |
| **VDD (1)**, **GND (0)** | Fija una señal a 1 o a 0. |
| **NMOS**, **PMOS** | Dibuja lógica a nivel de transistor. Revisa la compatibilidad de ese diseño antes de exportarlo a otro flujo. |
| **Registro (DFF)** | Añade un biestable y conecta la entrada de datos y el reloj a los pines correspondientes. |
| **Submódulo** | Vincula otro diagrama lógico del proyecto y conecta sus puertos como un bloque. |
| **Limpiar Pizarra** | Vacía el diagrama activo. |

Para cablear, arrastra desde un pin hasta el pin correspondiente. Haz doble clic en un componente para editarlo. Haz doble clic sobre un espacio vacío si quieres añadir una etiqueta de texto.

Para reutilizar un bloque, crea primero su diagrama con entradas y salidas nombradas. En el diagrama principal pulsa **Submódulo**, selecciona el archivo, revisa los puertos y pulsa **Vincular**. Desde la configuración del bloque puedes abrir el diagrama asociado.

### Ejercicio de semisumador

1. Añade dos **INPUT** llamados `A` y `B`, dos **OUTPUT** llamados `SUM` y `CARRY`, una **XOR** y una **AND**.
2. Conecta ambas entradas a las dos compuertas. Lleva la salida de **XOR** a `SUM` y la de **AND** a `CARRY`.
3. Pulsa **Simular en Vivo**, o entra por **Simulación → Combinacional en tiempo real**. Cambia los valores de las entradas y observa las salidas. Para `A=1, B=0` debes obtener `SUM=1, CARRY=0`. Para `A=B=1` debes obtener `SUM=0, CARRY=1`.
4. Abre **Hoja Técnica** para consultar el análisis combinacional del diseño, incluida la tabla de verdad y, cuando corresponda, los mapas de Karnaugh. Usa **Exportar a LaTeX** para llevar el análisis a un informe o **Exportar SVG** en la barra para guardar el dibujo.

![Ejemplo de semisumador en el editor lógico](assets/home/semisumador.jpg)

## SystemVerilog y exportación

- **Ver Código Generado** abre el RTL del diagrama o de la máquina de estados. Pulsa **Copiar** para llevarlo a otro editor o **Usar en editor** para colocarlo en el panel SystemVerilog cuando esté disponible.
- **Sintetizar RTL** toma el código del panel SystemVerilog del diagrama lógico y usa Yosys para construir una representación gráfica. Pega un módulo sintetizable, ejecuta la síntesis y revisa el resultado. Si aparece un error de OSS CAD Suite, consulta la ruta indicada en el mensaje. Guarda el diseño gráfico antes de sintetizar otro módulo en el mismo archivo.
- **Archivo → Generar C++** exporta el diagrama lógico o la FSM activa como archivo `.cpp`. Elige dónde guardarlo y revisa las funciones generadas para integrarlas en tus pruebas.

### Generar un proyecto XPR

1. Abre **Archivo → Generar XPR**. Introduce el nombre y elige el **Archivo principal**.
2. Comprueba la **Jerarquía** y las dependencias del diseño. Marca los archivos exportables adicionales que quieras incluir.
3. Selecciona la **Ubicación del proyecto**. Si ArcLab solicita la herramienta, usa **Configurar Vivado** para señalar su instalación.
4. Asigna un pin de Basys 3 a cada puerto en las tablas de entradas y salidas. Usa un pin distinto por puerto y asigna el reloj a la entrada de reloj de la placa cuando el diseño lo requiera.
5. Pulsa **Generar XPR**. Abre el proyecto resultante en Vivado o impórtalo en el simulador de Basys 3.

![Ventana de generación de un proyecto XPR](assets/home/xpr.jpg)

## Máquinas de estados

1. Crea un archivo de **Máquina de Estados** y elige **Moore** o **Mealy** con el selector del lienzo.
2. Añade los estados con **Nuevo Estado**. Edita cada estado con doble clic y verifica en la tabla cuál es el inicial.
3. Arrastra el punto de conexión del estado de origen hacia el estado de destino. Escribe la condición de entrada, por ejemplo `x && !z`. Haz doble clic en la transición para corregirla.
4. En **Moore**, asigna la salida al estado. En **Mealy**, escribe la salida en cada transición. Puedes usar valores como `0`, `1` o `01` según el ancho de salida.
5. Pulsa **Tabla de Transiciones** para revisar estado actual, condiciones, siguiente estado y salidas. Usa **Exportar SVG** para guardar el diagrama.

Prueba con dos estados, **Espera** y **Activo**. Desde cualquiera de ellos, define que `x` lleve a **Activo** y `!x` a **Espera**. En Moore asigna 0 a **Espera** y 1 a **Activo**. En Mealy asigna 1 a las transiciones con `x` y 0 a las transiciones con `!x`. La tabla te permite comparar dónde se define la salida en cada caso.

**Ver Código Generado** abre el SystemVerilog de la FSM. Para el flujo inverso, pega una FSM con un formato RTL compatible en el editor y usa **Importar RTL**. Confirma el reemplazo si el archivo ya contiene estados y revisa la tabla resultante. **Limpiar Pizarra** vacía el archivo de estados activo.

![Máquina de estados en ArcLab](assets/home/fsm.jpg)

## Diagramas de tiempo

Abre un **Diagrama de Tiempo** desde el explorador. Si el archivo ya contiene señales, edita sus nombres en las filas y dibuja con el botón derecho sobre un tick o arrástralo para editar varios intervalos. Cada columna representa un paso con nivel alto o bajo. Usa el control de la fila para eliminar una señal.

En ArcLab 1.4.3, la barra de este editor aparece vacía. Crear señales, ajustar los ticks y exportar el cronograma requieren que esos controles vuelvan a estar disponibles. Por eso, un diagrama nuevo puede abrirse sin filas que editar.

## Álgebra booleana

Crea un archivo de **Álgebra Booleana**, escribe la expresión y pulsa **Enter** o el botón de ejecución junto al campo. Usa la sintaxis del editor:

| Operación | Entrada |
| --- | --- |
| AND | `AB` |
| OR | `A+B` |
| XOR | `A#B` |
| NOT | `A'` |
| Agrupación | `A(B+C)` |

Por ejemplo, escribe `AB + AB'` y ejecuta el resolvedor. Revisa los pasos y la ley aplicada en cada uno hasta obtener `A`. El desarrollo se puede seleccionar y copiar en pantalla. En 1.4.3, la barra de este editor no muestra el control de exportación a LaTeX.

[Volver al índice](#indice)
