/*

EJERCICIO 1
Elige una página de tu AC2.1 que tenga al menos dos tipos distintos de componentes, por ejemplo
navegación y formulario, filtros y resultados, o imagen y datos de detalle.
• Anota qué contenido y acciones deben seguir disponibles. Puedes crear un Word y guardarlo en una
carpeta “Adaptaciones responsive”
• Decide qué necesita cada componente para seguir siendo claro y utilizable en un espacio estrecho.
• Adapta el diseño con medidas flexibles y Flexbox o Grid. Permite que los grupos de enlaces, filtros o
botones se envuelvan si es adecuado.
• Si algún componente necesita cambiar de disposición, añade una media query y anota el breakpoint en
que la aplicas.
• Comprueba la página en un ancho estrecho, otro intermedio y otro amplio. Revisa también el orden de
lectura y que no haya contenido cortado.
• Anota en el Word qué cambios has realizado
• Guarda los cambios en el repositorio con un commit descriptivo y súbelo a GitHub al final de la clase

*/


Documentación Ejercicio 1 – Adaptaciones Responsive (catalogo.html)

1. Página elegida y componentes incluidos
Se ha seleccionado la página catalogo.html (Catálogo de instalaciones deportivas), ya que integra cuatro tipos de componentes distintos en una misma vista:
• Navegación principal (header / nav): Título del centro deportivo y enlaces a las 4 secciones (Inicio, Instalaciones, Mi Reserva, Acceso).
• Formulario de búsqueda y filtros (.filtros): Campo de texto de búsqueda, selectores de superficie y ubicación, y botón de acción ("Aplicar filtros").
• Cuadrícula de resultados (.catalogo-grid): Tarjetas de instalaciones con fotografía, etiqueta destacada, título, descripción, tarifa y botón de acción ("Ver detalles" / "No disponible").
• Paginación numérica (.paginacion): Controles de navegación entre páginas de resultados.
2. Contenido y acciones que deben seguir disponibles en pantallas estrechas
• Navegación: Mantener visibles y accesibles los 4 enlaces principales sin ocultarlos ni recortarlos.
• Filtros: Conservar todos los campos de búsqueda (texto, superficie y ubicación) junto con el botón de envío totalmente legibles y fáciles de pulsar con el dedo.
• Resultados: Mostrar todas las tarjetas con su imagen completa (sin recortes laterales ni deformación), precio, disponibilidad y botón de acción a ancho completo.
• Paginación: Permitir cambiar de página con áreas táctiles cómodas que no se solapen.
3. Decisiones de diseño para cada componente en espacio estrecho
• Navegación: Uso de Flexbox con flex-wrap: wrap para que los enlaces se envuelvan si falta espacio y apilamiento vertical centrado en móvil.
• Filtros: En escritorio los campos se reparten en fila (flex: 1 1 200px), mientras que en móvil se apilan en una sola columna (flex-direction: column) con el botón "Aplicar filtros" ocupando el 100% del ancho para facilitar el uso táctil.
• Cuadrícula de resultados: Uso de CSS Grid fluido con minmax(min(100%, 270px), 1fr) para evitar desbordamiento horizontal en móviles muy estrechos (320px–360px), pasando de 3 columnas en escritorio a 2 en tablet y 1 en móvil. Además, la tarjeta destacada (.tarjeta-destacada) ocupa 2 columnas solo cuando hay ancho suficiente.
• Paginación: Uso de Flexbox con flex-wrap: wrap y gap: 0.6rem para que los botones numéricos salten de línea ordenadamente si es necesario.
4. Media Queries y Breakpoints aplicados
• @media (max-width: 600px) (Móvil / pantalla estrecha):
	• Reduce el padding lateral de header y main a 1rem para aprovechar mejor el ancho de pantalla.
	• Apila y centra la cabecera (.contenedor-cabecera) y centra los enlaces de nav ul.
	• Cambia .barra-filtros a disposición vertical (flex-direction: column; align-items: stretch) y expande sus campos y el botón .btn al 100% de ancho.
• @media (min-width: 680px) (Tablet y Escritorio):
	• Permite que .tarjeta-destacada ocupe 2 columnas (grid-column: span 2) únicamente cuando la cuadrícula ya dispone de al menos dos columnas reales, evitando romper el flujo en móvil.
5. Comprobación en distintos anchos y orden de lectura
• Ancho estrecho (360px): Cabecera centrada, filtros apilados verticalmente a ancho completo, tarjetas en 1 sola columna sin scroll horizontal y paginación legible.
• Ancho intermedio (768px): Cabecera en una línea, filtros distribuidos en dos filas flexibles y cuadrícula de 2 columnas con la tarjeta destacada ocupando el ancho superior.
• Ancho amplio (1280px): Contenedor centrado a 1200px, filtros alineados en una única barra horizontal y cuadrícula de 3 columnas.
• Orden de lectura: El flujo visual coincide exactamente con el orden del DOM HTML (Cabecera → Aviso → Filtros → Resumen → Tarjetas → Paginación → Pie de página) sin reordenamientos artificiales con order.
6. Resumen de cambios realizados
• Sustitución de minmax(290px, 1fr) por minmax(min(100%, 270px), 1fr) en .catalogo-grid para eliminar cualquier riesgo de desbordamiento horizontal en móviles estrechos.
• Incorporación de reglas responsive para .barra-filtros, .barra-filtros .campo, .barra-filtros .btn, header y main dentro del punto de ruptura @media (max-width: 600px).



Documentación Ejercicio 2 – Comprobación a 200 % de zoom y viewport de 320 px

• Página y tarea probadas: Página carrito.html (Mi Reserva). Tarea: modificar la duración en horas de una pista reservada (usando los botones - y +) y verificar el subtotal y el total estimado.
• Condición de prueba: Viewport estrecho de 320 píxeles CSS en herramientas de desarrollo (DevTools) y ampliación de pantalla al 200 % de zoom en navegador de escritorio.
• Problema detectado: En un ancho de 320px (y con zoom al 200 %), el contenedor .controles-cantidad disponía los botones -, el texto de horas y el botón + en una sola línea sin flex-wrap: wrap y con áreas táctiles reducidas (padding: 0.35rem 0.75rem), lo que dejaba poco margen de separación en pantallas muy estrechas y dificultaba pulsar con precisión los controles de ajuste. Asimismo, el título h1 de la cabecera ocupaba excesiva altura vertical en 320px.
• Cambio realizado: Se añadió una media query específica @media (max-width: 400px) en css/estilos.css para:
	1. Permitir el salto de línea flexible (flex-wrap: wrap) y centrado en .controles-cantidad, ampliando además el tamaño mínimo táctil de los botones - y + a 44x44px (min-width: 44px; min-height: 44px).
	2. Ajustar ligeramente el tamaño de fuente de header h1 (1.2rem) y el espaciado de los enlaces de navegación (nav a) sin ocultar ningún enlace ni control.
• Resultado tras el cambio: Al repetir la prueba a 320px y al 200 % de zoom, todos los controles siguen visibles y accesibles, los botones - y + se pulsan cómodamente sin solaparse ni provocar desplazamiento lateral, y la tarea de ajustar horas y revisar el importe total se completa sin dificultad.
• Contenido con desplazamiento horizontal por naturaleza: En esta página (y en el resto del sitio) ningún elemento requiere desplazamiento horizontal, ya que todos los bloques, formularios y tarjetas se adaptan verticalmente al ancho disponible.

[Captura pantalla – Antes de la corrección 200% zoom](img/captura1.png)


