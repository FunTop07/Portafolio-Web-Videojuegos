# Gabriel Bravo — Portafolio web v2.1

## Abrir el proyecto
1. Descomprime el ZIP. Abre la carpeta que contiene `index.html` en Visual Studio Code.
2. Instala Live Server si no lo tienes y usa **Open with Live Server** sobre `index.html`. Alternativamente, abre la terminal en esa carpeta y ejecuta `python -m http.server 8000`, luego visita `http://localhost:8000`. No abras index con doble clic: los GLB se cargan vía fetch y el navegador podría bloquear file://.
3. Para desplegar, copia todo el contenido de esta carpeta al repositorio `Portafolio-Web-Videojuegos` (index.html en la raíz), haz commit y push. Conserva GitHub Pages activo, y verifica HTTPS en Settings > Pages. Haz una copia de tu versión previa o usa una rama primero.

## Estructura
- index.html: inicio, videojuegos, proyectos 3D, blog y contacto con scroll snap.
- arcade.html: enlaces originales, tours AR, simulador de aviones complementario e historial local.
- blog.html / contacto.html: vistas independientes solicitadas en la rúbrica.
- ar-experience.html: showroom de modelos, cámara de superposición y módulo A-Frame/WebXR con cursor/raycaster.
- css/styles.css: estilos originales y rediseño responsive; variables de tema.
- js/main.js: navegación, tema, carruseles, formulario y métricas localStorage.
- js/viewer.js: renderizado WebGL y alternativa Canvas 2D (proyección 3D texturizada), carga diferida GLB, rotación, zoom y arrastre. Enfoca el visor antes de usar la rueda; teclas de flecha, +, -, 0. En móvil, toca y arrastra; la página mantiene el desplazamiento vertical fuera del visor.
- js/arcade.js: avión 3D proyectado sobre Canvas, colisiones, puntuación, historial, pausa.
- js/ar.js: permisos y liberación de cámara, selección de modelo, carga bajo demanda de A-Frame y raycaster.
- js/config.js: URLs originales y Formspree. El código acepta URL o ID del formulario (se corrigió el error original de concatenación de URL).

## Modelos
Se convirtieron los FBX proporcionados a GLB estático centrado y normalizado, con triángulos, normales y UV originales; las texturas entregadas se incluyen en los GLB. El escudo y tabla fueron reorientados para exposición. Dos mapas Poliigon (BaseColor y Metallic) no estaban en el ZIP de texturas; se usó un gris metálico aproximado. Los modelos están listos para reutilizarse en otras páginas. No se importaron las animaciones FBX; el visor implementa su propia rotación. El inicio usa gris permanente #202123, sin textura de madera. Los juegos originales se mantienen enlazados, sus imágenes se comprimieron a WebP.

## Rúbrica y límites
- El diseño y la navegación unificada, los cinco HTML, el alternador de tema, los dos juegos existentes, el simulador complementario y localStorage están implementados.
- El juego de aviones del curso no venía en el ZIP; el nuevo es un sustituto, no la versión original. Si tienes el archivo o enlace original, reemplázalo en arcade.html.
- No se puede leer localStorage de los juegos externos desde este sitio (distinta ruta/origen según el despliegue; aun compartiendo origen, se necesita conocer sus claves y esquema, no suministrados). Se registran aperturas, interacciones con modelos, WebAR y resultados del simulador integrado. Los marcadores de fútbol/Pong se conservan en sus propias implementaciones si estas los incluyen; no se han comprobado sus modos ni su persistencia.
- A-Frame 1.6.0 se carga desde Internet solo al solicitarlo. WebXR inmersiva necesita dispositivo/navegador compatible y HTTPS. El modo cámara es una superposición visual, no AR con anclaje espacial. Debe probarse en teléfono real.
- Pruebas aisladas en Chromium: diseño desktop 1440x900 y móvil 390x844; navegación por carrusel, tema, modelo GLB vía fallback Canvas, cambio de modelo, arcade y validación local de formulario; sin errores JS no controlados en esas pruebas. El entorno bloqueó navegación a servidor, WebGL y acceso a CDN, por lo que WebGL GPU, cámara, A-Frame, envío real del formulario y juegos externos no se verificaron.
- No se afirma aprobación W3C ni puntuación Lighthouse. Después de desplegar, ejecuta https://validator.w3.org/nu/ con la URL pública y Lighthouse móvil en Chrome DevTools; guarda capturas auténticas y corrige lo que reporten. Objetivos: cero errores W3C y >=85 Lighthouse. El manual PDF 1920x1080 y la sustentación presencial son entregables distintos no incluidos en este ZIP.

## Revisión v2.1
- Carrusel principal de cuatro juegos: Fútbol, Ping-Pong, Carolina del Norte Tour y Florida Tour. El simulador de vuelo permanece en arcade.html. Los tours utilizan las capturas suministradas, convertidas a WebP, y las URLs proporcionadas en el mismo orden. No fue posible comprobar los destinos externos desde el entorno de pruebas.
- Encabezado transparente con contraste dependiente de la sección y el tema, menú móvil, glow de navegación y especialidades (también por toque o teclado). Indicadores superiores de regreso en todas las secciones que tienen una anterior.
- Pruebas aisladas con recursos locales incrustados en Chromium: 1440×900 y 390×844; cuatro tarjetas y ciclo completo, regreso al inicio, cambio de tema y contraste de navegación, visualización de los tres modelos. Sin errores JavaScript no controlados en estas pruebas. No se verificó el despliegue real ni se modificó GitHub.
