# Documentación UD2.8 – Adaptaciones Responsive y Comprobación a 200 % de Zoom

## Ejercicio 1 – Adaptaciones Responsive (`catalogo.html`)

### 1. Página elegida y componentes incluidos
Se ha seleccionado la página `catalogo.html` (Catálogo de instalaciones deportivas), ya que integra cuatro tipos de componentes distintos en una misma vista:
* **Navegación principal (`header` / `nav`):** Título del centro deportivo y enlaces a las 4 secciones (Inicio, Instalaciones, Mi Reserva, Acceso).
* **Formulario de búsqueda y filtros (`.filtros`):** Campo de texto de búsqueda, selectores de superficie y ubicación, y botones de acción.
* **Cuadrícula de resultados (`.catalogo-grid`):** Tarjetas de instalaciones con fotografía, etiqueta destacada, título, descripción, tarifa y botón de acción.
* **Paginación numérica (`.paginacion`):** Controles de navegación entre páginas de resultados.

### 2. Contenido y acciones disponibles en pantallas estrechas
* **Navegación:** Mantener visibles y accesibles los 4 enlaces principales sin ocultarlos ni recortarlos.
* **Filtros:** Conservar todos los campos de búsqueda (texto, superficie y ubicación) junto con los botones totalmente legibles y fáciles de pulsar.
* **Resultados:** Mostrar todas las tarjetas con su imagen completa (sin recortes laterales ni deformación), precio, disponibilidad y botón de acción a ancho completo.
* **Paginación:** Permitir cambiar de página con áreas táctiles cómodas que no se solapen.

### 3. Decisiones de diseño por componente
* **Navegación:** Uso de Flexbox con `flex-wrap: wrap` para que los enlaces se envuelvan si falta espacio y apilamiento vertical centrado en móvil.
* **Filtros:** En escritorio los campos se reparten en fila (`flex: 1 1 200px`), mientras que en móvil se apilan en una sola columna (`flex-direction: column`) con los botones ocupando el 100 % del ancho.
* **Cuadrícula de resultados:** Uso de CSS Grid fluido con `minmax(min(100%, 270px), 1fr)` para evitar desbordamiento horizontal en móviles estrechos (`320px–360px`), pasando de 3 columnas en escritorio a 2 en tablet y 1 en móvil. La tarjeta destacada (`.tarjeta-destacada`) ocupa 2 columnas solo cuando hay ancho suficiente.
* **Paginación:** Uso de Flexbox con `flex-wrap: wrap` y `gap: 0.6rem` para que los botones numéricos salten de línea ordenadamente.

### 4. Media Queries y Breakpoints aplicados
* **`@media (max-width: 600px)` (Móvil / pantalla estrecha):**
  * Reduce el `padding` lateral de `header` y `main` a `1rem`.
  * Apila y centra la cabecera (`.contenedor-cabecera`) y centra los enlaces de `nav ul`.
  * Cambia `.barra-filtros` a disposición vertical (`flex-direction: column; align-items: stretch`) y expande sus campos y botones al 100 % de ancho.
* **`@media (min-width: 680px)` (Tablet y Escritorio):**
  * Permite que `.tarjeta-destacada` ocupe 2 columnas (`grid-column: span 2`) únicamente cuando la cuadrícula dispone de al menos dos columnas reales.

### 5. Comprobación en distintos anchos y orden de lectura
* **Ancho estrecho (`360px`):** Cabecera centrada, filtros apilados verticalmente a ancho completo, tarjetas en 1 sola columna sin scroll horizontal y paginación legible.
* **Ancho intermedio (`768px`):** Cabecera en una línea, filtros distribuidos en filas flexibles y cuadrícula de 2 columnas con la tarjeta destacada ocupando el ancho superior.
* **Ancho amplio (`1280px`):** Contenedor centrado a `1200px`, filtros alineados y cuadrícula de 3 columnas.
* **Orden de lectura:** El flujo visual coincide exactamente con el orden del DOM HTML (`Cabecera → Aviso → Filtros → Resumen → Tarjetas → Paginación → Pie de página`) sin reordenamientos con `order`.

---

## Ejercicio 2 – Comprobación a 200 % de zoom y viewport de 320 px (`carrito.html`)

* **Página y tarea probadas:** Página `carrito.html` (Mi Reserva). Tarea: modificar la duración en horas de una pista reservada (usando los botones `-` y `+`) y verificar el subtotal y el total estimado.
* **Condición de prueba:** Viewport estrecho de `320px` en DevTools y ampliación de pantalla al **200 % de zoom** en navegador de escritorio (`1366px` reales → `683px` efectivos).
* **Problema detectado:** En anchos estrechos (`320px`) y al ampliar al `200 %` (`683px`), los elementos internos de `.fila-carrito` (título de la pista, controles `-`/`+`, subtotal y botón `Eliminar`) quedaban demasiado juntos en una sola línea, y en `320px` los botones `-` y `+` tenían un área táctil reducida.
* **Cambios realizados:**
  1. Se reorganizó `.fila-carrito` y `.acciones-carrito` en disposición vertical (`flex-direction: column`) en pantallas estrechas para evitar solapamientos y facilitar la lectura de importes.
  2. Se añadió `@media (max-width: 400px)` en `css/estilos.css` para permitir `flex-wrap: wrap` en `.controles-cantidad`, garantizar un tamaño táctil mínimo de `44x44px` en los botones `-` y `+`, y ajustar el tamaño de `header h1` (`1.2rem`) y `nav a`.
* **Contenido con desplazamiento horizontal por naturaleza:** Ningún elemento requiere desplazamiento horizontal en este sitio, ya que todos los bloques y formularios se adaptan verticalmente al ancho disponible.

![Captura pantalla – Comprobación 200% zoom](../docs/zoom_200_UD2.8_Diseno_adaptable_II_EJERCICIO_2.png)