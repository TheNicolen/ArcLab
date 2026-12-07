---
hide:
  - toc
---

<!-- =========================================================
     HERO
     ========================================================= -->

<div align="center" style="margin-top: 45px; margin-bottom: 55px;">

  <p style="color: #00e5ff; font-size: 0.95em; letter-spacing: 3px; margin-bottom: 10px;">
    ARCLAB STUDIO
  </p>

  <h1 style="font-size: 3.4em; font-weight: bold; margin: 0 0 12px 0;">
    Diseña. Visualiza. Genera.
  </h1>

  <p style="max-width: 700px; margin: 0 auto 25px auto; font-size: 1.15em; color: #b0bec5; line-height: 1.7;">
    Una herramienta para diseñar y simular circuitos digitales, máquinas de estado
    y lógica RTL desde una única interfaz.
  </p>

  <p style="color: #00e5ff; font-size: 1em; letter-spacing: 1px;">
    V 1.4.2 &nbsp;•&nbsp; Alpha Release
  </p>

  <div style="margin-top: 30px;">

    <a href="descargas/"
       class="md-button md-button--primary"
       style="margin-right: 12px; font-weight: bold;">
      Descargar ArcLab
    </a>

    <a href="tutoriales/"
       class="md-button">
      Explorar ArcLab
    </a>

  </div>

</div>


<section aria-labelledby="simulador-basys3" style="margin: 0 auto 3.5rem;">
  <h2 id="simulador-basys3" style="margin-bottom: 0.4rem;">Simulador interactivo Basys 3</h2>
  <p style="margin-top: 0;">Acciona los switches y pulsadores de la placa virtual y observa los LEDs y el display de siete segmentos. El ejemplo integrado suma dos números de 4 bits con Verilator.</p>

  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/home/basys3.jpg">
    <img src="assets/home/demo-arclab.gif"
         width="1000" height="620"
         alt="Demostración de ArcLab: los switches de la Basys 3 cambian la suma del display, seguida del editor, la hoja técnica, la máquina de estados y la exportación."
         style="display: block; width: 100%; height: auto; border-radius: 10px; border: 1px solid #30343d;">
  </picture>
  <p><a href="assets/home/basys3.jpg">Ampliar captura del simulador</a></p>
</section>

<section aria-labelledby="galeria-arclab" style="margin: 0 auto 3.5rem;">
  <h2 id="galeria-arclab">Del circuito a la implementación</h2>
  <p><a href="assets/home/circuitos-de-ejemplo.arc" download>Descargar el semisumador y el control de marcha (.arc)</a></p>
  <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 16rem), 1fr)); gap: 1rem;">

    <div style="padding: 0.8rem; border: 1px solid #30343d; border-radius: 8px; background: #20232b;">
      <a href="assets/home/semisumador.jpg">
        <img src="assets/home/semisumador.jpg" loading="lazy"
             alt="Semisumador con compuertas XOR y AND y salidas de suma y acarreo"
             style="display: block; width: 100%; border-radius: 5px;">
      </a>
      <h3 style="margin: 0.7rem 0 0.2rem;">Diagramas lógicos</h3>
      <p style="margin: 0;">Construye un semisumador y sigue las señales entre sus compuertas.</p>
    </div>

    <div style="padding: 0.8rem; border: 1px solid #30343d; border-radius: 8px; background: #20232b;">
      <a href="assets/home/fsm.jpg">
        <img src="assets/home/fsm.jpg" loading="lazy"
             alt="Máquina de Moore de dos estados con transiciones arrancar y detener"
             style="display: block; width: 100%; border-radius: 5px;">
      </a>
      <h3 style="margin: 0.7rem 0 0.2rem;">Máquinas de estado</h3>
      <p style="margin: 0;">Define estados y condiciones para un control de marcha.</p>
    </div>

    <div style="padding: 0.8rem; border: 1px solid #30343d; border-radius: 8px; background: #20232b;">
      <a href="assets/home/transiciones.jpg">
        <img src="assets/home/transiciones.jpg" loading="lazy"
             alt="Tabla de Moore con el estado actual, la condición de entrada, el estado siguiente y la salida"
             style="display: block; width: 100%; border-radius: 5px;">
      </a>
      <h3 style="margin: 0.7rem 0 0.2rem;">Tabla de transiciones</h3>
      <p style="margin: 0;">Revisa cómo cambia de estado el control de marcha.</p>
    </div>

    <div style="padding: 0.8rem; border: 1px solid #30343d; border-radius: 8px; background: #20232b;">
      <a href="assets/home/hoja-tecnica.jpg">
        <img src="assets/home/hoja-tecnica.jpg" loading="lazy"
             alt="Hoja técnica con el mapa de Karnaugh y la tabla de verdad de la salida SUMA"
             style="display: block; width: 100%; border-radius: 5px;">
      </a>
      <h3 style="margin: 0.7rem 0 0.2rem;">Hoja técnica</h3>
      <p style="margin: 0;">Consulta la tabla de verdad y el mapa de Karnaugh de la salida SUMA.</p>
    </div>

    <div style="padding: 0.8rem; border: 1px solid #30343d; border-radius: 8px; background: #20232b;">
      <a href="assets/home/systemverilog.jpg">
        <img src="assets/home/systemverilog.jpg" loading="lazy"
             alt="Ventana con el código SystemVerilog generado a partir del semisumador"
             style="display: block; width: 100%; border-radius: 5px;">
      </a>
      <h3 style="margin: 0.7rem 0 0.2rem;">SystemVerilog</h3>
      <p style="margin: 0;">Genera RTL desde el diseño y revisa las asignaciones de sus señales.</p>
    </div>

    <div style="padding: 0.8rem; border: 1px solid #30343d; border-radius: 8px; background: #20232b;">
      <a href="assets/home/xpr.jpg">
        <img src="assets/home/xpr.jpg" loading="lazy"
             alt="Diálogo Generar XPR con asignación de pines y lista de archivos SystemVerilog"
             style="display: block; width: 100%; border-radius: 5px;">
      </a>
      <h3 style="margin: 0.7rem 0 0.2rem;">Generar XPR</h3>
      <p style="margin: 0;">Elige los archivos del proyecto y asigna sus puertos a pines de la placa.</p>
    </div>

  </div>
</section>


<!-- =========================================================
     FLUJO DE TRABAJO
     ========================================================= -->

<div style="
  max-width: 900px;
  margin: 0 auto 75px auto;
">

  <h2 style="text-align: center; margin-bottom: 15px;">
    Del diseño al código
  </h2>

  <p style="
    text-align: center;
    color: #b0bec5;
    margin-bottom: 40px;
  ">
    Un flujo de trabajo pensado para sistemas digitales.
  </p>


  <div style="
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    align-items: center;
    gap: 15px;
    text-align: center;
  ">

    <div style="
      padding: 18px 25px;
      border: 1px solid #30343d;
      border-radius: 7px;
      background: #20232b;
    ">
      <strong style="color: #00e5ff;">01</strong><br>
      Diseña
    </div>

    <div style="color: #607d8b; font-size: 1.5em;">
      →
    </div>

    <div style="
      padding: 18px 25px;
      border: 1px solid #30343d;
      border-radius: 7px;
      background: #20232b;
    ">
      <strong style="color: #00e5ff;">02</strong><br>
      Visualiza
    </div>

    <div style="color: #607d8b; font-size: 1.5em;">
      →
    </div>

    <div style="
      padding: 18px 25px;
      border: 1px solid #30343d;
      border-radius: 7px;
      background: #20232b;
    ">
      <strong style="color: #00e5ff;">03</strong><br>
      Genera RTL
    </div>

    <div style="color: #607d8b; font-size: 1.5em;">
      →
    </div>

    <div style="
      padding: 18px 25px;
      border: 1px solid #30343d;
      border-radius: 7px;
      background: #20232b;
    ">
      <strong style="color: #00e5ff;">04</strong><br>
      Implementa
    </div>

  </div>

</div>


<!-- =========================================================
     HERRAMIENTAS INTEGRADAS
     ========================================================= -->

<h2 style="text-align: center; margin-bottom: 35px;">
  Herramientas integradas
</h2>

<div style="
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
  justify-content: center;
  margin-bottom: 75px;
">

  <div style="
    flex: 1 1 220px;
    max-width: 280px;
    padding: 22px;
    border-left: 3px solid #00e5ff;
    background: #20232b;
  ">

    <h3 style="margin-top: 0;">
      Álgebra Booleana
    </h3>

    <p style="color: #b0bec5;">
      Simplificación paso a paso mediante axiomas
      del álgebra de Boole y exportación a LaTeX.
    </p>

  </div>


  <div style="
    flex: 1 1 220px;
    max-width: 280px;
    padding: 22px;
    border-left: 3px solid #00e5ff;
    background: #20232b;
  ">

    <h3 style="margin-top: 0;">
      Diagramas de Tiempo
    </h3>

    <p style="color: #b0bec5;">
      Analiza ticks y señales para estudiar y depurar
      circuitos secuenciales.
    </p>

  </div>


  <div style="
    flex: 1 1 220px;
    max-width: 280px;
    padding: 22px;
    border-left: 3px solid #00e5ff;
    background: #20232b;
  ">

    <h3 style="margin-top: 0;">
      Exportación
    </h3>

    <p style="color: #b0bec5;">
      Genera imágenes de tus diseños listas para
      incorporar en informes y documentación.
    </p>

  </div>

</div>


<!-- =========================================================
     ENFOCADO EN APRENDIZAJE
     ========================================================= -->

<div style="
  max-width: 850px;
  margin: 0 auto 75px auto;
  padding: 35px;
  border: 1px solid #30343d;
  border-radius: 8px;
  background: #1d2027;
  text-align: center;
">

  <h2 style="margin-top: 0;">
    Diseñado para aprender sistemas digitales
  </h2>

  <p style="
    color: #b0bec5;
    line-height: 1.8;
    margin-bottom: 0;
  ">
    Desde los primeros circuitos combinacionales hasta máquinas
    de estado y diseños RTL, ArcLab busca reunir en un solo
    entorno las herramientas necesarias para estudiar y desarrollar
    sistemas digitales.
  </p>

</div>


<!-- =========================================================
     CALL TO ACTION FINAL
     ========================================================= -->

<div style="
  text-align: center;
  margin: 80px auto 50px auto;
  padding: 50px 20px;
  border-top: 1px solid #30343d;
  border-bottom: 1px solid #30343d;
">

  <p style="
    color: #00e5ff;
    letter-spacing: 2px;
    font-size: 0.9em;
  ">
    ARCLAB STUDIO
  </p>

  <h2 style="
    font-size: 2em;
    margin-bottom: 12px;
  ">
    ¿Listo para diseñar?
  </h2>

  <p style="
    color: #b0bec5;
    margin-bottom: 30px;
  ">
    Descarga ArcLab y comienza tu próximo proyecto digital.
  </p>

  <a href="descargas/"
     class="md-button md-button--primary"
     style="font-weight: bold;">
    Descargar ArcLab
  </a>

  <p style="
    color: #607d8b;
    font-size: 0.85em;
    margin-top: 20px;
  ">
    V 1.4.1 • Alpha Release
  </p>

</div>
