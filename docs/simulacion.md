# Simulación de FPGA

[Inicio de ArcLab](index.md)

Esta guía describe el desarrollo actual de ArcLab. Consulta [Descargas](descargas.md) y [Patch Logs](changelog.md) para saber qué incluye tu versión instalada.

## Qué necesita un XPR

Abre **Simulación → Basys 3 · Simulador** o **Nexys Video · Simulador** y selecciona **Abrir XPR**. Conserva el XPR, los fuentes RTL, las restricciones XDC y los recursos referenciados, por ejemplo archivos de inicialización **.mem**. El top debe estar definido y el XDC debe asociar sus puertos a los pines de la placa que quieras usar. La placa virtual usa ese mapeo para conectar los controles al diseño.

Puedes editar los fuentes con ArcLab u otro editor. Guarda los cambios y vuelve a iniciar la simulación para que el motor compile el diseño actualizado. Si agregas un archivo, revisa que forme parte del conjunto de fuentes del XPR. Abrir y simular el RTL requiere los fuentes accesibles. Síntesis, implementación y bitstream son pasos del flujo de hardware físico.

## Elegir motor

| Motor | Uso | Requisitos |
| --- | --- | --- |
| Sirius | Motor predeterminado. Elabora RTL y compila un modelo C optimizado para la sesión | Yosys con Slang y GCC |
| Verilator | Alternativa para RTL sintetizable en el simulador de Windows | MSYS2 UCRT64, Verilator y compilador C++ |
| XSim | Alternativa en Windows que ejecuta el simulador de Vivado | Vivado con las herramientas XSim |

**Ubicación** permite configurar las herramientas del motor. Al pulsar **Iniciar**, ArcLab prepara el modelo y comienza a ejecutar ciclos. **Pausar** conserva el estado para continuar y **Detener** termina la sesión. El indicador inferior muestra el tiempo simulado y su ritmo de avance. El rendimiento depende del RTL, el equipo y los instrumentos activos.

## Basys 3

Acciona los switches y pulsadores y observa LEDs y display de siete segmentos. Para probar el VGA, abre **Monitor VGA** y usa un diseño con RGB, sincronismos y temporización compatibles. El teclado simulado puede usar el teclado físico o virtual en diseños con las señales correspondientes. También puedes conectar un generador de estímulos o un DAC virtual cuando el proyecto y el motor lo permitan.

El **Osciloscopio** abre una ventana aparte. Selecciona las sondas en los pines disponibles y elige los canales, colores y mediciones que necesitas. Las mediciones dependen de la captura y de su resolución temporal. En una PWM, verifica que la adquisición incluya varios períodos y suficientes muestras por período antes de interpretar duty o frecuencia.

## Nexys Video

Los switches, pulsadores, LEDs y OLED reaccionan al RTL conectado. Los instrumentos se habilitan según el mapeo del proyecto y el motor. La placa indica los puertos conectados.

| Instrumento | Uso |
| --- | --- |
| HDMI IN | Selecciona una pantalla o ventana del equipo en Windows. La captura entra al RTL por el puente TMDS de Sirius. |
| HDMI OUT | Abre el monitor en su propia ventana. Ajusta 720p o 1080p de acuerdo con el modo que utiliza el diseño. |
| Ethernet | Abre el cuadro de conexión para consultar el puerto UDP local. En Windows, abre PowerShell desde el botón del cuadro para enviar datos y observar TX y RX. El flujo RGMII requiere un diseño con los pines del PHY asignados. |
| Teclado | Selecciona el teclado físico o virtual cuando el diseño expone sus señales. |
| Mesa de sonido | Configura LINE IN, MIC IN y la escucha de LINE OUT o HPH OUT. Puedes usar audio del PC en Windows, micrófono, tonos de prueba o un archivo Csound. |
| Analizador de salida | Compara LINE IN y la salida RTL mediante trazas, espectro FFT y métricas. Permite elegir canal, ajustar la ventana temporal, pausar y exportar el CSV. |

Para probar Csound, abre **Mesa de sonido**, carga un **.csd** y compílalo. Usa **Escuchar entrada** para monitorizar la fuente. Selecciona la reproducción por LINE IN una vez o en bucle y habilita una salida para oír el audio procesado durante la simulación. Un diseño I²S de paso directo permite comprobar el trayecto antes de probar filtros u otra lógica de audio.

Los botones de DisplayPort, USB UART, JTAG/DPTI, MicroSD y alimentación están reservados en la interfaz. La disponibilidad del resto depende del sistema operativo, el motor y el diseño. El puente Ethernet opera en UDP local. HDMI y RGMII simulan señales del diseño con los modelos implementados por Sirius.

## Ejercicios de verificación

- **Basys 3 · PWM complementarias**. Conecta las sondas a las dos salidas PWM y ajusta el duty con los pulsadores. Comprueba que las salidas se complementan.
- **Basys 3 · Cuadrado VGA**. Abre el monitor y mueve el cuadrado con los pulsadores.
- **Nexys Video · OLED y LEDs**. Cambia los switches y compara los LEDs. Comprueba el contenido del OLED.
- **Nexys Video · HDMI loopback**. Prueba el mismo modo de vídeo en la fuente y el monitor.
- **Nexys Video · Audio Csound**. Usa los tonos de prueba y compara la entrada y la salida.
- **Nexys Video · UDP**. Envía un datagrama desde la consola y comprueba la respuesta definida en el RTL.

Las carpetas de estos diseños están bajo examples (`examples/`).
