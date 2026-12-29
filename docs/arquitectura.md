# Arquitectura y dependencias

Las rutas de esta página se refieren al árbol de código de ArcLab Studio. Este repositorio contiene el sitio y sus guías.

[Inicio de ArcLab](index.md)

## Organización del código

| Área | Implementación |
| --- | --- |
| Aplicación de escritorio | Flutter y Dart. Punto de entrada (`lib/main.dart`), editores e instrumentos (`lib/widgets/`) |
| Proyectos y persistencia | Gestor .arc (`lib/models/proyecto_arc.dart`), explorador (`lib/widgets/arbol_proyecto.dart`) |
| Diseño y conversiones | Modelos Dart para circuitos y tiempos; utilidades de jerarquía, álgebra, FSM y exportación en lib/utils (`lib/utils/`) |
| Taller RTL | Extracción de diagramas, FSM y trazas (`lib/utils/taller_rtl.dart`) |
| XPR | Lector de proyectos y pines (`lib/utils/basys3_project.dart`), generación con Tcl (`lib/utils/exportacion_vivado.dart`) |
| Simulador interactivo | Control de sesiones, estímulos y periféricos (`lib/widgets/fpga_prototype.dart`), con backends Sirius, Verilator y XSim |
| Ventanas auxiliares | Instrumentos de escritorio (`lib/widgets/scope_window.dart`) y transporte de datos (`lib/utils/scope_link.dart`) |
| Núcleo Sirius en Rust | Crate Sirius (`sirius/`), incluye modelos TMDS y HDMI |
| Sirius para XPR | Orquestación de la sesión (`lib/utils/sirius_session.dart`) y generación del modelo C (`lib/utils/sirius_c.dart`) |

### Por qué Flutter, Rust y C

Flutter concentra la interfaz, los editores y la interacción con las placas en la misma base de código de escritorio. Dart coordina los proyectos, invoca las herramientas de HDL y comunica las sesiones con la interfaz. Rust permite mantener un núcleo de simulación con tipos explícitos, pruebas unitarias y control sobre memoria y rendimiento. La ruta habitual de XPR genera C especializado para cada diseño. GCC optimiza ese modelo antes de iniciar la sesión, lo que desplaza trabajo al arranque y reduce el coste por ciclo durante la interacción.

### De un XPR a una simulación con Sirius

1. Dart lee el XML del XPR, resuelve los archivos y usa el XDC para asignar los puertos físicos.
2. Yosys con Slang elabora SystemVerilog y produce una red de celdas que el generador puede recorrer.
3. ArcLab genera código C y lo compila localmente con GCC. Este modelo permanece activo durante la sesión.
4. ArcLab envía estímulos por lotes y lee los cambios de salida. Los componentes visuales e instrumentos muestran esas señales o las traducen al formato de su periférico.

El backend compilado trabaja con un conjunto de celdas y comportamientos compatibles. El reconocimiento de una IP en el XPR no garantiza su simulación. Una IP de fabricante necesita fuentes o un modelo que el backend pueda elaborar y ejecutar. El núcleo Rust y la ruta que genera C son componentes distintos. El usuario del backend C necesita GCC para los modelos y no necesita instalar Cargo para iniciar un XPR.

## Bibliotecas y herramientas

| Componente | Función |
| --- | --- |
| Flutter, Dart y Material | Interfaz y lógica de la aplicación |
| shared_preferences y path_provider | Preferencias y carpetas de soporte |
| file_picker | Diálogos nativos para abrir, importar y guardar |
| window_manager | Control de ventanas independientes y pantalla completa |
| xml y archive | Lectura de formatos XML y manejo de archivos comprimidos |
| flutter_svg | Visualización de SVG |
| ffi y win32 | Integración nativa en Windows para funciones de escritorio |
| http, package_info_plus y url_launcher | Consulta de versiones, datos del paquete y apertura de enlaces |
| Yosys y Slang | Elaboración de RTL para Sirius y conversiones de diseño |
| Icarus Verilog | Simulación del banco de prueba en el taller RTL |
| GCC | Compilación del modelo generado por Sirius |
| Verilator y GCC C++ | Motor alternativo para el RTL compatible |
| Vivado y Tcl | Creación de XPR. La instalación de Vivado aporta XSim como motor alternativo |
| Csound 7.0.0 | Renderizado de .csd para el instrumento de audio. La integración del runtime se define en CMake |

Las restricciones de versiones de las bibliotecas Dart están en pubspec.yaml (`pubspec.yaml`) y sus resoluciones en pubspec.lock (`pubspec.lock`). Los requisitos de ejecución dependen de la función. Los editores y el gestor de proyectos funcionan con la distribución de ArcLab. La elaboración de Sirius requiere Yosys con Slang y un GCC compatible. El paquete Debian declara GCC como dependencia e incluye el conjunto de herramientas Yosys preparado para Linux. En Windows, Sirius puede usar MSYS2 UCRT64 para GCC y OSS CAD Suite para Yosys.

## Desarrollo y comprobación

Desde la raíz del repositorio, prepara Flutter para la plataforma de escritorio y ejecuta:

```sh
flutter doctor -v
flutter pub get
flutter analyze
flutter test
cargo test --manifest-path sirius/Cargo.toml
```

Las pruebas de Flutter cubren modelos y widgets. Las pruebas del crate requieren Rust y Cargo. Las verificaciones que ejecutan diseños reales están en tool (`tool/`) y necesitan las herramientas del motor bajo prueba. Para comprobar periféricos dependientes del sistema, ejecuta ArcLab en la plataforma correspondiente y usa un diseño de examples (`examples/`).

El instalador de Windows se configura en Inno Setup (`instalador/setup.iss`). Para generar un .deb desde Linux o WSL, sigue la guía de empaquetado Debian (`instalador/linux/README.md`). El chequeo de actualización consulta las publicaciones de GitHub y compara su etiqueta con la versión del paquete instalado.
